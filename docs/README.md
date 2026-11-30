# Documentation Index

This directory contains engineering documentation for the Bangladesh Railway Ticket Booking System.

## Purpose

Documentation is used to:
- capture confirmed requirements and open questions,
- record architecture and design decisions,
- preserve trade-offs and rationale,
- support maintainable, production-minded engineering practices.

## Structure

```text
docs/
  README.md                     # This index
  01-product/
    PRD.md                      # Product Requirements Document (draft)
  02-requirements/
    SRS.md                      # Software Requirements Specification (draft)
  03-domain/
    USER-STORIES.md             # Role-based user stories with acceptance criteria
    USER-FLOWS.md               # Major journeys, alternatives, failures, Mermaid diagrams
    BUSINESS-RULES.md           # Domain rules, examples, critical-rule acceptance criteria
  architecture/
    README.md                   # Architecture documentation index/placeholder
  04-architecture/
    SYSTEM-ARCHITECTURE.md      # Proposed system architecture and module boundaries
    ARCHITECTURE-DECISIONS.md   # ADRs, options, trade-offs, approval checklist
  05-database/
    DATABASE-DESIGN.md          # Logical DB design, constraints, transactions, validation
    ERD.md                      # Logical ERD and conditional entities
  decisions/
    README.md                   # ADR index and template
  requirements/
    OPEN_QUESTIONS.md           # Unknown/unconfirmed requirements and clarifications
```

## Documentation Conventions

- **Be explicit**: mark information as `Confirmed`, `Proposed`, `Unknown`, or `Superseded`.
- **No assumptions**: unknown business requirements must be recorded in `docs/requirements/OPEN_QUESTIONS.md`.
- **Trade-offs first**: major technical decisions require options, pros/cons, risks, and recommendation before finalization.
- **Traceability**: link requirements, ADRs, and architecture docs where relevant.
- **Keep current**: update docs when decisions or scope change; do not leave stale documentation unmarked.
- **Security and integrity**: document security, booking accuracy, and concurrency implications for relevant changes.

## Where to Put Things

| Type | Location | Notes |
|---|---|---|
| Product requirements (PRD) | `docs/01-product/` | Product vision, goals, MVP scope, assumptions, and approval decisions |
| Software requirements (SRS) | `docs/02-requirements/` | Functional/non-functional requirements, validation, permissions, errors, traceability |
| Domain user stories/flows | `docs/03-domain/` | Role journeys, acceptance criteria, alternatives/failures, flow diagrams, business rules |
| Open/unconfirmed requirements | `docs/requirements/OPEN_QUESTIONS.md` | Default place for unknowns; do not guess |
| Confirmed requirements/scope | `docs/requirements/` | Add focused docs as scope is clarified (e.g., `MVP_SCOPE.md`) |
| Domain model/glossary | `docs/requirements/` | Add after requirements clarification |
| Architecture overviews/diagrams | `docs/architecture/`, `docs/04-architecture/` | System boundaries, data flow, quality attributes, deployment |
| Architecture Decision Records (ADRs) | `docs/04-architecture/ARCHITECTURE-DECISIONS.md`, `docs/decisions/` | ADRs with options/trade-offs and ADR template/index |
| Database design/ERD | `docs/05-database/` | Logical data model, constraints, indexes, transactions, ERD diagrams |
| Operational/runbook notes | `docs/` or `docs/architecture/` | Add when deployment/ops stage begins |

## Status Labels

Use these labels consistently in docs:

- `Confirmed` — approved by project owner
- `Proposed` — suggested, pending approval
- `Unknown` — needs clarification; no assumption made
- `Draft` — in progress, not yet approved
- `Superseded` — replaced by a newer decision/doc
