# Database Design

## Bangladesh Railway Ticket Booking System

- **Document status**: Revised draft — MongoDB selected; remaining details pending approval
- **Owner**: Project Owner
- **Last updated**: 2026-11-30
- **Baseline inputs**: `docs/02-requirements/SRS.md`, `docs/03-domain/BUSINESS-RULES.md`, `docs/04-architecture/SYSTEM-ARCHITECTURE.md`, `docs/04-architecture/ARCHITECTURE-DECISIONS.md`
- **Scope**: Logical entities, relationships, fields, indexes, constraints, validation, transaction requirements. This document does **not** contain physical schemas, SQL/NoSQL DDL, migrations, or application code.

## Owner Decision Update — 2026-11-30

- **Database selected**: MongoDB Atlas, because the owner has prior experience with it.
- **Booking lifecycle selected**: direct purchase based on current availability with immediate payment completion.
- **Not in MVP**: 10-minute holds, expiry, hold counters, deferred/async payment confirmation.
- **Next iteration**: hold/expiry and future/async payment handling.
- **Consequence**: MongoDB correctness safeguards are mandatory: atomic inventory updates, idempotency keys, unique indexes, short transactions, and concurrency tests.

## 1. Design Status and Approval Dependencies

| Topic | Status | Blocking Decision |
|---|---|---|
| Database product category | Accepted: MongoDB Atlas | Owner decision; ADR-ARCH-002 |
| Inventory unit granularity | Unknown | REQ-008 |
| Journey segment seat reuse | Unknown | Business rules UBR-004 |
| Booking lifecycle states | Direct purchase with immediate payment accepted | Failure/timeout states still open: REQ-012 |
| Payment strategy | Immediately completed payment direction accepted | Mock vs real/provider: REQ-003, ADR-ARCH-005 |
| Idempotency mechanism | Recommended but not finalized | REQ-013 |
| Specific seat assignment/seat numbers | Unknown | REQ-010, BR-SA-010 |
| Hold expiry | Deferred to next iteration | ADR-ARCH-009; not in MVP |
| Booking/passenger detail fields | Unknown | REQ-010 |

> **Important**: The database product is selected, but inventory semantics and idempotency mechanics are not final. This document remains a logical design, not a physical schema.

---

## 2. MongoDB vs Relational Database Evaluation

### 2.1 Decision Context

The critical data problem is concurrent, journey-specific seat allocation with strong invariants:

- no overbooking beyond capacity,
- no duplicate seat/conflicting reservation,
- booking/payment consistency,
- idempotent retry/callback handling,
- auditable state transitions.

### 2.2 Comparison

| Dimension | Relational / PostgreSQL-compatible | MongoDB | Assessment |
|---|---|---|---|
| ACID transactions | Mature multi-row/table transactions | Multi-document ACID available, but design discipline differs | Relational is simpler/safer for booking core |
| Row/record locking | Row-level locks, conditional updates, constraints | Document-level locks; multi-document coordination more complex | Relational better for hot inventory rows |
| Declarative constraints | FKs, unique constraints, check constraints, transactional isolation | Schema validation and unique indexes exist, but cross-document constraints are app-enforced | Relational stronger for invariant enforcement |
| Journey segment overlap queries | Relational joins/indexes natural; range queries on stop ordinals | Embedded arrays can be efficient but complex update atomicity across docs | Relational easier to reason about |
| Idempotency/uniqueness | Unique constraints + transactions | Unique indexes can work; multi-step consistency needs care | Both possible; relational simpler |
| Schema flexibility | Requires migrations | Flexible documents | MongoDB advantage for rapidly changing fields, but not priority |
| Serverless deployment | Requires pooling/Data API | Atlas/Data API options; driver/pooling considerations too | Similar operational concern |
| Team/project fit | Portfolio-friendly; demonstrates strong transactional design | Also acceptable, but correctness burden higher | Relational recommended for MVP |

### 2.3 Evaluation Conclusion

- **Accepted decision**: Use **MongoDB Atlas**.
- **Rationale**: The owner has prior MongoDB experience, improving delivery speed and maintainability for the portfolio project.
- **Accepted trade-off**: MongoDB requires stricter application-level invariant enforcement than a relational default.
- **Mandatory mitigations**: atomic conditional inventory updates, idempotency keys/unique indexes, short transactions, and concurrency tests.
- **Hybrid caution**: Hybrid relational + document stores are not selected; avoid them unless a future requirement justifies the complexity.

