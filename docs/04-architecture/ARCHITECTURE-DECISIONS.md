# Architecture Decisions & ADRs

## Bangladesh Railway Ticket Booking System

- **Document status**: Revised draft — selected decisions recorded below; remaining items still `Proposed`/`Unknown`
- **Owner**: Project Owner
- **Last updated**: 2026-11-30
- **Related docs**: `docs/04-architecture/SYSTEM-ARCHITECTURE.md`, `docs/decisions/README.md`, `docs/requirements/OPEN_QUESTIONS.md`
- **Policy**: No major technical decision is final without trade-off review, owner approval, and status change to `Accepted`.

## Decision Index

| ADR | Title | Selected Direction / Recommendation | Status | Notes |
|---|---|---|---|---|
| ADR-ARCH-001 | Application architecture style | Separate client and server deployments; server remains modular | Accepted direction | Supersedes monolith deployment idea |
| ADR-ARCH-002 | Database category | MongoDB Atlas | Accepted | Owner has prior MongoDB experience; stricter invariants required |
| ADR-ARCH-003 | Inventory concurrency strategy | MongoDB atomic conditional updates + transactions where needed | Accepted in principle | Exact mechanics depend on REQ-008/013 |
| ADR-ARCH-004 | Deployment architecture | Client + server deployed separately on Vercel | Accepted direction | Exact server runtime still TBD |
| ADR-ARCH-005 | Payment strategy | Immediate payment completion; mock vs real provider still open | Partially accepted | REQ-003 still pending |
| ADR-ARCH-006 | Email integration | Provider adapter with event mapping | Proposed | Requires REQ-011/provider choice |
| ADR-ARCH-007 | Authentication/authorization | Better Auth with server-side RBAC | Accepted direction | Cross-origin/cookie config required; REQ-004/014 details pending |
| ADR-ARCH-008 | Booking lifecycle model | Direct availability-based purchase with immediate payment; no hold | Accepted for MVP | Hold/expiry and deferred payment next iteration |
| ADR-ARCH-009 | Hold expiry mechanism | Deferred | Deferred | Next iteration only |
| ADR-ARCH-010 | Serverless DB connectivity | MongoDB Atlas connection strategy appropriate for Vercel | Proposed | Exact driver/Data API/pooling choice TBD |

## Owner Decision Update — 2026-11-30

The following decisions were selected by the project owner and supersede earlier proposals where they conflict:

1. **MongoDB is selected** because the owner has prior experience with it.
2. **No 10-minute seat hold/expiry in MVP**; holds are deferred to a later iteration.
3. **MVP booking model**: buy tickets based on current availability and complete payment immediately.
4. **Deferred/future payment handling** is next iteration; do not design async payment confirmation into MVP.
5. **Client and server are deployed separately**, not as a single monolith deployment.
6. **Vercel remains the hosting target** for the selected stack.
7. **Better Auth, shadcn/ui, MongoDB, and Vercel** are accepted as the preferred stack direction.
8. **Unknowns still block final physical design**: inventory unit (REQ-008), payment failure handling (REQ-012), idempotency mechanism (REQ-013), email events (REQ-011), and exact server runtime on Vercel.

---

## ADR-ARCH-001: Application Architecture Style

- **Status**: Accepted direction (revised)
- **Date**: 2026-11-30
- **Related Stage**: Stage 3 — Architecture & Technical Decisions
- **Related Requirements**: NFR-007, FR-B-*, FR-P-*, FR-E-*, FR-O-*

### Context
The MVP is simple-to-medium with strong booking correctness and concurrency requirements. The system must support web UI, API, roles, booking, payment, and email without overengineering.

### Decision Drivers
- Booking accuracy and transactional consistency
- Maintainability and clear module boundaries
- Deployment simplicity
- Team/portfolio scope
- Scalability that does not compromise correctness

### Options Considered

#### Option A — Modular Monolith (Recommended)
- **Pros**: One codebase/deploy unit; simple local dev; single transaction boundary; easy to enforce invariants; good for portfolio clarity.
- **Cons**: Requires discipline to keep module boundaries; can become coupled if shortcuts accumulate.
- **Risks**: Boundary erosion over time; mitigated by dependency rules and docs.

#### Option B — Microservices
- **Pros**: Independent scaling/deployments; strong service autonomy.
- **Cons**: Distributed transactions; much higher operational complexity; poor fit for simple MVP.
- **Risks**: Booking consistency becomes harder; likely schedule overrun.

#### Option C — Fine-grained Serverless Functions as Service Decomposition
- **Pros**: Low ops; scales; matches Vercel preference.
- **Cons**: Many small functions fragment logic; stateless orchestration; harder maintainability.
- **Risks**: Critical invariants spread across functions.

