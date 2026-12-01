# Product Backlog

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for owner approval
- **Author role**: Senior Technical Product Manager / Engineering Manager
- **Last updated**: 2026-12-01
- **Purpose**: Define an implementation-ready backlog structure linked to validation use cases, acceptance criteria, and test scenarios.
- **Companion documents**: `docs/11-planning/EPICS.md`, `docs/11-planning/TASK-BREAKDOWN.md`, `docs/11-planning/SPRINT-PLAN.md`, `docs/11-planning/DELIVERY-ROADMAP.md`
- **Scope**: Planning documentation only. No code, commands, migrations, or task execution is included.

---

## 1. Backlog Status

This backlog is implementation-ready in structure but **not release-approved**. `VG-001` records that no controlled approved requirement baseline exists. Stories marked `Blocked` or `Conditional` must not be treated as executable until their named decisions and acceptance criteria are approved.

No team size, daily availability, sprint length, velocity, or calendar duration is assumed. Story points are relative complexity only.

### 1.1 Point scale

`1`, `2`, `3`, `5`, `8`, `13` Fibonacci-style relative complexity. Points include design, implementation, integration, and verification uncertainty at story level. They are not hours.

### 1.2 Status labels

| Status | Meaning |
|---|---|
| `Blocked` | A decision or approval prevents execution. |
| `Conditional` | Scenario shape is ready; execution needs an approved decision/fixture. |
| `Ready` | No known decision blocks the story after its predecessor is complete. |
| `Future-only` | Outside MVP; scope change required. |

---

## 2. MVP Product Backlog

