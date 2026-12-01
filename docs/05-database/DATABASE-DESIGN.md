# Database Design

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for approval — MongoDB logical design; no physical schema, migrations, or database operations defined
- **Owner**: Project Owner
- **Last updated**: 2026-11-30
- **Baseline inputs**: `docs/01-product/PRD.md`, `docs/02-requirements/SRS.md`, `docs/03-domain/BUSINESS-RULES.md`, `docs/04-architecture/SYSTEM-ARCHITECTURE.md`, `docs/04-architecture/ARCHITECTURE-DECISIONS.md`, `docs/requirements/OPEN_QUESTIONS.md`
- **Related docs**: `docs/05-database/ERD.md`, `docs/05-database/INDEXING-STRATEGY.md`, `docs/05-database/TRANSACTION-STRATEGY.md`
- **Scope**: Collections, document structures, BSON types, validation rules, references, relationships, and integrity mechanisms.

---

## 0. Interpretation of “AD-005 through AD-007”

No files named `AD-005`, `AD-006`, or `AD-007` were found in the repository. This document interprets the request as referring to the ADRs in `docs/04-architecture/ARCHITECTURE-DECISIONS.md`:

| Short Reference | ADR | Direction Used in This Design |
|---|---|---|
| AD-005 | ADR-ARCH-005 — Payment strategy | Payment is part of the booking flow; mock vs real provider is still unresolved; no refund behavior in MVP. |
| AD-006 | ADR-ARCH-006 — Email integration | Email events are recorded separately; email failures never determine booking/payment success. |
| AD-007 | ADR-ARCH-007 — Authentication/authorization | Better Auth owns auth collections; server-side RBAC enforces Passenger/Operator/Admin. |

**Approval requested**: Confirm this interpretation or provide the intended AD documents.

---

## 1. Design Status and Scope Boundaries

### 1.1 Confirmed / Accepted Inputs

| Topic | Status | Source |
|---|---|---|
| MongoDB Atlas | Confirmed | Owner decision; ADR-ARCH-002 |
| Official MongoDB Node.js driver or approved integration | Proposed technology boundary | User direction; exact integration approval pending |
| Better Auth MongoDB adapter | Accepted direction | ADR-ARCH-007 |
| Replica set first; sharding only if actual scale requires it | Proposed deployment posture | User direction |
| No Redis or availability cache in MVP | Confirmed design constraint | User direction |
| Max 100 seats per approved inventory unit | Confirmed value; unit granularity unresolved | MVP-003, REQ-008 |
| No seat class | Confirmed | MVP-003 |
| No per-person ticket limit | Confirmed | MVP-004 |
| Direct availability-based purchase with immediate payment | Accepted MVP direction | ADR-ARCH-008 |
| No temporary hold/expiry in MVP | Confirmed | MVP-011, ADR-ARCH-009 |
| No cancellation, refund, or waitlist in MVP | Confirmed | MVP-002, FR-B-007 |
| Email integration included | Confirmed | MVP-006 |
| Three roles: Passenger, Operator, Admin | Confirmed | MVP-005 |

### 1.2 Items Included as Future/Conditional Design Only

The current request asks for temporary seat holds and refunds, but confirmed MVP scope excludes both. They are documented here for forward compatibility only and must not be implemented without a scope-change approval.

| Area | Status | Reason |
|---|---|---|
| `holds` collection | Future/conditional | No 10-minute hold approved for MVP. |
| Hold expiration | Future/conditional | ADR-ARCH-009 deferred to next iteration. |
| `refunds` collection | Future/conditional | Refunds explicitly out of MVP scope. |
| Physical seat numbers / `seats` | Conditional/Unknown | REQ-010 and BR-SA-010 unresolved. |
| Segment-level seat reuse | Conditional/Unknown | REQ-008 and BR-JS-003 unresolved. |
| Real payment provider references | Unknown | REQ-003 unresolved. |

> **No silent scope change**: Hold/refund structures below are design placeholders, not approved MVP collections.

---

## 2. Architectural Data Principles

1. **MongoDB is authoritative for all booking state.** Frontend validation is convenience only; the server revalidates every critical input against MongoDB.
2. **No availability cache.** Search results may be stale; booking-time checks must use current MongoDB state.
3. **Inventory is the only seat-capacity authority.** Bookings do not keep independent copies of available-seat counts.
4. **Atomic conditional writes are mandatory.** Availability checks and mutations must be one database-guarded operation.
5. **Transactions are short.** External payment/email calls must not happen while database transactions are open.
6. **Idempotency is first-class.** Booking creation, payment confirmation, and future webhook/callback handling require unique idempotency guards.
7. **Use manual references, not DBRefs.** Store plain `ObjectId`/adapter-defined identifiers; do not duplicate referenced documents unnecessarily.
8. **Embed only owned, read-together data.** Examples: route stops, schedule stops, booking passengers.
9. **Minimize sensitive data.** Do not store raw secrets, card data, provider payloads, or unnecessary identity documents.
10. **Validate at multiple layers.** Server boundary validation, collection-level BSON validation, and transactional invariants all matter.

---

## 3. Technology Baseline

