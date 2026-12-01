# Delivery Roadmap

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for owner approval
- **Author role**: Senior Technical Product Manager / Engineering Manager
- **Last updated**: 2026-12-01
- **Purpose**: Define dependency-based delivery milestones, measurable completion criteria, critical-path gates, and MVP/post-MVP/future lanes.
- **Companion documents**: `docs/11-planning/EPICS.md`, `docs/11-planning/PRODUCT-BACKLOG.md`, `docs/11-planning/TASK-BREAKDOWN.md`, `docs/11-planning/SPRINT-PLAN.md`
- **Scope**: Planning documentation only. No code, commands, migrations, or task execution is included.

---

## 1. Roadmap Authority

This roadmap is a **proposed delivery sequence**, not an approved schedule. It is derived from the confirmed item-level MVP scope, accepted architecture directions, draft validation artifacts, and the planning candidate set in `docs/11-planning/`.

No team size, daily availability, sprint length, velocity, start date, end date, or calendar duration is invented. `PLAN-OPEN-001` remains open. Milestones are reached by evidence and approval, not by elapsed time.

No roadmap stage has been transitioned by this planning work. Stage approvals in `ROADMAP.md` remain pending unless separately and explicitly granted by the owner.

---

## 2. Delivery Lanes

| Lane | Epics | Stories | Provisional points | Sprint/milestone linkage | Status |
|---|---|---|---:|---|---|
| MVP | EPIC-001..EPIC-007 | PBS-001..PBS-038 | 190 | SPR-001..SPR-006; MS-002..MS-007 | Candidate; blocked/conditional stories gated |
| Post-MVP | EPIC-008 | PBS-039..PBS-040 | 13 | No MVP sprint; milestone after MS-007 only | Future-only; scope change required |
| Future | EPIC-009 | PBS-043 | 8 | No MVP sprint; milestone after MS-007 only | Excluded from MVP |
| Future | EPIC-010 | PBS-041..PBS-042 | 13 | No MVP sprint; milestone after MS-007 only | Future-only; decisions required |

**Total provisional backlog**: 224 points  
**MVP candidate points**: 190  
**Post-MVP/future provisional points**: 34

Future stories are traceability placeholders. They must not be used to absorb unused MVP capacity.

---

## 3. Milestone Index

| Milestone ID | Name | Linked sprint | Points | Nature |
|---|---|---|---:|---|
| MS-001 | Planning Baseline Accepted | SPR-000 | 0 | Mandatory approval gate |
| MS-002 | Platform and Access Foundation Ready | SPR-001 | 24 | Candidate |
| MS-003 | Search and Journey Foundation Ready | SPR-002 | 23 | Candidate |
| MS-004 | Booking Integrity Proven | SPR-003 | 39 | Candidate; critical path |
| MS-005 | Payment Integrity Proven | SPR-004 | 37 | Candidate; critical path |
| MS-006 | MVP Functional Baseline Complete | SPR-005 | 36 | Candidate |
| MS-007 | Hardening and Release Candidate Accepted | SPR-006 | 31 | Candidate; final MVP gate |

**MVP total across MS-002..MS-007**: 190 points  
**Calendar timing**: not estimated

---

## 4. Milestone Details

### MS-001 — Planning Baseline Accepted

- **Goal**: Establish an approved, traceable planning baseline before feature execution.
- **Linked sprint**: SPR-000.
- **Deliverables**:
  - `docs/11-planning/EPICS.md`
  - `docs/11-planning/PRODUCT-BACKLOG.md`
  - `docs/11-planning/TASK-BREAKDOWN.md`
  - `docs/11-planning/SPRINT-PLAN.md`
  - `docs/11-planning/DELIVERY-ROADMAP.md`
  - `PLAN-OPEN-001`..`006` recorded in `docs/requirements/OPEN_QUESTIONS.md`
- **Measurable completion criteria**:
  1. All five planning documents are owner-approved or explicitly marked with approved exceptions.
  2. Unique ID checks pass for `EPIC-*`, `PBS-*`, `TASK-*`, `SUB-*`, `SPR-*`, and `MS-*`.
  3. Every MVP story links to at least one `VUC` and one `VAC`/`TS` pair, or is explicitly documentation-only.
  4. `VG-001` and `PLAN-OPEN-001`..`006` are resolved or accepted as explicit release exceptions.
  5. `VG-002` UI deferral is approved if no UI/UX source is created.
  6. No application code, package installation, schema, migration, index, endpoint, or database operation has been produced.
- **Blocking relationships**: Blocks MS-002 and all `TASK-*` execution.
- **Failure condition**: Planning remains a draft candidate; no sprint is committed.

---

### MS-002 — Platform and Access Foundation Ready