---

## 3. Logical Data Model Principles

1. **Separate catalog from inventory**: Static route/station/schedule data is distinct from mutable seat availability.
2. **Inventory is the only writable authority for capacity**: Booking must not maintain its own conflicting seat counters.
3. **Reservations are explicit**: Each booked/held allocation is represented as a reservation record, not just counters.
4. **Journey-specific availability is derived or maintained with strict invariants**: Must support origin/destination stops and possible intermediate segments.
5. **Money and seats are never inferred from UI state**: Payment and booking states are server-side records.
6. **Idempotency is a first-class concept**: Duplicate booking submissions, payment callbacks, and email events must be detectable.
7. **Lifecycle transitions are validated**: Invalid transitions are rejected and logged.
8. **Sensitive data minimization**: Fields classified after REQ-010; no secrets or unnecessary PII in logs.

---

## 4. Entities Overview

| Entity | Purpose | Status |
|---|---|---|
| User | Authenticated system user | Proposed |
| Role | Passenger/Operator/Admin role definition | Confirmed values; model proposed |
| Station | Demo/approved station identity | Proposed |
| Route | Ordered origin/destination route definition | Proposed |
| RouteStop | Station occurrence/order within route | Proposed |
| Train | Train identity/service metadata | Proposed |
| Schedule | Specific train departure/service instance | Proposed; inventory unit TBD |
| ScheduleStop | Stop order/time metadata for a schedule | Proposed; time rules TBD |
| InventoryUnit | Mutable capacity authority for a schedule/departure (or confirmed unit) | Required; key granularity unknown |
| SegmentInventory | Optional per-segment availability/capacity if segment reuse approved | Conditional/Unknown |
| Seat | Physical/assignable seat identity, if specific seats approved | Conditional/Unknown |
| Reservation | Allocation of one or more seat units for a booking/journey | Proposed |
| Booking | Customer booking aggregate and lifecycle state | Required; states unknown |
| BookingDetail | Passenger/ticket details captured per booking | Required; fields unknown |
| PaymentAttempt | Payment request/attempt linked to booking | Required |
| PaymentEvent | Payment outcome/callback record for audit/idempotency | Proposed |
| IdempotencyRecord | Duplicate request/callback guard | Proposed |
| EmailEvent | Email trigger and delivery outcome | Proposed |
| AuditEvent | Safe audit/state-transition record | Proposed; scope unknown |

---

## 5. Entity Fields (Logical)

> Field names below are logical concepts, not physical column definitions. Types are described conceptually.

### 5.1 Identity

#### User
- **user_id** — unique user identifier.
- **email_or_identity** — unique login/contact identity; exact identifier TBD (REQ-004/010).
- **credential_reference** — secure reference to authentication credential/session provider; no plaintext secrets.
- **role** — Passenger/Operator/Admin.
- **status** — active/disabled or approved lifecycle state (TBD).
- **created_at**, **updated_at**.

#### Role
- **role_name** — Passenger/Operator/Admin.
- **permissions** — approved permission set; detailed capabilities TBD (REQ-006).

### 5.2 Catalog / Journey

#### Station
- **station_id** — unique identifier.
- **station_name** — display name.
- **station_code_or_reference** — optional if approved; no official code assumed.
- **active_flag**.

#### Route
- **route_id** — unique identifier.
- **origin_station_id**, **destination_station_id**.
- **route_name_or_reference**.
- **active_flag**.

#### RouteStop
- **route_id**.
- **station_id**.
- **stop_sequence** — ordered position.
- **allows_boarding**, **allows_alighting** — proposed; exact rules TBD (REQ-001/007).

#### Train
- **train_id**.
- **train_name_or_number** — demo/approved identifier; no official timetable assumed.
- **active_flag**.

#### Schedule
- **schedule_id**.
- **train_id**.
- **route_id**.
- **journey_date_or_departure_reference** — exact semantics TBD (REQ-018).
- **departure_reference**, **arrival_reference** — TBD.
- **capacity** — fixed at 100 unless explicitly approved otherwise.
- **status** — scheduled/active/inactive; schedule-change behavior TBD.

#### ScheduleStop
- **schedule_id**.
- **station_id** or **route_stop_id**.
- **stop_sequence**.
- **scheduled_arrival/departure_reference** — TBD.
- **boarding_allowed**, **alighting_allowed** — proposed.

### 5.3 Inventory / Seat Allocation

