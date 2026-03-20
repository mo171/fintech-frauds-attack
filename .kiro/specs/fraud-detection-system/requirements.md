# Requirements Document

## Introduction

An AI-powered, multi-layer fraud detection system that scores financial transactions in real-time before settlement, provides an analyst dashboard for triage and investigation, delivers customer-facing anomaly warnings, and includes a preventive browser extension for phishing/scam detection. The system uses a multi-agent architecture combining a trained ML model (XGBoost), anomaly detection (Isolation Forest), and rule-based agents to produce explainable risk scores.

The training dataset is the Kaggle "Bank Transaction Fraud Detection" dataset (marusagar), which contains labeled transactions with features including transaction amounts, account balances, account type, demographics, verification flags, and a binary `fraudulent` target column.

---

## Glossary

- **Transaction**: A financial event submitted for scoring (payment, transfer, withdrawal).
- **Risk_Score**: A 0–100 composite score representing fraud likelihood.
- **Risk_Band**: Categorical label derived from Risk_Score: `LOW`, `REVIEW`, `HIGH`.
- **Action**: System-recommended disposition: `ALLOW`, `REVIEW`, or `BLOCK`.
- **ML_Model**: The trained XGBoost supervised classifier (primary scoring model).
- **Anomaly_Model**: The trained Isolation Forest unsupervised model (novelty detection).
- **Feature_Vector**: The set of engineered numeric/categorical features fed to models.
- **Reason_Codes**: Machine-readable codes explaining score contributors (e.g., `VELOCITY_SPIKE`, `NEW_DEVICE`, `AMOUNT_OUTLIER`).
- **Reasons**: Human-readable explanation strings derived from Reason_Codes.
- **Sub_Scores**: Per-agent intermediate scores: `mlScore`, `anomalyScore`, `rulesScore`.
- **Feedback**: Analyst or customer label applied to a scored transaction (`FRAUD` or `LEGIT`).
- **Drift**: Statistical shift in feature or score distributions over time.
- **Scoring_API**: The backend REST service that accepts transactions and returns risk scores.
- **Dashboard**: The web-based analyst interface for monitoring, triage, and feedback.
- **Customer_App**: The customer-facing UI surface showing anomaly warnings and confirmation flows.
- **Extension**: The browser extension providing phishing/scam page detection.
- **Replay_Simulator**: A component that streams historical dataset rows as live transaction events.
- **Agent**: A modular processing unit with a single responsibility in the scoring pipeline.
- **Model_Version**: A string identifier for the currently loaded ML artifact.
- **SMOTE**: Synthetic Minority Over-sampling Technique for handling class imbalance.

---

## Requirements

### Requirement 1: Transaction Ingestion

**User Story:** As a bank/PSP integration engineer, I want to submit transactions to the system via a REST API and via a replay simulator, so that the system can score them in real-time and I can demonstrate the system without a live bank connection.

#### Acceptance Criteria

1. THE Scoring_API SHALL expose a `POST /risk/score` endpoint that accepts a transaction payload and returns a scored result.
2. WHEN a transaction payload is received, THE Scoring_API SHALL validate that all required fields are present and correctly typed before processing.
3. IF a required field is missing or malformed, THEN THE Scoring_API SHALL return an HTTP 422 response with a field-level error description.
4. THE Replay_Simulator SHALL read rows from the training dataset CSV in timestamp order and submit them to `POST /risk/score` at a configurable replay rate.
5. WHEN the Replay_Simulator is started, THE Replay_Simulator SHALL emit transactions at a rate between 1 and 100 transactions per second, configurable via a parameter.

---

### Requirement 2: Feature Engineering

**User Story:** As a data scientist, I want the system to compute a consistent feature vector from raw transaction data, so that both the ML model and anomaly model receive correctly preprocessed inputs.

#### Acceptance Criteria

1. THE Feature_Builder_Agent SHALL compute a Feature_Vector from each incoming transaction and cached per-user baseline statistics.
2. THE Feature_Builder_Agent SHALL compute velocity features: transaction count and total amount in the last 1 hour, 6 hours, and 24 hours per account.
3. THE Feature_Builder_Agent SHALL compute an amount z-score relative to the user's historical mean and standard deviation.
4. THE Feature_Builder_Agent SHALL produce a binary `new_merchant` flag when the merchant has not appeared in the user's transaction history.
5. THE Feature_Builder_Agent SHALL produce a binary `new_device` flag when the device identifier has not appeared in the user's transaction history.
6. THE Feature_Builder_Agent SHALL apply the same preprocessing pipeline (encoding, scaling) used during model training to ensure feature consistency.
7. WHEN a user has fewer than 5 historical transactions, THE Feature_Builder_Agent SHALL use global population statistics as fallback for z-score computation.

---

### Requirement 3: ML Model Training

