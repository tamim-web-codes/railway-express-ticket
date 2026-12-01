# Task Breakdown

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for owner approval
- **Author role**: Senior Technical Product Manager / Engineering Manager
- **Last updated**: 2026-12-01
- **Purpose**: Break MVP backlog stories into execution-facing frontend, backend, database, integration, and QA tasks while preserving decision gates.
- **Companion documents**: `docs/11-planning/EPICS.md`, `docs/11-planning/PRODUCT-BACKLOG.md`, `docs/11-planning/SPRINT-PLAN.md`, `docs/11-planning/DELIVERY-ROADMAP.md`
- **Scope**: Planning documentation only. No application code, commands, schema creation, migrations, index creation, or task execution is included.

---

## 1. Conventions

### 1.1 Task types

| Type | Meaning |
|---|---|
| `FE` | Frontend/UI behavior or state rendering. |
| `BE` | Backend/API/domain behavior. |
| `DB` | Logical data model, constraint, query, or persistence concern. No physical DDL or database operation is authorized here. |
| `INT` | External integration or provider adapter concern. |
| `QA` | Test design/execution/evidence against `VAC`/`TS`. |
| `DOC` | Planning, evidence, or documentation deliverable. |

### 1.2 Estimation rule

Story points are assigned at story level in `PRODUCT-BACKLOG.md`. Task-level hours/durations are intentionally not estimated. Calendar duration requires actual capacity input (`PLAN-OPEN-001`).

### 1.3 Critical path marker

`CP` marks tasks on the technical critical path. A blocked `CP` task stops dependent delivery until its decision gate is approved.

### 1.4 Gate rule

A task with a gate in **Depends on / gate** must not start merely because its predecessor task is complete. Gate decisions must be approved and recorded in `docs/requirements/OPEN_QUESTIONS.md`.

---

## 2. Task Index by Story

### EPIC-001 — Secure Accounts and Role-Based Access

| Task ID | Story | Type | Execution intent | Depends on / gate | CP |
|---|---|---|---|---|---|
| TASK-001 | PBS-001 | FE | Render approved registration/login states and validation feedback. | PBS-033; UI/UX scope (`VG-002`) | No |
| TASK-002 | PBS-001 | BE | Orchestrate approved account registration/login through the selected auth direction. | TASK-001; `REQ-004`, `REQ-014` | Yes |
| TASK-003 | PBS-001 | DB | Map user identity and default role/server-controlled status to the approved persistence model. | TASK-002; `REQ-004`, `DB-OPEN-003` | Yes |
| TASK-004 | PBS-001 | INT | Connect the selected auth provider/adapter without client-controlled privilege fields. | TASK-002; `REQ-014`, `ADR-ARCH-007` | Yes |
| TASK-005 | PBS-001 | QA | Execute VAC-001..VAC-003 / TS-001..TS-003 with safe credential-failure assertions. | TASK-004 | Yes |
| TASK-006 | PBS-002 | BE | Enforce server-derived role/status and reject or ignore privileged client fields. | TASK-002 | Yes |
| TASK-007 | PBS-002 | DB | Validate persisted role value against the confirmed Passenger/Operator/Admin enum. | TASK-006 | Yes |
| TASK-008 | PBS-002 | QA | Execute VAC-004 / TS-004. | TASK-007 | No |
| TASK-009 | PBS-003 | FE | Provide logout action and post-logout result handling. | TASK-001 | No |
| TASK-010 | PBS-003 | BE | Invalidate the active session/token per approved auth method. | TASK-009; `REQ-004`, `REQ-014` | No |
| TASK-011 | PBS-003 | QA | Execute VAC-003 and VAC-059 / TS-003 and TS-059. | TASK-010 | No |
| TASK-012 | PBS-004 | BE | Enforce authentication before protected business logic on the approved endpoint list. | TASK-006; `REQ-006`, `VAL-OPEN-003` | Yes |
| TASK-013 | PBS-004 | BE | Enforce role checks before business validation or mutation. | TASK-012; `REQ-006` | Yes |
| TASK-014 | PBS-004 | QA | Execute VAC-056 and VAC-057 / TS-056 and TS-057. | TASK-013 | Yes |
| TASK-015 | PBS-005 | FE | Render owner booking/payment status views with minimized sensitive fields. | TASK-012; UI/UX scope (`VG-002`) | No |
| TASK-016 | PBS-005 | BE | Apply owner/staff-scope filtering and return not-found for cross-owner passenger access. | TASK-015; `REQ-006`, `VAL-OPEN-003` | Yes |
| TASK-017 | PBS-005 | DB | Constrain booking/payment reads by owner and approved staff scope. | TASK-016 | Yes |
| TASK-018 | PBS-005 | QA | Execute VAC-022..VAC-024 and VAC-058 / TS-022..TS-024 and TS-058. | TASK-017 | Yes |

