# Business Rules

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft
- **Owner**: Project Owner
- **Last updated**: 2026-11-30
- **Baseline inputs**: `docs/01-product/PRD.md`, `docs/02-requirements/SRS.md`, `docs/03-domain/USER-STORIES.md`, `docs/03-domain/USER-FLOWS.md`, `docs/requirements/OPEN_QUESTIONS.md`
- **Purpose**: Define MVP and deferred domain rules for routes, journeys, seat inventory, booking/payment behavior, and edge cases. This is not official Bangladesh Railway policy.

## Status Labels

| Label | Meaning |
|---|---|
| `Confirmed` | Explicitly confirmed by project owner in MVP scope or existing approved docs |
| `Proposed` | Domain rule recommended for MVP clarity; pending approval |
| `Unknown` | Not confirmed; must not be assumed |
| `Out of Scope (MVP)` | Explicitly excluded from MVP (recorded for future traceability only) |

## Critical Scope Boundaries

- **Confirmed**: Max 100 seats per train/schedule; no seat class; no per-person ticket limit; no cancellation/refund/waitlist in MVP.
- **Confirmed**: Email integration included; roles are Passenger, Operator, Admin.
- **Proposed/Unknown**: Temporary seat holds, expiry, payment verification mechanics, schedule-change handling, route/station rules, and segment semantics require confirmation.
- **No official policy claim**: Nothing here describes or replicates official Bangladesh Railway rules unless explicitly provided and approved by the owner.

---

## 1. Routes and Intermediate Stations

### 1.1 Route Model

| Rule ID | Rule | Status | Acceptance Criteria / Notes |
|---|---|---|---|
| BR-RT-001 | A train service may be associated with an approved route containing an origin, a destination, and zero or more intermediate stations. | Proposed | Given route data exists, when viewed/searched, then origin/destination and any approved intermediate stations are represented in order. |
| BR-RT-002 | Route/station data used by MVP shall come from an approved source (seeded, admin/operator-managed, or imported). | Blocked (REQ-007) | Acceptance criteria TBD after REQ-007 confirms data source/management. |
| BR-RT-003 | Station identifiers and names shall be validated before use. | Proposed | Given invalid/unknown station input, when search/booking is attempted, then request is rejected or no results are returned without state mutation. |
| BR-RT-004 | The system shall not claim official Bangladesh Railway station codes, fares, routes, or timetables as authoritative unless explicitly approved. | Confirmed boundary | Documentation/UI must label data as demo/portfolio data unless owner confirms otherwise. |

### 1.2 Intermediate Station Rules

| Rule ID | Rule | Status | Acceptance Criteria / Notes |
|---|---|---|---|
| BR-RT-005 | Intermediate stations may be used as journey endpoints if the approved schedule supports boarding/alighting there. | Unknown | Confirm whether MVP allows origin/destination to be intermediate stations (REQ-001, REQ-007). |
| BR-RT-006 | Station order shall be used to determine valid travel direction for a journey. | Proposed | Given stations A→B→C on a route, a journey A→C is valid if service stops at both; C→A is not valid unless an approved reverse schedule exists. |
| BR-RT-007 | If a schedule does not stop at a requested board/alight station, the journey is invalid. | Proposed | Given non-stop request, when search/booking is submitted, then system rejects or excludes it from results. |
| BR-RT-008 | Stop-level timing/booking cutoffs at intermediate stations are out of scope unless confirmed. | Unknown | REQ-018 (time/date rules) and REQ-001 (search criteria) must define requirements. |

### Example (Non-Official Demo Example)

```text
Demo Train T-100 route:
Dhaka (A) → Gazipur (B) → Mymensingh (C)

Valid proposed journeys:
- A → C (if both are approved stops)
- A → B (if both are approved stops)
- B → C (if both are approved stops)

Invalid proposed journeys:
- C → A (unless a separate reverse-direction schedule exists)
- A → intermediate point not listed as a stop
```

> This example is illustrative only and is not an official Bangladesh Railway route or policy.

---

## 2. Journey Segments

