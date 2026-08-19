# AGENTS.md

## Purpose

This file is the working agreement for people and coding agents contributing to NOVABANK. Keep it current as the product and technical stack become concrete.

## Non-negotiables

- Treat all banking and customer data as sensitive. Never commit real credentials, account details, personal data, or production exports.
- Prefer secure-by-default designs: least privilege, server-side authorization, input validation, auditability, and encrypted transport/storage where applicable.
- Do not implement financial calculations, identity verification, payments, or compliance rules from assumptions. Record the source requirement and obtain domain review.
- Make small, reviewable changes. Include tests and documentation updates with behavior changes.

## Before starting work

1. Read `README.md` and the relevant file in `docs/`.
2. Confirm the task's product scope, acceptance criteria, and data classification.
3. Identify security, privacy, regulatory, and reliability implications.
4. Propose an ADR in `docs/adr/` for a durable architecture decision.

## Development standards

- Use a clear module boundary: UI, API, domain logic, persistence, and integrations must not be tightly coupled.
- Keep business rules deterministic and covered by unit tests.
- Use explicit error handling; never leak internals or sensitive data in client-facing responses or logs.
- Store configuration in environment-specific mechanisms, never in source control.
- Add structured logging and an audit trail for security-sensitive actions once application development begins.

## Pull requests

- Use focused commits and a descriptive PR summary.
- State what changed, why, test evidence, and any security or migration impact.
- Do not merge a change that lowers test coverage or bypasses required checks without a documented exception.

## Documentation ownership

- Update `docs/PRODUCT.md` when product scope changes.
- Update `docs/ARCHITECTURE.md` when system boundaries or trust boundaries change.
- Update `docs/DEVELOPMENT.md` when contributor commands or quality gates change.
