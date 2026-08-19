# ADR-0001: Keep the platform simulation-only

## Context

The roadmap contains banking, KYC, cards, payments, loans, and AI capabilities, but the project is intended as a portfolio platform and has no regulated banking partner or payment-rail integration.

## Decision

All financial activity, user data, cards, documents, and notifications are simulated with synthetic data. The application will not initiate real transfers, store real KYC documents, or generate usable card credentials.

## Alternatives considered

- Integrate real banking/payment services: rejected because legal, compliance, security, and operational requirements are outside project scope.

## Consequences

Features must be labelled as simulated, fixtures must be synthetic, and external-provider adapters remain interfaces or sandbox-only integrations.

## Owner and date

Project owner — 2026-08-19