| Area | Direction | Notes |
|---|---|---|
| Database | MongoDB Atlas | Managed replica set initially. |
| Driver/integration | Official MongoDB Node.js driver or approved integration | Exact choice pending Stage 4 approval. No ODM assumed. |
| Auth collections | Better Auth MongoDB adapter | Adapter owns collection shape/fields; domain design only extends user role metadata. |
| Critical reads | Primary / majority-aware | Do not serve booking decisions from stale secondary reads. |
| Cache layer | None in MVP | No Redis, no in-memory availability cache. |
| Topology | Replica set first | Sharding only after measured scale need; see `INDEXING-STRATEGY.md` and `TRANSACTION-STRATEGY.md`. |

---

## 4. BSON Type Conventions

| Concept | BSON Type | Notes |
|---|---|---|
| Domain identifiers | `objectId` | Stored as `_id` or manual reference fields. |
| Better Auth identifiers | adapter-defined | Often string/ObjectId depending on adapter config; follow adapter exactly. |
| Names/codes/status strings | `string` | Enum-like values validated by server + collection rules. |
| Stop sequence, quantity, capacity | `int32` | Positive integers; no floating-point counts. |
| Money | `decimal128` | Never use `double` for money. Currency field pending REQ-003/REQ-010. |
| Timestamps | `date` | BSON UTC dates; timezone/display rules pending REQ-018. |
| Flags | `bool` | Boolean only. |
| Embedded lists | `array` | Used for route stops, schedule stops, and passengers. |
| Nested value objects | `object` | Used for journey, validation metadata, safe snapshots. |
| Optional cleared values | `null` | Prefer omitting unused fields; `null` only where semantics are clear. |
| Hashes | `string` | Hex digest, e.g., SHA-256 of non-sensitive canonical request data. |
| References | `objectId` / adapter id | Manual references only; avoid `DBRef`. |

---

## 5. Collection Map

| Collection | Purpose | Status |
|---|---|---|
| `users` | Better Auth user identity plus domain `role` | Confirmed direction; adapter-owned fields |
| `sessions`, `accounts`, `verificationTokens` | Better Auth session/provider/verification state | Adapter-owned; exact names/config pending |
| `stations` | Demo/approved station catalog | Proposed |
| `trains` | Train identity/service metadata | Proposed |
| `coaches` | Physical or logical coach grouping under a train | Conditional if physical seats approved; otherwise optional catalog only |
| `routes` | Ordered origin/destination journey path with embedded stops | Proposed |
| `schedules` | Specific train departure/service instance with embedded stop schedule | Proposed; time semantics pending REQ-018 |
| `seatInventory` | Authoritative seat capacity/counters per inventory unit | Required; unit granularity pending REQ-008 |
| `seats` | Physical seat identity within coach/inventory unit | Conditional/Unknown |
| `seatSegmentClaims` | Atomic per-seat/per-segment claim state | Conditional if physical seats/segment reuse approved |
| `holds` | Temporary seat reservation aggregate | Future only; not MVP |
| `bookings` | Booking aggregate with embedded passengers and journey reference | Required; lifecycle details pending REQ-012 |
| `payments` | Payment attempt records | Required; provider details pending REQ-003 |
| `paymentEvents` | Safe payment outcome/callback records for audit/idempotency | Proposed |
| `refunds` | Refund attempts/outcomes | Future only; out of MVP scope |
| `idempotencyRecords` | Duplicate request/callback guard and result pointer | Strongly recommended; REQ-013 pending |
| `emailEvents` | Email trigger and delivery outcome records | Proposed; event types pending REQ-011 |
| `auditEvents` | Safe state-transition/audit records | Proposed; scope pending REQ-017 |

---

## 6. Logical Collection Designs

### 6.1 Authentication and Users

#### `users` — Better Auth owned, domain role extended

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | adapter-defined | Owned by Better Auth adapter. |
| `name` | `string` | Adapter field; exact requirements pending REQ-004/010. |
| `email` | `string` | Adapter field; unique per adapter config. |
| `emailVerified` | `bool` | Adapter field; account lifecycle pending REQ-004. |
| `image` | `string` or `null` | Adapter field if enabled. |
| `role` | `string` | Domain extension: `passenger`, `operator`, or `admin`; server-side RBAC only. |
| `status` | `string` | Proposed: `active`, `disabled`; exact lifecycle pending REQ-004. |
| `createdAt`, `updatedAt` | `date` | Adapter-managed where applicable. |

- **Do not** store plaintext passwords, raw tokens, or provider secrets in domain collections.
- **Do not** trust a client-supplied role. Role assignment is an authorized server operation.
- **Avoid denormalization**: do not copy `role` into every booking; use `auditEvents.actorRole` only when an immutable audit snapshot is needed.

#### `sessions`, `accounts`, `verificationTokens`

- Owned and shaped by the Better Auth MongoDB adapter.
- Exact collection names, token hashing, expiry fields, and indexes must follow the selected adapter version.
- No domain module should write these collections directly.

**Illustrative document — domain-relevant fields only:**

```json
{
  "_id": "user_7f1c",
  "name": "Demo Passenger",
  "email": "passenger@example.test",
  "emailVerified": true,
  "role": "passenger",
  "status": "active",
  "createdAt": "2026-11-30T06:00:00Z",
  "updatedAt": "2026-11-30T06:00:00Z"
}
```

