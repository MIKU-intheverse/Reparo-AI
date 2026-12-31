# Reparo AI

**An AI-powered revenue recovery system for Razorpay that detects failed payments, understands why they failed, and coordinates intelligent recovery actions.**

Reparo AI is designed to reduce revenue lost through failed payments by turning payment failures into actionable recovery workflows.

Instead of simply notifying a merchant that a payment has failed, Reparo analyses the failure, estimates the likelihood of recovery, selects an appropriate strategy, and coordinates the next action. Customer-facing actions require human approval, while eligible silent retries operate within predefined safety limits.

The system combines a rule-based recovery engine, machine learning, an AI agent, and Razorpay integration in one platform.

It includes a stateful Test Mode for exploring the complete workflow without payment credentials and a Live Mode that integrates with Razorpay.

---

## The Problem

A failed payment does not necessarily mean lost revenue.

Some failures are temporary and can be resolved through a retry. Others require a new payment method, customer communication, or manual intervention.

The challenge is deciding:

- Which failed payments are worth recovering?
- Why did the payment fail?
- When should another attempt be made?
- Should the customer be contacted?
- When should the system stop trying?

Reparo AI addresses these questions through a recovery pipeline that combines deterministic rules, machine learning predictions, and controlled automation.

## System Architecture

The platform is organized around a recovery engine that coordinates payment data, decision-making, execution, and verification.

```mermaid
flowchart TB
    User["Merchant / User"]

    subgraph Frontend["Frontend"]
        Dashboard["Next.js Dashboard"]
        Console["Recovery Console"]
        Insights["ML Insights"]
        AgentUI["AI Agent"]
    end

    subgraph Backend["Backend - FastAPI"]
        API["API Layer"]
        Provider["Data Provider"]
        Recovery["Recovery Engine"]

        subgraph Decisions["Decision Pipeline"]
            Classifier["Failure Classification"]
            Security["Security Screening"]
            Risk["Recovery Probability Model"]
            Strategy["Recovery Strategy"]
            Timing["Retry Timing Bandit"]
        end

        Approval["Human Approval"]
        Execution["Recovery Execution"]
        Verification["Outcome Verification"]
        Audit["Recovery Audit Trail"]
    end

    subgraph Integrations["External Services and Infrastructure"]
        Razorpay["Razorpay API"]
        Webhooks["Signed Webhooks"]
        Groq["Groq LLM"]
        SMTP["SMTP"]
        Database[("SQLite / SQLAlchemy")]
    end

    User --> Dashboard
    Dashboard --> Console
    Dashboard --> Insights
    Dashboard --> AgentUI

    Console --> API
    AgentUI --> API
    Insights --> API

    API --> Provider
    Provider --> Razorpay
    Provider --> Database

    API --> Recovery
    Recovery --> Classifier
    Classifier --> Security
    Security --> Risk
    Risk --> Strategy
    Strategy --> Timing
    Timing --> Approval
    Approval --> Execution

    Execution --> Provider
    Execution --> Groq
    Execution --> SMTP

    Webhooks --> Verification
    Verification --> Audit
    Execution --> Audit
    Recovery --> Audit

    Audit --> Database
```

### Frontend

Built with Next.js 14, TypeScript, and Tailwind CSS.

The frontend provides the merchant-facing interface for managing payment activity and monitoring recovery operations.

### Backend

Built with FastAPI and SQLAlchemy.

The backend manages authentication, payment operations, recovery workflows, machine learning services, integrations, and persistence.

### Recovery Engine

The recovery engine coordinates the complete lifecycle of a failed payment, from detection and classification to execution, follow-up, verification, and termination.

### ML Layer

The machine learning layer improves recovery decisions through probability estimation, retry timing, and anomaly detection.

All ML components are accessed through a fail-safe service layer. If a model is unavailable, the system falls back to its original rule-based behaviour.

---

## Revenue Recovery Engine

The recovery workflow lives in `backend/app/recovery/`.