- **Goal**: Provide the approved runtime baseline, safe error contract, and server-controlled identity/role foundation.
- **Linked sprint**: SPR-001.
- **Stories**: PBS-033, PBS-035, PBS-001, PBS-002, PBS-003, PBS-031.
- **Measurable completion criteria**:
  1. 100% of linked platform/account VAC scenarios have evidence records.
  2. Platform smoke checklist passes for the approved client/server split.
  3. Secrets/environment review records no committed secret or client-side privileged exposure.
  4. Zero tested flows accept a client-supplied role or privilege field.
  5. Invalid role values and self-elevation attempts are rejected server-side.
  6. Unexpected failures return generic messages with correlation IDs and no internal detail.
  7. Stage 4 scaffold approval is recorded before feature implementation.
- **Blocking relationships**: Blocks MS-003 protected-action and search work.
- **Critical tasks**: `TASK-002`..`TASK-008`, `TASK-112`..`TASK-115`, `TASK-119`..`TASK-122`.
- **Open gates**: `REQ-004`, `REQ-014`, `REQ-015`, `DB-OPEN-003`, `DB-OPEN-004`, `VG-002`, `VG-029`, `VG-032`.

---

### MS-003 — Search and Journey Foundation Ready

- **Goal**: Enable protected search, safe validation, advisory availability, and journey selection.
- **Linked sprint**: SPR-002.
- **Stories**: PBS-004, PBS-006, PBS-007, PBS-008, PBS-009.
- **Measurable completion criteria**:
  1. 100% of linked search/authorization/journey VAC scenarios have evidence records.
  2. Unauthenticated and wrong-role protected requests are denied before business mutation.
  3. Search availability is explicitly advisory and never reserves capacity.
  4. Invalid fields, unsupported filters, and no-result searches produce safe responses.
  5. Invalid origin/destination, direction, or journey associations are rejected.
  6. No seat class and no per-person limit are preserved in all tested selection paths.
  7. Inventory unit and segment model are approved and dated.
- **Blocking relationships**: Blocks MS-004 booking work.
- **Critical tasks**: `TASK-012`..`TASK-014`, `TASK-020`..`TASK-029`.
- **Open gates**: `REQ-001`, `REQ-006`, `REQ-007`, `REQ-008`, `REQ-010`, `REQ-018`, `VAL-OPEN-003`, `VG-006`, `API-OPEN-009`.

---

### MS-004 — Booking Integrity Proven

- **Goal**: Prove seat allocation correctness under valid, duplicate, stale, insufficient, and concurrent conditions.
- **Linked sprint**: SPR-003.
- **Stories**: PBS-010, PBS-011, PBS-012, PBS-013, PBS-014, PBS-015.
- **Measurable completion criteria**:
  1. 100% of linked booking/concurrency/idempotency VAC scenarios have evidence records.
  2. Zero duplicate bookings in duplicate-submission scenarios.
  3. Zero double-decrements of inventory in retry/replay scenarios.
  4. Zero capacity overflow in concurrency scenarios.
  5. Zero partial booking/inventory state in rejected or rolled-back scenarios.
  6. Booking-time revalidation blocks stale availability from overbooking.
  7. No waitlist, hold, or queue is created by sold-out or insufficient-availability requests.
  8. Bounded retry behavior and exhausted-conflict responses follow approved policy.
- **Blocking relationships**: Blocks MS-005 payment work.
- **Critical tasks**: `TASK-031`..`TASK-051`, `SUB-001`..`SUB-003`.
- **Hard blockers**: `TASK-034`, `TASK-045`, `TASK-049`.
- **Open gates**: `REQ-008`, `REQ-010`, `REQ-012`, `REQ-013`, `REQ-016`, `VG-022`..`VG-024`, `VAL-OPEN-005`, `VAL-OPEN-006`, `DB-OPEN-004`.

---

### MS-005 — Payment Integrity Proven

- **Goal**: Establish amount integrity, verified checkout callbacks, replay safety, and non-authoritative browser returns.
- **Linked sprint**: SPR-004.
- **Stories**: PBS-016, PBS-017, PBS-021, PBS-022, PBS-023, PBS-024, PBS-025.
- **Measurable completion criteria**:
  1. 100% of linked amount/checkout/callback/provider VAC scenarios have evidence records.
  2. Zero client-controlled amount or currency values are accepted.
  3. Zero payment or booking transitions occur before callback authenticity is verified.
  4. Zero duplicate provider events produce a second payment or booking effect.
  5. `risk_level = 1` callbacks produce no automatic confirmation.
  6. Browser success/fail/cancel returns produce zero local confirmations.
  7. Provider outage produces a safe error with zero corrupted booking/payment state.
  8. SSLCommerz-specific evidence exists only if `REQ-003`, `REQ-012`, and `ADR-ARCH-005` are approved.