> The string `_id` above is illustrative because Better Auth adapter configuration decides the actual BSON type.

---

### 6.2 Stations

#### `stations`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Domain identifier. |
| `name` | `string` | Required; display name. |
| `code` | `string` | Proposed local/demo reference; no official Bangladesh Railway code assumed. |
| `active` | `bool` | Default `true`. |
| `createdAt`, `updatedAt` | `date` | Required. |

- Station identity must not depend on a mutable display name.
- Duplicate/ambiguous station name handling is unresolved (REQ-001/REQ-007).

**Illustrative document:**

```json
{
  "_id": "6601a0000000000000000001",
  "name": "Dhaka Demo Station",
  "code": "DHA-DEMO",
  "active": true,
  "createdAt": "2026-11-30T06:00:00Z",
  "updatedAt": "2026-11-30T06:00:00Z"
}
```

---

### 6.3 Trains and Coaches

#### `trains`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Domain identifier. |
| `number` | `string` | Demo/approved identifier; not an official timetable claim. |
| `name` | `string` | Optional display name. |
| `active` | `bool` | Required. |
| `createdAt`, `updatedAt` | `date` | Required. |

#### `coaches` — Conditional

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Domain identifier. |
| `trainId` | `objectId` | Reference to `trains._id`. |
| `code` | `string` | Unique within train, e.g., `C1`. |
| `capacity` | `int32` | Positive; must reconcile with approved 100-seat rule if seats are used. |
| `active` | `bool` | Required. |
| `createdAt`, `updatedAt` | `date` | Required. |

- If physical seat assignment is not approved, `coaches` may remain a lightweight catalog entity or be omitted entirely.
- If physical seats are approved, the sum of active coach capacities must not contradict the approved schedule inventory capacity.

**Illustrative document:**

```json
{
  "_id": "6601b0000000000000000001",
  "trainId": "6601a0000000000000000009",
  "code": "C1",
  "capacity": 50,
  "active": true,
  "createdAt": "2026-11-30T06:00:00Z",
  "updatedAt": "2026-11-30T06:00:00Z"
}
```

---

### 6.4 Routes and Intermediate Stops

#### `routes` with embedded `stops[]`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Domain identifier. |
| `code` | `string` | Proposed unique route reference; no official route claim. |
| `name` | `string` | Optional display name. |
| `originStationId` | `objectId` | Must match first stop station reference. |
| `destinationStationId` | `objectId` | Must match last stop station reference. |
| `active` | `bool` | Required. |
| `stops` | `array<object>` | Ordered station references; embedded because read with route. |
| `stops[].stationId` | `objectId` | Reference to `stations._id`. |
| `stops[].stopSequence` | `int32` | Positive, unique within route. |
| `stops[].allowsBoarding` | `bool` | Proposed; rules pending REQ-001/REQ-007. |
| `stops[].allowsAlighting` | `bool` | Proposed; rules pending REQ-001/REQ-007. |
| `createdAt`, `updatedAt` | `date` | Required. |

- Embedding avoids a separate `routeStops` collection unless stop-level independent editing becomes a confirmed requirement.
- Store `stationId`, not station name, to avoid duplication.

**Illustrative document:**

```json
{
  "_id": "6601c0000000000000000001",
  "code": "DEMO-R-100",
  "name": "Demo Route A to D",
  "originStationId": "6601a0000000000000000001",
  "destinationStationId": "6601a0000000000000000004",
  "active": true,
  "stops": [
    { "stationId": "6601a0000000000000000001", "stopSequence": 1, "allowsBoarding": true, "allowsAlighting": false },
    { "stationId": "6601a0000000000000000002", "stopSequence": 2, "allowsBoarding": true, "allowsAlighting": true },
    { "stationId": "6601a0000000000000000003", "stopSequence": 3, "allowsBoarding": true, "allowsAlighting": true },
    { "stationId": "6601a0000000000000000004", "stopSequence": 4, "allowsBoarding": false, "allowsAlighting": true }
  ],
  "createdAt": "2026-11-30T06:00:00Z",
  "updatedAt": "2026-11-30T06:00:00Z"
}
```

---

### 6.5 Journey Schedules

#### `schedules`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Domain identifier. |
| `trainId` | `objectId` | Reference to `trains._id`. |
| `routeId` | `objectId` | Reference to `routes._id`. |
| `serviceDate` | `date` | Proposed local service date; exact semantics pending REQ-018. |
| `departureAtUtc` | `date` | Proposed normalized departure instant; exact rules pending REQ-018. |
| `arrivalAtUtc` | `date` | Proposed normalized arrival instant; optional if unknown. |
| `capacity` | `int32` | Confirmed value 100 unless explicitly changed by approved decision. |
| `status` | `string` | Proposed: `scheduled`, `open`, `closed`; schedule-change behavior pending BR-EDGE-002. |
| `stops` | `array<object>` | Embedded schedule-specific stop list. |
| `stops[].stationId` | `objectId` | Reference to `stations._id`. |
| `stops[].routeStopSequence` | `int32` | Corresponding route stop sequence. |
| `stops[].scheduleStopSequence` | `int32` | Positive, unique within schedule. |
| `stops[].arrivalAtUtc` | `date` | Optional; pending REQ-018. |
| `stops[].departureAtUtc` | `date` | Optional; pending REQ-018. |
| `createdAt`, `updatedAt` | `date` | Required. |