**User Story:** As a data scientist, I want to train a supervised XGBoost classifier and an Isolation Forest anomaly model on the Kaggle bank transaction dataset, so that the system has a production-ready scoring artifact.

#### Acceptance Criteria

1. THE ML_Model SHALL be trained on the Kaggle "Bank Transaction Fraud Detection" dataset using XGBoost as the primary classifier.
2. WHEN training, THE ML_Model training pipeline SHALL apply SMOTE to address class imbalance before fitting the classifier.
3. THE ML_Model training pipeline SHALL perform a stratified train/validation/test split with ratios 70/15/15.
4. THE ML_Model training pipeline SHALL output a serialized model artifact and a `modelVersion` string derived from the training timestamp.
5. THE ML_Model training pipeline SHALL log evaluation metrics: ROC-AUC, precision, recall, F1-score, and false positive rate on the held-out test set.
6. THE Anomaly_Model SHALL be trained as an Isolation Forest on the same dataset feature space (unsupervised, using all transactions).
7. THE ML_Model training pipeline SHALL serialize the fitted preprocessing pipeline (scaler, encoder) alongside the model artifact so that serving-time features are transformed identically to training-time features.
8. WHEN the trained ML_Model achieves a ROC-AUC below 0.80 on the test set, THE training pipeline SHALL emit a warning and halt artifact export.

---

### Requirement 4: Real-Time Risk Scoring

**User Story:** As a bank risk engine owner, I want every submitted transaction to receive a composite risk score with sub-scores and reason codes within 500ms, so that I can make authorization decisions before settlement.

#### Acceptance Criteria

1. WHEN a transaction is received, THE Scoring_API SHALL return a scored response within 500 milliseconds (p95 latency).
2. THE Scoring_API SHALL compute a composite `riskScore` (0–100) using the formula: `riskScore = 100 × clip(w1×mlScore + w2×anomalyScore + w3×rulesScore, 0, 1)`.
3. THE Scoring_API SHALL derive `riskBand` from `riskScore`: `LOW` for scores 0–39, `REVIEW` for 40–69, `HIGH` for 70–100.
4. THE Scoring_API SHALL derive `action` from `riskBand`: `ALLOW` for `LOW`, `REVIEW` for `REVIEW`, `BLOCK` for `HIGH`.
5. THE Scoring_API SHALL include `mlScore`, `anomalyScore`, `rulesScore`, `reasons[]`, `modelVersion`, and `latencyMs` in every scored response.
6. THE Fraud_Prediction_Agent SHALL load the serialized ML_Model artifact at startup and cache it in memory for the lifetime of the process.
7. THE Anomaly_Detection_Agent SHALL compute an `anomalyScore` using the Isolation Forest model and per-user z-score statistics.
8. THE Rules_Policy_Agent SHALL evaluate at minimum the following rules: velocity spike (>3× user 24h average), impossible travel (geo distance > 500km in < 1 hour), suspicious merchant category, and amount threshold breach.
9. THE Explanation_Agent SHALL map Reason_Codes to human-readable Reasons strings and include the top 3 contributors in the response.

---

### Requirement 5: Persistent Storage

**User Story:** As a fraud ops analyst, I want all scored transactions, sub-scores, reasons, and feedback labels to be persisted in a relational database, so that I can query, investigate, and audit the system's decisions.

#### Acceptance Criteria

1. THE Scoring_API SHALL persist every scored transaction to the database within the same request lifecycle before returning the response.
2. THE database SHALL store: transaction payload fields, Feature_Vector, Sub_Scores, `riskScore`, `riskBand`, `action`, `reasons[]`, `modelVersion`, `latencyMs`, and `createdAt` timestamp.
3. THE database SHALL store Feedback records linked to transactions with fields: `transactionId`, `label` (`FRAUD`/`LEGIT`), `source` (`ANALYST`/`CUSTOMER`), and `createdAt`.
4. WHEN a Feedback record is created, THE database SHALL update the corresponding transaction's `feedbackLabel` and `feedbackAt` fields.
5. THE database schema SHALL be defined and managed via SQL migration files.

---

### Requirement 6: Analyst Dashboard

**User Story:** As a fraud ops analyst, I want a web dashboard that shows a live feed of scored transactions, lets me open investigation views, and submit fraud/legit labels, so that I can triage alerts efficiently.

#### Acceptance Criteria