| Rule ID | Rule | Status | Acceptance Criteria / Notes |
|---|---|---|---|
| BR-JS-001 | A journey is defined by an approved schedule and an origin/destination pair valid for that schedule. | Proposed | Given valid schedule and endpoints, when journey is created, then it is associated with that schedule and endpoints. |
| BR-JS-002 | Journey segments are the ordered stop-to-stop parts between selected origin and destination. | Proposed | For route A→B→C→D, journey B→D has segments B→C and C→D. |
| BR-JS-003 | Segment-level seat reuse may be allowed only if approved; otherwise each ticket consumes capacity for the full schedule. | Unknown | This materially changes inventory math; must be confirmed before data model design. |
| BR-JS-004 | MVP simplicity rule: if segment reuse is not confirmed, seat capacity is treated per schedule/departure instance and each booked ticket consumes one unit for that unit. | Proposed fallback | Given no approved segment reuse rule, when booking is created, then one available seat/unit is consumed for the whole schedule inventory unit. |
| BR-JS-005 | Journey date/time interpretation and cutoff rules require confirmation. | Unknown | REQ-018; cannot assume cutoff before departure or timezone. |

### Examples

**Journey segments example (illustrative):**
```text
Stops: A → B → C → D
Passenger journey: B → D
Segments: B→C, C→D
```

**Inventory interpretation example:**
```text
Schedule capacity: 100 units (if per schedule/departure approved)
Passenger books: 2 tickets B→D
Proposed fallback consumption: 2 units from schedule capacity
Segment-aware alternative (not confirmed): consume 1 unit on B→C and C→D each, allowing reuse between disjoint segments
```

---

## 3. Seat Allocation and Availability

### 3.1 Capacity and Inventory Unit

| Rule ID | Rule | Status | Acceptance Criteria / Notes |
|---|---|---|---|
| BR-SA-001 | Inventory capacity is 100 seats per approved inventory unit. | Confirmed value; unit Unknown | Given an approved unit with capacity 100, booked/held units shall never exceed 100. |
| BR-SA-002 | The exact inventory unit (per train, per schedule, per date/departure, or per segment) is unconfirmed. | Unknown | REQ-008 must be resolved before implementation. |
| BR-SA-003 | No seat class exists in MVP. | Confirmed | Class-based pricing/allocation/UI must not be introduced. |
| BR-SA-004 | No per-person ticket limit per train exists in MVP. | Confirmed | A user may request any quantity up to remaining availability; risk acceptance REQ-009 pending. |
| BR-SA-005 | Availability shown to users shall be derived from the approved inventory unit and booking state. | Proposed | Given booked and held counts, available = capacity - booked - active holds, if holds are approved. |

### 3.2 Allocation Behavior

| Rule ID | Rule | Status | Acceptance Criteria / Notes |
|---|---|---|---|
| BR-SA-006 | Booking quantity shall be a positive integer. | Confirmed (SRS VAL-002) | Quantity <= 0 is rejected. |
| BR-SA-007 | Booking quantity shall not exceed current availability for the approved inventory unit. | Confirmed | Quantity > available is rejected with availability error. |
| BR-SA-008 | Available seat count shall never be negative. | Confirmed | Invariant holds after success/failure/retry. |
| BR-SA-009 | Booked seats shall never exceed capacity (100 per approved unit). | Confirmed | Invariant holds under serial and concurrent attempts. |
| BR-SA-010 | Specific seat assignment/seat numbers are not confirmed for MVP. | Unknown | USER-FLOWS marks “seat selection” TBD; quantity-only may be used if approved. |
| BR-SA-011 | Ticket numbering/ticket artifact format is not confirmed. | Unknown | Needed for email/ticket display; must be clarified. |

### Example

```text
Capacity (approved unit): 100
Confirmed bookings: 60
Active holds (if approved): 10
Availability (if holds approved): 100 - 60 - 10 = 30

Request: book 31 tickets
Result: reject; availability insufficient
Request: book 30 tickets
Result: proceed according to approved booking lifecycle
```

---

## 4. Concurrent Booking Prevention

| Rule ID | Rule | Status | Acceptance Criteria / Notes |
|---|---|---|---|
| BR-CB-001 | Concurrent booking attempts shall not cause overbooking. | Confirmed | AC-003: parallel requests for last seats produce only capacity-compliant successes. |
| BR-CB-002 | Availability checks and inventory mutation shall be treated as one atomic critical section. | Confirmed (requirement-level) | No race window where two requests both observe same availability then both allocate beyond capacity. |
| BR-CB-003 | Failed over-capacity attempts shall not partially mutate booking/inventory state. | Confirmed | Rejected request leaves no extra booking/payment/inventory mutation. |
| BR-CB-004 | Duplicate submissions/retries shall not create duplicate confirmed bookings or double inventory decrement. | Proposed (REQ-013) | Idempotency behavior must be confirmed before implementation. |
| BR-CB-005 | Retry/conflict handling method is a technical decision requiring ADR. | Confirmed process rule | Mechanism depends on stack/database decisions (REQ-015/REQ-016). |