### EPIC-002 — Train, Schedule, and Search Experience

| Task ID | Story | Type | Execution intent | Depends on / gate | CP |
|---|---|---|---|---|---|
| TASK-019 | PBS-006 | FE | Render approved search form, result list, and advisory-availability label. | PBS-033; `REQ-001`, `VG-002` | No |
| TASK-020 | PBS-006 | BE | Implement search orchestration using approved required criteria. | TASK-019; `REQ-001` | Yes |
| TASK-021 | PBS-006 | DB | Apply approved query/index design for schedule search. | TASK-020; `REQ-001`, `REQ-007`, `REQ-018` | Yes |
| TASK-022 | PBS-006 | BE | Project advisory availability from the approved inventory authority. | TASK-021; `REQ-008`, `VG-024` | Yes |
| TASK-023 | PBS-006 | QA | Execute VAC-005 and VAC-006 / TS-005 and TS-006. | TASK-022 | Yes |
| TASK-024 | PBS-007 | BE | Validate search fields, formats, date rules, unknown parameters, and limit bounds. | TASK-020; `REQ-001`, `REQ-018`, `API-OPEN-009` | No |
| TASK-025 | PBS-007 | FE | Render validation, no-result, and unsupported-filter states safely. | TASK-024; `VG-002` | No |
| TASK-026 | PBS-007 | QA | Execute VAC-007 and VAC-008 / TS-007 and TS-008. | TASK-025 | No |
| TASK-027 | PBS-008 | BE | Validate origin/destination stops, direction, and journey association. | TASK-020; `REQ-001`, `REQ-007` | Yes |
| TASK-028 | PBS-008 | DB | Represent the approved journey/segment model without assuming segment reuse. | TASK-027; `REQ-008`, `VG-006` | Yes |
| TASK-029 | PBS-008 | QA | Execute VAC-032 and VAC-033 / TS-032 and TS-033. | TASK-028 | Yes |

### EPIC-003 — Seat Availability, Booking, and Concurrency Integrity

