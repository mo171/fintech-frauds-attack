# Design Document — Fraud Detection System

## Overview

A multi-layer, real-time fraud detection platform composed of three surfaces:

1. **Scoring API + Analyst Dashboard** (core): Python/FastAPI backend scoring transactions via a multi-agent pipeline (ML + anomaly + rules), persisting to PostgreSQL, serving a React analyst dashboard.
2. **Customer App** (secondary): React web app showing anomaly warnings and a "Was this you?" confirmation flow.
3. **Browser Extension** (preventive add-on): Manifest V3 Chrome extension evaluating URLs client-side for phishing/scam signals.

Training dataset: Kaggle "Bank Transaction Fraud Detection" (marusagar) — labeled transactions with features: transaction time, current/last/most-recent bank amounts, time taken, account type, marital status, age, occupation, credit card type, verification flags, and binary `fraudulent` target.

---

## Architecture

```mermaid
graph TD
    subgraph Ingestion
        RS[Replay Simulator] -->|POST /risk/score| API
        BANK[Bank / PSP] -->|POST /risk/score| API
    end
    subgraph Backend
        API[Scoring API - FastAPI] --> FB[Agent A: Feature Builder]
        FB --> FP[Agent B: XGBoost]
        FB --> AD[Agent C: IsoForest]
        FB --> RP[Agent D: Rules and Policy]
        FP & AD & RP --> SC[Score Combiner]
        SC --> EX[Agent F: Explanation]
        EX --> PERSIST[Persist to DB]
    end
    subgraph Async
        FA[Agent G: Feedback]
        DM[Agent H: Drift Monitor]
    end
    PERSIST --> PG[(PostgreSQL)]
    FA --> PG
    FA --> RQ[Retraining Queue CSV]
    DM --> PG
    DASH[Analyst Dashboard] -->|REST| API
    CAPP[Customer App] -->|REST| API
    EXT[Browser Extension] -->|POST /risk/phishing-signal| API
```

---

## Components and Interfaces

### Backend (Python / FastAPI)

| Component | Responsibility |
|---|---|
| `api/routes/score.py` | POST /risk/score |
| `api/routes/feed.py` | GET /risk/feed |
| `api/routes/transaction.py` | GET /risk/transaction/:id |
| `api/routes/feedback.py` | POST /risk/feedback |
| `api/routes/metrics.py` | GET /risk/metrics |
| `api/routes/phishing.py` | POST /risk/phishing-signal |
| `agents/feature_builder.py` | Agent A: feature engineering |
| `agents/fraud_prediction.py` | Agent B: XGBoost inference |
| `agents/anomaly_detection.py` | Agent C: Isolation Forest inference |
| `agents/rules_policy.py` | Agent D: rule evaluation + action derivation |
| `agents/explanation.py` | Agent F: reason code to human text |
| `agents/feedback_agent.py` | Agent G: feedback aggregation + retraining queue |
| `agents/drift_monitor.py` | Agent H: rolling drift detection |
| `ml/train.py` | Training pipeline |
| `ml/preprocess.py` | Shared preprocessing pipeline |
| `replay/simulator.py` | CSV replay streamer |
| `db/models.py` | SQLAlchemy ORM models |
| `db/migrations/` | SQL migration files |

### Frontend (React / TypeScript)

| Component | Responsibility |
|---|---|
| `dashboard/TransactionFeed` | Paginated, filterable feed |
| `dashboard/TransactionDetail` | Investigation view with sub-scores |
| `dashboard/MetricsPanel` | Aggregate stats + drift alerts |
| `dashboard/FeedbackButton` | Fraud/legit label submission |
| `customer/WarningCard` | High-risk transaction warning |
| `customer/ConfirmDenyFlow` | "Was this you?" UX |

### Browser Extension (Manifest V3)

| Component | Responsibility |
|---|---|
| `background.js` | Service worker, URL evaluation on navigation |
| `content.js` | Warning overlay injection |
| `heuristics.js` | Client-side phishing heuristics |
| `popup.html` | Extension popup UI |

---

## Data Models