It is designed as a controlled pipeline rather than a collection of independent retry operations.

### Failure Detection

The detector scans failed payments from the active `DataProvider` and creates a `RecoveryCase` for each eligible payment.

This abstraction allows the same recovery workflow to operate with both real Razorpay data and simulated payment data.

### Failure Classification

Each payment failure is classified using deterministic rules implemented in `app/recovery/rules.py`.

The system distinguishes between:

- Soft declines
- Technical failures
- Hard declines
- Unknown failure reasons

This classification helps determine whether a payment should be retried, redirected towards a new payment method, or sent for manual review.

### Security Screening

An Isolation Forest analyses per-customer transaction velocity features to identify suspicious bursts of small failing payments.

Suspected card-testing activity is placed on a `security_hold`.

While a case is on hold, automated retries and customer communications are paused until a human reviewer releases or confirms the case.

### Recovery Assessment

The recovery model estimates the probability that a failed payment will be recovered within the configured recovery window.

It also estimates expected recovered value and provides a per-case explanation of the prediction.

Cases below the configurable recovery threshold can be suppressed instead of being pursued.

If the ML model is unavailable, the engine uses its original static category-based score.

### Strategy Selection

Based on the failure category, recovery probability, and applicable rules, the system selects an appropriate strategy.

Possible actions include:

- Retrying the payment.
- Requesting a new payment method.
- Sending a recovery communication.
- Routing the case for manual review.

### Retry Scheduling

The retry-timing bandit learns how long to wait before the next silent retry for different failure reasons.

It operates within the cooldown and recovery-window constraints defined by the recovery rules.

During a detected payment-method outage, retries are deferred without consuming the retry budget.

When the bandit is unavailable, the engine falls back to configurable category-specific retry windows.

### Customer Communication

The system drafts recovery messages and follow-up reminders.

Groq is used when `GROQ_API_KEY` is configured. Otherwise, deterministic templates are used.

Each communication is recorded in `RecoveryCommunication`, including its type and delivery status.

Communication types include:

- Recovery notification
- Follow-up reminder
- Escalation
- Confirmation

Messages are marked as sent only when SMTP actually sends them. Otherwise, their status accurately reflects whether they were simulated or failed.

### Approval and Execution

Silent retries can execute automatically within the configured retry limits.

Any action that reaches a customer requires explicit human approval through the Recovery Console.

Execution behaviour depends on the selected environment:

| Environment | Behaviour |
|---|---|
| Test Mode | Simulates retry outcomes using persistent sandbox state |
| Live Mode | Creates a real Razorpay Payment Link for recovery |

Razorpay does not provide an API to replay a declined charge. Therefore, Live Mode creates a Payment Link rather than pretending to retry the original transaction.

The payment link remains in a prepared state until the actual payment outcome is confirmed.

### Follow-up and Verification

Cases move into a waiting state after an action is executed.

Subsequent recovery scans check whether the payment has already succeeded, whether the cooldown has elapsed, and whether the case remains within its configured limits.

Verification differs between environments:

- **Test Mode:** Checks the captured payment against the persisted simulation state.
- **Live Mode:** Requires a signed Razorpay webhook to confirm successful payment.

### Recovery Termination

Every case has explicit stop conditions.

A recovery workflow stops when:

- The payment is recovered.
- The retry limit is reached.
- The communication limit is reached.
- The recovery window expires.
- The failure is classified as non-recoverable.
- A reviewer rejects the proposed recovery action.

Every stage is recorded as an immutable `RecoveryTraceStep`, providing a complete history of the recovery process.

### Recovery Guardrails

Automation is deliberately bounded.

The following settings are enforced through the central recovery rules:

| Configuration | Purpose |
|---|---|
| `RECOVERY_MAX_RETRIES` | Maximum number of retries |
| `RECOVERY_MAX_COMMUNICATIONS` | Maximum customer communications |
| `RECOVERY_COOLDOWN_HOURS` | Minimum interval between actions |
| `RECOVERY_WINDOW_DAYS` | Maximum recovery period |