### Decision
**Accepted for MVP**: Use **separate client and server deployments**. The server codebase should remain internally modular, but it is not deployed as one monolithic client/server application.

### Consequences
- Positive: clear API boundary; independent client/server deployability; strong portfolio signal.
- Negative/trade-off: more configuration, CORS/cookie setup, and local dev complexity.
- Follow-up: define API contracts, trusted origins, and environment variables before scaffolding.

### Approval Required
No further approval needed for the direction. Exact server runtime remains an implementation ADR item.

---

## ADR-ARCH-002: Database Category

- **Status**: Accepted
- **Date**: 2026-11-30
- **Related Requirements**: FR-B-002/004, NFR-003/004/012, REQ-008/016

### Context
Seat inventory and booking/payment consistency require atomic updates, constraints, and safe concurrent access.

### Options Considered

#### Option A — Managed Relational DB / PostgreSQL-compatible (Recommended)
- **Pros**: ACID transactions; row-level locks; constraints; mature tooling; strong fit for seat inventory.
- **Cons**: Requires connection pooling in serverless; migration discipline.
- **Risks**: Hot-row contention; mitigated by short transactions and conditional updates.

#### Option B — MySQL-compatible Managed DB
- **Pros**: ACID; widely understood; strong transactional behavior.
- **Cons**: Lock/DDL behavior differences; team familiarity TBD.
- **Risks**: Similar pooling/contention concerns.

#### Option C — SQLite/Demo File DB
- **Pros**: Very simple local demo.
- **Cons**: Unsafe for multi-instance serverless concurrency; limited multi-writer.
- **Risks**: Overbooking under concurrent requests.

#### Option D — NoSQL Document DB
- **Pros**: Flexible schema.
- **Cons**: Harder to enforce inventory invariants transactionally; eventual consistency risks.
- **Risks**: Booking accuracy compromised unless heavily engineered.

### Decision
**Accepted**: Use **MongoDB Atlas** as the database.

Rationale: the owner has prior MongoDB experience, which improves maintainability and delivery speed for this portfolio project. This decision explicitly accepts the trade-off that MongoDB requires stronger application-level invariant enforcement than a relational default.

### Consequences
- Positive: team familiarity; modern stack fit; flexible document modeling.
- Negative/trade-off: higher correctness burden for inventory, idempotency, and payment consistency; concurrency tests are mandatory.
- Follow-up: define MongoDB concurrency controls, indexes, and idempotency keys in database design.

### Approval Required
No further approval needed for database selection. Exact physical design remains blocked by REQ-008/REQ-013.

---

## ADR-ARCH-003: Inventory Concurrency Strategy

- **Status**: Accepted in principle
- **Date**: 2026-11-30
- **Related Requirements**: FR-B-002/004, FR-B-008, NFR-003/004/012, REQ-008/013

### Context
Concurrent booking requests for last seats must not overbook or create negative availability. Availability check and allocation must be atomic.

```mermaid
flowchart TD
    A[Start booking transaction] --> B[Apply idempotency check]
    B --> C[Lock/conditionally update inventory unit]
    C --> D{Sufficient availability?}
    D -->|No| E[Rollback and return capacity error]
    D -->|Yes| F[Create booking in approved state]
    F --> G[Commit]
    G --> H[Proceed to payment/lifecycle]
```

### Options Considered

#### Option A — DB Transaction + Row Lock / Conditional Update (Recommended)
- **Pros**: Strong correctness; simple; integrates with relational DB; handles last-seat races.
- **Cons**: Lock contention on hot inventory; requires short transactions and timeouts.
- **Risks**: Deadlocks/timeouts; mitigated by consistent lock order and retry policy.

#### Option B — Optimistic Concurrency / Version Check
- **Pros**: No long-held locks; good for low conflict.
- **Cons**: Requires retries; conflicts frequent on sold-out trains.
- **Risks**: More application complexity.

#### Option C — Queue/Serialized Booking Worker
- **Pros**: Deterministic ordering; smooths spikes.
- **Cons**: Extra infra; eventual consistency; overkill for MVP.
- **Risks**: Deployment/ops complexity; user feedback latency.

#### Option D — Application-level Mutex/In-memory Counter
- **Pros**: Locally simple.
- **Cons**: Broken across serverless instances/restarts.
- **Risks**: Overbooking; reject.

### Decision
**Accepted for MongoDB**: Use MongoDB **atomic conditional updates** as the primary guard for inventory allocation. Use multi-document transactions where booking/reservation/payment records must commit together. Keep transactions short, and use unique idempotency keys to prevent duplicate effects.