```typescript
interface ScoredTransaction {
  transactionId: string;
  accountId: string;
  amount: number;
  merchantId: string;
  merchantCategory: string;
  deviceId: string;
  timestamp: string;
  mlScore: number;        // 0.0 to 1.0
  anomalyScore: number;   // 0.0 to 1.0
  rulesScore: number;     // 0.0 to 1.0
  riskScore: number;      // 0 to 100
  riskBand: "LOW" | "REVIEW" | "HIGH";
  action: "ALLOW" | "REVIEW" | "BLOCK";
  reasons: string[];      // top 3 human-readable
  reasonCodes: string[];
  modelVersion: string;
  latencyMs: number;
  feedbackLabel: "FRAUD" | "LEGIT" | null;
  feedbackAt: string | null;
  createdAt: string;
}

interface FeedbackRecord {
  feedbackId: string;
  transactionId: string;
  label: "FRAUD" | "LEGIT";
  source: "ANALYST" | "CUSTOMER";
  createdAt: string;
}
```

---

## Database Schema (PostgreSQL)

### SQL Migration: `001_initial_schema.sql`

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- transactions
CREATE TABLE transactions (
    transaction_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    account_id          VARCHAR(64)      NOT NULL,
    amount              NUMERIC(18, 4)   NOT NULL,
    merchant_id         VARCHAR(128),
    merchant_category   VARCHAR(64),
    device_id           VARCHAR(128),
    ip_address          INET,
    latitude            DOUBLE PRECISION,
    longitude           DOUBLE PRECISION,
    transaction_time    TIMESTAMPTZ      NOT NULL,
    feature_vector      JSONB,
    ml_score            NUMERIC(6, 5)    NOT NULL,
    anomaly_score       NUMERIC(6, 5)    NOT NULL,
    rules_score         NUMERIC(6, 5)    NOT NULL,
    risk_score          SMALLINT         NOT NULL CHECK (risk_score BETWEEN 0 AND 100),
    risk_band           VARCHAR(8)       NOT NULL CHECK (risk_band IN ('LOW','REVIEW','HIGH')),
    action              VARCHAR(8)       NOT NULL CHECK (action IN ('ALLOW','REVIEW','BLOCK')),
    reasons             TEXT[]           NOT NULL DEFAULT '{}',
    reason_codes        TEXT[]           NOT NULL DEFAULT '{}',
    model_version       VARCHAR(64)      NOT NULL,
    latency_ms          INTEGER          NOT NULL,
    feedback_label      VARCHAR(8)       CHECK (feedback_label IN ('FRAUD','LEGIT')),
    feedback_at         TIMESTAMPTZ,
    created_at          TIMESTAMPTZ      NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_transactions_account_id  ON transactions (account_id);
CREATE INDEX idx_transactions_risk_band   ON transactions (risk_band);
CREATE INDEX idx_transactions_created_at  ON transactions (created_at DESC);

-- feedback
CREATE TABLE feedback (
    feedback_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id      UUID             NOT NULL REFERENCES transactions(transaction_id) ON DELETE CASCADE,
    label               VARCHAR(8)       NOT NULL CHECK (label IN ('FRAUD','LEGIT')),
    source              VARCHAR(16)      NOT NULL CHECK (source IN ('ANALYST','CUSTOMER')),
    created_at          TIMESTAMPTZ      NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_feedback_transaction_id ON feedback (transaction_id);

-- trigger: sync feedback_label back to transactions row
CREATE OR REPLACE FUNCTION sync_feedback_label()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE transactions
    SET feedback_label = NEW.label,
        feedback_at    = NEW.created_at
    WHERE transaction_id = NEW.transaction_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_sync_feedback
AFTER INSERT ON feedback
FOR EACH ROW EXECUTE FUNCTION sync_feedback_label();

-- phishing_signals
CREATE TABLE phishing_signals (
    signal_id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    account_id          VARCHAR(64),
    domain_hash         VARCHAR(64)      NOT NULL,
    reason_codes        TEXT[]           NOT NULL DEFAULT '{}',
    phish_score         NUMERIC(6, 5)    NOT NULL,
    created_at          TIMESTAMPTZ      NOT NULL DEFAULT NOW()
);

-- drift_alerts
CREATE TABLE drift_alerts (
    alert_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    feature_name        VARCHAR(128)     NOT NULL,
    training_mean       DOUBLE PRECISION NOT NULL,
    training_std        DOUBLE PRECISION NOT NULL,
    current_mean        DOUBLE PRECISION NOT NULL,
    deviation_sigmas    DOUBLE PRECISION NOT NULL,
    resolved_at         TIMESTAMPTZ,
    created_at          TIMESTAMPTZ      NOT NULL DEFAULT NOW()
);

-- user_baselines (per-account rolling stats for feature engineering)
CREATE TABLE user_baselines (
    account_id          VARCHAR(64)      PRIMARY KEY,
    tx_count            INTEGER          NOT NULL DEFAULT 0,
    amount_mean         DOUBLE PRECISION NOT NULL DEFAULT 0,
    amount_std          DOUBLE PRECISION NOT NULL DEFAULT 0,
    known_merchants     TEXT[]           NOT NULL DEFAULT '{}',
    known_devices       TEXT[]           NOT NULL DEFAULT '{}',
    last_latitude       DOUBLE PRECISION,
    last_longitude      DOUBLE PRECISION,
    last_tx_time        TIMESTAMPTZ,
    updated_at          TIMESTAMPTZ      NOT NULL DEFAULT NOW()
);

-- api_keys
CREATE TABLE api_keys (
    key_id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    key_hash            VARCHAR(128)     NOT NULL UNIQUE,
    label               VARCHAR(128)     NOT NULL,
    is_active           BOOLEAN          NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ      NOT NULL DEFAULT NOW()
);
```

---

## ML Model — Training Specification

### Dataset

**Source**: Kaggle — "Bank Transaction Fraud Detection" (marusagar)
**Target column**: `fraudulent` (binary: 0 = legit, 1 = fraud)

| Column | Type | Description |
|---|---|---|
| `transaction_id` | int | Row identifier |
| `transaction_time` | datetime | Timestamp |
| `current_bank_amount` | float | Balance at transaction time |
| `last_bank_amount` | float | Previous balance |
| `most_recent_bank_amount` | float | Most recent recorded balance |
| `time_taken` | float | Seconds to complete transaction |
| `account_type` | categorical | Type of bank account |
| `marital_status` | categorical | Customer marital status |
| `age` | int | Customer age |
| `occupation` | categorical | Customer occupation |
| `credit_card_type` | categorical | Credit card type |
| `account_source_verification` | binary | Source account verified |
| `transaction_source_verification` | binary | Transaction source verified |
| `account_destination_verification` | binary | Destination account verified |
| `fraudulent` | binary | **Target**: 1 = fraud, 0 = legit |

### Engineered Features

```python
df["amount_delta"]         = df["current_bank_amount"] - df["last_bank_amount"]
df["balance_change_ratio"] = df["amount_delta"] / (df["last_bank_amount"].abs() + 1e-9)
```

### Preprocessing Pipeline (`ml/preprocess.py`)

```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, OrdinalEncoder
from sklearn.impute import SimpleImputer

numeric_features     = ["current_bank_amount", "last_bank_amount", "most_recent_bank_amount",
                        "time_taken", "age", "amount_delta", "balance_change_ratio"]
categorical_features = ["account_type", "marital_status", "occupation", "credit_card_type"]
binary_features      = ["account_source_verification", "transaction_source_verification",
                        "account_destination_verification"]

numeric_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler",  StandardScaler()),
])
categorical_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("encoder", OrdinalEncoder(handle_unknown="use_encoded_value", unknown_value=-1)),
])

