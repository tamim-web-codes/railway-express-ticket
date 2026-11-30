# Entity Relationship Diagram (ERD)

## Bangladesh Railway Ticket Booking System

- **Document status**: Revised draft — MongoDB selected; logical ERD pending remaining approvals
- **Related docs**: `docs/05-database/DATABASE-DESIGN.md`, `docs/04-architecture/ARCHITECTURE-DECISIONS.md`
- **Scope**: Logical entities and relationships only; no physical schema, DDL, or code.

## Decision Update

- MongoDB Atlas is selected.
- MVP uses direct availability-based purchase with immediate payment.
- No 10-minute hold/expiry in MVP; hold/expiry fields and states are future-iteration concepts.
- Hold-related fields in this ERD are retained only as conditional future design notes.

## Legend

- **Required (proposed)** — needed for MVP design but exact fields may be blocked.
- **Conditional** — exists only if a related business rule is approved (e.g., `Seat`, `SegmentInventory`).
- **Blocked** — cannot be finalized until open questions are resolved.

## 1. Core ERD

```mermaid
erDiagram
    USER ||--o{ BOOKING : places
    ROLE ||--o{ USER : assigned_to

    STATION ||--o{ ROUTE_STOP : appears_in
    ROUTE ||--o{ ROUTE_STOP : contains
    ROUTE ||--o{ SCHEDULE : used_by
    TRAIN ||--o{ SCHEDULE : operates

    SCHEDULE ||--o{ SCHEDULE_STOP : has
    STATION ||--o{ SCHEDULE_STOP : served_by
    SCHEDULE ||--o{ INVENTORY_UNIT : has

    INVENTORY_UNIT ||--o{ SEGMENT_INVENTORY : optional_segments
    INVENTORY_UNIT ||--o{ SEAT : optional_physical_seats
    INVENTORY_UNIT ||--o{ RESERVATION : tracks

    BOOKING ||--o{ RESERVATION : consumes
    BOOKING ||--o{ BOOKING_DETAIL : includes
    BOOKING ||--o{ PAYMENT_ATTEMPT : paid_by
    PAYMENT_ATTEMPT ||--o{ PAYMENT_EVENT : has
    BOOKING ||--o{ EMAIL_EVENT : triggers

    USER {
        string user_id PK
        string email_or_identity UK
        string credential_reference
        string role FK
        string status
        datetime created_at
        datetime updated_at
    }

    ROLE {
        string role_name PK
        string permissions
    }

    STATION {
        string station_id PK
        string station_name
        string station_code_or_reference
        boolean active_flag
    }

    ROUTE {
        string route_id PK
        string origin_station_id FK
        string destination_station_id FK
        string route_name_or_reference
        boolean active_flag
    }

    ROUTE_STOP {
        string route_stop_id PK
        string route_id FK
        string station_id FK
        int stop_sequence
        boolean allows_boarding
        boolean allows_alighting
    }

    TRAIN {
        string train_id PK
        string train_name_or_number
        boolean active_flag
    }

    SCHEDULE {
        string schedule_id PK
        string train_id FK
        string route_id FK
        string journey_date_or_departure_reference
        string departure_reference
        string arrival_reference
        int capacity
        string status
    }

    SCHEDULE_STOP {
        string schedule_stop_id PK
        string schedule_id FK
        string station_id FK
        string route_stop_id FK
        int stop_sequence
        string scheduled_arrival_reference
        string scheduled_departure_reference
        boolean boarding_allowed
        boolean alighting_allowed
    }

    INVENTORY_UNIT {
        string inventory_unit_id PK
        string schedule_id FK
        int capacity
        int booked_count
        int held_count
        string version_or_lock_reference
        string status
    }

    SEGMENT_INVENTORY {
        string segment_inventory_id PK
        string inventory_unit_id FK
        int from_stop_sequence
        int to_stop_sequence
        int segment_capacity
        int segment_booked_count
        int segment_held_count
    }

    SEAT {
        string seat_id PK
        string inventory_unit_id FK
        string seat_label_or_number
        string seat_status
    }

    RESERVATION {
        string reservation_id PK
        string booking_id FK
        string inventory_unit_id FK
        int from_stop_sequence
        int to_stop_sequence
        int quantity
        string seat_reference
        string state
        datetime expires_at
        datetime created_at
        datetime updated_at
    }

    BOOKING {
        string booking_id PK
        string user_id FK
        string schedule_id FK
        int origin_stop_sequence
        int destination_stop_sequence
        int quantity
        string state
        string total_amount
        string idempotency_key_reference UK
        datetime created_at
        datetime updated_at
    }

    BOOKING_DETAIL {
        string booking_detail_id PK
        string booking_id FK
        string passenger_name
        string contact
        string document_fields
        string ticket_reference
    }

    PAYMENT_ATTEMPT {
        string payment_attempt_id PK
        string booking_id FK
        string amount
        string status
        string provider_reference
        string idempotency_key_reference UK
        datetime created_at
        datetime updated_at
    }

    PAYMENT_EVENT {
        string payment_event_id PK
        string payment_attempt_id FK
        string event_type
        string event_payload_reference
        datetime received_at
        datetime processed_at
        string processing_state
    }

    EMAIL_EVENT {
        string email_event_id PK
        string booking_id FK
        string event_type
        string recipient_reference
        string template_reference
        string status
        int attempt_count
        datetime created_at
        datetime last_attempt_at
    }
```