| ID | Epic | MoSCoW | User story | Use case | Acceptance criteria / scenarios | Pts | Depends on / blockers | Status |
|---|---|---|---|---|---|---:|---|---|
| PBS-001 | EPIC-001 | Must | As a passenger, I can register or log in through the approved account lifecycle so that I can access protected booking features. | VUC-001 | VAC-001..VAC-003 / TS-001..TS-003 | 5 | PBS-033; `REQ-004`, `REQ-014` | Blocked |
| PBS-002 | EPIC-001 | Must | As the system, I assign roles server-side and reject client-supplied privileged fields so that users cannot self-elevate. | VUC-001 | VAC-004 / TS-004 | 3 | PBS-001 | Conditional |
| PBS-003 | EPIC-001 | Must | As a passenger, I can log out and invalidate my session so that my account cannot be reused from the same session. | VUC-001, VUC-015 | VAC-003, VAC-059 / TS-003, TS-059 | 3 | PBS-001; `REQ-004`, `REQ-014` | Blocked |
| PBS-004 | EPIC-001 | Must | As the system, I authenticate and authorize every protected action so that unauthenticated or wrong-role requests cannot mutate state. | VUC-015 | VAC-056, VAC-057 / TS-056, TS-057 | 5 | PBS-001, PBS-002; `REQ-006`, `VAL-OPEN-003` | Conditional |
| PBS-005 | EPIC-001 | Must | As a passenger, I can read only my own booking and payment state so that other passengers' data is not exposed. | VUC-006, VUC-015 | VAC-022..VAC-024, VAC-058 / TS-022..TS-024, TS-058 | 5 | PBS-004, PBS-010, PBS-017 | Conditional |
| PBS-006 | EPIC-002 | Must | As a passenger, I can search schedules with advisory availability so that I can choose a possible journey. | VUC-002 | VAC-005, VAC-006 / TS-005, TS-006 | 5 | PBS-033; `REQ-001`, `REQ-007`, `REQ-008`, `REQ-018` | Conditional |
| PBS-007 | EPIC-002 | Must | As a passenger, I receive safe validation errors or an empty result set so that invalid searches never query or mutate business state incorrectly. | VUC-002 | VAC-007, VAC-008 / TS-007, TS-008 | 3 | PBS-006; `REQ-001`, `API-OPEN-009` | Conditional |
| PBS-008 | EPIC-002 | Must | As the system, I validate journey endpoints and apply the approved segment model so that invalid journeys are rejected. | VUC-009 | VAC-032, VAC-033 / TS-032, TS-033 | 5 | PBS-006; `REQ-008`, `REQ-018`, `VG-006` | Conditional |
| PBS-009 | EPIC-003 | Must | As a passenger, I can select a valid journey, quantity, and booking details so that I can proceed to booking under confirmed constraints. | VUC-003 | VAC-009..VAC-012 / TS-009..TS-012 | 5 | PBS-008; `REQ-010`, `REQ-009` | Conditional |
| PBS-010 | EPIC-003 | Must | As a passenger, I can submit a valid booking that creates exactly one owned booking and atomically allocates availability. | VUC-004 | VAC-013, VAC-014 / TS-013, TS-014 | 8 | PBS-009, PBS-033; `REQ-008`, `REQ-010`, `REQ-012`, `REQ-013` | Conditional |
| PBS-011 | EPIC-003 | Must | As the system, I reject insufficient/sold-out requests without partial state, waitlist, or queue. | VUC-004, VUC-010 | VAC-015, VAC-016, VAC-039 / TS-015, TS-016, TS-039 | 5 | PBS-010 | Conditional |
| PBS-012 | EPIC-003 | Must | As the system, I revalidate current authoritative availability at booking time so that stale search results cannot overbook. | VUC-004 | VAC-017 / TS-017 | 5 | PBS-006, PBS-010; `VG-022` | Conditional |
| PBS-013 | EPIC-003 | Must | As a passenger, repeated booking submissions with the same key and payload do not create duplicate bookings or double-decrement inventory. | VUC-011 | VAC-041..VAC-043 / TS-041..TS-043 | 8 | PBS-010; `REQ-013` | Conditional |
| PBS-014 | EPIC-003 | Must | As the system, concurrent bookings never exceed capacity and losing requests leave no partial state. | VUC-008 | VAC-028, VAC-029, VAC-031 / TS-028, TS-029, TS-031 | 8 | PBS-010, PBS-013; `REQ-008`, `REQ-013` | Conditional |
| PBS-015 | EPIC-003 | Should | As the system, transient allocation conflicts are retried within an approved bound and exhausted conflicts fail safely. | VUC-008 | VAC-030 / TS-030 | 5 | PBS-014; `VG-023` | Conditional |
| PBS-016 | EPIC-004 | Must | As the system, I derive booking total and currency server-side so that clients cannot alter payment amounts. | VUC-019 | VAC-070, VAC-071 / TS-070, TS-071 | 5 | PBS-010; `API-OPEN-008` | Blocked |
| PBS-017 | EPIC-004 | Must | As a passenger, I can initiate payment for my booking using the approved payment strategy. | VUC-005 | VAC-018 / TS-018 | 5 | PBS-010, PBS-016; `REQ-003`, `ADR-ARCH-005` | Conditional |
| PBS-018 | EPIC-004 | Must | As the system, an approved successful payment outcome confirms the booking exactly once. | VUC-005, VUC-012 | VAC-018, VAC-021, VAC-044 / TS-018, TS-021, TS-044 | 8 | PBS-017, PBS-022; `REQ-012` | Conditional |
| PBS-019 | EPIC-004 | Must | As the system, a failed payment leaves the booking unconfirmed and follows the approved failure/inventory rule. | VUC-005, VUC-012 | VAC-019 / TS-019 | 5 | PBS-017; `REQ-012`, `VAL-OPEN-008` | Blocked |
| PBS-020 | EPIC-004 | Must | As the system, timeout or cancel follows an approved terminal rule and cannot be confirmed later by a stale event. | VUC-005 | VAC-020 / TS-020 | 5 | PBS-017; `REQ-012` | Blocked |
| PBS-021 | EPIC-004 | Must | As the system, payment callbacks are authenticated, amount/tran/currency matched, and high-risk callbacks are not auto-confirmed. | VUC-012, VUC-018 | VAC-045..VAC-047 / TS-045..TS-047 | 8 | PBS-017; `REQ-003`, `API-OPEN-004`, `API-OPEN-005` | Blocked |
| PBS-022 | EPIC-004 | Must | As the system, duplicate provider events are acknowledged without a second booking confirmation or payment effect. | VUC-012, VUC-018 | VAC-044, VAC-068 / TS-044, TS-068 | 5 | PBS-013, PBS-021; `REQ-013` | Conditional |
| PBS-023 | EPIC-004 | Should | As a passenger, browser success/fail/cancel returns show result pages but never confirm payment directly. | VUC-012 | VAC-048 / TS-048 | 3 | PBS-017 | Conditional |
| PBS-024 | EPIC-004 | Should | As a passenger, checkout provider outage returns a safe error without corrupting booking or payment state. | VUC-012, VUC-016 | VAC-049 / TS-049 | 3 | PBS-017, PBS-035 | Conditional |
| PBS-025 | EPIC-004 | Must | As the system, SSLCommerz IPN is verified through the approved sequence before any state transition. | VUC-018 | VAC-067, VAC-069 / TS-067, TS-069 | 8 | PBS-021; `REQ-003`, `ADR-ARCH-005`, `API-OPEN-002..005` | Blocked |
| PBS-026 | EPIC-005 | Must | As the system, an approved email event creates an email event record and send attempt without changing booking or payment state. | VUC-007 | VAC-025 / TS-025 | 5 | PBS-033; `REQ-011`, `ADR-ARCH-006` | Blocked |
| PBS-027 | EPIC-005 | Must | As the system, email provider failure is recorded but never fails or reverses an otherwise successful booking/payment. | VUC-007, VUC-016 | VAC-026, VAC-027, VAC-061 / TS-026, TS-027, TS-061 | 5 | PBS-026 | Conditional |
| PBS-028 | EPIC-005 | Should | As an admin, I can view minimized email-event metadata without seeing message bodies, credentials, raw payloads, or unnecessary PII. | VUC-007, VUC-014 | VAC-027, VAC-055 / TS-027, TS-055 | 5 | PBS-026, PBS-004; `REQ-017` | Conditional |
| PBS-029 | EPIC-006 | Must | As an operator, I can perform only the approved operational actions and I am denied admin-only actions. | VUC-013 | VAC-050..VAC-052 / TS-050..TS-052 | 5 | PBS-004; `REQ-005`, `REQ-006`, `REQ-007` | Blocked |
| PBS-030 | EPIC-006 | Should | As an admin, I can perform approved governance actions using only approved fields. | VUC-014 | VAC-053 / TS-053 | 5 | PBS-029; `REQ-005`, `REQ-006` | Blocked |
| PBS-031 | EPIC-006 | Must | As the system, invalid role values and self-elevation attempts are rejected by server authorization. | VUC-014 | VAC-054 / TS-054 | 3 | PBS-002 | Ready |
| PBS-032 | EPIC-006 | Should | As an admin, I can view audit events under the approved audit policy, and audit write failure follows the approved fail-open/fail-closed rule. | VUC-014 | VAC-055 / TS-055 | 5 | PBS-004; `REQ-017`, `VAL-OPEN-010` | Blocked |
| PBS-033 | EPIC-007 | Must | As the delivery team, we have an approved Vercel-ready client/server and serverless runtime baseline before feature implementation. | VUC-016 | Platform smoke checklist; no runtime VAC | 5 | Stage 4 scaffold approval; `REQ-015`, `DB-OPEN-003`, `DB-OPEN-004` | Conditional |
| PBS-034 | EPIC-007 | Must | As the system, a failed critical transaction rolls back so that no partial booking, payment, or inventory state remains. | VUC-016 | VAC-060 / TS-060 | 5 | PBS-010, PBS-013; `REQ-013` | Conditional |
| PBS-035 | EPIC-007 | Must | As a user, unexpected or dependency failures return generic safe errors with correlation IDs and no sensitive data. | VUC-016 | VAC-062 / TS-062 | 5 | PBS-033; `VG-029`, `VG-032` | Conditional |
| PBS-036 | EPIC-007 | Should | As the delivery team, basic performance, browser, accessibility, and rate-limit evidence is captured against approved targets. | NFR-001, NFR-002, NFR-011 | No runtime VAC until `REQ-020` is approved | 3 | `REQ-020`, `VG-028` | Blocked |
| PBS-037 | EPIC-007 | Must | As the delivery team, release evidence links requirements, stories, criteria, scenarios, decisions, and known exceptions. | Cross-cutting | Traceability sign-off checklist | 3 | All MVP stories | Conditional |
| PBS-038 | EPIC-007 | Must | As the system, MVP exposes no cancellation, refund, waitlist, or hold path. | VUC-010 | VAC-037, VAC-038, VAC-040 / TS-037, TS-038, TS-040 | 3 | PBS-011; `VG-018`, `VG-019` | Conditional |

