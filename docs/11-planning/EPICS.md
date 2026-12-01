# Epics

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for owner approval
- **Author role**: Senior Technical Product Manager / Engineering Manager
- **Last updated**: 2026-12-01
- **Purpose**: Group MVP capabilities into logical epics and trace each epic to requirements, use cases, acceptance criteria, and backlog stories.
- **Companion documents**: `docs/11-planning/PRODUCT-BACKLOG.md`, `docs/11-planning/TASK-BREAKDOWN.md`, `docs/11-planning/SPRINT-PLAN.md`, `docs/11-planning/DELIVERY-ROADMAP.md`
- **Scope**: Planning documentation only. No application code, commands, migrations, or execution are defined or performed.

---

## 1. Planning Authority

The request refers to approved documentation. No reviewed document carries document-level approval, and `docs/10-validation/USE-CASE-VALIDATION.md` records this as `VG-001`. This plan therefore uses the following authority order:

1. Confirmed item-level MVP scope in `AGENTS.md` and `docs/requirements/OPEN_QUESTIONS.md` (`MVP-001..MVP-012`).
2. Accepted architecture directions in `ADR-ARCH-001..004`, `ADR-ARCH-007`, `ADR-ARCH-008`.
3. Draft validation outputs in `docs/10-validation/ACCEPTANCE-CRITERIA.md` and `docs/10-validation/REQUIREMENT-TRACEABILITY.md` as candidate, not approved, test baselines.
4. Open decisions in `REQ-*`, `API-OPEN-*`, `DB-OPEN-*`, `VAL-OPEN-*`, and `VG-*` as execution gates.

No railway policy, fare, route, timetable, station code, team size, daily availability, or calendar commitment is invented.

### 1.1 MoSCoW convention

| Label | Meaning in this plan |
|---|---|
| `Must` | Confirmed MVP capability or mandatory integrity/security control. Blocked items remain `Must` but cannot start until their gate is cleared. |
| `Should` | Important for a professional MVP demo/operability but dependent on unresolved capability or scope decisions. |
| `Could` | Valuable enhancement that can be deferred without invalidating the MVP flow. |
| `Won't (MVP)` | Explicitly excluded from MVP or deferred until a scope change is approved. |

### 1.2 Epic point totals

Story points are relative complexity estimates. They are not hours, duration, or capacity commitments. Blocked stories carry provisional points and must be re-estimated if their decisions change scope materially.

---

## 2. Epic Index

| Epic ID | Title | Tier | MoSCoW | Stories | Points | Status |
|---|---|---|---|---:|---:|---|
| EPIC-001 | Secure Accounts and Role-Based Access | MVP | Must | PBS-001..PBS-005 | 21 | Blocked/conditional |
| EPIC-002 | Train, Schedule, and Search Experience | MVP | Must | PBS-006..PBS-009 | 13 | Conditional |
| EPIC-003 | Seat Availability, Booking, and Concurrency Integrity | MVP | Must | PBS-010..PBS-015 | 44 | Conditional |
| EPIC-004 | Payment Checkout, Verification, and Consistency | MVP | Must | PBS-016..PBS-025 | 55 | Blocked/conditional |
| EPIC-005 | Email Notifications and Operational Visibility | MVP | Must/Should | PBS-026..PBS-028 | 15 | Blocked |
| EPIC-006 | Operator and Admin Governance | MVP | Must/Should | PBS-029..PBS-032 | 18 | Blocked |
| EPIC-007 | Platform, Scope Guards, and Release Readiness | MVP | Must/Should | PBS-033..PBS-038 | 24 | Conditional |
| EPIC-008 | Temporary Holds and Expiry | Post-MVP | Won't (MVP) | PBS-039..PBS-040 | 13 | Deferred; scope change required |
| EPIC-009 | Cancellation, Refund, and Waitlist | Future | Won't (MVP) | PBS-043 | 8 | Excluded from MVP |
| EPIC-010 | Segment-Aware Claims and Physical Seat Assignment | Future | Won't (MVP) | PBS-041..PBS-042 | 13 | Deferred; decisions required |

**MVP story-point total**: 190  
**Post-MVP/future provisional total**: 34  
**Total provisional backlog**: 224

---

## 3. MVP Epics

### EPIC-001 — Secure Accounts and Role-Based Access