### Example

```text
Availability: 3 seats
Concurrent requests:
- User A requests 2
- User B requests 2

Acceptable outcomes:
- A succeeds (availability 1), B fails with insufficient availability
- B succeeds (availability 1), A fails with insufficient availability

Unacceptable:
- Both succeed (booked exceeds capacity)
- Availability becomes negative
- Failed request leaves a hidden seat allocation
```

---

## 5. Temporary Seat Holds and Expiry

| Rule ID | Rule | Status | Acceptance Criteria / Notes |
|---|---|---|---|
| BR-HOLD-001 | Temporary seat holds are not confirmed for MVP. | Unknown | REQ-002 asks immediate confirmation vs hold/reservation before payment. |
| BR-HOLD-002 | If approved, a hold reserves availability for a limited time while payment is attempted. | Proposed conditional | Given approved hold flow, when booking is created, then seats are marked held and removed from availability until confirm/expiry. |
| BR-HOLD-003 | If approved, hold duration and expiry behavior must be explicitly confirmed. | Unknown | No duration assumed. |
| BR-HOLD-004 | If approved, expired holds shall release availability automatically or on next validated access, per approved rule. | Proposed conditional | Given expired hold, when system processes expiry/access, then availability is restored and hold is marked expired. |
| BR-HOLD-005 | If immediate confirmation model is approved, no temporary hold is used; inventory changes follow payment success/failure rules. | Proposed conditional | Depends on REQ-002/REQ-012. |
| BR-HOLD-006 | Hold-related state transitions must be idempotent and concurrency-safe. | Proposed conditional | Duplicate confirm/expiry/callback must not double-release or double-book. |

### Example (Conditional, Not MVP-Confirmed)

```text
Capacity: 100
Existing confirmed: 70
Hold rule approved: hold 5 seats for 10 minutes

After hold creation:
- Confirmed: 70
- Active holds: 5
- Available shown: 25

If hold expires without payment:
- Active holds: 0
- Available shown: 30
```

---

## 6. Booking Lifecycle

| Rule ID | Rule | Status | Acceptance Criteria / Notes |
|---|---|---|---|
| BR-BL-001 | A booking shall be associated with an approved inventory unit, passenger/account context, and booking details. | Proposed (details blocked REQ-010) | Required fields TBD. |
| BR-BL-002 | Booking lifecycle states and transitions are not confirmed. | Unknown | REQ-002/REQ-012 must define states. |
| BR-BL-003 | On successful completion, booking state and payment state shall be consistent. | Confirmed | FR-P-005/NFR-004; no confirmed booking without required payment success. |
| BR-BL-004 | On payment failure/timeout, booking/inventory behavior is unconfirmed. | Unknown | REQ-012 must define failure states and inventory release/retention. |
| BR-BL-005 | Cancellation, refund, and waitlist states are excluded from MVP. | Confirmed | OOS-001/OOS-002/OOS-003. |
| BR-BL-006 | All lifecycle transitions shall be validated against allowed transitions before mutation. | Proposed | Invalid transition attempt is rejected with no state change. |

### Candidate Lifecycle (Proposed — Pending REQ-002/REQ-012)

```text
Option A — Hold model (not confirmed):
DRAFT → HOLD_ACTIVE → PAYMENT_PENDING → CONFIRMED
                  ↘ EXPIRED
PAYMENT_PENDING → PAYMENT_FAILED → (retry allowed? TBD)

Option B — Immediate/direct model (not confirmed):
PENDING_PAYMENT → CONFIRMED
               ↘ FAILED / ABANDONED (behavior TBD)
```

> Do not implement a lifecycle option until the owner confirms REQ-002 and REQ-012.

---

## 7. Payment Verification

