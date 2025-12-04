Welcome to the FraudDetectionsuingvLLM wiki!
**Architecture**

1. Product Overview
Banks receive high-volume transaction requests across multiple channels—Mobile App, Web UI, REST API, third-party integrations, etc. Traditional fraud detection models typically inspect only the transaction payload, which leaves blind spots such as metadata tampering, MITM manipulation, or cross-service attribute drift.
This PRD introduces a dual-layer protection system:
AI Fraud Detection Layer — XGBoost model served via Flask API and scaled using vLLM inference engine.
Data Lineage Integrity Layer — Attribute-level lineage tracking + metadata anomaly detection.
Together, these layers provide real-time, fine-grained protection against both behavioral fraud and data manipulation across service hops.

2. Goals & Success Metrics
2.1 Primary Goals
Detect fraudulent transactions in real-time using an AI model.
Identify any unauthorized mutation of transaction payload or metadata (e.g., TIMESTAMP, IP, device fingerprint, headers).
Enable audit-grade lineage visibility for compliance, governance, and security teams.

2.2
Metric | Target
-- | --
Fraud detection accuracy | > 96%
False positives | < 2%
Lineage anomaly detection precision | > 90%
End-to-end inference latency | < 150 ms
Uptime | 99.9%

3. Users & Personas
1. Fraud Risk & Security Teams
Need real-time scoring and manipulation alerts.

2. Banking Operations
Want visibility into transaction journey for dispute resolution.

3. Compliance & Audit
Require lineage history for regulatory reporting.

4. Engineering Teams
Need scalable APIs and clean service architecture.

**4. Functional Requirements**
4.1 Data Ingestion

System must accept requests from:

* Mobile Apps

* Web UI

* REST API clients

* Partner systems

Payload includes customer transaction request (amount, account, merchant, location, timestamp, etc.)

All incoming requests must pass through a standard Request Gateway.

**4.2 Layer 1: AI Fraud Detection Service**

Purpose: Provide real-time scoring using XGBoost, served via Flask API and optimized through vLLM.

Functional Requirements

* Provide REST endpoint /fraud/score.

* Accept transaction payload as JSON.

* Run preprocessing and feature engineering.

* Call XGBoost model to compute fraud score.

* Route inference through vLLM inference engine for:

* batching

* GPU utilization

* low -latency

* cost-efficient scaling

* Return:

* fraud_score

* risk_label (Low, Medium, High)

* model_explanation (feature importance slice)

**4.3 Layer 2: Data Lineage & Integrity Verification**

Purpose: Detect metadata manipulation, attribute drift, and suspicious service-level transformations.

Functional Requirements

* Track lineage for every key payload attribute (amount, sourceAcct, IP, headers, timestamps).

* Store lineage hop-by-hop:

* client → API gateway → fraud service → downstream systems

* Detect anomalies such as:

* mismatch between expected vs observed metadata

* unauthorized changes in payload fields

* timestamp drift

* IP/device inconsistency

* header or signature mutation

* Generate lineage_risk_score and anomaly description.

* Forward combined results to the decision engine.

**4.4 Decision Engine**

Combine:

AI fraud_score

lineage_risk_score

Apply configurable rule set (e.g., thresholds).

Return final decision: Approve, Challenge, Decline.

**5. Non-Functional Requirements (NFRs)**

Category | Requirement
-- | --
Performance | P99 latency < 150ms per request
Scalability | Must support 10k transactions per second
Security | All requests encrypted, lineage immutable
Compliance | Must support audit logging for 7 years
Availability | 99.9% uptime
Observability | Logs, traces, feature stats, lineage graph

6. Assumptions

XGBoost model is already trained and model artifacts are provided.

vLLM engine is available with GPU/CPU autoscaling.

Clients follow a consistent schema for requests.

7. Out of Scope

Downstream core banking processing.

Model training pipelines.

Customer-facing UI.

**8. Risks & Mitigations**

Risk | Mitigation
-- | --
Metadata drift across legacy systems | Strict middleware schema validation
Increased latency due to lineage computations | Asynchronous lineage persistence + caching
High model inference cost | vLLM batching & KV cache reuse
Client schema variations | Schema registry + versioning

**9. High-Level Workflow**

Client submits transaction request.

API Gateway normalizes payload & metadata.

Fraud Detection Service scores request via XGBoost (served by vLLM).

Lineage Service records attribute metadata across hops.

Lineage service evaluates anomalies.

Decision Engine merges outputs and returns final decision.