- Schedule stops are embedded because they describe the schedule and are read together with it.
- Do not duplicate station names or route metadata beyond identifiers and stop sequence.
- If schedules can be edited after bookings exist, snapshot behavior is unresolved (BR-EDGE-002).

**Illustrative document:**

```json
{
  "_id": "6601d0000000000000000001",
  "trainId": "6601a0000000000000000009",
  "routeId": "6601c0000000000000000001",
  "serviceDate": "2026-12-01T00:00:00Z",
  "departureAtUtc": "2026-12-01T05:30:00Z",
  "arrivalAtUtc": "2026-12-01T11:45:00Z",
  "capacity": 100,
  "status": "open",
  "stops": [
    { "stationId": "6601a0000000000000000001", "routeStopSequence": 1, "scheduleStopSequence": 1, "departureAtUtc": "2026-12-01T05:30:00Z" },
    { "stationId": "6601a0000000000000000002", "routeStopSequence": 2, "scheduleStopSequence": 2, "arrivalAtUtc": "2026-12-01T06:40:00Z", "departureAtUtc": "2026-12-01T06:45:00Z" },
    { "stationId": "6601a0000000000000000003", "routeStopSequence": 3, "scheduleStopSequence": 3, "arrivalAtUtc": "2026-12-01T08:10:00Z", "departureAtUtc": "2026-12-01T08:15:00Z" },
    { "stationId": "6601a0000000000000000004", "routeStopSequence": 4, "scheduleStopSequence": 4, "arrivalAtUtc": "2026-12-01T11:45:00Z" }
  ],
  "createdAt": "2026-11-30T06:00:00Z",
  "updatedAt": "2026-11-30T06:00:00Z"
}
```

---

### 6.6 Seat Inventory

#### `seatInventory`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Inventory unit identifier. |
| `scheduleId` | `objectId` | Reference to `schedules._id` under proposed REQ-008 simplification. |
| `inventoryUnitType` | `string` | Proposed: `schedule`; alternatives pending REQ-008. |
| `capacity` | `int32` | 100 unless approved otherwise. |
| `allocatedCount` | `int32` | Confirmed/current allocations; never negative. |
| `heldCount` | `int32` | Future only; must remain 0 in MVP. |
| `availableCount` | `int32` | Authoritative count for fast search; must equal `capacity - allocatedCount - heldCount`. |
| `status` | `string` | Proposed: `open`, `sold_out`, `closed`; must match counters. |
| `version` | `int32` | Optional optimistic marker; conditional writes still required. |
| `createdAt`, `updatedAt` | `date` | Required. |

- This collection is **not** a cache. It is the authoritative counter document for the approved inventory unit.
- If segment-based inventory is approved, add `segmentInventory` or rely on `seatSegmentClaims`; do not derive availability from stale search responses.
- In MVP with no holds, `heldCount` is fixed at 0 and hold math is not used.

**Illustrative document:**

```json
{
  "_id": "6601e0000000000000000001",
  "scheduleId": "6601d0000000000000000001",
  "inventoryUnitType": "schedule",
  "capacity": 100,
  "allocatedCount": 37,
  "heldCount": 0,
  "availableCount": 63,
  "status": "open",
  "version": 37,
  "createdAt": "2026-11-30T06:00:00Z",
  "updatedAt": "2026-11-30T06:05:00Z"
}
```

---

### 6.7 Physical Seats and Segment Claims

#### `seats` — Conditional/Unknown

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Seat identifier. |
| `inventoryUnitId` | `objectId` | Reference to `seatInventory._id`. |
| `coachId` | `objectId` | Reference to `coaches._id`, if coaches approved. |
| `label` | `string` | Unique within inventory unit, e.g., `C1-12A`. |
| `active` | `bool` | Required. |
| `createdAt`, `updatedAt` | `date` | Required. |

#### `seatSegmentClaims` — Conditional but critical if physical seats/segment reuse are approved

One document per physical seat per ordered segment of the schedule. Example: a four-stop schedule has segments `1→2`, `2→3`, `3→4`.

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Claim-unit identifier. |
| `inventoryUnitId` | `objectId` | Reference to `seatInventory._id`. |
| `seatId` | `objectId` | Reference to `seats._id`. |
| `segmentOrdinal` | `int32` | Segment index; maps to `fromScheduleStopSequence → toScheduleStopSequence`. |
| `fromScheduleStopSequence` | `int32` | Inclusive lower stop sequence. |
| `toScheduleStopSequence` | `int32` | Inclusive upper stop sequence endpoint. |
| `state` | `string` | `available`, `held`, `claimed`, `released`, `blocked`. |
| `claimGroupId` | `objectId` or `null` | Groups all segments claimed by one booking/hold. |
| `holderType` | `string` or `null` | `booking`, `hold`, or `null`. |
| `holderId` | `objectId` or `null` | Reference to booking/hold. |
| `expiresAt` | `date` or `null` | Future holds only; `null` in MVP bookings. |
| `version` | `int32` | Optional; guard conditional transitions. |
| `createdAt`, `updatedAt` | `date` | Required. |