| Task ID | Story | Type | Execution intent | Depends on / gate | CP |
|---|---|---|---|---|---|
| TASK-030 | PBS-009 | FE | Capture journey, quantity, and approved passenger/booking fields. | TASK-029; `REQ-010`, `VG-002` | No |
| TASK-031 | PBS-009 | BE | Validate quantity, approved fields, no-seat-class rule, and no-per-person-limit behavior. | TASK-030; `REQ-009`, `REQ-010` | Yes |
| TASK-032 | PBS-009 | DB | Map booking/passenger fields to the approved persistence shape. | TASK-031; `REQ-010`, `VG-031` | Yes |
| TASK-033 | PBS-009 | QA | Execute VAC-009..VAC-012 / TS-009..TS-012. | TASK-032 | Yes |
| TASK-034 | PBS-010 | BE | Create exactly one owned booking and atomically validate/allocate availability. | TASK-033; `REQ-008`, `REQ-012`, `REQ-013`, `VG-024` | Yes |
| TASK-035 | PBS-010 | DB | Apply approved unique/idempotency and inventory constraints for booking creation. | TASK-034; `REQ-013`, `DB-OPEN-004` | Yes |
| TASK-036 | PBS-010 | FE | Handle booking submission, pending state, and safe failure feedback. | TASK-034; `VG-002` | No |
| TASK-037 | PBS-010 | QA | Execute VAC-013 and VAC-014 / TS-013 and TS-014. | TASK-035 | Yes |
| TASK-038 | PBS-011 | BE | Enforce insufficient-availability and sold-out guards without waitlist. | TASK-034 | Yes |
| TASK-039 | PBS-011 | DB | Verify rollback/no-partial-state behavior for rejected allocation. | TASK-038; `REQ-016` | Yes |
| TASK-040 | PBS-011 | FE | Render sold-out and insufficient-availability feedback. | TASK-038; `VG-002` | No |
| TASK-041 | PBS-011 | QA | Execute VAC-015, VAC-016, and VAC-039 / TS-015, TS-016, and TS-039. | TASK-039 | Yes |
| TASK-042 | PBS-012 | BE | Recheck authoritative availability at booking time rather than trusting search results. | TASK-022, TASK-034; `VG-022` | Yes |
| TASK-043 | PBS-012 | BE | Guarantee search availability remains advisory and non-authoritative. | TASK-042 | Yes |
| TASK-044 | PBS-012 | QA | Execute VAC-017 / TS-017. | TASK-043 | Yes |
| TASK-045 | PBS-013 | BE | Define approved idempotency key scope, request hash, replay response, and reuse conflict. | TASK-034; `REQ-013` | Yes |
| TASK-046 | PBS-013 | DB | Enforce unique scoped idempotency record and at-most-one effective booking effect. | TASK-045; `REQ-013` | Yes |
| TASK-047 | PBS-013 | FE | Generate/propagate idempotency key safely across retries. | TASK-045; `REQ-013` | No |
| TASK-048 | PBS-013 | QA | Execute VAC-041..VAC-043 / TS-041..TS-043. | TASK-046 | Yes |
| TASK-049 | PBS-014 | BE | Apply the approved conditional allocation strategy for concurrent booking attempts. | TASK-034, TASK-046; `REQ-008`, `REQ-013`, `ADR-ARCH-003` | Yes |
| TASK-050 | PBS-014 | DB | Verify inventory invariants under serial and concurrent allocation. | TASK-049; `INV-001..INV-004`, `INV-008` | Yes |
| TASK-051 | PBS-014 | QA | Execute VAC-028, VAC-029, and VAC-031 / TS-028, TS-029, and TS-031. | TASK-050 | Yes |
| TASK-052 | PBS-015 | BE | Apply approved bounded retry and exhausted-conflict response. | TASK-049; `VG-023`, `VAL-OPEN-006` | No |
| TASK-053 | PBS-015 | DB | Verify retries do not double-decrement inventory or duplicate booking records. | TASK-052 | No |
| TASK-054 | PBS-015 | QA | Execute VAC-030 / TS-030. | TASK-053 | No |

### EPIC-004 — Payment Checkout, Verification, and Consistency

