# Sprint Plan

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for owner approval
- **Author role**: Senior Technical Product Manager / Engineering Manager
- **Last updated**: 2026-12-01
- **Purpose**: Propose dependency-based sprint boundaries, goals, candidate story scopes, and exit criteria without inventing capacity.
- **Companion documents**: `docs/11-planning/EPICS.md`, `docs/11-planning/PRODUCT-BACKLOG.md`, `docs/11-planning/TASK-BREAKDOWN.md`, `docs/11-planning/DELIVERY-ROADMAP.md`
- **Scope**: Planning documentation only. No code, commands, migrations, or task execution is included.

---

## 1. Capacity Rule

This plan does **not** assume team size, daily availability, sprint length, start/end dates, historical velocity, or a validated capacity figure. `PLAN-OPEN-001` records these as unknown.

Sprint IDs below are **dependency boundaries**, not calendar commitments. Story-point totals describe relative scope only. They must not be used to declare a sprint achievable until actual capacity is confirmed.

- `SPR-000` is a decision/refinement boundary with no story-point commitment.
- `SPR-001`..`SPR-006` are candidate MVP slices ordered by technical dependency.
- Points are not balanced against velocity because no velocity is known.
- A `Blocked` or `Conditional` story does not enter a sprint merely because its ID appears in the candidate scope.
- `Must` stories may be re-cut into smaller slices after `PLAN-OPEN-001` is resolved; priority is not changed by re-cutting.
- `Should` stories may be deferred only by owner approval (`PLAN-OPEN-003`).
- Future-only stories `PBS-039`..`PBS-043` are excluded from all MVP sprints.

---

## 2. Sprint Index

| Sprint ID | Goal | Candidate stories | Points | Nature |
|---|---|---|---:|---|
| SPR-000 | Establish an executable decision and refinement baseline | None; gate and refinement only | 0 | Mandatory gate |
| SPR-001 | Platform baseline, safe errors, and authenticated identity | PBS-033, PBS-035, PBS-001, PBS-002, PBS-003, PBS-031 | 24 | Candidate |
| SPR-002 | Protected actions and search/journey foundation | PBS-004, PBS-006, PBS-007, PBS-008, PBS-009 | 23 | Candidate |
| SPR-003 | Atomic booking, idempotency, and concurrency integrity | PBS-010, PBS-011, PBS-012, PBS-013, PBS-014, PBS-015 | 39 | Candidate; critical path |
| SPR-004 | Server-derived amount, checkout, callback guards, and provider adapter | PBS-016, PBS-017, PBS-021, PBS-022, PBS-023, PBS-024, PBS-025 | 37 | Candidate; critical path |
| SPR-005 | Terminal payment outcomes, owner reads, email isolation, and scope guards | PBS-018, PBS-019, PBS-020, PBS-005, PBS-026, PBS-027, PBS-038 | 36 | Candidate |
| SPR-006 | Governance, email visibility, rollback safety, NFR evidence, and release traceability | PBS-028, PBS-029, PBS-030, PBS-032, PBS-034, PBS-036, PBS-037 | 31 | Candidate; release gate |

**MVP candidate total**: 190 points across SPR-001..SPR-006  
**SPR-000**: 0 points; gates only  
**Calendar duration**: not estimated

`PBS-037` is a tail gate in SPR-006. It starts only after the other SPR-006 stories are accepted because it depends on all MVP stories.

---

## 3. Sprint Details

### SPR-000 — Decision and Refinement Baseline

- **Goal**: Convert the draft planning baseline into an executable set of stories by resolving start gates and assigning later gates.
- **Candidate scope**: No feature story. Refinement only.
- **Primary task references**: None. `TASK-*` execution is not authorized in this sprint.
- **Minimum gate set for entry into SPR-001**:
  - `VG-001` — controlled approved baseline.
  - `PLAN-OPEN-001` — actual capacity inputs, or explicit owner decision that the sequence remains uncommitted.
  - `PLAN-OPEN-002`..`006` — planning approval, Should deferral, point-scale acceptance, solo-sequence acknowledgement, and evidence format.
  - Stage 4 scaffold approval.
  - `REQ-004`, `REQ-014` — account lifecycle and authentication method.
  - `REQ-015`, `DB-OPEN-003`, `DB-OPEN-004` — platform runtime and database integration/topology.
  - `VG-002` — UI/UX document or explicit acceptance that frontend validation is provisional/deferred.
  - `VG-029`, `VG-032` — API status-code and error-code catalog reconciliation.
