# ROADMAP — Bangladesh Railway Ticket Booking System

This roadmap tracks planned engineering stages for the project. Stages are executed incrementally and require explicit approval before moving forward.

## Status Legend

- `Not Started` — work has not begun
- `In Progress` — currently being executed
- `Blocked` — waiting on clarification/decision
- `Complete` — deliverables finished and approved

## Stage Overview

| Stage | Name | Status | Approval Gate |
|---|---|---:|---|
| 1 | Foundation & Documentation | Complete | Approval required before Stage 2 |
| 2 | Requirements Clarification & Domain Modeling | In Progress | Stage initiated by request; approval required before Stage 3 |
| 3 | Architecture & Technical Decisions | In Progress | Architecture docs/ADRs drafted; approval required before Stage 4 |
| 4 | Project Scaffold & Tooling | Not Started | Approval required before Stage 5 |
| 5 | Core Domain & Data Model Design | In Progress | Database/API design docs drafted; approval required before Stage 6 |
| 6 | MVP Implementation — Accounts & Access | Not Started | Approval required before Stage 7 |
| 7 | MVP Implementation — Search & Inventory | Not Started | Approval required before Stage 8 |
| 8 | MVP Implementation — Booking, Payment & Email | Not Started | Approval required before Stage 9 |
| 9 | Testing, Security Hardening & Observability | Not Started | Approval required before Stage 10 |
| 10 | Deployment, Documentation & Portfolio Readiness | Not Started | Final review/approval |

---

## Stage 1 — Foundation & Documentation

- **Status**: Complete
- **Goal**: Establish project context, engineering rules, documentation structure, and planning baseline.
- **Deliverables**:
  - `AGENTS.md` with project context, engineering standards, documentation rules, AI workflow, and approval requirements.
  - `ROADMAP.md` with planned engineering stages.
  - `docs/` structure for requirements, architecture, and decisions.
  - `docs/requirements/OPEN_QUESTIONS.md` capturing unknown requirements.
- **Exit criteria**: Foundation files created; unknowns recorded; no assumptions made; no packages/app code added.

## Stage 2 — Requirements Clarification & Domain Modeling

- **Status**: In Progress (initiated by user request; formal stage approval pending)
- **Goal**: Convert confirmed MVP scope into clear, testable requirements and domain rules.
- **Key tasks**:
  - Resolve open questions in `docs/requirements/OPEN_QUESTIONS.md`.
  - Define MVP user stories/use cases for Passenger, Operator, and Admin roles.
  - Define booking lifecycle, inventory rules, and invariants (100-seat cap, no seat class, no waitlist/cancel/refund).
  - Clarify search criteria, schedule/train data model expectations, and email event triggers.
  - Clarify payment behavior (real gateway vs. simulated) and account provisioning/management rules.
  - Produce a domain glossary and MVP scope boundary document.
- **Deliverables**:
  - `docs/01-product/PRD.md` (draft created; pending approval)
  - `docs/02-requirements/SRS.md` (draft created; pending approval)
  - `docs/03-domain/USER-STORIES.md` (draft created; pending approval)
  - `docs/03-domain/USER-FLOWS.md` (draft created; pending approval)
  - `docs/03-domain/BUSINESS-RULES.md` (draft created; pending approval)
  - `docs/requirements/MVP_SCOPE.md` (or equivalent confirmed requirements doc)
  - `docs/requirements/DOMAIN_MODEL.md`
  - `docs/10-validation/USE-CASE-VALIDATION.md` (draft created; validation gap register pending approval)
  - `docs/10-validation/ACCEPTANCE-CRITERIA.md` (draft created; Gherkin criteria pending approval)
  - `docs/10-validation/REQUIREMENT-TRACEABILITY.md` (draft created; traceability matrix pending approval)
  - `docs/11-planning/EPICS.md` (draft created; planning baseline pending approval)
  - `docs/11-planning/PRODUCT-BACKLOG.md` (draft created; backlog pending approval)
  - `docs/11-planning/TASK-BREAKDOWN.md` (draft created; task plan pending approval)
  - `docs/11-planning/SPRINT-PLAN.md` (draft created; capacity-neutral sequence pending approval)
  - `docs/11-planning/DELIVERY-ROADMAP.md` (draft created; milestone baseline pending approval)
  - Updated `docs/requirements/OPEN_QUESTIONS.md` including `PLAN-OPEN-001..006`