def build_preprocessor():
    return ColumnTransformer([
        ("num", numeric_pipeline,     numeric_features),
        ("cat", categorical_pipeline, categorical_features),
        ("bin", "passthrough",        binary_features),
    ])
```

### Training Pipeline (`ml/train.py`)

```python
import pandas as pd, numpy as np, joblib, json
from datetime import datetime
from sklearn.model_selection import train_test_split
from sklearn.metrics import roc_auc_score, precision_score, recall_score, f1_score, confusion_matrix
from sklearn.ensemble import IsolationForest
from imblearn.over_sampling import SMOTE
from xgboost import XGBClassifier
from ml.preprocess import build_preprocessor

df = pd.read_csv("data/bank_transaction_fraud.csv")
df["amount_delta"]         = df["current_bank_amount"] - df["last_bank_amount"]
df["balance_change_ratio"] = df["amount_delta"] / (df["last_bank_amount"].abs() + 1e-9)

X = df.drop(columns=["transaction_id", "transaction_time", "fraudulent"])
y = df["fraudulent"]

# Stratified 70 / 15 / 15 split
X_train, X_temp, y_train, y_temp = train_test_split(X, y, test_size=0.30, stratify=y, random_state=42)
X_val,   X_test, y_val,   y_test = train_test_split(X_temp, y_temp, test_size=0.50, stratify=y_temp, random_state=42)