### Consequences
- Positive: feasible with MongoDB; protects against overbooking when implemented correctly.
- Negative/trade-off: invariant enforcement is more application-driven than relational constraints; concurrency tests are required.
- Follow-up: exact update target and uniqueness keys depend on inventory unit (REQ-008) and idempotency behavior (REQ-013).

### Approval Required
Direction accepted. Physical mechanics require REQ-008/REQ-013 before implementation.

---

## ADR-ARCH-004: Deployment Architecture

- **Status**: Accepted direction
- **Date**: 2026-11-30
- **Related Requirements**: MVP-007, NFR-008, REQ-015, REQ-016

### Context
Project owner prefers simple Vercel deployment. Booking concurrency and DB connectivity must remain safe.

### Options Considered

#### Option A — Vercel Web + Serverless API + Managed DB (Recommended Candidate)
- **Pros**: Matches preference; low ops; integrated frontend/API deployment; fast portfolio setup.
- **Cons**: Serverless execution limits; DB connection pooling; scheduled/background work design needed if holds approved.
- **Risks**: Long-running transactions or local in-memory state are unsafe.

#### Option B — Vercel Frontend + Managed Backend Service
- **Pros**: Clear backend runtime; easier long-running jobs/background expiry; cleaner transaction control.
- **Cons**: More platforms/config; slightly higher complexity/cost.
- **Risks**: More DevOps overhead for portfolio MVP.

#### Option C — Single Container/PaaS Full-Stack
- **Pros**: Consistent runtime; easier local parity; long-running processes.
- **Cons**: More ops than Vercel preference; deployment setup more involved.
- **Risks**: Over-engineering for simple MVP.

### Decision
**Accepted direction**: Deploy the **client and server separately**. The client is deployed on Vercel. The server API is also targeted for Vercel unless a Node/PaaS runtime becomes necessary. MongoDB Atlas is the managed database.

### Consequences
- Positive: clear separation; independent deploys; matches owner preference.
- Negative/trade-off: CORS, cookie/session domain, environment variables, and two deploy pipelines must be managed.
- Follow-up: choose exact server runtime and cross-origin auth configuration.

### Approval Required
Direction accepted. Exact server runtime and cookie/CORS strategy still require implementation ADR.

---

## ADR-ARCH-005: Payment Strategy

- **Status**: Proposed
- **Date**: 2026-11-30
- **Related Requirements**: FR-P-001..005, REQ-002/003/012/013, SEC-005

### Context
MVP includes payments but no refunds. A real gateway introduces provider selection, security/compliance, callbacks, verification, and reconciliation complexity.

### Options Considered

#### Option A — Simulated/Mock Payment Adapter (Recommended for MVP)
- **Pros**: Simple; deterministic tests; no provider secrets/compliance; supports portfolio demo; no refund scope.
- **Cons**: Not a real production payment integration; less realistic for external users.
- **Risks**: Must be clearly labeled as simulation; no real money claims.

#### Option B — Real Payment Gateway
- **Pros**: Realistic end-to-end payment behavior; stronger portfolio story if configured.
- **Cons**: Provider selection, KYC/credentials, webhooks, signature verification, reconciliation, error handling; no refunds means careful configuration.
- **Risks**: Security/compliance mistakes; deployment blocked on credentials.

#### Option C — Hybrid: Mock by Default, Real Provider via Adapter Later
- **Pros**: MVP simplicity with clean extension point.
- **Cons**: Adapter must be designed carefully; extra initial abstraction.
- **Risks**: Overengineering if abstraction too generic.

### Decision
**Proposed**: Use a mock payment adapter for MVP behind a payment interface; allow a real provider adapter later without changing booking core.

### Consequences
- Positive: matches simple-to-medium goal; reduces risk and dependency on external credentials.
- Negative/trade-off: demo payments only; portfolio must state this clearly.
- Follow-up: define mock outcome rules and explicit labels; no provider invented.

### Approval Required
Confirm REQ-003: mock/simulated payment or approved real provider.

---

## ADR-ARCH-006: Email Integration

- **Status**: Proposed
- **Date**: 2026-11-30
- **Related Requirements**: FR-E-001..003, REQ-011, REQ-017

### Context
Email integration is included, but event types and provider are unconfirmed. Email failure must not affect booking/payment state.

### Options Considered

#### Option A — Provider Adapter Behind Notification Module (Recommended)
- **Pros**: Provider-agnostic; simple to test; event mapping centralized; safe failure isolation.
- **Cons**: Some adapter code/config required; provider choice still needed.
- **Risks**: Email content/PII mishandling if not reviewed.