#### InventoryUnit
- **inventory_unit_id**.
- **schedule_id** (or confirmed alternative).
- **capacity** — 100 per confirmed value.
- **booked_count** — confirmed/allocated units.
- **held_count** — not used in MVP; reserved for possible future hold model.
- **version_or_lock_reference** — concurrency control marker; physical mechanism TBD.
- **status** — open/closed/sold_out derived or stored.

#### SegmentInventory (Conditional)
- **segment_inventory_id**.
- **inventory_unit_id**.
- **from_stop_sequence**, **to_stop_sequence**.
- **segment_capacity**.
- **segment_booked_count**, **segment_held_count**.
- Used only if segment-level seat reuse is approved.

#### Seat (Conditional)
- **seat_id**.
- **inventory_unit_id**.
- **seat_label_or_number** — only if specific seat assignment approved.
- **seat_status** — available/held/booked/blocked (if approved).

#### Reservation
- **reservation_id**.
- **booking_id**.
- **inventory_unit_id**.
- **from_stop_sequence**, **to_stop_sequence** — journey segment endpoints.
- **quantity** — positive integer.
- **seat_reference(s)** — conditional; required only if specific seat assignment approved.
- **state** — committed allocation in MVP; held/released/expired states deferred to next iteration.
- **expires_at** — not used in MVP; deferred with hold model.
- **created_at**, **updated_at**.

### 5.4 Booking / Payment / Notification

#### Booking
- **booking_id**.
- **user_id**.
- **schedule_id**.
- **origin_stop_sequence**, **destination_stop_sequence**.
- **quantity**.
- **state** — approved lifecycle TBD.
- **total_amount** — if pricing confirmed; no fares invented.
- **idempotency_key_reference** — if duplicate submission guard approved.
- **created_at**, **updated_at**.

#### BookingDetail
- **booking_detail_id**.
- **booking_id**.
- **passenger_name/contact/document fields** — exact fields TBD (REQ-010).
- **ticket_reference** — format TBD.

#### PaymentAttempt
- **payment_attempt_id**.
- **booking_id**.
- **amount**.
- **status** — initiated/success/failed/timeout/canceled; exact states TBD.
- **provider_reference** — only if real gateway approved; no provider invented.
- **idempotency_key_reference**.
- **created_at**, **updated_at**.

#### PaymentEvent
- **payment_event_id**.
- **payment_attempt_id**.
- **event_type** — success/failure/timeout/callback.
- **event_payload_reference** — safe, non-sensitive reference only.
- **received_at**, **processed_at**.
- **processing_state** — received/processed/ignored_duplicate/failed.

#### IdempotencyRecord
- **idempotency_key**.
- **operation_type** — booking_create/payment_confirm/etc.
- **request_context_hash** — safe reference/hash; no sensitive raw payload.
- **result_reference** — pointer to created booking/payment outcome.
- **status** — in_progress/completed/failed.
- **created_at**, **expires_at** if applicable.

#### EmailEvent
- **email_event_id**.
- **event_type** — booking confirmation/payment receipt/etc.; TBD (REQ-011).
- **recipient_reference** — minimized PII.
- **template_reference**.
- **status** — pending/sent/failed/ignored.
- **attempt_count**.
- **created_at**, **last_attempt_at**.

#### AuditEvent
- **audit_event_id**.
- **actor_id**, **actor_role**.
- **entity_type**, **entity_id**.
- **action**, **from_state**, **to_state**.
- **correlation_id**.
- **created_at**.
- Sensitive payloads excluded.

---

## 6. Relationships

Logical relationships are shown in `docs/05-database/ERD.md` with Mermaid. Key relationships:

- A **Route** has many **RouteStops**; each RouteStop references one **Station**.
- A **Train** has many **Schedules**.
- A **Schedule** follows one **Route** and has many **ScheduleStops**.
- A **Schedule** has one or more **InventoryUnits** depending on approved granularity.
- An **InventoryUnit** has many **Reservations**.
- A **Booking** has one or more **Reservations** and one or more **BookingDetails**.
- A **Booking** has many **PaymentAttempts**.
- A **PaymentAttempt** has many **PaymentEvents**.
- A **Booking** may trigger many **EmailEvents**.
- State changes may create **AuditEvents**.

---

## 7. Journey-Specific Seat Availability

### 7.1 Inventory Granularity Options

