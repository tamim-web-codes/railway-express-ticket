# Entity Relationship Diagram (ERD)

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for approval — MongoDB logical ERD; no physical schema, DDL, or code
- **Related docs**: `docs/05-database/DATABASE-DESIGN.md`, `docs/05-database/INDEXING-STRATEGY.md`, `docs/05-database/TRANSACTION-STRATEGY.md`
- **Scope**: Logical collections, embedded documents, and references.

---

## 0. Decision Boundaries Reflected Here

| Item | Status in Diagram |
|---|---|
| MongoDB Atlas, Better Auth, server-side RBAC | Reflected as selected direction. |
| `users`, `sessions`, `accounts`, `verificationTokens` | Reflected as Better Auth adapter-owned. |
| Direct availability-based purchase with immediate payment | Reflected in core booking/payment path. |
| Temporary holds and expiry | Shown only in the future/conditional diagram. |
| Refunds | Shown only in the future/conditional diagram. |
| Physical seats and segment claims | Shown as conditional; required only if seat assignment/segment reuse is approved. |
| Cancel/waitlist | Excluded. |

> The request asks for holds and refunds, but confirmed MVP scope excludes them. They are shown for forward compatibility only.

---

## 1. Legend

- **Solid core entities**: MVP-relevant logical collections.
- **Conditional entities**: Entities that exist only after a related decision is approved (`seats`, `seatSegmentClaims`, optionally `coaches`).
- **Future entities**: `holds`, `refunds`; not part of MVP implementation.
- **Embedded documents**: `routeStops`, `scheduleStops`, `passengers` are shown as logical entities but are embedded in their parent MongoDB documents.
- **References**: Plain `objectId` / adapter-defined identifiers; no `DBRef`.

---

## 2. Core MongoDB ERD — MVP Direction

