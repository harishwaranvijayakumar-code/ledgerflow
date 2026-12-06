# LedgerFlow · [Try LedgerFlow](https://ledgerflow-kj4a.onrender.com)

[![Python](https://img.shields.io/badge/Python-3.14%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Backend](https://img.shields.io/badge/Backend-Django-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Database](https://img.shields.io/badge/Database-PostgreSQL%2017-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Queue](https://img.shields.io/badge/Queue-Lease--Backed-E34F26?style=for-the-badge&logo=postgresql&logoColor=white)](https://github.com/harishwaranvijayakumar-code/ledgerflow)
[![Processor](https://img.shields.io/badge/Processor-Deterministic%20Sim-7C3AED?style=for-the-badge&logo=checkmarx&logoColor=white)](https://github.com/harishwaranvijayakumar-code/ledgerflow)
[![WSGI](https://img.shields.io/badge/Server-Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white)](https://gunicorn.org/)

**LedgerFlow** is a distributed payment-reliability simulator that models and experimentally validates fault-tolerance mechanisms at the boundary between an HTTP API, a relational database, asynchronous lease-backed workers, and an unreliable external processor. It isolates duplicate requests, concurrent race conditions, mid-flight worker crashes, bounded exponential retries, and reconciliation across uncertain processor outcomes.

> **Simulation & Hosting Scope:** LedgerFlow is an experimental reliability harness—not a live payment gateway or PCI-compliant system—and never processes real funds or card data. On Render's free web tier (which omits a continuous background worker daemon), `LEDGERFLOW_INLINE_WORKER=true` executes newly queued jobs inline for demonstration rather than via an independent worker pool.

---

## 1. Problem Formulation: Ambiguous Failure at the Payment Boundary

In distributed payment systems, network partitions and process crashes create fundamental outcome ambiguity: when an HTTP response is lost or a worker dies mid-call, the caller cannot distinguish between *never received*, *failed before side effect*, and *committed remotely with a dropped acknowledgment*.

```text
Naive Retry (Duplicate Side Effect)         Idempotent Resolution (LedgerFlow)
───────────────────────────────────         ──────────────────────────────────
Request 1 (Key K) ──► Payment A             Request 1 (Key K) ─┐
Request 2 (Key K) ──► Payment B (Bug)       Request 2 (Key K) ─┴─► Payment A
                                                                    ├── Attempt 1: UNKNOWN (op_id=X)
                                                                    └── Attempt 2: Reconcile(X) ──► SUCCEEDED
```

LedgerFlow treats payment execution as a state-machine and concurrency problem rather than simple CRUD persistence:
1. **Concurrent TOCTOU Races:** Simultaneous identical requests bypass application-level `if not exists()` checks. LedgerFlow enforces a single logical payment per idempotency key via database uniqueness constraints, atomic transactions, and deterministic `request_fingerprint` validation.
2. **Attempt-Scoped Uncertainty:** Marking a payment `FAILED` on a processor timeout invites unsafe retries; marking it `SUCCEEDED` fabricates certainty. LedgerFlow isolates `UNKNOWN` on `PaymentAttempt` while preserving `processor_operation_id` for state reconciliation.
3. **Crash-Recoverable Job Leases:** Background workers acquire time-bounded leases (`lease_expires_at`). If a worker crashes mid-execution, expired leases transition stranded `PROCESSING` jobs back to `QUEUED` for recovery without duplicating the underlying processor operation.

---

## 2. State Machines, Data Model & Processor Matrix

### Decoupled Lifecycle State Machines
LedgerFlow separates the logical payment lifecycle from individual execution attempts and queue scheduling:

* **`Payment`:** `CREATED` $\rightarrow$ `PROCESSING` $\rightarrow$ `{SUCCEEDED, FAILED}`
* **`PaymentAttempt`:** `{SUCCESS, FAILED, UNKNOWN}` *(retains `processor_operation_id` across retries/reconciliation)*
* **`PaymentJob`:** `QUEUED` $\rightarrow$ `PROCESSING` *(lease-bound)* $\rightarrow$ `{COMPLETED, FAILED}`

### Core Persistence Schema

| Model | Key Attributes | Architectural Role |
| :--- | :--- | :--- |
| `Payment` | `amount`, `currency`, `status`, timestamps | Authoritative logical payment entity. |
| `IdempotencyRecord` | `key` (unique), `payment`, `request_fingerprint` | Maps repeated client attempts to one logical payment while rejecting payload drift. |
| `PaymentAttempt` | `payment`, `processor_operation_id`, `status`, `failure_type`, `error` | Immutable record of each processor invocation and its classification. |
| `ProcessorOperation` | `operation_id` (unique), `outcome` | Simulated external ledger state enabling idempotent reconciliation. |
| `PaymentJob` | `payment`, `processor_behavior`, `status`, `attempts`, `available_at`, `lease_expires_at` | Durable PostgreSQL queue entry governing backoff scheduling and crash recovery. |

### Simulated Processor & Recovery Semantics

| Processor Outcome | Attempt State | System Recovery Behavior |
| :--- | :--- | :--- |
| `SUCCESS` | `SUCCESS` | Transitions `Payment` $\rightarrow$ `SUCCEEDED` and `PaymentJob` $\rightarrow$ `COMPLETED`. |
| `TRANSIENT_FAILURE` | `FAILED` | Schedules retry on the same logical payment via bounded exponential backoff (`5s` $\rightarrow$ `10s` $\rightarrow$ `20s`, max `60s`) up to the attempt ceiling. |
| `PERMANENT_FAILURE` | `FAILED` | Transitions `Payment` $\rightarrow$ `FAILED` and `PaymentJob` $\rightarrow$ `FAILED` immediately with zero automatic retries. |
| `UNKNOWN` | `UNKNOWN` | Preserves `processor_operation_id` and routes the attempt to reconciliation rather than issuing a blind duplicate charge. |

---

## 3. System Architecture & Repository Layout

```text
  ┌──────────────────────────┐
  │       HTTP Client        │  Idempotency-Key + Payload
  └────────────┬─────────────┘
               ▼
  ┌──────────────────────────┐
  │   Django API &           │  Fingerprint check, DB unique constraint,
  │   Idempotency Layer      │  atomic Payment + PaymentJob creation
  └────────────┬─────────────┘
               ▼
  ┌──────────────────────────┐       ┌──────────────────────────┐
  │   PostgreSQL Job Queue   │◄─────►│   Lease-Based Worker     │
  │  (Lease & Backoff State) │       │  (Crash Recovery Loop)   │
  └──────────────────────────┘       └────────────┬─────────────┘
                                                  │
               ┌──────────────────────────────────┴──────────────────────────────────┐
               ▼                                                                     ▼
  ┌──────────────────────────┐                                          ┌──────────────────────────┐
  │   Processor Simulator    │                                          │   Reconciliation Engine  │
  │ (Deterministic Outcomes) │                                          │ (Resolves UNKNOWN op_id) │
  └──────────────────────────┘                                          └──────────────────────────┘
```

### Repository Layout

```text
ledgerflow/
├── docs/                          # Formal design specs: api-contract.md, concurrency.md,
│                                  # data-model.md, payment-lifecycle.md, retry-and-reconciliation.md
├── experiments/                   # Controlled failure-injection protocols and recorded results:
│   ├── concurrency/               # Simultaneous identical-key race verification
│   ├── worker-crash/              # Mid-flight termination and lease-expiry recovery
│   ├── retry-reconciliation/      # Backoff, terminal failure, and UNKNOWN reconciliation
│   └── production-deployment/     # Render deployment and host-header validation log
├── src/
│   ├── api/                       # Idempotent payment ingestion and detail endpoints
│   ├── config/                    # Django settings, URL routing, WSGI entrypoint
│   ├── payments/                  # Payment, Attempt, Job models, worker loop, simulator
│   ├── static/ & templates/       # Operational UI (Overview, Payments, Payment Detail, Simulator, System)
│   └── manage.py                  # Django CLI entrypoint
├── tests/                         # Unit and integration test suite
├── build.sh                       # Dependency installation and static asset build
├── docker-compose.yml             # Local PostgreSQL 17 container
└── render.yaml                    # Render infrastructure specification
```

---

## 4. Correctness Invariants

* **Idempotency & Payload Consistency:** Identical `(key, request_fingerprint)` pairs converge on the same logical `Payment`; reusing an existing `key` with a divergent payload is rejected.
* **Database-Enforced Concurrency Safety:** Simultaneous identical requests resolve deterministically through PostgreSQL unique constraints and transaction boundaries without creating duplicate payments.
* **Operation-Identity Preservation:** When an external invocation yields `UNKNOWN`, reconciliation queries and resolves the original `processor_operation_id` rather than minting a second operation.
* **Lease-Based Crash Recovery:** Worker termination never permanently strands a job; once `lease_expires_at` passes, another worker reclaims the job cleanly.
* **Retry & Terminal Isolation:** Transient failures retry exclusively against the existing logical payment; permanent failures terminate immediately without entering retry loops.

---

## 5. Controlled Experiments & Verification

Each reliability mechanism is paired with a reproducible failure-injection experiment under `experiments/`:

| Experiment Suite | Failure Mode Injected | Mechanism Verified |
| :--- | :--- | :--- |
| `experiments/concurrency/` | Simultaneous identical HTTP payment submissions | Unique constraint race resolution & single-payment invariant |
| `experiments/worker-crash/` | Worker termination post-claim and post-processor execution | Lease expiration recovery & idempotent `operation_id` reuse |
| `experiments/retry-reconciliation/` | `TRANSIENT_FAILURE`, `PERMANENT_FAILURE`, and `UNKNOWN` outcomes | Exponential backoff (`5s–60s`), terminal halt, and reconciliation |
| `experiments/production-deployment/` | Live Render + PostgreSQL deployment | Host-header validation (resolving initial `400 Bad Request`), TLS, and persistence |

### Verification Commands

```powershell
# Run Django configuration and deployment security checks
python src/manage.py check
python src/manage.py check --deploy

# Execute automated test suite
python src/manage.py test

# Collect production static assets
python src/manage.py collectstatic --noinput
```

---

## 6. Local Development & Production Deployment

### Local Setup (Windows PowerShell)

```powershell
git clone [https://github.com/harishwaranvijayakumar-code/ledgerflow.git](https://github.com/harishwaranvijayakumar-code/ledgerflow.git)
cd ledgerflow
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Start local PostgreSQL 17 and apply schema migrations
docker compose up -d
python src/manage.py migrate
python src/manage.py runserver
```

Access the operational interface at `http://127.0.0.1:8000/` and inspect end-to-end state (`Payment` $\rightarrow$ `PaymentJob` $\rightarrow$ `PaymentAttempt` $\rightarrow$ `ProcessorOperation`) on the **Payment Detail** view.

### Production Deployment (Render)

Configured via `render.yaml` and `build.sh` running Gunicorn + WhiteNoise against Render PostgreSQL with HTTPS redirect, HSTS, `nosniff`, frame denial, and secure session/CSRF cookies enabled:

| Environment Variable | Purpose |
| :--- | :--- |
| `DJANGO_ENV` | Runtime environment selector (`production`) |
| `DJANGO_DEBUG` | Must be `false` in production |
| `DJANGO_SECRET_KEY` | Cryptographic signing key injected via Render environment settings |
| `DJANGO_ALLOWED_HOSTS` | Deployed Render hostname |
| `DJANGO_CSRF_TRUSTED_ORIGINS` | Trusted HTTPS origin for CSRF protection |
| `LEDGERFLOW_INLINE_WORKER` | Processes queued jobs inline (`true`) on single-instance free tiers |
| `DATABASE_URL` | Render PostgreSQL connection URI |

---

## 7. Architectural Boundaries

* **Simulated Ledger Scope:** `ProcessorOperation` models deterministic external processor responses in PostgreSQL; LedgerFlow does not integrate with live payment networks or settle financial transactions.
* **Inline vs. Dedicated Worker Pool:** Enabling `LEDGERFLOW_INLINE_WORKER=true` keeps the hosted free-tier demo interactive without a background daemon, whereas high-throughput production topologies decouple API ingress from an independent multi-worker pool polling the job queue.