- **Exit criteria**:
  1. Every decision required by SPR-001 stories is `Confirmed` and dated in `docs/requirements/OPEN_QUESTIONS.md`.
  2. Every remaining gate is assigned to a named decision owner and target sprint.
  3. Blocked story points are re-estimated if scope materially changed.
  4. Definition of Ready is applied to each SPR-001 story.
  5. No application code, package installation, schema, migration, or database operation has been performed.
- **Failure condition**: If the gate set is unresolved, SPR-001 remains a candidate and must not be committed.

---

### SPR-001 — Platform Baseline, Safe Errors, and Authenticated Identity

- **Goal**: Establish the approved runtime baseline, generic safe error behavior, and server-controlled identity/role foundation.
- **Candidate stories / points**:
  - PBS-033 — platform baseline (5)
  - PBS-035 — safe errors and correlation IDs (5)
  - PBS-001 — registration/login (5)
  - PBS-002 — server-side role assignment (3)
  - PBS-003 — logout/session invalidation (3)
  - PBS-031 — invalid role/self-elevation rejection (3)
- **Primary task references**: `TASK-001`..`TASK-011`, `TASK-106`..`TASK-107`, `TASK-112`..`TASK-115`, `TASK-119`..`TASK-122`
- **Acceptance evidence**: VAC-001..VAC-004, VAC-054, VAC-059, VAC-062 / TS-001..TS-004, TS-054, TS-059, TS-062; platform smoke checklist.
- **Exit criteria**:
  1. Separate client/server Vercel-ready baseline passes the smoke checklist.
  2. Secrets/environment review records no committed secret or unsafe client exposure.
  3. Registration, login, and logout scenarios pass with safe credential-failure responses.
  4. Client-supplied privileged fields are ignored or rejected in all tested flows.
  5. Invalid role values and self-elevation attempts are rejected server-side.
  6. Unexpected failures return generic messages with correlation IDs and no internal detail.
- **Open gates**: `REQ-004`, `REQ-014`, `REQ-015`, `DB-OPEN-003`, `DB-OPEN-004`, `VG-002`, `VG-029`, `VG-032`, Stage 4 approval.
- **Carryover rule**: Any unresolved auth/platform gate returns to SPR-000 refinement; it is not silently deferred.

---

### SPR-002 — Protected Actions and Search/Journey Foundation

- **Goal**: Enforce protected-action authorization and provide validated schedule search with advisory availability and journey selection.
- **Candidate stories / points**:
  - PBS-004 — authentication and role checks (5)
  - PBS-006 — schedule search (5)
  - PBS-007 — validation/no-result behavior (3)
  - PBS-008 — journey endpoint validation (5)
  - PBS-009 — journey, quantity, and booking-detail selection (5)
- **Primary task references**: `TASK-012`..`TASK-014`, `TASK-019`..`TASK-033`
- **Acceptance evidence**: VAC-005..VAC-009, VAC-032, VAC-033, VAC-056, VAC-057 / TS-005..TS-009, TS-032, TS-033, TS-056, TS-057.
- **Exit criteria**:
  1. Unauthenticated and wrong-role requests cannot mutate protected state.
  2. Search returns advisory availability only, with no authoritative reservation semantics.
  3. Invalid fields, unsupported filters, and no-result searches produce safe responses.
  4. Invalid origin/destination, direction, or journey associations are rejected.
  5. Booking-detail capture preserves the no-seat-class and no-per-person-limit constraints.