```mermaid
erDiagram
    ROLE ||--o{ USER : assigned_to
    USER ||--o{ SESSION : has
    USER ||--o{ ACCOUNT : links
    USER ||--o{ VERIFICATION_TOKEN : uses

    STATION ||--o{ ROUTE_STOP : appears_in
    ROUTE ||--o{ ROUTE_STOP : contains
    ROUTE ||--o{ SCHEDULE : used_by
    TRAIN ||--o{ COACH : optional_coaches
    TRAIN ||--o{ SCHEDULE : operates
    SCHEDULE ||--o{ SCHEDULE_STOP : has
    SCHEDULE ||--o{ SEAT_INVENTORY : has

    SEAT_INVENTORY ||--o{ SEAT : optional_seats
    SEAT ||--o{ SEAT_SEGMENT_CLAIM : optional_claims

    USER ||--o{ BOOKING : places
    BOOKING ||--o{ PASSENGER : embeds
    BOOKING ||--o{ PAYMENT : paid_by
    PAYMENT ||--o{ PAYMENT_EVENT : records
    BOOKING ||--o{ EMAIL_EVENT : triggers
    BOOKING ||--o{ AUDIT_EVENT : observed_by
    IDEMPOTENCY_RECORD ||--o{ BOOKING : result_reference
    IDEMPOTENCY_RECORD ||--o{ PAYMENT : result_reference

    USER {
        objectId_or_adapter_id id PK
        string email UK
        string name
        string role
        string status
        datetime createdAt
        datetime updatedAt
    }

    ROLE {
        string name PK
        string permissions
    }

    SESSION {
        objectId_or_adapter_id id PK
        objectId_or_adapter_id userId FK
        string tokenHash
        datetime expiresAt
    }

    ACCOUNT {
        objectId_or_adapter_id id PK
        objectId_or_adapter_id userId FK
        string providerId
        string providerAccountId
    }

    VERIFICATION_TOKEN {
        objectId_or_adapter_id id PK
        string identifier
        string tokenHash
        datetime expiresAt
    }

    STATION {
        objectId id PK
        string name
        string code
        bool active
    }

    ROUTE {
        objectId id PK
        string code UK
        objectId originStationId FK
        objectId destinationStationId FK
        bool active
    }

    ROUTE_STOP {
        objectId id PK
        objectId routeId FK
        objectId stationId FK
        int stopSequence
        bool allowsBoarding
        bool allowsAlighting
    }

    TRAIN {
        objectId id PK
        string number UK
        string name
        bool active
    }

    COACH {
        objectId id PK
        objectId trainId FK
        string code
        int capacity
        bool active
    }

    SCHEDULE {
        objectId id PK
        objectId trainId FK
        objectId routeId FK
        datetime serviceDate
        datetime departureAtUtc
        datetime arrivalAtUtc
        int capacity
        string status
    }

    SCHEDULE_STOP {
        objectId id PK
        objectId scheduleId FK
        objectId stationId FK
        int routeStopSequence
        int scheduleStopSequence
        datetime arrivalAtUtc
        datetime departureAtUtc
    }

    SEAT_INVENTORY {
        objectId id PK
        objectId scheduleId FK
        string inventoryUnitType
        int capacity
        int allocatedCount
        int heldCount
        int availableCount
        string status
    }

    SEAT {
        objectId id PK
        objectId inventoryUnitId FK
        objectId coachId FK
        string label
        bool active
    }

    SEAT_SEGMENT_CLAIM {
        objectId id PK
        objectId inventoryUnitId FK
        objectId seatId FK
        int segmentOrdinal
        int fromScheduleStopSequence
        int toScheduleStopSequence
        string state
        objectId claimGroupId
        string holderType
        objectId holderId
        datetime expiresAt
    }

    BOOKING {
        objectId id PK
        string reference UK
        objectId_or_adapter_id userId FK
        objectId scheduleId FK
        objectId inventoryUnitId FK
        int fromStopSequence
        int toStopSequence
        int quantity
        objectId claimGroupId
        string state
        decimal totalAmount
        string currency
        string idempotencyKey
        datetime createdAt
        datetime updatedAt
    }

    PASSENGER {
        objectId id PK
        objectId bookingId FK
        string name
        object contact
        string ticketReference
        string seatLabel
    }

    PAYMENT {
        objectId id PK
        objectId bookingId FK
        decimal amount
        string currency
        string status
        string methodType
        string providerReference
        string scopeId
        string idempotencyKey
        datetime createdAt
        datetime resolvedAt
    }

    PAYMENT_EVENT {
        objectId id PK
        objectId paymentId FK
        string eventType
        string provider
        string providerEventId
        string processingState
        object safeMetadata
        datetime receivedAt
        datetime processedAt
    }

    IDEMPOTENCY_RECORD {
        objectId id PK
        string operationType
        string scopeId
        string idempotencyKey
        string requestHash
        string state
        objectId resultReference
        datetime expiresAt
    }

    EMAIL_EVENT {
        objectId id PK
        string eventType
        string entityType
        objectId entityId
        string recipientReference
        string templateReference
        string status
        int attemptCount
    }

    AUDIT_EVENT {
        objectId id PK
        objectId_or_adapter_id actorId
        string actorRole
        string entityType
        objectId entityId
        string action
        string fromState
        string toState
        string correlationId
        datetime createdAt
    }
```

### Core Diagram Notes

1. `ROUTE_STOP`, `SCHEDULE_STOP`, and `PASSENGER` are logical entities shown for clarity; in MongoDB they are embedded arrays in `routes`, `schedules`, and `bookings`.
2. `SEAT` and `SEAT_SEGMENT_CLAIM` are conditional. If physical seat assignment is not approved, omit them and use `SEAT_INVENTORY` counters only.
3. `heldCount` exists on `SEAT_INVENTORY` only as a future placeholder; it remains 0 in MVP.
4. `IDEMPOTENCY_RECORD.resultReference` logically points to at most one result entity for the operation.
5. `EMAIL_EVENT` and `AUDIT_EVENT` are records, not controllers of booking/payment state.