The LLM is never responsible for deciding retry limits, cooldowns, approval requirements, or other safety-critical execution rules.

ML outputs are also validated through rule-based safeguards before influencing recovery decisions.

---

## Machine Learning Layer

The ML implementation lives in `backend/app/ml/`.

It is designed to improve the existing recovery engine without weakening its execution guardrails.

All ML functionality is accessed through `app/ml/service.py`, which provides a fail-safe interface to the models.

Set `ML_ENABLED=false` to run the original rule-based recovery engine.

### ML Components

| Component | Approach | Responsibility |
|---|---|---|
| Recovery Probability Model | Monotonic-constrained gradient boosting with calibration | Estimates recovery probability and expected value |
| Retry Timing Bandit | Thompson sampling with Beta posteriors | Learns retry delays for different failure reasons |
| Card-Testing Detector | Isolation Forest | Identifies suspicious transaction bursts |
| Outage Detector | Exact binomial testing | Detects payment-method outages and defers retries |
| Policy Evaluation | Common-random-number replay and bootstrap | Compares recovery policies with confidence intervals |

### Recovery Probability Model

The recovery model estimates:

`P(recovered within recovery window | case state)`

Its output is used for recovery suppression, expected-value estimation, and review-queue prioritisation.

The implementation uses:

- Monotonic-constrained gradient boosting.
- Platt or isotonic calibration.
- Time-ordered, case-level data splits.
- Group attribution for per-case explanations.

The Recovery Console provides a per-case explanation showing why a payment received its recovery probability.

### Retry Timing Bandit

The retry-timing model uses Thompson sampling to learn how long to wait before another silent retry.

It maintains Beta posteriors for retry-delay options and updates its learning from retries that actually execute.

The available delay options are filtered through `rules.allowed_delay_arms`, ensuring that learned decisions remain inside the recovery engine's configured boundaries.

### Card-Testing Detection

The security detector uses an Isolation Forest trained on benign transaction behaviour.

It analyses per-customer velocity features and places suspicious activity on a security hold.

A minimum-evidence requirement helps prevent weak signals from automatically triggering security holds.

### Payment-Method Outage Detection

The outage detector compares payment-method failure behaviour against its own historical baseline using exact binomial tests.

When an outage is detected, the recovery engine defers retries until the payment method is considered healthy again.

### ML Decision Logging

The system records model decisions, features, model versions, and outcomes.

These records are stored in:

- `ml_decisions`
- `bandit_arms`
- `ml_alerts`

The logged outcomes also provide a foundation for retraining and updating the retry-timing bandit.

---

## ML Evaluation

The ML layer is evaluated against multiple recovery policies using the same simulated payment draws.

The evaluation includes confidence intervals, ablation experiments, a shifted environment, and a conservative environment calibrated against published industry recovery statistics.

### Policy Comparison

The following results are based on 6,000 simulated failed payments.

Net value represents recovered revenue minus retry, communication, and review costs.

| Policy | Recovery Rate | Net ₹ per Failed Payment (95% CI) |
|---|---:|---:|
| Do Nothing | 18.3% | 515 [468, 560] |
| Naive Retry | 67.0% | 1,816 [1,736, 1,893] |
| Rules | 77.3% | 2,098 [2,016, 2,189] |
| Rules + Risk Model | 77.3% | 2,098 [2,019, 2,183] |
| **Rules + Risk Model + Learned Timing** | **81.7%** | **2,243 [2,160, 2,331]** |

### Additional Results

**Policy improvement**

The full ML policy improves net recovery value over the rule-based engine by ₹145 per failed payment, representing a 6.9% increase.

The improvement remains positive in a shifted environment, with an increase of ₹136 per failed payment.

**Conservative evaluation**

In a conservative environment calibrated to published industry recovery statistics:

- Rules-based recovery rate: 38.7%
- Full ML recovery rate: 43.7%
- Net improvement: ₹134 per failed payment, or 13.8%