| Option | Meaning | Pros | Cons | Status |
|---|---|---|---|---|
| **Full schedule/departure unit (proposed fallback)** | Each ticket consumes one unit from the schedule's 100-seat capacity regardless of origin/destination | Simple; matches “max 100 seats” simplicity; fewer race conditions | Does not allow seat reuse between non-overlapping segments | Proposed pending REQ-008 |
| **Segment-based units** | Availability tracked per stop-to-stop segment; capacity enforced per segment | More realistic for intermediate stations; allows reuse on disjoint segments | More complex invariants and concurrency; requires stop-order logic and more tests | Unknown; requires approval |
| **Per train only** | Capacity shared across all dates/schedules for a train | Extremely simple | Incorrect for separate journey dates/departures; not recommended | Reject unless explicitly confirmed |
| **Per seat-specific units** | Assign physical seats by label/number | Realistic ticket assignment | Requires seat map/seat-number rules not confirmed | Conditional/Unknown |

### 7.2 Availability Derivation

For MVP (no holds):

```text
available = capacity - confirmed/current allocations
```

If segment-based inventory is approved later:

```text
available(segment) = segment_capacity - confirmed_allocations_overlapping_segment

Journey availability = minimum available across all journey segments
```

Hold-based formulas are deferred to the next iteration.

### 7.3 Segment Overlap Rule (If Segment-Based Approved)

For journey from stop sequence `S` to stop sequence `E`, a reservation overlaps when:

```text
reservation.from_stop_sequence < E
AND reservation.to_stop_sequence > S
```

This captures segment ranges between ordered stops. Exact inclusive/exclusive semantics require domain confirmation before implementation.

### 7.4 Validation Rules

- Origin stop sequence must be less than destination stop sequence.
- Both stops must belong to the same schedule route/stop list.
- Boarding/alighting permissions must be satisfied if approved.
- Quantity must be positive integer.
- Quantity must not exceed availability for all affected segments/unit.
- Availability checks must occur inside the allocation transaction, not only at search time.

---

## 8. Intermediate Station Segments

### 8.1 Data Representation

- Route and schedule stop order are represented by `stop_sequence`.
- A journey uses `origin_stop_sequence` and `destination_stop_sequence`.
- Segments are the ordered stop-to-stop ranges between those endpoints.
- `SegmentInventory`, if approved, stores counts per segment range.

### 8.2 Example (Non-Official)

```text
Stops: A(seq 1) → B(seq 2) → C(seq 3) → D(seq 4)

Journey B→D:
segments = [B→C, C→D]

Existing reservation A→C overlaps:
- overlaps B→C
- does not overlap C→D

If segment-based inventory approved:
- B→C capacity must account for existing A→C reservation
- C→D capacity need not account for A→C reservation
```

### 8.3 Open Questions

- Can passengers book from/to intermediate stops in MVP? (REQ-001/REQ-007)
- Are boarding/alighting permissions required at each stop?
- Is segment-level seat reuse a confirmed business rule?
- How are schedule changes/stop-order changes handled after bookings exist?

---

## 9. Concurrent Reservations

### 9.1 Core Critical Section

The database must make the following one atomic operation:

1. Read current availability for the affected inventory unit/segments.
2. Verify quantity fits availability.
3. Create reservation record(s).
4. Update booked/held counters or locked segment records.
5. Create booking in approved initial state.
6. Record idempotency result.
7. Commit or roll back entirely.

### 9.2 Recommended Constraints

| Constraint | Purpose | Status |
|---|---|---|
| Unique booking idempotency key per operation | Prevent duplicate booking creation | Proposed (REQ-013) |
| Unique payment event/provider reference | Prevent duplicate payment processing | Proposed (REQ-003/013) |
| Capacity invariant check | booked + held <= capacity | Confirmed |
| Positive quantity check | Reject invalid quantities | Confirmed |
| Lifecycle transition validation | Prevent invalid booking/payment states | Proposed |
| Reservation uniqueness constraint | Prevent duplicate seat/seat-unit allocation | Conditional, see below |

### 9.3 Concurrency Mechanisms

- **MongoDB selected**: single-document atomic conditional updates as the primary inventory guard.
- **MongoDB transactions**: use for multi-document booking/reservation/payment consistency where required; keep transactions short.
- **Unique indexes**: required for idempotency keys and payment/booking duplicate prevention.
- **Mandatory testing**: concurrency tests for last-seat and duplicate-submission scenarios.
- **Avoid**: application-level counters, read-then-write without atomic conditional update, or trusting availability displayed earlier.