Why this shape:

- A physical seat cannot be assigned twice for the same segment because each `(inventoryUnitId, seatId, segmentOrdinal)` is a unique atomic unit.
- A journey from stop 2 to stop 4 claims segment documents `2→3` and `3→4`.
- Another journey from stop 1 to stop 2 does not conflict; another from stop 2 to stop 3 does.
- Overlap prevention becomes a set of atomic state transitions on shared segment documents, not a frontend check or post-hoc query.

If physical seat assignment is not approved, these collections are not implemented; capacity-only allocation uses `seatInventory` and optional `segmentInventory` counters.

**Illustrative document:**

```json
{
  "_id": "6601f0000000000000000002",
  "inventoryUnitId": "6601e0000000000000000001",
  "seatId": "6601f0000000000000000012",
  "segmentOrdinal": 2,
  "fromScheduleStopSequence": 2,
  "toScheduleStopSequence": 3,
  "state": "claimed",
  "claimGroupId": "6601b1000000000000000001",
  "holderType": "booking",
  "holderId": "6601b0000000000000000007",
  "expiresAt": null,
  "version": 1,
  "createdAt": "2026-11-30T06:00:00Z",
  "updatedAt": "2026-11-30T06:07:00Z"
}
```

---

### 6.8 Temporary Seat Holds — Future Only

#### `holds`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Hold identifier. |
| `userId` | adapter id | Reference to authenticated user. |
| `inventoryUnitId` | `objectId` | Reference to `seatInventory._id`. |
| `journey.fromStopSequence` | `int32` | Valid schedule stop. |
| `journey.toStopSequence` | `int32` | Greater than origin. |
| `quantity` | `int32` | Positive. |
| `claimGroupId` | `objectId` | Links to `seatSegmentClaims`. |
| `state` | `string` | Proposed: `active`, `confirmed`, `expired`, `released`, `failed`. |
| `expiresAt` | `date` | Required for active holds; duration unresolved. |
| `confirmedBookingId` | `objectId` or `null` | Set on successful confirmation. |
| `scopeId` | `string` | Scope for idempotency key, typically user/actor id. |
| `idempotencyKey` | `string` | Scoped duplicate guard. |
| `createdAt`, `updatedAt`, `releasedAt` | `date` | Required/timing-specific. |

- **Not MVP.** Do not create active hold state in the current implementation.
- Expiry must be idempotent: `active → expired` once; release claims once using `claimGroupId` guards.
- Do not rely solely on TTL deletion for seat release; TTL timing is not a business guarantee.

**Illustrative future document:**

```json
{
  "_id": "6602a0000000000000000001",
  "userId": "user_7f1c",
  "inventoryUnitId": "6601e0000000000000000001",
  "journey": { "fromStopSequence": 2, "toStopSequence": 4 },
  "quantity": 2,
  "claimGroupId": "6602a0000000000000000002",
  "state": "active",
  "expiresAt": "2026-12-01T05:40:00Z",
  "confirmedBookingId": null,
  "scopeId": "user_7f1c",
  "idempotencyKey": "hold_user_7f1c_9c1f...",
  "createdAt": "2026-12-01T05:30:00Z",
  "updatedAt": "2026-12-01T05:30:00Z"
}
```

---

### 6.9 Bookings and Passengers

#### `bookings`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Booking identifier. |
| `reference` | `string` | Human-facing reference; format TBD (BR-SA-011). |
| `userId` | adapter id | Reference to `users._id`. |
| `scheduleId` | `objectId` | Reference to `schedules._id`. |
| `inventoryUnitId` | `objectId` | Reference to `seatInventory._id`. |
| `journey.fromStopSequence` | `int32` | Valid stop sequence. |
| `journey.toStopSequence` | `int32` | Greater than origin. |
| `quantity` | `int32` | Positive; matches passenger array count. |
| `claimGroupId` | `objectId` or `null` | Present if physical seat claims used. |
| `state` | `string` | Exact lifecycle pending REQ-012; no cancel/refund states in MVP. |
| `totalAmount` | `decimal128` | Pricing rules unresolved; never invent fares. |
| `currency` | `string` | Pending REQ-003/REQ-010. |
| `idempotencyKey` | `string` | Scoped to booking-create operation. |
| `passengers` | `array<object>` | Embedded; fields pending REQ-010. |
| `passengers[].passengerId` | `objectId` | Local array identifier. |
| `passengers[].name` | `string` | PII; minimize and validate after REQ-010. |
| `passengers[].contact` | `object` | PII; exact fields pending REQ-010. |
| `passengers[].ticketReference` | `string` or `null` | Format TBD. |
| `passengers[].seatLabel` | `string` or `null` | Conditional on physical seat approval. |
| `createdAt`, `updatedAt` | `date` | Required. |

- Passengers are embedded because they are owned by the booking and read together.
- No cancellation/refund/waitlist states are allowed in MVP.
- Booking state must be consistent with payment state; no confirmed booking without successful payment outcome.

**Illustrative document:**