- **Blocking relationships**: Blocks MS-006 successful/failed/terminal outcome work.
- **Critical tasks**: `TASK-055`..`TASK-061`, `TASK-072`..`TASK-088`, `SUB-004`..`SUB-006`.
- **Hard blockers**: `TASK-055`, `TASK-072`, `TASK-085`.
- **Open gates**: `REQ-003`, `REQ-012`, `REQ-013`, `ADR-ARCH-005`, `API-OPEN-002`..`005`, `API-OPEN-008`, `VAL-OPEN-006`, `VAL-OPEN-008`.

---

### MS-006 — MVP Functional Baseline Complete

- **Goal**: Complete terminal payment outcomes, owner-safe reads, email isolation, and MVP scope guards.
- **Linked sprint**: SPR-005.
- **Stories**: PBS-018, PBS-019, PBS-020, PBS-005, PBS-026, PBS-027, PBS-038.
- **Measurable completion criteria**:
  1. 100% of linked outcome/ownership/email/scope-guard VAC scenarios have evidence records.
  2. Zero bookings are confirmed without an approved successful payment outcome.
  3. Failed, timed-out, and cancelled attempts each follow an approved terminal rule.
  4. Zero stale events revive terminal payment attempts.
  5. Zero cross-owner booking/payment reads succeed for passenger callers.
  6. Email provider failure changes zero booking/payment fields.
  7. Zero cancellation, refund, waitlist, or hold actions are exposed.
- **Blocking relationships**: Blocks MS-007 rollback, NFR, and release evidence.
- **Critical tasks**: `TASK-062`..`TASK-071`, `TASK-093`..`TASK-095`, `TASK-127`..`TASK-128`.
- **Hard blocker**: `TASK-062`.
- **Open gates**: `REQ-011`, `REQ-012`, `REQ-017`, `VAL-OPEN-008`, `ADR-ARCH-006`, `VG-018`, `VG-019`.

---

### MS-007 — Hardening and Release Candidate Accepted

- **Goal**: Complete governance, rollback evidence, NFR evidence, and traceable release sign-off.
- **Linked sprint**: SPR-006.
- **Stories**: PBS-028, PBS-029, PBS-030, PBS-032, PBS-034, PBS-036, PBS-037.
- **Measurable completion criteria**:
  1. 100% of accepted MVP stories have linked VAC/TS evidence or approved documentation-only evidence.
  2. Zero unresolved `Must` story gates remain.
  3. Operator and Admin action sets match the approved capability matrix.
  4. Admin views expose zero message bodies, credentials, raw provider payloads, or unnecessary PII.
  5. Audit write failure follows the approved fail-open/fail-closed policy.
  6. Failed critical transactions leave zero partial booking, payment, inventory, or email-event state.
  7. NFR evidence is captured against approved `REQ-020` targets, or PBS-036 is an approved exception.
  8. Release traceability links requirement → story → VAC → TS → decision for all accepted MVP stories.
  9. All exceptions are recorded with decision ID, date, and approver.
  10. Zero future-only stories are exposed as MVP functionality.
- **Blocking relationships**: No further MVP milestone. Deployment remains a separate approval gate.
- **Critical tasks**: `TASK-116`..`TASK-126`.
- **Open gates**: `REQ-005`, `REQ-006`, `REQ-017`, `REQ-020`, `VAL-OPEN-010`, `VG-028`, `VG-029`, `VG-032`, `PLAN-OPEN-006`.

---

## 5. Dependency Order

```text
MS-001 Planning approval
  └─ MS-002 Platform + access foundation
       └─ MS-003 Protected actions + search/journey
            └─ MS-004 Booking integrity
                 └─ MS-005 Payment integrity
                      └─ MS-006 Functional baseline
                           └─ MS-007 Hardening + release candidate

Post-MVP / future lanes begin only after MS-007 and explicit scope approval.
```

This is a dependency order, not a calendar forecast. Work may overlap only when gates are approved and no critical-path task is blocked.

---

## 6. Critical Path

The technical critical path is:

1. `TASK-112`..`TASK-115` — platform baseline.
2. `TASK-002`..`TASK-008` — identity and server-controlled roles.
3. `TASK-020`..`TASK-029` — search, inventory authority, and journey validation.
4. `TASK-031`..`TASK-051` — booking atomicity, idempotency, and concurrency.
5. `TASK-055`..`TASK-088` — amount integrity, checkout, callback verification, and provider adapter.
6. `TASK-062`..`TASK-071` — terminal payment outcomes.
7. `TASK-116`..`TASK-126` — rollback safety, safe errors, NFR evidence, and release traceability.