---

## 10. Duplicate Seat Prevention

### 10.1 Ambiguity

The MVP confirms no seat class and 100-seat capacity, but **specific seat assignment/seat numbers are not confirmed**. Therefore “duplicate seat prevention” has two interpretations:

| Interpretation | Rule | Status |
|---|---|---|
| **Capacity-unit allocation** | Prevent more than 100 seat units from being allocated for the same journey inventory/segments | Confirmed invariant |
| **Physical seat assignment** | Prevent two bookings from assigning the same physical seat label/number for overlapping journeys | Conditional/Unknown; requires seat-number rules |

### 10.2 Capacity-Unit Duplicate Prevention

- Each accepted booking creates reservation record(s) that consume availability.
- Retrying the same booking request must not create a second reservation set (idempotency).
- Failed bookings must not leave ghost reservations.
- Rejected over-capacity attempts must roll back entirely.

### 10.3 Physical Seat Duplicate Prevention (Conditional)

If seat numbers are approved:

- A seat may be allocated to at most one active reservation for overlapping journey segments.
- Unique constraint must consider inventory unit, seat reference, and overlapping segment ranges; exact enforcement depends on database product.
- Non-overlapping segment reuse requires explicit approval and careful queries.

### 10.4 Acceptance Criteria

- Duplicate booking submit creates one booking and one reservation set.
- Concurrent attempts for last seat(s) produce only capacity-compliant successes.
- No two active reservations reference the same physical seat for overlapping segments.
- Rejected attempts leave no reservation, hold, or counter mutation.

---

## 11. Booking and Payment Consistency

### 11.1 Invariants

- Every payment attempt belongs to exactly one booking.
- A booking’s paid/confirmed state requires a recorded successful payment outcome, per approved lifecycle.
- A successful payment must not result in two confirmed bookings.
- A failed/timeout payment must not be treated as success unless explicitly reconciled under approved rules.
- Email delivery outcome does not determine booking/payment success.

### 11.2 Consistency Patterns

| Pattern | Use | Status |
|---|---|---|
| Atomic inventory conditional update | Prevents overbooking before creating booking/payment records | Selected |
| MongoDB transaction where needed | Keeps booking/reservation/payment docs consistent | Selected in principle |
| Immediate payment completion | Confirms purchase in the same checkout flow | Accepted MVP direction |
| Idempotency records / unique indexes | Prevent duplicate purchases and duplicate payment effects | Proposed pending REQ-013 |
| State transition guard | Prevent invalid lifecycle jumps | Proposed |
| Email event logging | Trigger approved email after committed booking/payment | Proposed |

### 11.3 Transaction Sequence (Logical — MVP Direct Purchase)

```mermaid
sequenceDiagram
    participant Client
    participant App
    participant DB as MongoDB Atlas
    participant PaymentAdapter
    participant EmailAdapter

    Client->>App: Submit purchase request
    App->>DB: Check idempotency key
    App->>DB: Atomic conditional inventory update
    alt Availability sufficient
        App->>PaymentAdapter: Process immediate mock/approved payment
        PaymentAdapter-->>App: Success outcome
        App->>DB: Create booking + reservation + payment records consistently
        App->>DB: Commit transaction where needed
        App->>EmailAdapter: Send approved email
        EmailAdapter-->>App: Delivery outcome
        App->>DB: Log email outcome
        App-->>Client: Ticket confirmed
    else Availability insufficient
        App-->>Client: Availability error
    end
```

> If payment failure/timeout is selected as a supported MVP scenario, REQ-012 must define rollback/reconciliation behavior before implementation.

### 11.4 Failure Handling Requirements

- Transaction failure rolls back all booking/reservation/counter changes.
- Payment success recorded but booking transition failure must be retryable/reconcilable.
- Duplicate payment callback is ignored or processed once.
- Payment timeout follows approved REQ-012 rule; no confirmed state without valid success.
- Email failure never rolls back confirmed booking/payment.

---

## 12. Indexing Strategy (Logical)

> MongoDB is selected, but physical index definitions are deferred until query patterns and inventory granularity are approved.