- **Open gates**: `REQ-001`, `REQ-006`, `REQ-007`, `REQ-008`, `REQ-010`, `REQ-018`, `VAL-OPEN-003`, `VG-006`, `API-OPEN-009`.
- **Carryover rule**: If inventory unit or segment model changes, affected search/booking selection tasks must be re-estimated before SPR-003.

---

### SPR-003 — Atomic Booking, Idempotency, and Concurrency Integrity

- **Goal**: Prove that booking creation is atomic, duplicate-safe, capacity-safe, and free of partial state.
- **Candidate stories / points**:
  - PBS-010 — atomic booking and allocation (8)
  - PBS-011 — insufficient/sold-out guards (5)
  - PBS-012 — booking-time availability revalidation (5)
  - PBS-013 — duplicate submission protection (8)
  - PBS-014 — concurrency safety (8)
  - PBS-015 — bounded retry behavior (5)
- **Primary task references**: `TASK-034`..`TASK-054`, `SUB-001`..`SUB-003`
- **Acceptance evidence**: VAC-013..VAC-017, VAC-028..VAC-031, VAC-039, VAC-041..VAC-043 / TS-013..TS-017, TS-028..TS-031, TS-039, TS-041..TS-043.
- **Exit criteria**:
  1. One valid submission creates exactly one owned booking and one inventory effect.
  2. Repeated submissions with the same key and payload produce no duplicate booking and no double-decrement.
  3. Authoritative availability is rechecked at booking time; stale search results cannot overbook.
  4. Concurrent attempts never exceed approved capacity; losing attempts leave no partial state.
  5. Insufficient/sold-out attempts create no waitlist, queue, or hold.
  6. Bounded retries follow an approved limit and exhausted conflicts fail safely.
  7. Invariant checks show zero capacity-overflow and zero orphaned state in executed scenarios.
- **Open gates**: `REQ-008`, `REQ-010`, `REQ-012`, `REQ-013`, `REQ-016`, `VG-022`, `VG-023`, `VG-024`, `VAL-OPEN-005`, `VAL-OPEN-006`, `DB-OPEN-004`.
- **Critical-path note**: `TASK-034`, `TASK-045`, and `TASK-049` are hard blockers for downstream payment work.

---

### SPR-004 — Amount Integrity, Checkout, Callback Guards, and Provider Adapter

- **Goal**: Establish server-derived amounts and verify provider outcomes before any payment/booking state transition.
- **Candidate stories / points**:
  - PBS-016 — server-derived total/currency (5)
  - PBS-017 — checkout initiation (5)
  - PBS-021 — callback authenticity/matching/risk guard (8)
  - PBS-022 — duplicate provider events (5)
  - PBS-023 — non-authoritative browser returns (3)
  - PBS-024 — provider outage safety (3)
  - PBS-025 — SSLCommerz verification sequence (8)
- **Primary task references**: `TASK-055`..`TASK-061`, `TASK-072`..`TASK-088`, `TASK-079`..`TASK-084`, `SUB-004`..`SUB-006`
- **Acceptance evidence**: VAC-018, VAC-044..VAC-049, VAC-067..VAC-071 / TS-018, TS-044..TS-049, TS-067..TS-071.
- **Exit criteria**:
  1. Total and currency are derived server-side; client overrides are rejected.
  2. Checkout attempts are associated with exactly one booking.
  3. Callback authenticity is verified before any state transition.
  4. Transaction reference, amount, currency, and correlation values are matched.
  5. `risk_level = 1` callbacks are not auto-confirmed.
  6. Duplicate provider events are acknowledged without a second effect.
  7. Browser success/fail/cancel pages never confirm payment directly.
  8. Provider outage returns a safe error without corrupting booking or payment state.
  9. SSLCommerz verification tasks are executed only if `REQ-003`, `REQ-012`, and `ADR-ARCH-005` are approved.
- **Open gates**: `REQ-003`, `REQ-012`, `REQ-013`, `ADR-ARCH-005`, `API-OPEN-002`..`005`, `API-OPEN-008`, `VAL-OPEN-006`, `VAL-OPEN-008`.
- **Sequencing note**: PBS-018 is intentionally deferred to SPR-005 so the successful-outcome transition follows the replay guard from PBS-022.