- **Approval gate**: Confirmed requirements and domain rules before architecture decisions. Validation criteria and gap register (`VG-*`, `VAL-OPEN-*`) must be approved before being used as a release test baseline. Planning drafts (`EPIC-*`, `PBS-*`, `TASK-*`, `SPR-*`, `MS-*`) are candidate baselines only; `VG-001` and `PLAN-OPEN-001..006` must be resolved before execution commitments. No stage transition is implied by their creation.

## Stage 3 — Architecture & Technical Decisions

- **Status**: In Progress (stack direction accepted; remaining details pending)
- **Goal**: Make major technical decisions through trade-off analysis and ADRs.
- **Accepted direction**: Separate client/server deployment on Vercel, MongoDB Atlas, Better Auth, shadcn/ui, direct availability-based purchase with immediate payment, no MVP hold/expiry.
- **Key tasks**:
  - Evaluate architecture options suitable for simple-to-medium MVP with strong booking integrity.
  - Evaluate stack options (frontend, backend, database, ORM/query layer, auth, email, payment).
  - Evaluate deployment architecture against Vercel preference, including concurrency/transaction implications.
  - Define security baseline, data protection, and secrets management approach.
  - Define concurrency strategy for seat inventory and booking/payment consistency.
  - Create ADRs for all major decisions.
- **Deliverables**:
  - ADRs in `docs/decisions/`
  - `docs/architecture/SYSTEM_OVERVIEW.md`
  - `docs/architecture/DATA_INTEGRITY.md` (booking/payment invariants and concurrency strategy)
- **Approval gate**: Architecture and stack approved before project scaffolding.

## Stage 4 — Project Scaffold & Tooling

- **Status**: Not Started
- **Goal**: Create the approved project structure and development tooling.
- **Key tasks**:
  - Initialize selected stack and directory structure.
  - Configure linting, formatting, type checking, and test tooling.
  - Configure environment variable management and secrets handling conventions.
  - Set up local development workflow and basic CI checks (if approved).
  - Add initial README/setup documentation.
- **Deliverables**:
  - Approved repository scaffold
  - Tooling/configuration files
  - Developer setup documentation
- **Approval gate**: Scaffold and tooling approved before feature implementation.

## Stage 5 — Core Domain & Data Model Design

- **Status**: In Progress — MongoDB database design and API contracts drafted; approval pending
- **Goal**: Design the data model and core domain contracts for safe booking operations.
- **Current deliverables**: MongoDB collection design, ERD, indexing strategy, transaction strategy, REST API specification, and OpenAPI draft created; no schemas, migrations, indexes, endpoints, or database operations implemented.
- **Key tasks**:
  - Design schema/entities for users, roles, trains/schedules, seat inventory, bookings, payments, and email/audit events as needed.
  - Define booking/payment state machine and integrity constraints.
  - Define API/contracts and validation boundaries.
  - Plan migration/seed strategy for development and demo data.
- **Deliverables**:
  - `docs/05-database/DATABASE-DESIGN.md` (draft created; pending approval)
  - `docs/05-database/ERD.md` (draft created; pending approval)
  - `docs/05-database/INDEXING-STRATEGY.md` (draft created; pending approval)
  - `docs/05-database/TRANSACTION-STRATEGY.md` (draft created; pending approval)
  - `docs/06-api/API-SPECIFICATION.md` (draft created; pending approval)
  - `docs/06-api/OPENAPI.yaml` (draft created; structural checks passed, full parser validation pending; pending approval)
  - Booking/payment state transition documentation
  - Migration/seed plan
- **Approval gate**: Domain/data model and API contracts approved before implementation; SSLCommerz, holds, cancellation, and refund behavior require explicit scope/ADR approval.

## Stage 6 — MVP Implementation — Accounts & Access

- **Status**: Not Started
- **Goal**: Implement account management and role-based access control.
- **Key tasks**:
  - Implement authentication and account flows as confirmed.
  - Implement Passenger, Operator, Admin role boundaries.
  - Add authorization checks and secure session/token handling.
  - Add tests for auth and access control.
- **Deliverables**:
  - Working account/auth flows
  - Role-based access controls
  - Tests and documentation updates
- **Approval gate**: Access control reviewed before booking/inventory implementation.

