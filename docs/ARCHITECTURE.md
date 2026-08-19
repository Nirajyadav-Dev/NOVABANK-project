# NOVABANK architecture

## 1. Architecture decision

NOVABANK is a **simulation-only digital banking platform** for learning and portfolio demonstration. It must not connect to real payment rails, issue usable cards, store real KYC documents, or make financial decisions for users.

The initial release uses a **modular monolith**, not microservices. It preserves clear domain boundaries while avoiding distributed-transaction, deployment, and operational complexity. A module may be extracted only when there is an independently measurable scaling, ownership, or deployment need.

## 2. Technology baseline

| Layer | Decision |
| --- | --- |
| Web client | React, TypeScript, Vite, accessible component system |
| API | Java 21, Spring Boot, Spring Security, Bean Validation |
| Persistence | PostgreSQL with Flyway migrations; JPA only outside the ledger write path |
| Cache/rate limits | Redis, introduced only for sessions, throttling, or cached reads with a defined owner |
| Async work | Spring events/outbox first; Kafka is deferred until a real asynchronous integration need exists |
| Files | Local development storage; object storage only for synthetic documents in deployed environments |
| Observability | Structured JSON logs, metrics, health endpoints, tracing correlation IDs |
| Deployment | Docker Compose for development; one containerized API plus PostgreSQL/Redis in the first hosted release |

## 3. System context

```text
Browser (React)
  │ HTTPS / JSON
  ▼
Spring Boot API
  ├── Identity and access
  ├── Customer and profile
  ├── Accounts
  ├── Ledger and simulated payments
  ├── Fraud rules and case review
  ├── Loans and cards (later phases)
  ├── Notifications
  └── Administration and audit
  │                 │
  ▼                 ▼
PostgreSQL       Redis (optional)
  │
  └── Synthetic object storage / email sandbox
```

The browser is untrusted. All authorization, validation, balance changes, risk decisions, and audit creation occur server-side.

## 4. Module boundaries

| Module | Owns | May depend on |
| --- | --- | --- |
| `identity` | users, credentials, roles, sessions, MFA factors | audit, notification |
| `customer` | profile, synthetic KYC status, addresses, nominees | identity, audit |
| `accounts` | account products, account lifecycle, account views | customer, ledger |
| `ledger` | journal entries, postings, balances, transfer state | identity, audit |
| `risk` | rule-based risk scoring, fraud cases and outcomes | ledger, identity, audit |
| `loans` | simulated applications, schedules, approval workflow | customer, ledger, audit |
| `cards` | simulated card lifecycle and limits; no PAN/CVV storage | accounts, ledger, audit |
| `notification` | in-app/email-sandbox messages | domain events |
| `admin` | operational views and privileged workflows | published module queries, audit |
| `audit` | append-only security and business audit records | no business module |

Modules communicate through public application-service interfaces and domain events. They must not query or mutate another module's tables directly.

## 5. Data and transaction architecture

### 5.1 Ledger rules

- Monetary values use `NUMERIC(19,4)` and an ISO 4217 currency code; never floating-point types.
- Each posted transaction produces balanced, immutable debit and credit journal lines.
- Account balance is a derived read model from posted journal entries; a cached balance is never the source of truth.
- Every money-moving command requires an idempotency key, authenticated actor, authorization check, and audit event.
- Transaction lifecycle: `DRAFT -> PENDING_RISK -> POSTED` or `REJECTED` / `FAILED`; correction is a new reversing entry, never an update to a posted entry.
- Database posting uses one transaction with row locking or optimistic-version checks to prevent double spend.

### 5.2 Core records

`users`, `roles`, `permissions`, `sessions`, `mfa_factors`, `customers`, `addresses`, `accounts`, `account_holders`, `ledger_transactions`, `journal_entries`, `journal_lines`, `idempotency_keys`, `risk_assessments`, `fraud_cases`, `audit_events`, and `outbox_events` are the initial logical model.

All sample names, documents, account numbers, cards, and transactions must be generated synthetic data.

## 6. API architecture

- REST JSON endpoints are versioned under `/api/v1` and documented with OpenAPI.
- Commands use `POST`, `PATCH`, or action endpoints and require idempotency for financial commands. Query endpoints must not mutate state.
- Validate input at the API boundary and enforce authorization at the application-service boundary.
- Return a stable error envelope: `code`, `message`, `correlationId`, and optional field errors. Never expose stack traces, secrets, or internal identifiers.
- Use cursor pagination for account, transaction, audit, and admin lists.
- An API gateway is not part of the MVP. A reverse proxy/ingress terminates TLS when deployed.

## 7. Security architecture

| Area | Decision |
| --- | --- |
| Passwords | Argon2id hash; passwords are never encrypted or logged |
| Authentication | Short-lived access token plus rotating refresh token, stored/revoked server-side by session ID |
| MFA | TOTP or email OTP for the simulation; mandatory for privileged roles |
| Authorization | RBAC with explicit permissions; ownership checks for customer resources; maker-checker later for privileged flows |
| Transport | HTTPS only; secure headers; CORS allowlist; CSRF protection if cookie authentication is used |
| Abuse controls | Login and financial-command rate limiting, account lockout, device/session review |
| Secrets | Environment or secret manager only; `.env.example` contains placeholders only |
| Audit | Append-only events for authentication, authorization failures, account lifecycle, transactions, and administrator actions |

## 8. Risk, fraud, and AI

The first risk engine is deterministic rules: unusual amount, new beneficiary, velocity, device change, and impossible travel. It outputs `LOW`, `MEDIUM`, `HIGH`, or `CRITICAL` with rule evidence. `HIGH` and `CRITICAL` block or hold a simulated transaction and create a review case.

The AI assistant is a read-only feature, not a role. It receives minimised, authorised, synthetic context only; it cannot execute transactions, change account state, or provide regulated financial advice. Prompts, retrieved data identifiers, and responses are audited with sensitive values redacted.

## 9. Environments and deployment

| Environment | Purpose | Data |
| --- | --- | --- |
| Local | developer workflow | generated synthetic data |
| Test | automated integration/security tests | disposable synthetic fixtures |
| Demo | portfolio demonstration | resettable synthetic seed data |

The deployment pipeline builds an immutable container, runs migration validation and tests, deploys to Demo, runs smoke tests, and supports rollback to the previous image. Backups and restore drills apply to Demo even though its data is synthetic.

## 10. Quality and operational requirements

- Every module provides unit tests; API, ledger, and authorization paths have integration tests.
- Ledger posting, idempotency, and reversal tests are mandatory before transaction features are considered complete.
- CI must run formatting, static analysis, tests, dependency/secret scanning, and a container build.
- Health checks distinguish liveness from readiness. Logs include a correlation ID and redact secrets/PII.
- Initial targets: p95 read API latency below 500 ms, p95 write API latency below 1 s in Demo conditions, and recovery from a failed deployment through image rollback.

## 11. Delivery sequence

1. Identity, RBAC, synthetic seed data, audit foundation, and CI.
2. Customer profile and account lifecycle.
3. Immutable double-entry ledger, simulated transfers, idempotency, statements, and risk rules.
4. Admin monitoring, fraud case review, notifications, and security centre.
5. Simulated loans, cards, AI assistant, and advanced analytics.

## 12. Explicitly deferred

Real payment integrations, production KYC, real card/PAN/CVV handling, real investment advice, multi-region availability, microservice extraction, Kafka, Kubernetes, and production regulatory certification are out of scope for the MVP.