- **Tier**: MVP
- **MoSCoW**: Must
- **Goal**: Establish authenticated passenger access, server-controlled roles, safe session termination, role checks, and ownership-safe reads.
- **Stories**: PBS-001, PBS-002, PBS-003, PBS-004, PBS-005
- **Requirements**: `MVP-001`, `MVP-005`, `FR-A-001..FR-A-006`, `FR-O-003`, `NFR-005`, `VAL-001`, `VAL-004`, `SEC-001`, `SEC-002`, `SEC-004`, `ERR-002`, `ERR-003`
- **Use cases**: VUC-001, VUC-006, VUC-015
- **Acceptance criteria**: VAC-001..VAC-005, VAC-022..VAC-024, VAC-056..VAC-059
- **Test scenarios**: TS-001..TS-005, TS-022..TS-024, TS-056..TS-059
- **Dependencies / blockers**:
  - `REQ-004` — account lifecycle flows.
  - `REQ-014` — authentication method, cookies, CORS, CSRF.
  - `REQ-006`, `VAL-OPEN-003` — exact protected-action list and staff scope.
  - `REQ-013` — idempotency contract affects retry-safe protected mutations.
- **Delivery note**: Role values are confirmed, but role capabilities are not. Implement only server-controlled role assignment and confirmed access boundaries until `REQ-006` is approved.

### EPIC-002 — Train, Schedule, and Search Experience

- **Tier**: MVP
- **MoSCoW**: Must
- **Goal**: Let users find schedules and see advisory availability while rejecting invalid or out-of-scope search criteria.
- **Stories**: PBS-006, PBS-007, PBS-008, PBS-009
- **Requirements**: `MVP-001`, `MVP-003`, `FR-S-001..FR-S-005`, `BR-RT-001..BR-RT-008`, `BR-JS-001..BR-JS-005`, `BR-SA-003`, `VAL-007`, `NFR-001`
- **Use cases**: VUC-002, VUC-003, VUC-009
- **Acceptance criteria**: VAC-005..VAC-009, VAC-032, VAC-033
- **Test scenarios**: TS-005..TS-009, TS-032, TS-033
- **Dependencies / blockers**:
  - `REQ-001` — search inputs, filters, result fields.
  - `REQ-007` — schedule/station data source.
  - `REQ-008` — inventory unit.
  - `REQ-018` — timezone, service date, cutoff rules.
  - `VG-006` — segment reuse versus full-schedule consumption.
- **Delivery note**: Search availability is advisory. Any booking-time revalidation belongs to EPIC-003.

### EPIC-003 — Seat Availability, Booking, and Concurrency Integrity

- **Tier**: MVP
- **MoSCoW**: Must
- **Goal**: Create bookings safely, prevent overbooking under concurrency, preserve invariants, and suppress duplicate submissions.
- **Stories**: PBS-010, PBS-011, PBS-012, PBS-013, PBS-014, PBS-015
- **Requirements**: `MVP-002`, `MVP-003`, `MVP-004`, `MVP-009`, `FR-B-001..FR-B-008`, `NFR-003`, `NFR-004`, `NFR-012`, `VAL-002`, `VAL-003`, `BR-SA-001..BR-SA-009`, `BR-CB-001..BR-CB-005`, `BR-AC-001..BR-AC-004`, `INV-001..INV-004`, `INV-007..INV-009`
- **Use cases**: VUC-003, VUC-004, VUC-008, VUC-010, VUC-011
- **Acceptance criteria**: VAC-009..VAC-017, VAC-028..VAC-031, VAC-039, VAC-041..VAC-043
- **Test scenarios**: TS-009..TS-017, TS-028..TS-031, TS-039, TS-041..TS-043
- **Dependencies / blockers**:
  - `REQ-008` — authoritative inventory unit.
  - `REQ-010` — passenger/booking fields.
  - `REQ-012` — booking lifecycle states and transitions.
  - `REQ-013` — idempotency key, scope, hash, replay, retention.
  - `VG-022` — booking-time revalidation confirmation.
  - `VG-023` — retry count and exhausted-conflict status.
  - `VG-024` — authoritative capacity field.
- **Delivery note**: This epic is the technical critical path. No booking or payment implementation should proceed until the inventory unit, lifecycle, and idempotency gates are approved.

### EPIC-004 — Payment Checkout, Verification, and Consistency