## Stage 7 — MVP Implementation — Search & Inventory

- **Status**: Not Started
- **Goal**: Implement train/schedule search and seat inventory visibility.
- **Key tasks**:
  - Implement schedule/train data management based on confirmed requirements.
  - Implement search flow and availability display.
  - Implement inventory rules for 100-seat cap and no seat class.
  - Add tests for search and inventory calculations.
- **Deliverables**:
  - Search functionality
  - Inventory/availability logic
  - Tests and documentation updates
- **Approval gate**: Search/inventory reviewed before booking/payment implementation.

## Stage 8 — MVP Implementation — Booking, Payment & Email

- **Status**: Not Started
- **Goal**: Implement the core booking flow with payment and email integration.
- **Key tasks**:
  - Implement booking creation with concurrency-safe seat reservation/decrement.
  - Implement payment flow (real or simulated, as approved).
  - Ensure atomic/consistent booking-payment state transitions.
  - Implement confirmed email notifications.
  - Add integration tests for concurrency, payment failures, and booking integrity.
- **Deliverables**:
  - End-to-end MVP booking flow
  - Payment integration/simulation
  - Email integration
  - Critical-path tests
- **Approval gate**: Core MVP flow reviewed before hardening/deployment.

## Stage 9 — Testing, Security Hardening & Observability

- **Status**: Not Started
- **Goal**: Validate reliability, security, and operational readiness.
- **Key tasks**:
  - Expand unit/integration/e2e test coverage for critical flows.
  - Perform security review: auth, input validation, secrets, dependency checks, OWASP basics.
  - Add logging/monitoring/error tracking appropriate for MVP.
  - Run concurrency/race-condition tests for booking integrity.
  - Document known limitations and risk mitigations.
  - Use `docs/10-validation/` as the candidate criteria and traceability source only after `VG-*` and `VAL-OPEN-*` approval.
- **Deliverables**:
  - Test reports/coverage for critical paths
  - Security hardening checklist/results
  - Observability/logging baseline
- **Approval gate**: Hardening complete before deployment.

## Stage 10 — Deployment, Documentation & Portfolio Readiness

- **Status**: Not Started
- **Goal**: Deploy the MVP and prepare professional portfolio-quality documentation.
- **Key tasks**:
  - Finalize deployment architecture per approved ADR (Vercel preference evaluated).
  - Configure environment, secrets, database, email, and payment settings.
  - Deploy and verify MVP flows.
  - Complete README, architecture docs, ADRs, setup/runbook, and demo instructions.
  - Prepare portfolio summary: goals, trade-offs, security/concurrency considerations, and future improvements.
- **Deliverables**:
  - Deployed MVP (or deployment-ready package, per approval)
  - Complete project documentation
  - Portfolio presentation/readme materials
- **Approval gate**: Final project review.

---

## Planning Deliverables (Draft — Not Approved)

| Document | Status | Approval gate |
|---|---|---|
| `docs/11-planning/EPICS.md` | Draft | Owner approval of epic decomposition, MoSCoW, and gate model |
| `docs/11-planning/PRODUCT-BACKLOG.md` | Draft | Owner approval of PBS IDs, links, points, and Definition of Ready/Done |
| `docs/11-planning/TASK-BREAKDOWN.md` | Draft | Owner approval of task split, subtasks, critical path, and risk register |
| `docs/11-planning/SPRINT-PLAN.md` | Draft | Owner approval plus `PLAN-OPEN-001` for capacity and `PLAN-OPEN-005` for solo sequencing |
| `docs/11-planning/DELIVERY-ROADMAP.md` | Draft | Owner approval plus `PLAN-OPEN-006` for milestone evidence format |

Planning approval is a gate before feature execution. No roadmap stage status has been changed by these drafts.

---

## Cross-Cutting Constraints

- No major technical decisions without trade-off analysis and approval.
- No invented business requirements; unknowns recorded in `docs/requirements/OPEN_QUESTIONS.md`.
- No package installation or application code before approved stages.
- API contracts are documentation-only until approved; SSLCommerz, holds, cancellation, and refund behavior require explicit scope/ADR decisions before implementation.
- Planning documents are candidates until approved; no sprint point total is a commitment without actual capacity (`PLAN-OPEN-001`).
- Security, booking accuracy, concurrency safety, maintainability, and scalability are mandatory considerations at every stage.