| Rule ID | Rule | Status | Acceptance Criteria / Notes |
|---|---|---|---|
| BR-PAY-001 | Payment is part of the booking flow. | Confirmed | F-004/MVP-001. |
| BR-PAY-002 | Payment strategy (mock vs real gateway) is not confirmed. | Unknown | REQ-003; no provider invented. |
| BR-PAY-003 | Each payment attempt shall be associated with a booking. | Proposed | Payment record includes booking association and outcome. |
| BR-PAY-004 | Payment success/failure/timeout outcomes shall be recorded with safe, non-sensitive detail. | Proposed | No card/PII leakage in logs/errors. |
| BR-PAY-005 | Payment verification/authenticity rules depend on the approved strategy. | Blocked | Mock: deterministic simulation rules; real: provider signature/callback verification rules (provider TBD). |
| BR-PAY-006 | Duplicate payment callbacks/submissions shall not cause duplicate confirmation. | Proposed (REQ-013) | Idempotent handling required. |
| BR-PAY-007 | No booking shall be marked paid/confirmed without a corresponding successful payment outcome per approved lifecycle. | Confirmed consistency rule | FR-P-005. |
| BR-PAY-008 | Refund/reversal behavior is excluded from MVP. | Confirmed | OOS-002. |

### Example

```text
Booking B-123 requires payment.

Mock strategy (if approved):
- Simulated SUCCESS → record payment success → booking transitions per confirmed lifecycle.
- Simulated FAILED → record failure → booking follows REQ-012 rule.

Real strategy (if approved):
- Provider SUCCESS callback verified → record success → transition.
- Provider FAILED/timeout → no confirmation; follow REQ-012.
```

---

## 8. Cancellation and Refunds

| Rule ID | Rule | Status | Acceptance Criteria / Notes |
|---|---|---|---|
| BR-CAN-001 | Cancellation is out of scope for MVP. | Confirmed | OOS-001/MVP-002/FR-B-007. |
| BR-REF-001 | Refunds are out of scope for MVP. | Confirmed | OOS-002/MVP-002. |
| BR-CAN-002 | No cancellation state transition or inventory release path shall exist in MVP. | Confirmed | Unsupported attempts rejected/unavailable. |
| BR-REF-002 | No refund workflow, reversal, or partial/full refund calculation shall be implemented in MVP. | Confirmed | Payment providers/integrations not assumed. |
| BR-CAN-003 | Future cancellation rules (eligibility, timing, inventory release, audit, customer communication) are unknown. | Unknown | Requires future scope and policy decisions; never infer official railway policy. |
| BR-REF-003 | Future refund rules (eligibility, amount, method, provider capability, timing) are unknown. | Unknown | Requires future scope and payment strategy approval. |

### Example (MVP)

```text
Passenger attempts to cancel confirmed booking B-123.
MVP outcome:
- No cancellation UI/API capability available.
- Direct unsupported request rejected.
- Booking/inventory/payment state remains unchanged.
```

---

## 9. Schedule Changes and Edge Cases

| Rule ID | Rule | Status | Acceptance Criteria / Notes |
|---|---|---|---|
| BR-EDGE-001 | Train/schedule data source and management model are unconfirmed. | Unknown | REQ-007. |
| BR-EDGE-002 | If schedules are edited after bookings exist, consistency behavior is unconfirmed. | Unknown | Define whether bookings remain tied to snapshot, updated schedule, or require notification. |
| BR-EDGE-003 | Timezone/date/cutoff rules are unconfirmed. | Unknown | REQ-018. |
| BR-EDGE-004 | Search availability may become stale between search and booking; booking-time revalidation is required. | Proposed | Given changed availability, when booking submitted, then current inventory is rechecked atomically. |
| BR-EDGE-005 | Sold-out schedules shall reject booking attempts without waitlist. | Confirmed | OOS-003; availability error, no queue. |
| BR-EDGE-006 | Duplicate/ambiguous station names handling is unconfirmed. | Unknown | REQ-001/REQ-007; must define identifiers. |
| BR-EDGE-007 | Bookings for partially cancelled/removed schedules are not defined in MVP. | Unknown | Since cancellation/notification policies are unknown, treat as deferred requirement. |
| BR-EDGE-008 | Day-boundary journeys, delayed arrivals, and multi-day schedules are not defined. | Unknown | REQ-018. |
| BR-EDGE-009 | Email delivery failure should not corrupt booking/payment state. | Proposed | FR-E-003/ERR-007. |

### Example

```text
Passenger searches at 10:00 and sees 4 seats available.
Another booking consumes 3 seats at 10:01.
Passenger submits booking for 2 seats at 10:02.

Expected:
- Booking-time revalidation detects only 1 seat remaining.
- Request rejected with availability error.
- No waitlist and no partial allocation.
```

