# Architecture baseline

## Status

No application architecture has been selected. This baseline captures constraints that should guide the decision rather than prescribing a stack prematurely.

## Proposed logical boundaries

| Boundary | Responsibility |
| --- | --- |
| Client | Accessible user experience; no trusted business decisions |
| API | Authentication, authorization, validation, rate limiting, request orchestration |
| Domain | Banking workflows and deterministic business rules |
| Data | Transactional records, lifecycle management, encryption, backups |
| Integrations | Isolated adapters for third-party systems and payment/core-banking providers |
| Operations | Observability, incident response, audit logs, deployment and recovery |

## Security baseline

- Use an established identity provider and enforce authorization server-side.
- Classify data before storing or exporting it; minimize collection and retention.
- Encrypt data in transit and at rest; manage secrets outside the repository.
- Record immutable or tamper-evident audit events for privileged and financial actions.
- Define reconciliation, idempotency, rollback, and failure-handling rules before any money-moving feature is built.

## Architecture decision records

Create one Markdown file per durable decision in `docs/adr/` using: context, decision, alternatives, consequences, owner, and date.