| Task ID | Story | Type | Execution intent | Depends on / gate | CP |
|---|---|---|---|---|---|
| TASK-055 | PBS-016 | BE | Derive booking total and currency server-side from approved fixture/pricing data. | TASK-034; `API-OPEN-008` | Yes |
| TASK-056 | PBS-016 | DB | Store immutable server-derived amount/currency and reject client overrides. | TASK-055; `VG-031` | Yes |
| TASK-057 | PBS-016 | QA | Execute VAC-070 and VAC-071 / TS-070 and TS-071. | TASK-056 | Yes |
| TASK-058 | PBS-017 | FE | Render checkout initiation and return-status handling. | TASK-055; `REQ-003`, `VG-002` | No |
| TASK-059 | PBS-017 | BE | Create payment attempt and associate it with the booking. | TASK-058; `REQ-012` | Yes |
| TASK-060 | PBS-017 | INT | Define provider-neutral checkout adapter for the approved mock/provider strategy. | TASK-059; `REQ-003`, `ADR-ARCH-005` | Yes |
| TASK-061 | PBS-017 | QA | Execute VAC-018 / TS-018 for checkout initiation. | TASK-060 | Yes |
| TASK-062 | PBS-018 | BE | Transition booking/payment state on approved successful outcome exactly once. | TASK-060, TASK-076; `REQ-012` | Yes |
| TASK-063 | PBS-018 | DB | Enforce no-confirmed-booking-without-success and no-double-success invariants. | TASK-062; `INV-005`, `INV-006` | Yes |
| TASK-064 | PBS-018 | INT | Ingest/process success callback through the approved provider adapter. | TASK-062 | Yes |
| TASK-065 | PBS-018 | QA | Execute VAC-018, VAC-021, and VAC-044 / TS-018, TS-021, and TS-044. | TASK-063 | Yes |
| TASK-066 | PBS-019 | BE | Apply approved failed-payment booking transition and inventory treatment. | TASK-060; `REQ-012`, `VAL-OPEN-008` | Yes |
| TASK-067 | PBS-019 | DB | Verify failure state persistence leaves no inconsistent inventory/payment state. | TASK-066 | Yes |
| TASK-068 | PBS-019 | QA | Execute VAC-019 / TS-019. | TASK-067 | Yes |
| TASK-069 | PBS-020 | BE | Apply approved timeout/cancel terminal rule and stale-event guard. | TASK-060; `REQ-012` | Yes |
| TASK-070 | PBS-020 | INT | Reconcile provider attempt status against the approved terminal rule. | TASK-069; `REQ-003` | Yes |
| TASK-071 | PBS-020 | QA | Execute VAC-020 / TS-020. | TASK-070 | Yes |
| TASK-072 | PBS-021 | BE | Verify callback authenticity before any payment or booking transition. | TASK-060; `REQ-003`, `API-OPEN-004` | Yes |
| TASK-073 | PBS-021 | BE | Match transaction reference, amount, currency, and correlation values. | TASK-072; `API-OPEN-008` | Yes |
| TASK-074 | PBS-021 | BE | Apply approved high-risk callback policy; never auto-confirm `risk_level = 1` by default. | TASK-072; `API-OPEN-005` | Yes |
| TASK-075 | PBS-021 | QA | Execute VAC-045..VAC-047 / TS-045..TS-047. | TASK-074 | Yes |
| TASK-076 | PBS-022 | DB | Enforce provider event replay uniqueness and duplicate acknowledgement. | TASK-046; `REQ-013` | Yes |
| TASK-077 | PBS-022 | BE | Acknowledge duplicate callbacks without a second state transition. | TASK-076 | Yes |
| TASK-078 | PBS-022 | QA | Execute VAC-044 and VAC-068 / TS-044 and TS-068. | TASK-077 | Yes |
| TASK-079 | PBS-023 | FE | Render browser success/fail/cancel result pages without local confirmation. | TASK-058; `VG-002` | No |
| TASK-080 | PBS-023 | BE | Provide authoritative state fetch used after browser return. | TASK-079; `REQ-012` | No |
| TASK-081 | PBS-023 | QA | Execute VAC-048 / TS-048. | TASK-080 | No |
| TASK-082 | PBS-024 | INT | Map provider outage to the approved upstream-unavailable error contract. | TASK-060, TASK-119; `REQ-003` | No |
| TASK-083 | PBS-024 | BE | Preserve retry safety and idempotency during provider failure. | TASK-082; `REQ-013` | No |
| TASK-084 | PBS-024 | QA | Execute VAC-049 / TS-049. | TASK-083 | No |
| TASK-085 | PBS-025 | INT | Select and configure the approved SSLCommerz verification algorithm/SDK. | TASK-072; `REQ-003`, `API-OPEN-004`, `ADR-ARCH-005` | Yes |
| TASK-086 | PBS-025 | INT | Integrate Order Validation API with approved status rules (`VALID`/`VALIDATED`). | TASK-085; `API-OPEN-002`, `API-OPEN-003` | Yes |
| TASK-087 | PBS-025 | BE | Map SSLCommerz product/customer fields and callback adapter to payment records. | TASK-086; `API-OPEN-003` | Yes |
| TASK-088 | PBS-025 | QA | Execute VAC-067 and VAC-069 / TS-067 and TS-069. | TASK-087 | Yes |

### EPIC-005 — Email Notifications and Operational Visibility

