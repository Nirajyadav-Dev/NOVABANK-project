# Development workflow

## Repository state

The project has not selected a language, framework, package manager, or deployment target. Add setup and validation commands here when they are introduced.

## Expected quality gates

Every application change should eventually pass:

1. Formatting and static analysis
2. Unit tests for domain logic
3. Integration tests for API, persistence, and external adapters
4. Dependency and secret scanning
5. Build or deployment validation

## Branch and review conventions

- Create focused branches using `codex/<short-description>` unless the team chooses another convention.
- Keep pull requests small enough for careful security review.
- Include test evidence, migration instructions, and rollback notes where relevant.

## Local configuration

- Provide an `.env.example` only after configuration variables are defined.
- Never put secrets in examples, commits, issues, or pull requests.
- Document required development services, seed data policy, and test accounts once the stack is chosen.