- **Tier**: MVP
- **MoSCoW**: Must
- **Goal**: Collect payment against a booking, record outcomes, verify callbacks, prevent duplicate effects, and never confirm a booking without an approved successful payment outcome.
- **Stories**: PBS-016, PBS-017, PBS-018, PBS-019, PBS-020, PBS-021, PBS-022, PBS-023, PBS-024, PBS-025
- **Requirements**: `MVP-001`, `MVP-012`, `FR-P-001..FR-P-005`, `NFR-002`, `NFR-006`, `VAL-006`, `SEC-005`, `SEC-006`, `ERR-005`, `ERR-006`, `ERR-008`, `REL-003`, `BR-PAY-001..BR-PAY-008`, `BR-BL-003..BR-BL-004`, `BR-AC-005..BR-AC-006`, `INV-005..INV-006`
- **Use cases**: VUC-005, VUC-012, VUC-018, VUC-019
- **Acceptance criteria**: VAC-018..VAC-021, VAC-044..VAC-049, VAC-067..VAC-071
- **Test scenarios**: TS-018..TS-021, TS-044..TS-049, TS-067..TS-071
- **Dependencies / blockers**:
  - `REQ-003` — mock versus real provider.
  - `REQ-012` — failure, timeout, cancel, and paid-but-unbooked rules.
  - `REQ-013` — duplicate callback/idempotency contract.
  - `ADR-ARCH-005` — payment strategy ADR is still Proposed.
  - `API-OPEN-002..005` — callback URLs, product fields, verification algorithm, risk policy.
  - `API-OPEN-008` — amount/currency calculation.
  - `VAL-OPEN-008` — recovery when payment succeeds but booking cannot confirm.
- **Delivery note**: Browser success/fail/cancel redirects are non-authoritative. SSLCommerz must not be implemented until `REQ-003`, `REQ-012`, and `ADR-ARCH-005` are updated and approved.

### EPIC-005 — Email Notifications and Operational Visibility

- **Tier**: MVP
- **MoSCoW**: Must for integration; Should for admin visibility
- **Goal**: Attempt approved email events, isolate delivery failures from booking/payment state, and expose minimized email event metadata to admin only.
- **Stories**: PBS-026, PBS-027, PBS-028
- **Requirements**: `MVP-006`, `FR-E-001..FR-E-003`, `NFR-006`, `NFR-010`, `ERR-007`, `BR-EDGE-009`, `INV-010`
- **Use cases**: VUC-007, VUC-014
- **Acceptance criteria**: VAC-025..VAC-027, VAC-055, VAC-061
- **Test scenarios**: TS-025..TS-027, TS-055, TS-061
- **Dependencies / blockers**:
  - `REQ-011` — email event list, templates, recipient source.
  - `REQ-017` — audit/event retention.
  - `ADR-ARCH-006` — email integration remains Proposed.
- **Delivery note**: Email is confirmed in scope, but the exact events are not. Implement the integration seam and failure isolation first; event triggers wait for `REQ-011`.

### EPIC-006 — Operator and Admin Governance

- **Tier**: MVP
- **MoSCoW**: Must for role boundaries; Should for detailed capabilities
- **Goal**: Provide role-appropriate operational and administrative actions without allowing privilege escalation or unauthorized state changes.
- **Stories**: PBS-029, PBS-030, PBS-031, PBS-032
- **Requirements**: `MVP-005`, `FR-A-002`, `FR-A-005`, `FR-O-001..FR-O-003`, `VAL-004`, `SEC-001`, `ERR-003`, `NFR-005`
- **Use cases**: VUC-013, VUC-014, VUC-015
- **Acceptance criteria**: VAC-050..VAC-055
- **Test scenarios**: TS-050..TS-055
- **Dependencies / blockers**:
  - `REQ-005` — Operator/Admin provisioning.
  - `REQ-006` — role capability matrix.
  - `REQ-017` — audit event list.
  - `VAL-OPEN-010` — audit failure policy.
- **Delivery note**: Role enum and self-elevation guards can proceed independently; operational/admin capability surfaces remain blocked.

### EPIC-007 — Platform, Scope Guards, and Release Readiness

