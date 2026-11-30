# Architecture Decision Records (ADRs)

This directory stores Architecture Decision Records for significant technical and project decisions.

## Purpose

ADRs capture:
- the context and problem being solved,
- options considered,
- trade-offs and risks,
- the approved decision,
- consequences and follow-up actions.

## When to Write an ADR

Create an ADR before or when making major decisions, including:

- Technology stack (frontend, backend, database, ORM/query layer)
- Authentication/authorization approach
- Payment integration strategy (real vs. simulated, provider)
- Deployment architecture (including Vercel preference evaluation)
- Data model/inventory concurrency strategy
- Email/notification provider integration
- Major security or infrastructure choices

## ADR Index

| ID | Title | Status | Date | Location |
|---|---|---|---|---|
| ADR-ARCH-001..010 | Architecture ADRs (modular monolith, DB, concurrency, deployment, payments, email, auth, lifecycle, expiry, pooling) | Proposed / Blocked | 2026-11-30 | `docs/04-architecture/ARCHITECTURE-DECISIONS.md` |

> Proposed architecture ADRs are documented in `docs/04-architecture/ARCHITECTURE-DECISIONS.md` pending owner approval. Use the template below for any separate approved ADR files created later.

## ADR Template

Create new ADRs as `docs/decisions/ADR-0001-short-title.md` (incrementing ID).

```md
# ADR-0001: Title

- **Status**: Proposed | Accepted | Superseded | Rejected
- **Date**: YYYY-MM-DD
- **Owners**: 
- **Related Stage**: 
- **Related Requirements**: 

## Context

Describe the problem, constraints, and why a decision is needed.

## Decision Drivers

- Security
- Booking accuracy
- Concurrency safety
- Maintainability
- Scalability
- Simplicity / MVP scope
- Cost / operational complexity

## Options Considered

### Option A — Name
- **Pros**:
- **Cons**:
- **Risks**:
- **Notes**:

### Option B — Name
- **Pros**:
- **Cons**:
- **Risks**:
- **Notes**:

## Decision

State the approved decision clearly.

## Consequences

- **Positive**:
- **Negative / Trade-offs**:
- **Follow-up actions**:

## Open Questions

List any unresolved items affected by this decision.
```