```json
{
  "_id": "6601b0000000000000000007",
  "reference": "TKT-DEMO-1007",
  "userId": "user_7f1c",
  "scheduleId": "6601d0000000000000000001",
  "inventoryUnitId": "6601e0000000000000000001",
  "journey": { "fromStopSequence": 2, "toStopSequence": 4 },
  "quantity": 2,
  "claimGroupId": "6601b1000000000000000001",
  "state": "confirmed",
  "totalAmount": 1200.00,
  "currency": "BDT",
  "idempotencyKey": "book_user_7f1c_c3a9...",
  "passengers": [
    {
      "passengerId": "6601b3000000000000000001",
      "name": "Demo Passenger One",
      "contact": { "email": "one@example.test" },
      "ticketReference": "TKT-DEMO-1007-1",
      "seatLabel": "C1-12A"
    },
    {
      "passengerId": "6601b3000000000000000002",
      "name": "Demo Passenger Two",
      "contact": { "email": "two@example.test" },
      "ticketReference": "TKT-DEMO-1007-2",
      "seatLabel": "C1-12B"
    }
  ],
  "createdAt": "2026-12-01T05:31:00Z",
  "updatedAt": "2026-12-01T05:33:00Z"
}
```

> `totalAmount` is shown as a JSON number for readability; persisted BSON type must be `decimal128`.

---

### 6.10 Payments and Refunds

#### `payments`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Payment attempt identifier. |
| `bookingId` | `objectId` | Reference to `bookings._id`. |
| `amount` | `decimal128` | Must match booking total unless partial payment approved. |
| `currency` | `string` | Currency rules pending REQ-003/REQ-010. |
| `status` | `string` | Proposed: `initiated`, `succeeded`, `failed`, `timeout`, `canceled`; exact states pending REQ-012. |
| `methodType` | `string` | `mock` or approved provider method; no provider invented. |
| `providerReference` | `string` or `null` | Only if real provider approved. |
| `scopeId` | `string` | Scope for idempotency key, typically user/actor id. |
| `idempotencyKey` | `string` | Scoped duplicate guard. |
| `failureCode` | `string` or `null` | Safe, non-sensitive code; no raw provider payload. |
| `createdAt`, `updatedAt`, `resolvedAt` | `date` | Required/timing-specific. |

#### `paymentEvents`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Event identifier. |
| `paymentId` | `objectId` | Reference to `payments._id`. |
| `eventType` | `string` | Proposed: `initiated`, `succeeded`, `failed`, `timeout`, `callback`. |
| `provider` | `string` or `null` | Conditional; required when more than one real provider is possible. |
| `providerEventId` | `string` or `null` | Unique with `provider` when real provider approved. |
| `processingState` | `string` | Proposed: `received`, `processed`, `ignored_duplicate`, `failed`. |
| `safeMetadata` | `object` | Non-sensitive only; no card/PII/secret payloads. |
| `receivedAt`, `processedAt` | `date` | Required/timing-specific. |

#### `refunds` — Future Only

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Refund identifier. |
| `paymentId` | `objectId` | Reference to `payments._id`. |
| `bookingId` | `objectId` | Reference to `bookings._id`. |
| `amount` | `decimal128` | Positive, <= eligible paid amount. |
| `status` | `string` | Proposed: `requested`, `approved`, `processed`, `failed`, `rejected`. |
| `reasonCode` | `string` | Safe code; policy unresolved. |
| `providerRefundReference` | `string` or `null` | Only if provider approved. |
| `scopeId` | `string` | Scope for idempotency key, typically user/actor id. |
| `idempotencyKey` | `string` | Scoped duplicate guard. |
| `createdAt`, `updatedAt`, `processedAt` | `date` | Required/timing-specific. |

- Refunds are **out of MVP scope**; no refund endpoint/state/transition should be implemented.
- Refund eligibility, amount, provider support, and timing are unknown (BR-REF-003).

**Illustrative documents:**

```json
{
  "_id": "6601c0000000000000000008",
  "bookingId": "6601b0000000000000000007",
  "amount": 1200.00,
  "currency": "BDT",
  "status": "succeeded",
  "methodType": "mock",
  "providerReference": null,
  "scopeId": "user_7f1c",
  "idempotencyKey": "pay_user_7f1c_8a44...",
  "failureCode": null,
  "createdAt": "2026-12-01T05:31:30Z",
  "updatedAt": "2026-12-01T05:32:00Z",
  "resolvedAt": "2026-12-01T05:32:00Z"
}
```

```json
{
  "_id": "6603a0000000000000000001",
  "paymentId": "6601c0000000000000000008",
  "bookingId": "6601b0000000000000000007",
  "amount": 1200.00,
  "status": "requested",
  "reasonCode": "POLICY_UNRESOLVED",
  "providerRefundReference": null,
  "scopeId": "user_7f1c",
  "idempotencyKey": "refund_user_7f1c_2b19...",
  "createdAt": "2026-12-01T06:00:00Z",
  "updatedAt": "2026-12-01T06:00:00Z"
}
```

> Amounts are shown as readable numbers; persisted BSON type must be `decimal128`. The refund document is future-only.

---

### 6.11 Idempotency Records