#### Option B — Direct Provider SDK Calls from Booking/Payment Code
- **Pros**: Faster initial wiring.
- **Cons**: Couples core flows to provider; harder testing; failures can pollute booking logic.
- **Risks**: Booking state corruption on email failure if not carefully isolated.

#### Option C — Defer Email Beyond MVP
- **Pros**: Less work.
- **Cons**: Violates confirmed MVP-006.
- **Risks**: Scope mismatch.

### Decision
**Proposed**: Implement an Email Notification module with a provider adapter and event-to-template mapping; log outcomes safely.

### Consequences
- Positive: maintainable; safe; flexible provider selection.
- Negative/trade-off: additional module boundary.
- Follow-up: confirm required email events (REQ-011) and provider.

### Approval Required
Confirm REQ-011 event types and provider selection.

---

## ADR-ARCH-007: Authentication and Authorization

- **Status**: Accepted direction
- **Date**: 2026-11-30
- **Related Requirements**: FR-A-001..006, FR-O-003, SEC-001/004, REQ-004/005/006/014

### Context
Accounts and roles (Passenger/Operator/Admin) are confirmed, but lifecycle/auth method details are unknown.

### Options Considered

#### Option A — Server-Side Sessions with Secure Cookies + RBAC (Recommended Candidate)
- **Pros**: Simple revocation/logout; good security defaults; server-side control; works with web app on Vercel if cookie/session store configured.
- **Cons**: Requires session store/secure cookie configuration; serverless state considerations.
- **Risks**: Cookie/CSRF config mistakes; mitigated by framework defaults and tests.

#### Option B — Stateless JWT
- **Pros**: Simple stateless scaling; no session store.
- **Cons**: Revocation/logout harder; token leakage risk; claims staleness for roles.
- **Risks**: Role changes not immediately reflected without extra design.

#### Option C — Managed Auth Provider
- **Pros**: Mature flows (reset/MFA); lower security implementation burden.
- **Cons**: External dependency/config; role model mapping; cost/vendor lock-in.
- **Risks**: Overkill for simple MVP unless team prefers it.

### Decision
**Accepted direction**: Use **Better Auth** on the server with server-side RBAC for Passenger/Operator/Admin. The client may use shadcn/ui components for role-aware UI, but roles and permissions must be enforced by the server.

### Consequences
- Positive: modern TypeScript-friendly auth; less custom auth code; strong portfolio fit.
- Negative/trade-off: cross-origin cookie/CORS configuration required because client and server are deployed separately.
- Follow-up: confirm account lifecycle (REQ-004), role provisioning (REQ-005/006), and trusted origins/cookie domain.

### Approval Required
Direction accepted. Detailed auth lifecycle still requires REQ-004/005/006/014 confirmation.

---

## ADR-ARCH-008: Booking Lifecycle Model

- **Status**: Accepted for MVP
- **Date**: 2026-11-30
- **Related Requirements**: FR-B-005, FR-P-004/005, REQ-002/012, BR-BL-002/004

### Context
The domain docs identify two candidate lifecycles but no confirmed choice: temporary hold before payment, or direct payment confirmation.

### Options Considered

#### Option A — Hold with Expiry
- **Pros**: Better user checkout experience; clearer inventory reservation; realistic.
- **Cons**: Requires expiry, cleanup, idempotent release/confirm; more states/tests.
- **Risks**: Hold leaks if expiry fails; more backend complexity.

#### Option B — Direct Confirmation After Payment
- **Pros**: Simpler MVP; fewer states; no expiry jobs.
- **Cons**: Inventory may need to be reserved until payment outcome or revalidated late; user may lose selection on payment failure.
- **Risks**: Availability changes during payment; must define behavior.

#### Option C — No Reservation; Confirm Only if Seats Available at Payment Success
- **Pros**: Simplest state model.
- **Cons**: Poor UX and correctness surprises; payment may succeed but no seats available.
- **Risks**: Inconsistent user expectations; not recommended.

### Decision
**Accepted for MVP**: Use a **direct availability-based purchase flow with immediate payment completion**.

- No 10-minute hold.
- No temporary seat reservation with expiry.
- Ticket purchase is based on current availability at checkout.
- Deferred/future/async payment handling is next iteration.
- Payment failure/timeout/cancel behavior remains an open requirement; do not silently invent it.

### Consequences
- Positive: simpler MVP; no hold expiry job; fewer states; aligns with simple-to-medium scope.
- Negative/trade-off: if real async payment is introduced later, a hold/pending reservation strategy may be needed.
- Follow-up: confirm failure/timeout behavior and exact booking state names before implementation.