| Task ID | Story | Type | Execution intent | Depends on / gate | CP |
|---|---|---|---|---|---|
| TASK-089 | PBS-026 | INT | Connect approved email provider adapter and safe delivery mechanism. | PBS-033; `REQ-011`, `ADR-ARCH-006` | No |
| TASK-090 | PBS-026 | BE | Create email event records and send attempts for approved trigger events. | TASK-089; `REQ-011` | No |
| TASK-091 | PBS-026 | DB | Persist minimized email event metadata and status. | TASK-090; `REQ-017`, `VG-031` | No |
| TASK-092 | PBS-026 | QA | Execute VAC-025 / TS-025. | TASK-091 | No |
| TASK-093 | PBS-027 | BE | Isolate email failure from booking/payment result and state. | TASK-090; `INV-010` | Yes |
| TASK-094 | PBS-027 | INT | Apply approved provider failure/retry policy to email events. | TASK-093; `REQ-011`, `VAL-OPEN-006` | No |
| TASK-095 | PBS-027 | QA | Execute VAC-026, VAC-027, and VAC-061 / TS-026, TS-027, and TS-061. | TASK-094 | Yes |
| TASK-096 | PBS-028 | FE | Render admin email-event metadata view with minimization. | TASK-004; `VG-002` | No |
| TASK-097 | PBS-028 | BE | Enforce admin-only access and safe metadata projection. | TASK-096; `REQ-017` | No |
| TASK-098 | PBS-028 | QA | Execute VAC-027 and VAC-055 / TS-027 and TS-055. | TASK-097 | No |

### EPIC-006 — Operator and Admin Governance

| Task ID | Story | Type | Execution intent | Depends on / gate | CP |
|---|---|---|---|---|---|
| TASK-099 | PBS-029 | FE | Render approved operator action surfaces only after capabilities are confirmed. | TASK-013; `REQ-006`, `VG-002` | No |
| TASK-100 | PBS-029 | BE | Enforce operator-only authorization and deny passenger/admin-only actions. | TASK-099; `REQ-005`, `REQ-006` | No |
| TASK-101 | PBS-029 | DB | Map approved operational views/data minimization. | TASK-100; `REQ-007`, `REQ-017` | No |
| TASK-102 | PBS-029 | QA | Execute VAC-050..VAC-052 / TS-050..TS-052. | TASK-101 | No |
| TASK-103 | PBS-030 | BE | Apply approved admin governance actions to approved fields only. | TASK-100; `REQ-006` | No |
| TASK-104 | PBS-030 | DB | Enforce user/role change constraints under approved provisioning model. | TASK-103; `REQ-005` | No |
| TASK-105 | PBS-030 | QA | Execute VAC-053 / TS-053. | TASK-104 | No |
| TASK-106 | PBS-031 | BE | Reject invalid role values and self-elevation attempts. | TASK-006, TASK-007 | No |
| TASK-107 | PBS-031 | QA | Execute VAC-054 / TS-054. | TASK-106 | No |
| TASK-108 | PBS-032 | BE | Record approved audit events for booking/payment/admin/admin-config actions. | TASK-013; `REQ-017` | No |
| TASK-109 | PBS-032 | DB | Apply approved audit event shape, retention, and fail-open/fail-closed behavior. | TASK-108; `VAL-OPEN-010` | No |
| TASK-110 | PBS-032 | FE | Render admin audit view with safe minimized metadata. | TASK-109; `VG-002` | No |
| TASK-111 | PBS-032 | QA | Execute VAC-055 / TS-055 including audit failure policy. | TASK-110 | No |

### EPIC-007 — Platform, Scope Guards, and Release Readiness