#### `idempotencyRecords`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Record identifier. |
| `operationType` | `string` | `booking_create`, `payment_confirm`, `hold_create`, `hold_confirm`, `refund_create`, etc. |
| `scopeId` | `string` | Example: Better Auth user id or adapter-defined scope. |
| `idempotencyKey` | `string` | Client/provider supplied key; scoped by operation and scope. |
| `requestHash` | `string` | Hash of canonical non-sensitive request data. |
| `state` | `string` | Proposed: `in_progress`, `completed`, `failed`. |
| `resultReference` | `objectId` or `null` | Booking/payment/hold/refund id as appropriate. |
| `resultSnapshot` | `object` | Safe response summary; no PII/secrets. |
| `expiresAt` | `date` | Optional retention boundary; TTL cleanup only. |
| `createdAt`, `updatedAt` | `date` | Required. |

- Duplicate key with same hash returns the original outcome.
- Duplicate key with different hash is rejected as key misuse.
- Unique constraint scope must be approved and must include shard key if sharding is introduced.

**Illustrative document:**

```json
{
  "_id": "6601d0000000000000000099",
  "operationType": "booking_create",
  "scopeId": "user_7f1c",
  "idempotencyKey": "book_user_7f1c_c3a9...",
  "requestHash": "9f2c...",
  "state": "completed",
  "resultReference": "6601b0000000000000000007",
  "resultSnapshot": { "bookingReference": "TKT-DEMO-1007", "state": "confirmed" },
  "expiresAt": "2026-12-08T05:33:00Z",
  "createdAt": "2026-12-01T05:31:00Z",
  "updatedAt": "2026-12-01T05:33:00Z"
}
```

---

### 6.12 Email and Audit Events

#### `emailEvents`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Event identifier. |
| `eventType` | `string` | Pending REQ-011; e.g., booking confirmation/payment receipt if approved. |
| `entityType`, `entityId` | `string`, `objectId` | Booking/payment/user reference. |
| `recipientReference` | `string` | Minimized PII; exact handling pending REQ-010/011. |
| `templateReference` | `string` | Provider-agnostic template key. |
| `status` | `string` | `pending`, `sent`, `failed`, `ignored`. |
| `attemptCount` | `int32` | Bounded retry count. |
| `lastErrorSafeCode` | `string` or `null` | No raw provider error/secret. |
| `createdAt`, `lastAttemptAt` | `date` | Required/timing-specific. |

#### `auditEvents`

| Field | BSON Type | Validation / Notes |
|---|---|---|
| `_id` | `objectId` | Event identifier. |
| `actorId` | adapter id or `objectId` | Authenticated actor, if any. |
| `actorRole` | `string` | Immutable snapshot for audit only. |
| `entityType`, `entityId` | `string`, `objectId` | Target entity. |
| `action` | `string` | Safe action name. |
| `fromState`, `toState` | `string` or `null` | Lifecycle transition snapshot. |
| `correlationId` | `string` | Request/correlation tracking. |
| `safeMetadata` | `object` | No secrets/PII. |
| `createdAt` | `date` | Required. |

---

## 7. Relationships

Logical relationships are illustrated in `docs/05-database/ERD.md`.

- `users` 1:N `bookings`.
- `trains` 1:N `schedules`; `trains` 0:N `coaches`.
- `routes` 1:N `schedules`; route stops are embedded.
- `schedules` 1:1 `seatInventory` under the proposed REQ-008 simplification.
- `seatInventory` 1:N `seats` and 1:N `seatSegmentClaims` if physical seats are approved.
- `bookings` embeds `passengers[]`.
- `bookings` 1:N `payments`.
- `payments` 1:N `paymentEvents`.
- Future: `holds` 1:1 `claimGroupId`; `payments` 0:N `refunds`.
- `idempotencyRecords` points to the affected booking/payment/hold/refund result.
- `emailEvents` and `auditEvents` reference entities but never decide their state.

---

## 8. Journey-Segment Seat Allocation

### 8.1 Segment Definition

For schedule stops `S1 → S2 → S3 → S4`:

| Journey | Segments Claimed |
|---|---|
| S1 → S2 | `1→2` |
| S2 → S4 | `2→3`, `3→4` |
| S1 → S3 | `1→2`, `2→3` |
| S3 → S4 | `3→4` |

Two reservations overlap if they require any of the same segment ordinals.

### 8.2 Capacity-Only Model — Proposed Fallback

If physical seat numbers are not approved:

- Use `seatInventory.availableCount` as the authoritative count for the whole schedule/departure unit.
- Each booked ticket consumes one unit regardless of origin/destination.
- Atomic conditional update must verify `availableCount >= quantity` before decrementing.
- This is simpler but does not allow seat reuse on non-overlapping segments.

### 8.3 Segment-Aware / Physical Seat Model — Conditional

If physical seats and/or segment reuse are approved:

- Claim every `seatSegmentClaim` document required by the journey.
- A claim unit transitions only from `available` to `held`/`claimed` when all required units satisfy the condition.
- Overlapping journeys contend on the same claim documents; non-overlapping journeys do not.
- `seatInventory` counters are updated in the same transaction as claims.
- `claimGroupId` ties all claimed segment documents to one booking or hold.

### 8.4 Overlap Invariant

For physical seats:

```text
No single seatSegmentClaim document may have more than one active holder.
No two active claim groups may claim the same (inventoryUnitId, seatId, segmentOrdinal).
```

For capacity counters:

```text
0 <= allocatedCount + heldCount <= capacity
availableCount == capacity - allocatedCount - heldCount
```