1. THE Dashboard SHALL display a paginated, filterable transaction feed sourced from `GET /risk/feed`, refreshing at most every 5 seconds.
2. THE Dashboard SHALL allow filtering the feed by `riskBand` (`LOW`, `REVIEW`, `HIGH`) and by date range.
3. WHEN an analyst opens a transaction detail view, THE Dashboard SHALL display: transaction fields, sub-score breakdown (ML / anomaly / rules), reasons list, user context timeline, and current feedback status.
4. WHEN an analyst submits a feedback label, THE Dashboard SHALL call `POST /risk/feedback` and reflect the updated label in the feed within one refresh cycle.
5. THE Dashboard SHALL display a metrics panel sourced from `GET /risk/metrics` showing: total transactions scored, review rate (%), block rate (%), average latency (ms), and model version.
6. WHEN the `riskBand` is `HIGH`, THE Dashboard SHALL visually distinguish the row with a red indicator.
7. WHEN the `riskBand` is `REVIEW`, THE Dashboard SHALL visually distinguish the row with an amber indicator.

---

### Requirement 7: Customer Warning Flow

**User Story:** As a customer, I want to receive an immediate warning when a high-risk transaction is detected on my account and be able to confirm or deny it, so that I can stop unauthorized transactions.

#### Acceptance Criteria

1. WHEN a scored transaction has `riskBand` of `HIGH` or `REVIEW`, THE Customer_App SHALL display a warning notification containing the transaction amount, merchant, and risk reason.
2. THE Customer_App SHALL present a "Was this you?" confirmation UI with two actions: `CONFIRM` and `DENY`.
3. WHEN a customer selects `DENY`, THE Customer_App SHALL submit a Feedback record with `label = FRAUD` and `source = CUSTOMER` via `POST /risk/feedback`.
4. WHEN a customer selects `CONFIRM`, THE Customer_App SHALL submit a Feedback record with `label = LEGIT` and `source = CUSTOMER` via `POST /risk/feedback`.
5. WHEN a customer denies a transaction, THE Customer_App SHALL display a confirmation message that the report has been submitted and recommend contacting the bank.

---

### Requirement 8: Phishing / Scam Shield Extension

**User Story:** As a customer, I want a browser extension that warns me when I visit a suspicious payment page or follow a scam link, so that I can avoid account takeover attempts before they result in fraudulent transactions.

#### Acceptance Criteria

1. WHEN a user navigates to a URL, THE Extension SHALL evaluate the URL against phishing heuristics and display a warning badge if the risk is elevated.
2. THE Extension SHALL evaluate at minimum: lookalike domain patterns (edit distance ≤ 2 from known financial domains), domain age (< 30 days where detectable), presence of suspicious keywords in the URL path, and absence of HTTPS.
3. WHEN the Extension detects a high-risk URL, THE Extension SHALL display a warning overlay with reason chips explaining the detection.
4. THE Extension SHALL operate without sending the full URL to any external server; all heuristic evaluation SHALL occur client-side within the extension.
5. WHEN a phishing signal is detected, THE Extension SHALL optionally record a `phishingSignal` event (user-id + timestamp + domain hash) to the Scoring_API for correlation with future transactions.

---

### Requirement 9: Feedback Loop and Drift Monitoring

**User Story:** As a data scientist, I want analyst and customer feedback to be collected and drift in model inputs to be monitored, so that the system can signal when retraining is needed.

#### Acceptance Criteria

1. THE Feedback_Agent SHALL aggregate all Feedback records and expose a summary via `GET /risk/metrics` including: total feedback count, fraud label rate, and legit label rate.
2. THE Drift_Monitor_Agent SHALL compute rolling feature distribution statistics (mean, std) over a configurable window (default: last 1000 transactions).
3. WHEN the mean of any feature deviates by more than 2 standard deviations from the training baseline, THE Drift_Monitor_Agent SHALL emit a drift alert stored in the database.
4. THE Dashboard SHALL display active drift alerts in the metrics panel.
5. THE Feedback_Agent SHALL write labeled transactions to a retraining queue file (CSV append) so that a data scientist can trigger a new training run.

---

### Requirement 10: API Completeness

**User Story:** As a developer integrating the system, I want a complete and consistent REST API, so that all surfaces (dashboard, customer app, extension) can be built against a stable contract.

#### Acceptance Criteria

1. THE Scoring_API SHALL expose `POST /risk/score` for transaction scoring.
2. THE Scoring_API SHALL expose `GET /risk/feed` with pagination (`page`, `pageSize`) and filter (`riskBand`, `startDate`, `endDate`) query parameters.
3. THE Scoring_API SHALL expose `GET /risk/transaction/:id` returning full transaction detail including sub-scores, reasons, feature vector, and feedback history.
4. THE Scoring_API SHALL expose `POST /risk/feedback` accepting `transactionId`, `label`, and `source`.
5. THE Scoring_API SHALL expose `GET /risk/metrics` returning aggregate statistics.
6. THE Scoring_API SHALL expose `POST /risk/phishing-signal` for extension-reported phishing events.
7. WHEN any endpoint receives an unauthenticated request, THE Scoring_API SHALL return HTTP 401.
8. THE Scoring_API SHALL include an API key authentication mechanism for all endpoints.