**Recovery model quality**

On held-out simulated data:

| Metric | ML Model | Static Score |
|---|---:|---:|
| AUC | 0.780 | 0.695 |
| Brier Score | 0.187 | 0.232 |
| Calibration Error | 1.4% | 12.9% |

**Anomaly detection**

The card-testing detector achieves 100% recall at 0.5% false positives on synthetic attacks.

The outage detector achieves 72% pooled recall and 89% recall on busy payment methods, with a median detection delay of 30 minutes.

### Evaluation Methodology and Data

A distinction is important when interpreting these results: the recovery model and policy comparisons are evaluated using a documented simulator, not a public dataset of real failed payments with recovery outcomes.

No such public recovery-outcome dataset is included in this project.

The repository also includes a one-week sample of the UCI Online Retail dataset:

- 552 invoices.
- 413 customers.
- Real invoice transactions.
- No payment failure or recovery labels.

This dataset is used to validate transaction-amount assumptions and stress-test the card-testing detector for false positives on real customer activity.

Published vendor recovery statistics are used to construct a conservative evaluation environment. These figures primarily describe subscription-card recovery and should not be interpreted as Razorpay or UPI-specific benchmarks.

The evaluation therefore demonstrates the behaviour of the models and recovery policies under documented experimental conditions, rather than claiming production recovery uplift.

The results can be reproduced with:

```bash
cd backend

python -m app.ml.train

python -c "from app.ml.anomaly import AnomalyModel; AnomalyModel.train_and_save(quiet=False)"

python -m app.ml.evaluate

python -m app.ml.realdata

python -m app.ml.train --from-db
```

Trained model artifacts are included under `app/ml/artifacts/`.

The application verifies model artifacts against a SHA-256 manifest before deserialisation and checks feature-semantics fingerprints to prevent incompatible models from being loaded.

---

## Razorpay Integration

Reparo AI uses a `DataProvider` abstraction to separate payment operations from the recovery engine.

Two providers are implemented:

| Provider | Responsibility |
|---|---|
| `RazorpayProvider` | Connects to the real Razorpay API using the official SDK |
| `SimulationProvider` | Provides a stateful, database-backed payment sandbox |

### Live Mode

Live Mode connects to Razorpay using merchant credentials.

Implemented functionality includes:

- Connecting and validating Razorpay credentials.
- Fetching payment and order information.
- Accessing supported payment operations.
- Creating real Razorpay Payment Links for recovery.
- Receiving and verifying signed Razorpay webhooks.
- Recording webhook activity for recovery verification.

Razorpay Key Secrets are encrypted at rest using Fernet. Key IDs are masked, and secrets are never returned to the browser.

### Test Mode

Test Mode provides a stateful simulation of payment operations without requiring real Razorpay credentials.

It includes:

- Customers
- Orders
- Payments
- Different payment failure reasons
- Refunds
- Settlements

Sandbox data is seeded once per account and then persisted. It is not regenerated every time a page is loaded.

This makes it possible to test the recovery pipeline, payment state changes, and follow-up behaviour consistently.

### Webhook Verification

Live Mode uses signed Razorpay webhooks to verify payment outcomes.

The webhook receiver validates signatures, deduplicates events, and feeds confirmed activity into the recovery verification process.

This ensures that the system does not mark a live recovery as successful simply because a Payment Link was created.

---

## AI Agent

The conversational AI agent is built using Groq's OpenAI-compatible tool-calling API.

It can interact with different parts of the payment platform through application tools, including:

- Payments
- Orders
- Refunds
- Settlements
- Disputes
- Recovery cases
- Recovery metrics

When Groq is unavailable or no API key is configured, the application uses a deterministic rule-based responder.

The AI agent and the recovery engine are separate responsibilities: the agent helps users interact with the platform, while the recovery engine owns the actual recovery workflow and its execution safeguards.

---

## Application Interface

The platform combines a Harry Potter-inspired landing experience with a professional