| Index Purpose | Fields / Concepts | Status |
|---|---|---|
| User identity lookup | `email_or_identity` unique | Proposed |
| Schedule search | `route_id`, `journey_date_or_departure_reference`, `status` | Proposed |
| Stop lookup by schedule | `schedule_id`, `stop_sequence` | Proposed |
| Route stop ordering | `route_id`, `stop_sequence` | Proposed |
| Inventory lookup | `schedule_id` or approved inventory unit fields | Proposed; granularity TBD |
| Reservation lookup by booking | `booking_id` | Proposed |
| Reservation overlap search | `inventory_unit_id`, `from_stop_sequence`, `to_stop_sequence`, `state` | Proposed if segment-based |
| Payment lookup by booking | `booking_id`, `status` | Proposed |
| Payment idempotency | `provider_reference` or `idempotency_key` unique | Proposed |
| Booking idempotency | `idempotency_key` unique with operation scope | Proposed |
| Email event retry | `status`, `attempt_count`, `created_at` | Proposed |
| Audit queries | `actor_id`, `entity_type`, `entity_id`, `created_at` | Proposed |

### Indexing Cautions

- Avoid indexing sensitive raw payloads.
- Do not over-index low-value fields in MVP.
- Hot inventory updates should use narrow rows/records to reduce lock contention.
- Query plans for segment-overlap searches require testing under demo data volume.

---

## 13. Validation Requirements by Entity

| Entity | Validation |
|---|---|
| User | Required identity; role must be Passenger/Operator/Admin; credential secrets never stored raw. |
| Station/Route/Stop | Stop sequence unique within route/schedule; origin before destination; valid station references. |
| Schedule | Capacity equals approved value (100) unless changed by approved decision; valid route/train references. |
| InventoryUnit | allocated <= capacity; counters non-negative; status consistent with counts; no hold counters in MVP. |
| SegmentInventory | segment capacity positive; allocations <= capacity; stop range valid. |
| Reservation | quantity > 0; valid journey range; state valid; seat references unique if seats approved. |
| Booking | valid user/schedule; origin/destination valid; quantity > 0; state transition valid. |
| BookingDetail | required fields TBD (REQ-010); PII handling rules TBD. |
| PaymentAttempt | amount matches booking; status valid; one booking association; provider refs valid if real. |
| PaymentEvent | event type valid; duplicate detection; no sensitive payload stored. |
| IdempotencyRecord | key unique per operation/scope; request hash safe; result reference valid. |
| EmailEvent | event type approved; recipient minimized; retry count bounded. |
| AuditEvent | actor/action/entity present; no secrets/PII payloads. |

---

## 14. Acceptance Criteria for Database Design

| AC ID | Criteria | Status |
|---|---|---|
| DB-AC-001 | No database design artifact contains physical schema/DDL/application code. | Confirmed |
| DB-AC-002 | MongoDB vs relational trade-offs are documented and MongoDB selection recorded. | Confirmed |
| DB-AC-003 | Journey-specific availability handles origin/destination stop sequences and intermediate segments. | Proposed |
| DB-AC-004 | Concurrent reservation allocation is atomic and cannot exceed capacity. | Confirmed requirement |
| DB-AC-005 | Duplicate booking/payment submissions do not create duplicate reservations/confirmations. | Proposed pending REQ-013 |
| DB-AC-006 | Booking/payment/email states remain consistent under failures. | Confirmed/Partially blocked |
| DB-AC-007 | Specific seat numbering/duplicate physical seat prevention is clearly marked conditional/unknown. | Confirmed |
| DB-AC-008 | Index strategy covers major lookup paths without sensitive data indexing. | Proposed |
| DB-AC-009 | Validation rules cover all critical entities, with TBD markers for unresolved fields. | Proposed |

---

## 15. Open Questions Blocking Finalization

| ID | Question | Impact |
|---|---|---|
| REQ-008 | Inventory unit granularity | Core inventory model and transaction target |
| UBR-004 | Segment-level seat reuse | Need SegmentInventory vs full-schedule counters |
| REQ-012 | Payment failure/timeout/cancel behavior | Booking/payment state fields and rollback rules |
| REQ-003 | Mock vs real payment | PaymentAttempt/PaymentEvent fields and verification |
| REQ-010 | Passenger/booking detail fields; specific seat assignment | BookingDetail and Seat model |
| REQ-011 | Email event types | EmailEvent templates/triggers |
| REQ-013 | Idempotency rules | IdempotencyRecord uniqueness/TTL |
| REQ-016 | MongoDB physical design details | Indexes, update filters, transaction boundaries |
| REQ-015 | Exact Vercel server runtime | MongoDB connection strategy |
| REQ-018 | Timezone/date/cutoff rules | Schedule time fields and validation |