---

### SPR-005 — Terminal Payment Outcomes, Owner Reads, Email Isolation, and Scope Guards

- **Goal**: Complete payment outcome handling, owner-safe reads, non-blocking email attempts, and MVP exclusion guards.
- **Candidate stories / points**:
  - PBS-018 — successful outcome confirms booking exactly once (8)
  - PBS-019 — failed payment outcome (5)
  - PBS-020 — timeout/cancel terminal rule and stale-event guard (5)
  - PBS-005 — owner-only booking/payment reads (5)
  - PBS-026 — approved email event record and send attempt (5)
  - PBS-027 — email failure isolation (5)
  - PBS-038 — no cancellation/refund/waitlist/hold path (3)
- **Primary task references**: `TASK-015`..`TASK-018`, `TASK-062`..`TASK-071`, `TASK-089`..`TASK-095`, `TASK-127`..`TASK-128`
- **Acceptance evidence**: VAC-018..VAC-027, VAC-037, VAC-038, VAC-040, VAC-044, VAC-058, VAC-061 / TS-018..TS-027, TS-037, TS-038, TS-040, TS-044, TS-058, TS-061.
- **Exit criteria**:
  1. No booking is confirmed without an approved successful payment outcome.
  2. Failed, timed-out, and cancelled attempts follow approved terminal rules and cannot be revived by stale events.
  3. Passenger reads are owner-scoped; cross-owner access returns not-found or denied as approved.
  4. Approved email events create event records and send attempts without changing booking/payment state.
  5. Email provider failure never fails or reverses an otherwise successful booking/payment.
  6. No cancellation, refund, waitlist, or hold action is exposed.
- **Open gates**: `REQ-011`, `REQ-012`, `REQ-017`, `VAL-OPEN-008`, `ADR-ARCH-006`, `VG-018`, `VG-019`.
- **Carryover rule**: If paid-but-unbooked recovery remains unresolved, PBS-018/PBS-019 stay blocked and SPR-006 rollback/release evidence cannot be completed.

---

### SPR-006 — Governance, Email Visibility, Rollback Safety, NFR Evidence, and Release Traceability

- **Goal**: Complete role governance, minimized administrative visibility, rollback evidence, NFR evidence, and release traceability.
- **Candidate stories / points**:
  - PBS-028 — admin email-event metadata view (5)
  - PBS-029 — operator action boundaries (5)
  - PBS-030 — admin governance actions (5)
  - PBS-032 — audit events and failure policy (5)
  - PBS-034 — critical transaction rollback (5)
  - PBS-036 — NFR evidence capture (3)
  - PBS-037 — release evidence and traceability sign-off (3)
- **Primary task references**: `TASK-096`..`TASK-111`, `TASK-116`..`TASK-126`, `TASK-123`..`TASK-124`
- **Acceptance evidence**: VAC-027, VAC-050..VAC-055, VAC-060, VAC-062 / TS-027, TS-050..TS-055, TS-060, TS-062; traceability sign-off checklist.
- **Exit criteria**:
  1. Operator and Admin actions are limited to the approved capability matrix.
  2. Admin views expose minimized metadata only; no bodies, credentials, raw payloads, or unnecessary PII.
  3. Audit write failure follows the approved fail-open/fail-closed policy.
  4. Failed critical transactions roll back with no partial booking, payment, inventory, or email-event state.
  5. NFR evidence is captured against approved `REQ-020` targets; if targets are absent, PBS-036 remains blocked.
  6. Release evidence links requirement → story → VAC → TS → decision for all accepted MVP stories.
  7. All approved exceptions are recorded with decision ID and date.
  8. No future-only story is exposed as MVP functionality.
- **Open gates**: `REQ-005`, `REQ-006`, `REQ-017`, `REQ-020`, `VAL-OPEN-010`, `VG-028`, `VG-029`, `VG-032`, `PLAN-OPEN-006`.
- **Release rule**: PBS-037 is the final tail gate; it is not accepted until every other MVP story in SPR-001..SPR-006 is accepted or explicitly approved as an exception.