### Approval Required
MVP direction accepted. REQ-012 still needs confirmation for failure scenarios.

---

## ADR-ARCH-009: Hold Expiry Mechanism

- **Status**: Deferred to next iteration
- **Date**: 2026-11-30
- **Depends on**: Future hold model decision; not applicable to MVP

### Context
If temporary holds are approved, expired holds must release availability exactly once and safely.

### Options Considered

#### Option A — Lazy Expiry on Access (Recommended for MVP)
- **Pros**: Simple; no scheduler/background worker; works in serverless.
- **Cons**: Expired holds may remain in DB until accessed/reconciled; availability projections must account for expiry time.
- **Risks**: Stale holds if never accessed; mitigated by querying active holds with expiry filter.

#### Option B — Scheduled Cleanup Job
- **Pros**: Deterministic cleanup; DB counters stay tidy.
- **Cons**: Needs scheduler; extra infra; serverless cron config.
- **Risks**: Job failure; requires idempotent cleanup.

#### Option C — Queue/Delayed Message per Hold
- **Pros**: Precise expiry events.
- **Cons**: Heavy infra for MVP; complex failure handling.
- **Risks**: Overengineering.

### Decision
**Deferred**: Do not implement hold expiry in MVP. Revisit after the next iteration decides to introduce temporary holds.

### Consequences
- Positive: avoids unnecessary expiry state and background cleanup in MVP.
- Negative/trade-off: checkout does not reserve seats over time; users may need to retry if availability changes.
- Follow-up: define hold duration, expiry behavior, and cleanup mechanism before enabling holds.

### Approval Required
No MVP work. Requires future iteration approval.

---

## ADR-ARCH-010: Serverless Database Connectivity

- **Status**: Proposed implementation detail
- **Date**: 2026-11-30
- **Depends on**: ADR-ARCH-002, ADR-ARCH-004

### Context
Serverless API handlers can exhaust DB connections if each invocation opens a direct connection.

### Options Considered

#### Option A — Managed Connection Pooling / Data API (Recommended)
- **Pros**: Safe for serverless; fewer connection issues; managed scaling.
- **Cons**: Provider/config choice; potential latency/cost.
- **Risks**: Vendor-specific setup.

#### Option B — Direct DB Connections per Invocation
- **Pros**: Simple locally.
- **Cons**: Connection exhaustion; unstable under load.
- **Risks**: Reliability failures during booking spikes.

#### Option C — Persistent Backend Service Owning DB Connections
- **Pros**: Avoids serverless DB issue; long-lived connections.
- **Cons**: More deployment complexity; conflicts with simple Vercel-only preference.
- **Risks**: Extra ops.

### Decision
**Proposed**: Use a MongoDB Atlas connection strategy appropriate for the selected Vercel server runtime. Exact driver/Data API/pooling details are implementation-level and should be decided during scaffolding.

### Consequences
- Positive: avoids serverless connection problems if configured correctly.
- Negative/trade-off: exact setup depends on server runtime and Vercel execution model.
- Follow-up: choose exact runtime and connection strategy in Stage 4.

### Approval Required
Direction accepted by ADR-ARCH-002/004; implementation detail pending.

---

## 12. Approval Checklist

### Accepted Directions
- [x] ADR-ARCH-001: Separate client and server deployments selected.
- [x] ADR-ARCH-002: MongoDB Atlas selected.
- [x] ADR-ARCH-003: MongoDB atomic inventory controls accepted in principle.
- [x] ADR-ARCH-004: Vercel hosting with separate client/server deployments selected in direction.
- [x] ADR-ARCH-007: Better Auth accepted in direction; server-side RBAC mandatory.
- [x] ADR-ARCH-008: Direct availability-based purchase with immediate payment; no MVP hold.
- [x] ADR-ARCH-009: Hold expiry deferred to next iteration.

### Still Required Before Implementation
- [ ] REQ-003 / ADR-ARCH-005: Confirm mock vs real payment.
- [ ] REQ-008: Confirm inventory unit granularity.
- [ ] REQ-010: Confirm booking/passenger detail fields and whether physical seat selection exists.
- [ ] REQ-011 / ADR-ARCH-006: Confirm email events/provider.
- [ ] REQ-012: Confirm payment failure/timeout/cancel behavior.
- [ ] REQ-013: Confirm idempotency mechanism.
- [ ] ADR-ARCH-010: Choose exact Vercel server runtime and MongoDB connection strategy.
- [ ] Confirm cross-origin cookie/CORS strategy for separate client/server deployments.

Implementation must not begin until unresolved items are either confirmed or explicitly deferred with owner approval.