---

## 3. Conditional Segment Claim View

This diagram shows the critical overlap-prevention model if physical seats are approved.

```mermaid
erDiagram
    SEAT_INVENTORY ||--o{ SEAT : contains
    SEAT ||--o{ SEAT_SEGMENT_CLAIM : has_one_per_segment
    BOOKING ||--o{ SEAT_SEGMENT_CLAIM : claims_via_claimGroupId

    SEAT_SEGMENT_CLAIM {
        objectId id PK
        objectId inventoryUnitId FK
        objectId seatId FK
        int segmentOrdinal
        string state
        objectId claimGroupId
        string holderType
        objectId holderId
    }
```

### Segment Claim Rule

For stops `S1 → S2 → S3 → S4`:

```text
Journey S2 → S4 claims segmentOrdinal 2 and 3.
Journey S1 → S2 claims segmentOrdinal 1.
Journey S2 → S3 claims segmentOrdinal 2.

Therefore:
- S2→S4 and S1→S2 may use the same physical seat.
- S2→S4 and S2→S3 may not use the same physical seat.
```

The unique atomic unit is:

```text
(inventoryUnitId, seatId, segmentOrdinal)
```

---

## 4. Journey and Segment Flow

```mermaid
flowchart LR
    S1[Stop seq 1] --> S2[Stop seq 2] --> S3[Stop seq 3] --> S4[Stop seq 4]

    J1[Journey: stop 2 to stop 4] --> Seg23[Segment 2-3]
    J1 --> Seg34[Segment 3-4]

    R1[Seat claim group] --> C23[Claim: seat X, segment 2-3]
    R1 --> C34[Claim: seat X, segment 3-4]

    C23 --> Inv[Seat inventory]
    C34 --> Inv
```

---

## 5. Reservation Integrity View

```mermaid
flowchart TD
    Booking[Booking] --> ClaimGroup[Claim group]
    ClaimGroup --> Inventory[Seat inventory]
    ClaimGroup --> SegmentClaims[Seat segment claims]
    Inventory --> InvInvariant{{allocated + held <= capacity}}
    SegmentClaims --> ClaimInvariant{{one active holder per seat segment}}
    Booking --> Payment[Payment]
    Payment --> PayInvariant{{no confirmed booking without payment success}}
    Booking --> Idem[Idempotency record]
    Idem --> DupInvariant{{one effective booking per scoped key}}
```

---

## 6. Future-Only Diagram — Holds and Refunds

```mermaid
erDiagram
    USER ||--o{ HOLD : creates
    HOLD ||--o{ SEAT_SEGMENT_CLAIM : holds
    HOLD ||--o| BOOKING : confirms_to
    PAYMENT ||--o{ REFUND : future_refunds

    HOLD {
        objectId id PK
        objectId_or_adapter_id userId FK
        objectId inventoryUnitId FK
        int fromStopSequence
        int toStopSequence
        int quantity
        objectId claimGroupId
        string state
        datetime expiresAt
        objectId confirmedBookingId FK
        string scopeId
        string idempotencyKey
    }

    REFUND {
        objectId id PK
        objectId paymentId FK
        objectId bookingId FK
        decimal amount
        string status
        string reasonCode
        string providerRefundReference
        string scopeId
        string idempotencyKey
    }
```

### Future Diagram Notes

- `HOLD` and `REFUND` are **not MVP entities**.
- Hold expiry and refund policies are unresolved; no duration, eligibility, or amount rules are assumed.
- TTL deletion must not be the sole seat-release mechanism.

---

## 7. Hold Expiry Flow — Future Only

```mermaid
flowchart TD
    H[Active hold] --> Check{Expired or failed?}
    Check -->|No| Active[Keep held claims]
    Check -->|Yes| Expire[Conditional active to expired transition]
    Expire --> Release[Release claims using claimGroupId guard]
    Release --> Counter[Decrement heldCount exactly once]
    Counter --> Done[Expired state persisted]
    Expire -->|Already expired| Ignore[Ignore duplicate expiry]
```