---

## 4. Carryover and Re-Cut Rules

1. A blocked story returns to refinement; it is not treated as “done enough” for release.
2. A `Should` story may be removed only by owner approval (`PLAN-OPEN-003`) and must be recorded as an approved MVP scope reduction.
3. Re-cutting a story may change story points but must not change linked `VAC`/`TS` coverage without approval.
4. A critical-path delay (`TASK-034`, `TASK-045`, `TASK-049`, `TASK-055`, `TASK-062`, `TASK-072`, `TASK-085`) blocks all downstream dependent work.
5. UI-dependent frontend tasks remain provisional until `VG-002` is resolved or UI validation is explicitly deferred.
6. Future-only stories are never pulled forward by available capacity; they require scope approval.

---

## 5. Unvalidated Solo-Developer Sequence

If one developer is assigned, the following order is the recommended dependency-based sequence. It is **not** validated against a known schedule and makes no daily-availability assumption.

1. Resolve planning and execution gates (`SPR-000`).
2. Establish runtime, secrets, error contract, and identity baseline (`SPR-001`).
3. Enforce protected actions, then build search/journey selection (`SPR-002`).
4. Build booking atomicity, idempotency, and concurrency evidence (`SPR-003`).
5. Build amount integrity, checkout, and callback/provider guards (`SPR-004`).
6. Complete payment outcomes, owner reads, email isolation, and exclusion guards (`SPR-005`).
7. Complete governance, rollback evidence, NFR evidence, and release traceability (`SPR-006`).

A solo developer may work on independent `Should` stories in parallel with later `Must` work only after their gates are approved and no critical-path task is blocked. This sequence remains an unvalidated proposal until `PLAN-OPEN-001` and `PLAN-OPEN-005` are confirmed.

---

## 6. Missing Estimates, Dependencies, and Open Decisions

### 6.1 Missing estimates

- No sprint duration, start date, or end date is estimated.
- No team size, daily availability, or velocity is assumed.
- No task-level hours are assigned.
- Story-point totals are relative scope indicators only.

### 6.2 Missing dependencies

- Actual capacity and working agreement (`PLAN-OPEN-001`).
- Approved baseline and planning approval (`VG-001`, `PLAN-OPEN-002`).
- UI/UX source or explicit deferral (`VG-002`).
- Role capability matrix (`REQ-006`, `VAL-OPEN-003`).
- Inventory unit, lifecycle, idempotency, retry, and capacity authority (`REQ-008`, `REQ-012`, `REQ-013`, `VG-022`..`VG-024`).
- Payment provider strategy and callback policy (`REQ-003`, `ADR-ARCH-005`, `API-OPEN-002`..`005`, `API-OPEN-008`).
- Email events and provider (`REQ-011`, `ADR-ARCH-006`).
- Audit policy (`REQ-017`, `VAL-OPEN-010`).
- NFR targets (`REQ-020`, `VG-028`).

### 6.3 Critical open decisions

`PLAN-OPEN-001`..`006`, `VG-001`, `VG-002`, `VG-006`, `VG-018`, `VG-019`, `VG-022`..`VG-024`, `VG-028`..`VG-032`, `REQ-003`..`REQ-014`, `REQ-017`, `REQ-018`, `REQ-020`, `API-OPEN-002`..`005`, `API-OPEN-008`, `DB-OPEN-003`, `DB-OPEN-004`, `VAL-OPEN-003`..`008`, `VAL-OPEN-010`, and `ADR-ARCH-005`.

---

## 7. Approval Request

Owner approval is requested for:

1. The capacity-neutral sprint boundary model.
2. The candidate story allocation and dependency order.
3. SPR-000 as a mandatory decision gate before story execution.
4. The rule that sprint point totals are not commitments.
5. The unvalidated solo-development sequence.
6. Carryover and re-cut rules.

Until approved, this sprint plan is a planning candidate and not a delivery commitment.