preprocessor = build_preprocessor()
X_train_proc = preprocessor.fit_transform(X_train)   # fit on train only
X_val_proc   = preprocessor.transform(X_val)
X_test_proc  = preprocessor.transform(X_test)

# SMOTE on training set only
X_train_res, y_train_res = SMOTE(random_state=42, k_neighbors=5).fit_resample(X_train_proc, y_train)

# XGBoost
xgb_model = XGBClassifier(
    n_estimators=400, max_depth=6, learning_rate=0.05,
    subsample=0.8, colsample_bytree=0.8,
    eval_metric="auc", early_stopping_rounds=20,
    random_state=42, n_jobs=-1,
)
xgb_model.fit(X_train_res, y_train_res, eval_set=[(X_val_proc, y_val)], verbose=50)

# Isolation Forest (unsupervised, all training features)
iso_forest = IsolationForest(n_estimators=200, contamination=0.05, random_state=42, n_jobs=-1)
iso_forest.fit(X_train_proc)

# Evaluate
y_pred_proba = xgb_model.predict_proba(X_test_proc)[:, 1]
y_pred       = (y_pred_proba >= 0.5).astype(int)
tn, fp, fn, tp = confusion_matrix(y_test, y_pred).ravel()
metrics = {
    "roc_auc":   round(roc_auc_score(y_test, y_pred_proba), 4),
    "precision": round(precision_score(y_test, y_pred), 4),
    "recall":    round(recall_score(y_test, y_pred), 4),
    "f1":        round(f1_score(y_test, y_pred), 4),
    "fpr":       round(fp / (fp + tn), 4),
}
print(json.dumps(metrics, indent=2))

# Guard: halt if ROC-AUC < 0.80
if metrics["roc_auc"] < 0.80:
    raise ValueError(f"ROC-AUC {metrics['roc_auc']} below 0.80. Artifact export halted.")

# Serialize
model_version = f"xgb_{datetime.utcnow().strftime('%Y%m%d_%H%M%S')}"
joblib.dump(xgb_model,    f"ml/artifacts/{model_version}_xgb.pkl")
joblib.dump(iso_forest,   f"ml/artifacts/{model_version}_iso.pkl")
joblib.dump(preprocessor, f"ml/artifacts/{model_version}_prep.pkl")
with open("ml/artifacts/latest_version.txt", "w") as f:
    f.write(model_version)
with open(f"ml/artifacts/{model_version}_metrics.json", "w") as f:
    json.dump(metrics, f, indent=2)
```

### Serving-Time Inference

```python
# Loaded once at startup, cached for process lifetime
class ModelRegistry:
    def __init__(self, version: str):
        base = f"ml/artifacts/{version}"
        self.preprocessor = joblib.load(f"{base}_prep.pkl")
        self.xgb          = joblib.load(f"{base}_xgb.pkl")
        self.iso          = joblib.load(f"{base}_iso.pkl")
        self.version      = version

    def score(self, feature_dict: dict) -> dict:
        X      = pd.DataFrame([feature_dict])
        X_proc = self.preprocessor.transform(X)
        ml_score      = float(self.xgb.predict_proba(X_proc)[0, 1])
        raw_iso       = self.iso.decision_function(X_proc)[0]
        anomaly_score = float(np.clip(1.0 - (raw_iso + 0.5), 0.0, 1.0))
        return {"mlScore": ml_score, "anomalyScore": anomaly_score}