---

## 9. Atomic Reservation and Booking Confirmation

### 9.1 MVP Direct Purchase — No Hold

Logical sequence:

1. Server validates input and authorization.
2. Server checks idempotency record using a unique scoped key.
3. Server revalidates journey endpoints and current inventory authority.
4. Inventory/seat claim conditional writes are attempted.
5. Booking, embedded passengers, and initial payment record are created consistently.
6. Payment success outcome is recorded.
7. Transaction commits only if all required conditions succeed.
8. Email event is recorded after commit; email sending can fail independently.

> External payment/email network calls are not held inside the database transaction. If a real asynchronous provider is selected, this flow is blocked until REQ-012 and the future hold model are approved.

### 9.2 Future Hold Confirmation

1. Create hold with `expiresAt`.
2. Claim segment documents with `state: held` and `holderType: hold`.
3. On payment success, transition hold → confirmed and claims held → claimed.
4. On expiry/failure, transition active hold → expired/released and claims → available exactly once.
5. Duplicate confirm/expiry requests are ignored through idempotency and state guards.

---

## 10. Duplicate Booking Prevention

| Risk | Guard |
|---|---|
| Double-click booking submit | Unique `(scopeId, operationType, idempotencyKey)` in `idempotencyRecords`. |
| Same key reused with different payload | Compare `requestHash`; reject mismatch. |
| Concurrent identical requests | One request wins unique insert; others read/settle on original result. |
| Retry after client timeout | Client resends same key; server returns original result. |
| Duplicate payment callback | Unique provider event/reference for real providers; `paymentEvents.processingState` guard. |
| Duplicate seat claim | Unique `(inventoryUnitId, seatId, segmentOrdinal)` plus conditional state transition. |
| Duplicate email | Proposed unique event purpose key; exact rules pending REQ-011. |

---

## 11. Validation Summary

| Entity | Required Validation |
|---|---|
| `users` | Adapter-compatible identity; role enum; no client-controlled privileged role; no raw secrets. |
| `stations` | Required name/reference; active flag; no official code assumption. |
| `trains`, `coaches` | Unique train/coach identifiers; capacity positive; coach train reference valid. |
| `routes` | Ordered stops; unique stop sequences; origin/destination consistent with stops. |
| `schedules` | Valid train/route; stop sequence valid; capacity 100; status compatible with booking. |
| `seatInventory` | Counters non-negative; `availableCount` matches capacity math; no MVP holds. |
| `seats`, `seatSegmentClaims` | Unique seat label per inventory unit; unique claim unit; valid segment ranges; valid state transitions. |
| `holds` | Future only; positive quantity; `expiresAt` required for active; idempotent transitions. |
| `bookings` | Valid user/schedule/journey; quantity positive; passenger count matches quantity; valid lifecycle. |
| `payments` | Amount matches booking; valid status; provider fields only if provider approved. |
| `refunds` | Future only; amount within eligible paid amount; valid status; no MVP implementation. |
| `idempotencyRecords` | Unique scoped key; safe hash; result reference valid. |
| `emailEvents` | Approved event type; minimized recipient; bounded attempts; no raw secrets. |
| `auditEvents` | Actor/action/entity present; no secrets/PII in metadata. |

Collection-level validation should express BSON types and simple field constraints; cross-document invariants must be enforced by server logic and transactions.

---

## 12. Unresolved Decisions and Approval Requests

| ID | Decision Needed | Impact | Current Position |
|---|---|---|---|
| DB-OPEN-001 | Confirm “AD-005 through AD-007” means `ADR-ARCH-005..007`. | Requirement interpretation. | Assumed; approval requested. |
| DB-OPEN-002 | Confirm whether holds/refunds remain future-only or become approved scope. | Whether `holds`/`refunds` are implemented. | Future-only; MVP scope currently excludes both. |
| REQ-008 | Confirm inventory unit granularity. | `seatInventory` identity and claim design. | Proposed: per schedule/departure instance. |
| REQ-010 | Confirm passenger fields and whether physical seat selection exists. | `bookings.passengers`, `seats`, `seatSegmentClaims`. | Unknown. |
| BR-JS-003 | Confirm segment-level seat reuse. | Whether segment claims are required. | Unknown. |
| REQ-003 | Mock vs real payment/provider. | `payments`, `paymentEvents`, refund feasibility. | Unknown. |
| REQ-012 | Payment failure/timeout/cancel behavior. | Booking states and rollback. | Unknown. |
| REQ-013 | Idempotency key issuance/scope. | `idempotencyRecords` uniqueness. | Strongly recommended; exact scope pending. |
| REQ-011 | Email event types/provider. | `emailEvents` event values/templates. | Unknown. |
| DB-OPEN-003 | Confirm official driver vs approved integration/ODM. | Data access boundary and connection strategy. | Proposed official driver; approval pending. |
| DB-OPEN-004 | Confirm replica set only or eventual sharded topology. | Shard keys and unique-index constraints. | Replica set first; sharding not justified yet. |
| REQ-018 | Timezone/date/cutoff rules. | Schedule date/time fields and validation. | Unknown. |

**Approval gate**: Do not implement collections, validators, indexes, migrations, or database operations until these decisions are resolved or explicitly deferred.