---

## 10. Examples Summary

### E-001 — Normal Booking (Lifecycle TBD)
```text
1. Passenger searches valid journey.
2. Selects quantity 2.
3. System rechecks availability atomically.
4. Booking created in approved initial state.
5. Payment processed/verified per approved strategy.
6. Booking reaches confirmed/paid state if payment succeeds.
```

### E-002 — Capacity Conflict
```text
Capacity: 100; confirmed bookings: 99; request: 2 tickets.
Result: reject (insufficient availability).
Invariant: booked <= 100; availability never negative.
```

### E-003 — Duplicate Submission
```text
User double-clicks booking submit.
Expected (pending REQ-013 approval):
- One booking/inventory effect.
- Second request returns idempotent or duplicate error.
- No double payment confirmation.
```

### E-004 — Cancellation Attempt
```text
User asks to cancel.
MVP result: unavailable; no state mutation.
```

---

## 11. Acceptance Criteria for Critical Rules

| AC ID | Critical Rule | Acceptance Criteria | Status |
|---|---|---|---|
| BR-AC-001 | Capacity invariant | Given capacity 100, any sequence of booking/payment/hold operations never results in booked+held > 100 or availability < 0. | Confirmed (unit TBD) |
| BR-AC-002 | Concurrent booking safety | Given parallel requests exceeding availability, only capacity-compliant requests succeed; others fail safely with no partial mutation. | Confirmed |
| BR-AC-003 | Search-to-booking revalidation | Given availability changed after search, when booking is submitted, then current availability is rechecked and stale results do not overbook. | Proposed |
| BR-AC-004 | No per-person limit | Given a user requests quantity up to remaining availability, system does not reject solely due to a per-person limit. | Confirmed (risk acceptance REQ-009) |
| BR-AC-005 | Lifecycle consistency | Given payment success/failure/timeout, booking and payment states are consistent with the approved lifecycle; no confirmed state without required payment success. | Confirmed / lifecycle Unknown |
| BR-AC-006 | Payment idempotency | Given duplicate callback/submission, system records at most one effective payment confirmation and one booking transition. | Proposed (REQ-013) |
| BR-AC-007 | Cancellation/refund exclusion | Given MVP, cancellation/refund endpoints/UI are unavailable; direct unsupported attempts do not mutate state. | Confirmed |
| BR-AC-008 | Route/stop validity | Given origin/destination not valid stops for a schedule, search excludes or booking rejects journey. | Proposed |
| BR-AC-009 | Hold expiry (conditional) | If holds approved, expired holds release availability exactly once and never double-release. | Blocked (REQ-002) |
| BR-AC-010 | No official policy invented | Business rules document labels non-official examples and does not state official Bangladesh Railway policies/integrations. | Confirmed |

---

## 12. Unresolved Items for Confirmation

| ID | Unresolved Rule | Blocking Questions | Impact |
|---|---|---|---|
| UBR-001 | Route/station data source and validity rules | REQ-001, REQ-007 | Search and journey validity |
| UBR-002 | Intermediate station boarding/alighting rules | REQ-001, REQ-007 | Endpoint validity and segments |
| UBR-003 | Inventory unit definition | REQ-008 | Booking correctness/data model |
| UBR-004 | Segment-level seat reuse vs full-schedule consumption | REQ-008 | Availability calculation |
| UBR-005 | Specific seat assignment/seat numbers | REQ-010 | Booking details/UX |
| UBR-006 | Temporary hold approval, duration, expiry behavior | REQ-002, REQ-012, REQ-013 | Booking lifecycle/inventory |
| UBR-007 | Booking lifecycle states/transitions | REQ-002, REQ-012 | Implementation state model |
| UBR-008 | Payment strategy and verification rules | REQ-003 | Security/integration/testing |
| UBR-009 | Payment failure/timeout behavior | REQ-012 | Reliability/integrity |
| UBR-010 | Duplicate/idempotency behavior | REQ-013 | Booking/payment integrity |
| UBR-011 | Timezone/date/cutoff rules | REQ-018 | Schedule/date handling |
| UBR-012 | Schedule edit/removal behavior after bookings | REQ-007, future scope | Consistency/communication |
| UBR-013 | Future cancellation/refund policies | Scope change required | Explicitly deferred; do not infer official rules |
