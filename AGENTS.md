# AGENTS.md — Bangladesh Railway Ticket Booking System

## Project Context

- **Project**: Bangladesh Railway Ticket Booking System
- **Purpose**: Professional portfolio project demonstrating realistic production-level engineering practices.
- **Domain inspiration**: Bangladesh Railway (ticket search, booking, accounts, payments). This is a portfolio system, not an official Bangladesh Railway product.
- **Complexity target**: Simple to medium MVP, engineered with production-minded discipline.

## Core Priorities

All design and implementation decisions must prioritize:

1. **Security** — secure defaults, least privilege, input validation, protection of user/payment data, auditability where appropriate.
2. **Booking accuracy** — no double-booking, correct seat inventory accounting, consistent booking state.
3. **Concurrency safety** — safe handling of simultaneous booking/payment attempts; transactional integrity for inventory changes.
4. **Maintainability** — clear boundaries, readable code, documented decisions, testability.
5. **Scalability** — design choices should not block reasonable growth; avoid premature complexity but preserve clean evolution paths.

## MVP Scope (User-Confirmed)

The following scope has been confirmed by the project owner and should be treated as current MVP intent:

- **Core features**: Search, book, accounts, payments.
- **User roles**: Passenger, Operator, Admin.
- **Inventory model**: Max 100 seats per train/schedule; no seat class.
- **Ticket limit**: No per-person ticket limit per train (simplicity constraint).
- **Out of scope for MVP**: Cancellation, refund, waitlist.
- **Email integration**: Included (specific email events/types to be confirmed).
- **Deployment preference**: Simple Vercel deployment (preference only; final deployment architecture requires trade-off review and ADR).
- **Overall simplicity**: Keep the project simple to medium.

> **Note**: Any detail not explicitly confirmed above is unknown and must be recorded in `docs/requirements/OPEN_QUESTIONS.md`, not assumed.

## Unknown Requirements Policy

- **Never invent business requirements.** If a requirement is unclear, missing, or ambiguous, record it in `docs/requirements/OPEN_QUESTIONS.md`.
- **Do not silently assume.** Assumptions that affect behavior, security, data model, or user experience must be surfaced for approval.
- **Confirmed vs. proposed**: Clearly label requirements as `Confirmed`, `Proposed`, or `Unknown`.
- **Change control**: When unknowns are resolved, update requirements docs and note the decision/date.

## Engineering Standards

### General
- Prefer simple, explicit solutions over clever abstractions.
- Keep changes consistent with existing project structure, naming, and patterns.
- Design for clear module boundaries and separation of concerns.
- Avoid premature optimization; measure and justify performance/scalability work.

### Security
- Validate and sanitize all external input at boundaries.
- Use secure defaults for authentication, sessions/tokens, cookies, headers, and secrets.
- Never commit secrets, credentials, or sensitive personal data.
- Apply least privilege for roles, API access, and infrastructure permissions.
- Treat payment and account flows as high-risk; document threat considerations.

### Data & Booking Integrity
- Model seat inventory and booking state explicitly.
- All booking/payment state transitions must be atomic where required.
- Protect against double-booking, lost updates, and inconsistent payment/booking states.
- Define invariants (e.g., available seats never negative, booked seats never exceed capacity) before implementation.

### Code Quality
- Write readable, self-explanatory code; comments explain "why", not obvious "what".
- Handle errors explicitly; no silent failures in critical flows.
- Add tests for critical business rules, especially booking, payments, and authorization.
- Keep dependencies minimal and justified.

### Documentation
- Documentation is a first-class deliverable, not an afterthought.
- Major technical decisions require ADRs in `docs/decisions/`.
- Architecture, requirements, and operational notes live in `docs/`.
- Keep `ROADMAP.md` updated as stages progress.

## Documentation Rules

- **Location**: All project documentation lives under `docs/`, except root-level `AGENTS.md` and `ROADMAP.md`.
- **Requirements**: `docs/requirements/` — scope, open questions, domain rules, user stories/use cases as they are confirmed.
- **Architecture**: `docs/architecture/` — system context, boundaries, data flow, quality attribute decisions.
- **Decisions**: `docs/decisions/` — ADRs for significant technical/business-impacting decisions.
- **Format**: Markdown, clear headings, date/context where useful, and explicit status labels.
- **Traceability**: Link decisions and architecture notes to requirements/open questions when relevant.
- **No fabrication**: Documentation must reflect confirmed facts or clearly marked unknowns/proposals.

## AI Workflow

When working in this repository, AI assistants/agents must:

1. **Inspect first** — understand the workspace, existing files, and current roadmap stage before acting.
2. **Plan incrementally** — propose small, reviewable steps; avoid large unapproved leaps.
3. **Explain trade-offs** — major technical decisions require options, pros/cons, risks, and a recommendation.
4. **Record unknowns** — add unclear requirements to `docs/requirements/OPEN_QUESTIONS.md` instead of guessing.
5. **Protect critical qualities** — evaluate changes against security, booking accuracy, concurrency safety, maintainability, and scalability.
6. **No premature implementation** — do not install packages or write application code before the appropriate approved stage.
7. **Document changes** — update relevant docs/roadmap when decisions or scope change.
8. **Summarize work** — report what changed, what was created, risks/open questions, and the recommended next stage.

## Approval Requirements

The following require explicit project-owner approval before proceeding:

- **Stage transitions** — moving from one roadmap stage to the next.
- **Major technical decisions** — language/framework, database, auth strategy, payment integration, deployment architecture, messaging/queues, major libraries/infrastructure.
- **Scope changes** — adding/removing MVP features, changing role capabilities, or altering confirmed constraints.
- **Application scaffolding/code** — installing packages, generating project skeletons, or writing production application code.
- **Destructive actions** — deleting/overwriting user work, force operations, or irreversible changes.
- **External integrations** — real payment providers, email providers, third-party APIs, or deployment credentials.

## Decision Log

Significant decisions will be recorded as Architecture Decision Records (ADRs) in `docs/decisions/`. See `docs/decisions/README.md` for the template and index.