| Task ID | Story | Type | Execution intent | Depends on / gate | CP |
|---|---|---|---|---|---|
| TASK-112 | PBS-033 | INT | Configure approved separate Vercel client/server deployment boundaries. | Stage 4 scaffold approval; `REQ-015` | Yes |
| TASK-113 | PBS-033 | BE | Define stateless serverless runtime baseline for API requests. | TASK-112 | Yes |
| TASK-114 | PBS-033 | DB | Define approved MongoDB connection/transaction strategy hook without live operations here. | TASK-113; `DB-OPEN-003`, `DB-OPEN-004` | Yes |
| TASK-115 | PBS-033 | QA | Execute deployment smoke checklist and environment/secrets review. | TASK-114 | Yes |
| TASK-116 | PBS-034 | BE | Apply rollback/critical-section behavior for failed booking/payment transactions. | TASK-034, TASK-046, TASK-062 | Yes |
| TASK-117 | PBS-034 | DB | Verify inventory/booking/payment invariants after rollback. | TASK-116; `REQ-016` | Yes |
| TASK-118 | PBS-034 | QA | Execute VAC-060 / TS-060. | TASK-117 | Yes |
| TASK-119 | PBS-035 | BE | Define safe error code/message/retryable/correlation contract. | TASK-113; `VG-029`, `VG-032` | Yes |
| TASK-120 | PBS-035 | FE | Render safe generic errors without internal detail. | TASK-119; `VG-002` | No |
| TASK-121 | PBS-035 | INT | Apply secret scanning, redaction, and safe logging checks. | TASK-119; `SEC-003` | Yes |
| TASK-122 | PBS-035 | QA | Execute VAC-062 / TS-062. | TASK-121 | Yes |
| TASK-123 | PBS-036 | QA | Build basic performance/NFR evidence capture harness. | `REQ-020`, `VG-028` | No |
| TASK-124 | PBS-036 | QA | Capture browser/accessibility/rate-limit evidence once targets are approved. | TASK-123 | No |
| TASK-125 | PBS-037 | DOC | Compile release evidence linking requirement → story → VAC → TS → decision. | All MVP stories | No |
| TASK-126 | PBS-037 | QA | Execute traceability sign-off checklist and record approved exceptions. | TASK-125 | No |
| TASK-127 | PBS-038 | BE | Expose no cancellation/refund/waitlist/hold action and reject direct attempts safely. | TASK-011; `VG-018`, `VG-019` | No |
| TASK-128 | PBS-038 | QA | Execute VAC-037, VAC-038, and VAC-040 / TS-037, TS-038, and TS-040. | TASK-127 | No |

---

## 3. Subtasks

Subtasks are used only where a task would otherwise hide multiple high-risk state transitions.

| Subtask ID | Parent task | Subtask | Gate |
|---|---|---|---|
| SUB-001 | TASK-034 | Validate authoritative availability inside the same critical operation as allocation. | `REQ-008`, `VG-024` |
| SUB-002 | TASK-034 | Create booking and inventory effect with at-most-one outcome. | `REQ-012`, `REQ-013` |
| SUB-003 | TASK-034 | Map capacity/idempotency failures to safe retryable or conflict responses. | `REQ-013`, `VG-023` |
| SUB-004 | TASK-072 | Validate provider signature/verification value before Order Validation. | `REQ-003`, `API-OPEN-004` |
| SUB-005 | TASK-072 | Call Order Validation and require approved status. | `API-OPEN-002`, `API-OPEN-003` |
| SUB-006 | TASK-072 | Match provider event identity and booking/payment fields before transition. | `API-OPEN-008`, `REQ-013` |

---

## 4. Critical-Path Tasks

The following tasks form the technical critical path:

1. `TASK-112..TASK-115` — platform/scaffold baseline.
2. `TASK-002..TASK-008` — auth identity and server-controlled role foundation.
3. `TASK-020..TASK-023` — search/inventory authority projection.
4. `TASK-031..TASK-037` — booking validation, atomic allocation, constraints.
5. `TASK-045..TASK-051` — idempotency and concurrency safety.
6. `TASK-055..TASK-065` — amount integrity, checkout, successful payment consistency.
7. `TASK-072..TASK-078` — callback authenticity, mismatch, risk, and replay guards.
8. `TASK-085..TASK-088` — SSLCommerz verification adapter, if approved.
9. `TASK-116..TASK-122` — rollback safety and safe error contract.
10. `TASK-125..TASK-126` — release traceability evidence.