## 2. Relationship Notes

| Relationship | Cardinality | Notes |
|---|---|---|
| USER → BOOKING | 1:N | A user may place many bookings. |
| ROLE → USER | 1:N | Role values confirmed; permissions unresolved (REQ-006). |
| ROUTE → ROUTE_STOP | 1:N | Ordered stops define route direction. |
| STATION → ROUTE_STOP | 1:N | Same station can appear in different routes. |
| SCHEDULE → SCHEDULE_STOP | 1:N | Stop order for a specific schedule/departure. |
| SCHEDULE → INVENTORY_UNIT | 1:N or 1:1 | Depends on REQ-008 inventory granularity. |
| INVENTORY_UNIT → SEGMENT_INVENTORY | 0:N | Conditional on segment-level seat reuse approval. |
| INVENTORY_UNIT → SEAT | 0:N | Conditional on specific seat assignment approval. |
| BOOKING → RESERVATION | 1:N | One booking may reserve multiple units/segments/tickets. |
| BOOKING → PAYMENT_ATTEMPT | 1:N | Retries may create multiple attempts; only valid success confirms. |
| PAYMENT_ATTEMPT → PAYMENT_EVENT | 1:N | Callbacks/outcomes; duplicate guard required. |
| BOOKING → EMAIL_EVENT | 1:N | Event types pending REQ-011. |

## 3. Conditional Entities

### 3.1 SegmentInventory

```mermaid
erDiagram
    INVENTORY_UNIT ||--o{ SEGMENT_INVENTORY : optional
    SEGMENT_INVENTORY {
        string segment_inventory_id PK
        string inventory_unit_id FK
        int from_stop_sequence
        int to_stop_sequence
        int segment_capacity
        int segment_booked_count
        int segment_held_count
    }
```

- **Status**: Conditional/Unknown.
- **Use case**: Needed only if seat reuse across non-overlapping journey segments is approved.
- **Critical rule**: Availability for a journey is the minimum availability across all overlapping segments.

### 3.2 Seat

```mermaid
erDiagram
    INVENTORY_UNIT ||--o{ SEAT : optional
    SEAT {
        string seat_id PK
        string inventory_unit_id FK
        string seat_label_or_number
        string seat_status
    }
```

- **Status**: Conditional/Unknown.
- **Use case**: Needed only if passengers select specific physical seats/seat numbers.
- **Critical rule**: No two active reservations may allocate the same physical seat for overlapping segments.

## 4. Journey / Segment View

This diagram illustrates how route stops and journey endpoints relate to reservations and optional segment inventory.

```mermaid
flowchart LR
    S1[Stop seq 1] --> S2[Stop seq 2] --> S3[Stop seq 3] --> S4[Stop seq 4]

    J1[Journey: stop 2 to stop 4] --> Seg1[Segment 2-3]
    J1 --> Seg2[Segment 3-4]

    R1[Reservation: from seq 2 to seq 4] --> Inv[Inventory Unit]
    Seg1 --> SI[SegmentInventory optional]
    Seg2 --> SI
    Inv --> SI
```

## 5. Reservation Integrity View

```mermaid
flowchart TD
    Booking[Booking] --> Res[Reservation]
    Res --> Inv[Inventory Unit]
    Res --> Seg[Segment Inventory optional]
    Res --> Seat[Seat optional]
    Inv --> Invariant{{booked + held <= capacity}}
    Seg --> SegInvariant{{segment booked + held <= segment capacity}}
    Seat --> SeatInvariant{{one active seat per overlapping segment}}
```

## 6. Payment Consistency View

```mermaid
flowchart TD
    Booking[Booking] --> PayAttempt[Payment Attempt]
    PayAttempt --> PayEvent[Payment Event]
    PayAttempt --> Idem[Idempotency Record]
    PayEvent --> StateCheck{Valid verified outcome?}
    StateCheck -->|Yes| Confirm[Allow booking transition]
    StateCheck -->|No| Reject[No confirmed state]
    Confirm --> Invariant{{No paid booking without payment success}}
```

## 7. ERD Acceptance Criteria

| AC ID | Criteria | Status |
|---|---|---|
| ERD-AC-001 | ERD covers identity, catalog, inventory, reservation, booking, payment, and email entities. | Confirmed |
| ERD-AC-002 | Conditional entities are clearly marked and not treated as confirmed MVP. | Confirmed |
| ERD-AC-003 | Relationships support journey-specific origin/destination via stop sequence. | Proposed |
| ERD-AC-004 | Model supports segment-level inventory if approved. | Proposed conditional |
| ERD-AC-005 | Model supports duplicate booking/payment prevention through idempotency records and unique keys. | Proposed pending REQ-013 |
| ERD-AC-006 | Model shows booking/payment consistency links and no cancellation/refund/waitlist entities in MVP. | Confirmed |
| ERD-AC-007 | No physical schema types, DDL, or application code included. | Confirmed |