```

### Score Combination

```python
W1, W2, W3 = 0.50, 0.30, 0.20  # ml, anomaly, rules

def combine_scores(ml_score: float, anomaly_score: float, rules_score: float):
    raw        = W1 * ml_score + W2 * anomaly_score + W3 * rules_score
    risk_score = int(round(min(max(raw, 0.0), 1.0) * 100))
    if risk_score >= 70:   return risk_score, "HIGH",   "BLOCK"
    elif risk_score >= 40: return risk_score, "REVIEW", "REVIEW"
    else:                  return risk_score, "LOW",    "ALLOW"
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Invalid payload returns 422
*For any* transaction payload with one or more required fields missing or of the wrong type, the Scoring API SHALL return HTTP 422 with a field-level error body.
**Validates: Requirements 1.2, 1.3**

### Property 2: Replay simulator preserves timestamp order
*For any* CSV dataset, the Replay Simulator SHALL emit transactions in non-decreasing `transaction_time` order.
**Validates: Requirements 1.4**

### Property 3: Feature vector completeness
*For any* valid transaction and user history, the Feature Builder Agent SHALL produce a Feature_Vector with all required fields and no null values.
**Validates: Requirements 2.1**

### Property 4: Velocity feature correctness
*For any* account history and incoming transaction, velocity counts and sums SHALL exactly match the count and sum of transactions within the respective time windows.
**Validates: Requirements 2.2**

### Property 5: Amount z-score correctness
*For any* account history with at least 5 transactions, the z-score SHALL equal `(amount - mean) / std` using the account's historical statistics.
**Validates: Requirements 2.3**

### Property 6: New entity flag correctness
*For any* transaction, `new_merchant` SHALL be True iff the merchant is absent from the account's known merchant list; `new_device` SHALL be True iff the device is absent from the account's known device list.
**Validates: Requirements 2.4, 2.5**

### Property 7: Preprocessing consistency (round-trip)
*For any* raw feature row, applying the fitted preprocessing pipeline at serving time SHALL produce an identical transformed vector to applying it at training time.
**Validates: Requirements 2.6, 3.7**

### Property 8: Stratified split preserves fraud rate
*For any* dataset split, the fraud rate in each split SHALL be within 1 percentage point of the overall dataset fraud rate.
**Validates: Requirements 3.3**

### Property 9: Training metrics are in valid ranges
*For any* completed training run, all reported metrics (ROC-AUC, precision, recall, F1, FPR) SHALL be in [0.0, 1.0].
**Validates: Requirements 3.5**

### Property 10: Score combination formula correctness
*For any* triple (mlScore, anomalyScore, rulesScore) each in [0, 1], the composite riskScore SHALL equal `round(clip(0.5*ml + 0.3*anomaly + 0.2*rules, 0, 1) * 100)` and SHALL be an integer in [0, 100].
**Validates: Requirements 4.2**

### Property 11: Risk band and action mapping
*For any* riskScore in [0, 100]: 0-39 maps to LOW/ALLOW, 40-69 maps to REVIEW/REVIEW, 70-100 maps to HIGH/BLOCK.
**Validates: Requirements 4.3, 4.4**

### Property 12: Scored response contains all required fields
*For any* successfully scored transaction, the response SHALL contain: mlScore, anomalyScore, rulesScore, riskScore, riskBand, action, reasons (length <= 3), modelVersion, and latencyMs.
**Validates: Requirements 4.5**

### Property 13: Anomaly score is in [0, 1]
*For any* feature vector, the Anomaly Detection Agent SHALL return an anomalyScore in [0.0, 1.0].
**Validates: Requirements 4.7**

### Property 14: Rules agent reason codes
*For any* transaction that triggers a rule (velocity spike, impossible travel, suspicious merchant, amount threshold), the Rules Policy Agent SHALL include the corresponding reason code in its output.
**Validates: Requirements 4.8**

### Property 15: Explanation agent limits to top 3
*For any* set of reason codes, the Explanation Agent SHALL return at most 3 human-readable reason strings.
**Validates: Requirements 4.9**