A blocked critical-path task prevents all downstream dependent work. In particular, `TASK-034`, `TASK-045`, `TASK-049`, `TASK-055`, `TASK-062`, `TASK-072`, and `TASK-085` require explicit decisions before execution.

---

## 5. Technical Risks

| Risk ID | Risk | Affected tasks | Mitigation / gate |
|---|---|---|---|
| TR-001 | Inventory unit remains unresolved, so capacity assertions may target the wrong unit. | TASK-021, TASK-022, TASK-034, TASK-049, TASK-050 | Resolve `REQ-008`, `VG-005`, `VG-024`. |
| TR-002 | Booking lifecycle states remain unresolved. | TASK-034, TASK-062, TASK-066, TASK-069, TASK-116 | Approve `REQ-012` lifecycle table before payment transitions. |
| TR-003 | Idempotency contract is proposed only. | TASK-045, TASK-046, TASK-049, TASK-076, TASK-083 | Approve `REQ-013` key scope/hash/replay/retention. |
| TR-004 | Payment strategy conflicts: mock assumption versus SSLCommerz direction. | TASK-060, TASK-085..TASK-088 | Update `ADR-ARCH-005`; resolve `REQ-003`, `VG-008`, `VG-020`. |
| TR-005 | High-risk payment callbacks could auto-confirm incorrectly. | TASK-074, TASK-088 | Resolve `API-OPEN-005`; default no auto-confirm for `risk_level = 1`. |
| TR-006 | Two capacity authority fields can drift. | TASK-021, TASK-022, TASK-035, TASK-050 | Resolve `VG-024`; choose one authoritative source. |
| TR-007 | Segment reuse/full-schedule consumption changes inventory math. | TASK-027, TASK-028, TASK-034, TASK-049 | Resolve `VG-006` before segment-aware work. |
| TR-008 | API spec/OpenAPI inconsistency creates contract-test conflicts. | TASK-024, TASK-119, TASK-122 | Resolve `VG-029` before contract tests. |
| TR-009 | Email event list is unknown, so triggers cannot be finalized. | TASK-090, TASK-094, TASK-098 | Resolve `REQ-011`; QA can test failure isolation first. |
| TR-010 | UI/UX source absent, so frontend task details are provisional. | All `FE` tasks | Resolve `VG-002` or explicitly defer UI validation. |
| TR-011 | Actual capacity is unknown, so sprint point totals are not commitments. | All sprint planning | Resolve `PLAN-OPEN-001`. |
| TR-012 | Future hold/cancellation endpoints may be mistaken for MVP scope. | TASK-127, TASK-128 | Resolve `VG-018`, `VG-019`; keep future endpoints unavailable. |

---

## 6. Missing Estimates, Dependencies, and Open Decisions

### 6.1 Missing estimates

- No task-level hour or duration estimates are provided by design.
- No calendar duration is assigned to any task or sprint.
- Points exist only at story level; blocked-story points are provisional.
- QA effort for performance/accessibility is unestimated until `REQ-020` sets targets.

### 6.2 Missing dependencies

- UI acceptance inputs for all `FE` tasks (`VG-002`).
- Provider credentials/environments for `TASK-085..TASK-088` (`API-OPEN-002`).
- Email provider/templates for `TASK-089..TASK-098` (`REQ-011`).
- Audit event list and failure policy for `TASK-108..TASK-111` (`REQ-017`, `VAL-OPEN-010`).
- Role capability matrix for `TASK-099..TASK-105` (`REQ-006`).

### 6.3 Open decisions

`PLAN-OPEN-001..006`, `VG-001..036`, `REQ-001`, `REQ-003..014`, `REQ-017..020`, `API-OPEN-001..009`, `DB-OPEN-001..004`, and `VAL-OPEN-001..010`.

---

## 7. Approval Request

Approval is requested for:

1. Task decomposition and unique task/subtask IDs.
2. Task type allocation across FE/BE/DB/INT/QA/DOC.
3. Critical-path identification and risk register.
4. The rule that gated tasks do not start on dependency completion alone.
5. Absence of task-level hour estimates pending capacity decisions.

This breakdown is a candidate execution plan until approved.
