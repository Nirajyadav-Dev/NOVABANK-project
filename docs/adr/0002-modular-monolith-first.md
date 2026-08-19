# ADR-0002: Use a modular monolith for the MVP

## Context

The roadmap names microservices, Kafka, and Kubernetes before individual product flows are validated.

## Decision

Build one Spring Boot deployment with enforced domain modules, PostgreSQL, and explicit domain events/outbox records. Extract a service only after a concrete scaling, ownership, or deployment reason exists.

## Alternatives considered

- Microservices from day one: rejected because distributed transactions and operational overhead make ledger correctness and MVP delivery harder.

## Consequences

Module interfaces and database ownership rules are mandatory. The design leaves a migration path without prematurely requiring infrastructure.

## Owner and date

Project owner — 2026-08-19