### Property 16: Transaction persistence round-trip
*For any* transaction submitted to POST /risk/score, querying GET /risk/transaction/:id SHALL return a record with the same riskScore, riskBand, action, and reasons.
**Validates: Requirements 5.1, 5.2**

### Property 17: Feedback round-trip
*For any* feedback submission, the corresponding transaction record SHALL have feedbackLabel updated to the submitted label.
**Validates: Requirements 5.3, 5.4**

### Property 18: Feed filter correctness
*For any* filter combination (riskBand, startDate, endDate), all transactions returned by GET /risk/feed SHALL satisfy all applied filter predicates.
**Validates: Requirements 6.2**

### Property 19: Customer warning triggers on HIGH or REVIEW
*For any* scored transaction with riskBand HIGH or REVIEW, the Customer App warning component SHALL render with amount, merchant, and at least one reason.
**Validates: Requirements 7.1**

### Property 20: Customer feedback label correctness
*For any* customer action (CONFIRM or DENY), the submitted Feedback record SHALL have label=LEGIT for CONFIRM and label=FRAUD for DENY, with source=CUSTOMER in both cases.
**Validates: Requirements 7.3, 7.4**

### Property 21: Extension heuristic correctness
*For any* URL, the extension heuristic engine SHALL correctly identify lookalike domains (edit distance <= 2 from known financial domains), absence of HTTPS, and suspicious keywords in the path.
**Validates: Requirements 8.1, 8.2**

### Property 22: Feedback summary counts are correct
*For any* set of feedback records, the summary from GET /risk/metrics SHALL report fraud and legit counts that exactly match the database counts.
**Validates: Requirements 9.1**

### Property 23: Drift alert threshold
*For any* feature whose rolling mean deviates by more than 2 standard deviations from the training baseline, a drift alert record SHALL be present in the database.
**Validates: Requirements 9.3**

### Property 24: Retraining queue append
*For any* feedback record submitted, the retraining queue CSV SHALL contain a row with the corresponding transactionId and label.
**Validates: Requirements 9.5**

### Property 25: Unauthenticated requests return 401
*For any* API endpoint called without a valid API key, the response SHALL be HTTP 401.
**Validates: Requirements 10.7, 10.8**

---

## Error Handling

| Scenario | Behavior |
|---|---|
| Missing required field in POST /risk/score | HTTP 422 with field-level errors |
| ML model artifact not found at startup | Fatal — service refuses to start |
| Database connection failure | HTTP 503 |
| Feature computation error (division by zero) | Fallback to global population stats; log warning |
| Rules agent exception | rules_score defaults to 0.0; log error; scoring continues |
| Anomaly model returns NaN | anomaly_score defaults to 0.5; log warning |
| Unauthenticated request | HTTP 401 |
| Unknown transactionId in feedback | HTTP 404 |
| Extension heuristic error | Fail silently; log to extension console |

---

## Testing Strategy

### Dual Testing Approach

Both unit tests and property-based tests are required and complementary:
- **Unit tests**: verify specific examples, edge cases, and error conditions
- **Property-based tests**: verify universal properties hold across all generated inputs

### Property-Based Testing Library

- **Backend (Python)**: [Hypothesis](https://hypothesis.readthedocs.io/) — `@given` decorators, `settings(max_examples=100)` minimum.
- **Frontend (TypeScript)**: [fast-check](https://fast-check.dev/) for utility function and component properties.

### Test Annotation Format

```python
# Feature: fraud-detection-system, Property N: <property_text>
```

### Unit Test Coverage

- All agent functions with specific known inputs
- Boundary values for score/band/action mapping (0, 39, 40, 69, 70, 100)
- Error conditions (missing fields, bad types, unknown IDs)
- Training pipeline: SMOTE output shape, split ratios, artifact file existence
- API authentication: valid key passes, missing/invalid key returns 401

### Property Test Coverage

Each of the 25 correctness properties maps to exactly one property-based test. Generators produce:
- Random transaction payloads (valid and invalid)
- Random account histories (0 to 500 transactions)
- Random sub-score triples in [0, 1]
- Random feedback records
- Random URL strings (including lookalike patterns)