**MVP total**: 190 story points

---

## 3. Post-MVP and Future Backlog

These items are recorded for traceability only. They are not MVP commitments and must not be implemented without explicit scope approval.

| ID | Epic | MoSCoW | User story | Use case | Acceptance criteria / scenarios | Pts | Blockers | Status |
|---|---|---|---|---|---|---:|---|---|
| PBS-039 | EPIC-008 | Won't (MVP) | As a passenger, I can create, confirm, or release a temporary hold with exactly-once state transitions. | VUC-017 | VAC-063, VAC-065, VAC-066 / TS-063, TS-065, TS-066 | 8 | `MVP-011`, `DB-OPEN-002`, `API-OPEN-007`, `VG-018` | Future-only |
| PBS-040 | EPIC-008 | Won't (MVP) | As the system, an expired hold releases availability exactly once and cannot create a booking. | VUC-017 | VAC-064 / TS-064 | 5 | `MVP-011`, `BR-AC-009`, `VAL-OPEN-003` | Future-only |
| PBS-041 | EPIC-010 | Won't (MVP) | As the system, overlapping segment claims are uniquely enforced under the approved segment model. | VUC-009 | VAC-034..VAC-036 / TS-034..TS-036 | 8 | `BR-JS-003`, `REQ-008`, `REQ-013`, `VG-006` | Future-only |
| PBS-042 | EPIC-010 | Won't (MVP) | As a passenger, I receive an approved ticket artifact/reference under the approved seat-assignment rule. | VUC-003, VUC-004, VUC-007 | VAC-009, VAC-013, VAC-025 / TS-009, TS-013, TS-025 | 5 | `REQ-010`, `BR-SA-010`, `BR-SA-011`, `VAL-OPEN-007` | Future-only |
| PBS-043 | EPIC-009 | Won't (MVP) | As a passenger, I can request cancellation/refund/waitlist only after those policies are explicitly approved. | VUC-010 | No positive MVP criteria; negative VAC-037..VAC-039 apply to MVP guards | 8 | `MVP-002`, `API-OPEN-006`, `DB-OPEN-002`, `VG-019` | Future-only |