- **Tier**: MVP
- **MoSCoW**: Must/Should
- **Goal**: Provide the approved Vercel-ready runtime baseline, safe failure behavior, scope guards for excluded capabilities, and release evidence.
- **Stories**: PBS-033, PBS-034, PBS-035, PBS-036, PBS-037, PBS-038
- **Requirements**: `MVP-007`, `MVP-010`, `NFR-004`, `NFR-006`, `NFR-007`, `NFR-008`, `NFR-009`, `NFR-010`, `SEC-003`, `ERR-009`, `REL-001`, `REL-004`, `FR-B-007`
- **Use cases**: VUC-010, VUC-016
- **Acceptance criteria**: VAC-037, VAC-038, VAC-040, VAC-060, VAC-062
- **Test scenarios**: TS-037, TS-038, TS-040, TS-060, TS-062
- **Dependencies / blockers**:
  - Stage 4 scaffold approval.
  - `REQ-020` — performance, browser, accessibility, rate-limit targets.
  - `VG-029` — API spec/OpenAPI status-code reconciliation.
  - `VG-032` — error message/code catalog.
  - `VAL-OPEN-006` — retry/timeout policy.
- **Delivery note**: Platform scaffolding is a prerequisite for every other epic even though it is listed here for planning clarity.

---

## 4. Post-MVP and Future Epics

### EPIC-008 — Temporary Holds and Expiry

- **Tier**: Post-MVP
- **MoSCoW**: Won't (MVP)
- **Stories**: PBS-039, PBS-040
- **Requirements/rules**: `MVP-011`, `BR-HOLD-001..BR-HOLD-006`, `BR-AC-009`, `INV-003`
- **Use cases**: VUC-017
- **Acceptance criteria**: VAC-063..VAC-066
- **Test scenarios**: TS-063..TS-066
- **Blockers**: `DB-OPEN-002`, `API-OPEN-007`, `ADR-ARCH-009`, `VG-018`
- **Decision required**: Confirm a scope change before any hold endpoint, state, counter, or expiry worker is implemented.

### EPIC-009 — Cancellation, Refund, and Waitlist

- **Tier**: Future
- **MoSCoW**: Won't (MVP)
- **Stories**: PBS-043
- **Requirements/rules**: `MVP-002`, `FR-B-007`, `OOS-001..OOS-003`, `BR-CAN-001..BR-CAN-003`, `BR-REF-001..BR-REF-003`, `BR-EDGE-005`
- **Use cases**: VUC-010
- **Acceptance criteria**: MVP negative criteria VAC-037..VAC-039; no future positive criteria approved
- **Test scenarios**: TS-037..TS-039
- **Blockers**: `API-OPEN-006`, `DB-OPEN-002`, `VG-019`
- **Decision required**: Define eligibility, timing, inventory release, audit, communication, and refund rules without inventing official railway policy.

### EPIC-010 — Segment-Aware Claims and Physical Seat Assignment

- **Tier**: Future
- **MoSCoW**: Won't (MVP)
- **Stories**: PBS-041, PBS-042
- **Requirements/rules**: `BR-JS-003`, `BR-SA-010`, `BR-SA-011`, `INV-007`, `UBR-003..UBR-005`
- **Use cases**: VUC-003, VUC-004, VUC-007, VUC-009
- **Acceptance criteria**: VAC-034..VAC-036, plus affected VAC-009/VAC-013/VAC-025
- **Test scenarios**: TS-034..TS-036, plus affected TS-009/TS-013/TS-025
- **Blockers**: `REQ-008`, `REQ-010`, `VG-006`, `VAL-OPEN-007`
- **Decision required**: Approve segment reuse/full-schedule consumption and ticket/seat artifact format.

---

## 5. Epic Dependency Order

```text
VG-001 baseline approval
  └─ Stage 4 scaffold approval
       └─ EPIC-007 platform baseline (PBS-033)
            ├─ EPIC-001 accounts/RBAC ──> EPIC-002 search ──> EPIC-003 booking
            │                                      │
            │                                      └─> EPIC-004 payment
            ├─ EPIC-005 email (event details blocked)
            └─ EPIC-006 governance (capability matrix blocked)

EPIC-008, EPIC-009, EPIC-010 remain outside MVP until scope decisions are approved.
```

The dependency order is logical, not a calendar schedule. Actual sequencing and sprint commitments require owner-confirmed capacity.

---

## 6. Approval Request

Approval is requested for:

1. The epic decomposition and story-to-epic allocation.
2. MoSCoW classification, especially `Should` items that may be deferred.
3. Provisional story-point estimates as relative complexity only.
4. The dependency order and the decision gates on the critical path.
5. Confirmation that EPIC-008..EPIC-010 remain outside MVP.
6. The baseline approval gap `VG-001` and planning gaps `PLAN-OPEN-001..006` in `docs/requirements/OPEN_QUESTIONS.md`.

Until approved, this epic set is a planning baseline candidate, not a committed delivery scope.