The highest-risk single blockers are `TASK-034`, `TASK-045`, `TASK-049`, `TASK-055`, `TASK-062`, `TASK-072`, and `TASK-085`. If any is blocked, downstream milestones cannot be declared complete.

---

## 7. Technical Risk Gates

| Risk ID | Milestone impact | Gate before completion |
|---|---|---|
| TR-001 | MS-003, MS-004 | Resolve `REQ-008`, `VG-005`, `VG-024`. |
| TR-002 | MS-004, MS-005, MS-006 | Approve `REQ-012` lifecycle table. |
| TR-003 | MS-004, MS-005 | Approve `REQ-013` idempotency contract. |
| TR-004 | MS-005 | Update/approve `ADR-ARCH-005`; resolve `REQ-003`. |
| TR-005 | MS-005 | Resolve `API-OPEN-005`; never auto-confirm high-risk callbacks. |
| TR-006 | MS-003, MS-004 | Choose one authoritative capacity field (`VG-024`). |
| TR-007 | MS-003, MS-004 | Resolve segment reuse vs full-schedule consumption (`VG-006`). |
| TR-008 | MS-002, MS-007 | Reconcile API status codes/error contracts (`VG-029`, `VG-032`). |
| TR-009 | MS-006, MS-007 | Resolve email events/provider (`REQ-011`, `ADR-ARCH-006`). |
| TR-010 | All frontend work | Resolve UI/UX source or approve deferral (`VG-002`). |
| TR-011 | All milestones | Resolve capacity inputs (`PLAN-OPEN-001`). |
| TR-012 | MS-006, MS-007 | Keep hold/cancellation/refund/waitlist unavailable (`VG-018`, `VG-019`). |

Full task-level risk detail remains in `docs/11-planning/TASK-BREAKDOWN.md`.

---

## 8. Post-MVP and Future Gates

| Lane | Items | Required gate before any implementation |
|---|---|---|
| Post-MVP holds | EPIC-008, PBS-039..PBS-040 | Scope change approval; `MVP-011` superseded; `DB-OPEN-002`, `API-OPEN-007`, `ADR-ARCH-009`, `VG-018` resolved. |
| Future cancellation/refund/waitlist | EPIC-009, PBS-043 | Scope change approval; `MVP-002` superseded; `API-OPEN-006`, `DB-OPEN-002`, `VG-019` resolved. |
| Future segment/seat assignment | EPIC-010, PBS-041..PBS-042 | `REQ-008`, `REQ-010`, `VG-006`, `VAL-OPEN-007` resolved and ticket/seat artifact format approved. |

No post-MVP or future item has an approved positive acceptance baseline in this roadmap.

---

## 9. Missing Estimates, Dependencies, and Open Decisions

### 9.1 Missing estimates

- No calendar duration, start date, or end date is estimated.
- No team size, daily availability, or velocity is assumed.
- No task-level hours are estimated.
- Post-MVP/future points are provisional only.

### 9.2 Missing dependencies

- Approved baseline and planning approval (`VG-001`, `PLAN-OPEN-002`).
- Capacity inputs (`PLAN-OPEN-001`).
- UI/UX source or deferral (`VG-002`).
- Payment provider strategy and callback policy (`REQ-003`, `ADR-ARCH-005`, `API-OPEN-002`..`005`, `API-OPEN-008`).
- Inventory, lifecycle, idempotency, retry, and capacity authority (`REQ-008`, `REQ-012`, `REQ-013`, `VG-022`..`VG-024`).
- Email events/provider and audit policy (`REQ-011`, `REQ-017`, `ADR-ARCH-006`, `VAL-OPEN-010`).
- NFR targets (`REQ-020`, `VG-028`).

### 9.3 Critical open decisions

`PLAN-OPEN-001`..`006`, `VG-001`, `VG-002`, `VG-005`, `VG-006`, `VG-018`, `VG-019`, `VG-022`..`VG-024`, `VG-028`..`VG-032`, `REQ-003`..`REQ-014`, `REQ-017`, `REQ-018`, `REQ-020`, `API-OPEN-002`..`005`, `API-OPEN-008`, `DB-OPEN-002`..`004`, `VAL-OPEN-003`..`010`, `ADR-ARCH-005`, `ADR-ARCH-006`, and `ADR-ARCH-009`.

---

## 10. Approval Request

Owner approval is requested for:

1. The milestone sequence and measurable completion criteria.
2. The MVP/post-MVP/future lane separation.
3. The critical path and risk gates.
4. The rule that no milestone is calendar-committed until `PLAN-OPEN-001` is resolved.
5. The rule that deployment is a separate approval gate after MS-007.
6. The planning gaps recorded as `PLAN-OPEN-001`..`006`.

Until approved, this roadmap is a candidate delivery baseline, not an approved schedule.