**Post-MVP/future provisional total**: 34 story points

---

## 4. Definition of Ready

A story may enter a sprint only when all applicable conditions are met:

1. The story is linked to at least one `VUC` and one `VAC`/`TS` pair, or explicitly marked documentation-only.
2. Every blocking decision ID in the story row is approved and recorded in `docs/requirements/OPEN_QUESTIONS.md`.
3. The linked acceptance criteria are no longer `Blocked`; `Conditional` criteria require approved fixtures and expected values.
4. API status codes/error contracts are reconciled where the story touches HTTP behavior (`VG-029`).
5. Database shape/invariants are approved where the story touches inventory, booking, payment, idempotency, or audit state.
6. Predecessor stories or approved stand-ins are complete.
7. Story points are accepted as relative estimates; no hour estimate is required.

---

## 5. Definition of Done

A story is done only when:

1. Every linked `VAC` has evidence against its `TS`.
2. Negative and boundary scenarios are executed, including no-state-change assertions where applicable.
3. Authorization and ownership checks are verified before business logic where applicable.
4. Safe error responses contain no secrets, stack traces, raw provider payloads, or unnecessary PII.
5. Critical booking/payment paths preserve inventory and state invariants.
6. Documentation and traceability are updated with the final decision/date and any approved exception.
7. No future-only capability is exposed as MVP functionality.

---

## 6. Priority Order for Refinement

Refinement should follow dependency order, not ticket number alone:

1. Baseline and scaffold gates: `VG-001`, Stage 4 approval, PBS-033.
2. Access foundation: PBS-001, PBS-002, PBS-003, PBS-004, PBS-005.
3. Search and journey foundation: PBS-006, PBS-007, PBS-008, PBS-009.
4. Booking integrity: PBS-010, PBS-011, PBS-012, PBS-013, PBS-014, PBS-015.
5. Payment consistency: PBS-016, PBS-017, PBS-018, PBS-021, PBS-022, PBS-025, PBS-019, PBS-020, PBS-023, PBS-024.
6. Notifications and governance: PBS-026, PBS-027, PBS-028, PBS-029, PBS-030, PBS-031, PBS-032.
7. Hardening and release: PBS-034, PBS-035, PBS-036, PBS-037, PBS-038.
8. Future lanes: PBS-039..PBS-043 only after scope approval.

---

## 7. Missing Estimates, Dependencies, and Open Decisions

### 7.1 Missing estimates

- No calendar duration is estimated.
- No task-level hours are estimated.
- No velocity or capacity-based sprint commitment is provided.
- Post-MVP/future story points are provisional and may change after scope decisions.
- Performance/rate-limit work (PBS-036) has no measurable threshold until `REQ-020` is approved.

### 7.2 Missing dependencies

- UI/UX task dependencies are missing because no UI/UX document exists (`VG-002`).
- Exact Operator/Admin action dependencies are missing (`REQ-006`).
- Provider credential/environment dependencies are missing (`API-OPEN-002`, `REQ-003`).
- Email provider and template dependencies are missing (`REQ-011`, `ADR-ARCH-006`).
- Audit storage/retention dependencies are missing (`REQ-017`, `VAL-OPEN-010`).

### 7.3 Critical open decisions

`VG-001`, `VG-002`, `VG-005`, `VG-006`, `VG-007`, `VG-008`, `VG-009`, `VG-010`, `VG-011`, `VG-012`, `VG-014`, `VG-018`, `VG-019`, `VG-020`, `VG-022`..`VG-024`, `VG-029`..`VG-034`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-008`, `REQ-010`..`REQ-014`, `REQ-017`, `REQ-018`, `REQ-020`, `API-OPEN-002`..`005`, `API-OPEN-008`, `DB-OPEN-002`..`004`, `VAL-OPEN-001`..`010`, and `PLAN-OPEN-001`..`006`.

---

## 8. Approval Request

Owner approval is requested for:

1. Story decomposition and unique IDs.
2. MoSCoW priorities.
3. Relative story-point estimates.
4. Definition of Ready and Definition of Done.
5. Dependency order and blocked-story gates.
6. Separation of MVP, post-MVP, and future backlog items.

This backlog is a candidate baseline until `VG-001` and `PLAN-OPEN-001..006` are resolved.