---

## 8. Relationship Notes

| Relationship | Cardinality | Status | Notes |
|---|---|---|---|
| `ROLE` → `USER` | 1:N | Confirmed values; model proposed | Role string on `users`; permissions enforced server-side. |
| `USER` → auth collections | 1:N | Better Auth adapter-owned | Exact field shape follows adapter version. |
| `STATION` → `ROUTE_STOP` | 1:N | Proposed | `ROUTE_STOP` embedded in `routes`. |
| `ROUTE` → `SCHEDULE` | 1:N | Proposed | Schedule references one route. |
| `TRAIN` → `SCHEDULE` | 1:N | Proposed | No official timetable claim. |
| `TRAIN` → `COACH` | 0:N | Conditional | Needed only if physical seats/coaches approved. |
| `SCHEDULE` → `SEAT_INVENTORY` | 1:1 proposed | Pending REQ-008 | Alternative granularity may change this. |
| `SEAT_INVENTORY` → `SEAT` | 0:N | Conditional | Pending REQ-010. |
| `SEAT` → `SEAT_SEGMENT_CLAIM` | 0:N | Conditional | One claim doc per seat per segment. |
| `USER` → `BOOKING` | 1:N | Proposed | No per-person ticket limit. |
| `BOOKING` → `PASSENGER` | 1:N embedded | Fields pending REQ-010 | Passenger count must match quantity. |
| `BOOKING` → `PAYMENT` | 1:N | Proposed | Retries may create multiple attempts. |
| `PAYMENT` → `PAYMENT_EVENT` | 1:N | Proposed | Duplicate provider events guarded. |
| `HOLD` → `BOOKING` | 0/1:1 | Future only | Confirmation converts hold to booking. |
| `PAYMENT` → `REFUND` | 0:N | Future only | Refunds out of MVP scope. |

---

## 9. ERD Acceptance Criteria

| AC ID | Criteria | Status |
|---|---|---|
| ERD-AC-001 | Covers identity/auth, stations, trains/coaches, routes, schedules, inventory, bookings/passengers, payments, email, and audit. | Confirmed |
| ERD-AC-002 | Holds and refunds are visibly marked future/conditional. | Confirmed |
| ERD-AC-003 | Physical seat/seat-segment entities are clearly conditional. | Confirmed |
| ERD-AC-004 | Model supports journey endpoints via stop sequences. | Proposed |
| ERD-AC-005 | Overlap prevention is represented by unique seat-segment claim units. | Proposed conditional |
| ERD-AC-006 | Duplicate booking/payment prevention is represented by idempotency records and unique constraints. | Proposed pending REQ-013 |
| ERD-AC-007 | No cancellation or waitlist entities are included. | Confirmed |
| ERD-AC-008 | No physical schema, DDL, or application code included. | Confirmed |

---

## 10. Open Decisions Affecting This ERD

| ID | Decision | Impact |
|---|---|---|
| DB-OPEN-001 | Confirm AD-005..AD-007 interpretation. | ADR traceability. |
| DB-OPEN-002 | Confirm holds/refunds remain future-only. | Whether future entities are implemented. |
| REQ-008 | Inventory unit granularity. | `SCHEDULE` → `SEAT_INVENTORY` cardinality. |
| REQ-010 | Passenger fields and physical seat selection. | `PASSENGER`, `SEAT`, `SEAT_SEGMENT_CLAIM`. |
| BR-JS-003 | Segment-level seat reuse. | Need for `SEAT_SEGMENT_CLAIM`. |
| REQ-003 | Mock vs real payment. | `PAYMENT_EVENT` provider fields. |
| REQ-012 | Payment failure/timeout behavior. | Booking/payment lifecycle. |
| REQ-013 | Idempotency key scope. | `IDEMPOTENCY_RECORD` uniqueness. |
| REQ-011 | Email events. | `EMAIL_EVENT` types/templates. |
