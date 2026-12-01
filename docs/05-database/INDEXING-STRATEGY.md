# Indexing Strategy

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for approval — logical index design only; no DDL, driver code, or index creation operations
- **Related docs**: `docs/05-database/DATABASE-DESIGN.md`, `docs/05-database/ERD.md`, `docs/05-database/TRANSACTION-STRATEGY.md`
- **Technology baseline**: MongoDB Atlas; replica set first; no Redis or availability cache in MVP.
- **Scope**: Index purposes, compound index shapes, unique constraints, and sharding caveats.

---

## 1. Indexing Principles

1. **Indexes support server-side authority.** They must make current MongoDB state checks fast; they never replace server validation.
2. **No availability cache.** Do not create a “cached availability” collection or trust search-time availability during booking.
3. **Unique indexes enforce integrity.** Idempotency, duplicate seats, duplicate references, and provider callbacks need database-enforced uniqueness.
4. **Query-driven only.** Each proposed index maps to a known lookup, search, claim, retry, or audit path.
5. **Avoid sensitive indexes.** Do not index raw passenger PII, secrets, tokens, raw provider payloads, or email bodies.
6. **Keep hot writes narrow.** Inventory/seat claim indexes should allow targeted document updates, not collection scans.
7. **Avoid over-indexing.** Status-only and low-cardinality indexes are avoided unless measurements justify them.
8. **Sharding is not assumed.** All uniqueness must be re-evaluated against the chosen shard key before sharding is introduced.

---

## 2. Critical Query Paths

| Path | Purpose | Required Index Behavior |
|---|---|---|
| Authentication lookup | Resolve Better Auth identity | Adapter-owned; do not duplicate. |
| Schedule search | Find schedules by route/train/date/status | Compound, selective on route/train + time. |
| Schedule stop validation | Confirm origin/destination and stop sequence | Embedded array lookup or `_id` fetch; no extra index unless proven needed. |
| Inventory allocation | Load and conditionally update one inventory unit | Unique `scheduleId` lookup. |
| Physical seat claim | Prevent same seat/same segment double allocation | Unique `(inventoryUnitId, seatId, segmentOrdinal)`. |
| Claim cleanup by group | Confirm/release all segments for one booking/hold | Index on `claimGroupId`. |
| Hold expiry (future) | Find active expired holds | Compound/partial `(state, expiresAt)`. |
| Booking idempotency | Detect duplicate booking requests | Unique scoped key. |
| Payment idempotency | Detect duplicate payment confirmation/callback | Unique scoped key and provider event reference. |
| User booking history | List a user's bookings | Compound `(userId, createdAt)`. |
| Operational audit | Trace entity/actor changes | Compound entity/actor + time indexes. |

---

## 3. Proposed Indexes by Collection

### 3.1 Better Auth Collections

| Collection | Index Purpose | Shape | Unique? | Status |
|---|---|---|---|---|
| `users` | Login identity | adapter-defined, typically email | Adapter-defined | Do not redefine manually. |
| `sessions` | Session token lookup | adapter-defined token/session key | Adapter-defined | Do not redefine manually. |
| `accounts` | Provider account lookup | adapter-defined provider pair | Adapter-defined | Do not redefine manually. |
| `verificationTokens` | Token lookup/expiry | adapter-defined | Adapter-defined | Do not redefine manually. |

**Validation required during scaffolding**: confirm the adapter creates the expected indexes and does not rely on a different collection naming convention.

---

### 3.2 Catalog Collections

| Collection | Index Purpose | Proposed Shape | Unique? | Status |
|---|---|---|---|---|
| `stations` | Stable station reference | `code` | Conditional unique | Proposed; code semantics unresolved. |
| `stations` | Display/search by name | `name` | No | Proposed only if search requires it. |
| `trains` | Train identity | `number` | Yes | Proposed; demo/approved identifier. |
| `trains` | Active list | `active` | No | Avoid status-only index unless needed. |
| `coaches` | Coach identity within train | `(trainId, code)` | Yes | Conditional on coaches/seats approval. |
| `routes` | Route identity | `code` | Yes | Proposed; no official route claim. |
| `routes` | Active routes | `active` | No | Optional; measure first. |

> Route stops and schedule stops are embedded. They do not need separate collection indexes unless independent stop-level querying/editing becomes approved.

---

### 3.3 Schedules

| Index Purpose | Proposed Shape | Unique? | Status | Rationale |
|---|---|---|---|---|
| Schedule identity | `(trainId, serviceDate, departureAtUtc)` | Yes | Proposed | Prevents duplicate service instance under proposed time semantics. |
| Search by route/time | `(routeId, departureAtUtc, status)` | No | Proposed | Primary passenger search path. |
| Search by train/time | `(trainId, departureAtUtc)` | No | Proposed | Train-specific lookup. |
| Operational list | `(status, departureAtUtc)` | No | Optional | Use only if operator/admin workflows require it. |

**Cautions**

- `serviceDate`, `departureAtUtc`, and cutoff semantics remain unresolved (REQ-018); index field order may change.
- Do not index station names embedded in schedules; reference `stationId`.

---

### 3.4 Seat Inventory

| Index Purpose | Proposed Shape | Unique? | Status | Rationale |
|---|---|---|---|---|
| Inventory unit lookup | `scheduleId` | Yes | Proposed under REQ-008 | One authoritative counter document per schedule/departure. |
| Inventory type lookup | `inventoryUnitType` | No | Avoid | Low selectivity; not needed. |
| Sold-out lookup | `(status, availableCount)` | No | Optional | Add only if a measured operational query needs it. |

**Critical note**: `availableCount` is an authoritative counter maintained by conditional writes in the same transaction as claims/bookings. It is not a cache. No separate availability cache collection is allowed.

---

### 3.5 Physical Seats and Segment Claims

#### `seats` — Conditional

| Index Purpose | Proposed Shape | Unique? | Status |
|---|---|---|---|
| Seat label identity | `(inventoryUnitId, label)` | Yes | Conditional on physical seat approval. |
| Seats by coach | `(inventoryUnitId, coachId)` | No | Conditional. |
| Active seats | `(inventoryUnitId, active)` | No | Optional; measure first. |

#### `seatSegmentClaims` — Conditional but critical if physical seats are approved

| Index Purpose | Proposed Shape | Unique? | Status | Rationale |
|---|---|---|---|---|
| Atomic claim unit | `(inventoryUnitId, seatId, segmentOrdinal)` | Yes | Conditional-critical | Prevents duplicate claim state for same seat/segment. |
| Claim lookup by group | `claimGroupId` | No | Conditional-critical | Confirms/releases all segments for one booking/hold. |
| Claims by segment | `(inventoryUnitId, segmentOrdinal, state)` | No | Conditional | Operational/verification queries. |
| Claims by holder | `(holderType, holderId, state)` | No | Conditional | Find claims for booking/hold. |
| Expiring held claims (future) | `(state, expiresAt)` | No | Future only | Hold expiry/reconciliation. |

**Uniqueness rule**: If sharding is introduced, the unique claim index must include the shard key. A ranged shard key on `inventoryUnitId` is compatible with the proposed unique index; a hashed shard key on another field may not be.

---

### 3.6 Temporary Holds — Future Only

| Index Purpose | Proposed Shape | Unique? | Status | Rationale |
|---|---|---|---|---|
| Hold idempotency | `(scopeId, idempotencyKey)` | Yes | Future | Prevents duplicate hold creation/confirmation. |
| Active expiry lookup | `(state, expiresAt)` | No | Future | Lazy expiry and cleanup. |
| Holds by inventory | `(inventoryUnitId, state)` | No | Future | Operational reconciliation. |
| Hold history by user | `(scopeId, createdAt)` | No | Future | User/dashboard queries. |

**TTL caution**: A TTL index may remove terminal hold documents after retention, but TTL deletion timing is not deterministic and must not be the seat-release mechanism.

---

### 3.7 Bookings and Passengers

| Collection | Index Purpose | Proposed Shape | Unique? | Status |
|---|---|---|---|---|
| `bookings` | Human-facing reference | `reference` | Yes | Format pending BR-SA-011. |
| `bookings` | User booking history | `(userId, createdAt)` | No | Proposed. |
| `bookings` | Schedule bookings | `(scheduleId, state)` | No | Proposed. |
| `bookings` | Inventory/claim group lookup | `(inventoryUnitId, claimGroupId)` | No | Conditional on physical claims. |
| `bookings` | Operational state list | `(state, createdAt)` | No | Optional; measure first. |
| `bookings` | Idempotency duplicate | Use `idempotencyRecords` | Yes | Do not rely on a non-unique field alone. |
| `passengers` embedded | Passenger lookup | Not indexed separately | No | Embedded; fields pending REQ-010. |

Do not index passenger names, contacts, or document fields unless a confirmed, privacy-reviewed query requires it.

---

### 3.8 Payments, Payment Events, and Refunds

| Collection | Index Purpose | Proposed Shape | Unique? | Status |
|---|---|---|---|---|
| `payments` | Payment lookup by booking | `(bookingId, createdAt)` | No | Proposed. |
| `payments` | Payment status operations | `(status, createdAt)` | No | Proposed. |
| `payments` | Request idempotency | `(scopeId, idempotencyKey)` | Yes | Proposed; scope may use user/booking context. |
| `payments` | Provider reference | `providerReference` | Conditional unique | Only if real provider approved. |
| `paymentEvents` | Provider callback dedupe | `(provider, providerEventId)` | Conditional unique | Required if real provider approved. |
| `paymentEvents` | Event history by payment | `(paymentId, receivedAt)` | No | Proposed. |
| `refunds` | Refund idempotency | `(scopeId, idempotencyKey)` | Yes | Future only. |
| `refunds` | Refund by payment | `paymentId` | No | Future only. |
| `refunds` | Refund status operations | `(status, createdAt)` | No | Future only. |
| `refunds` | Provider refund reference | `providerRefundReference` | Conditional unique | Future/provider-dependent. |

---

### 3.9 Idempotency, Email, and Audit

| Collection | Index Purpose | Proposed Shape | Unique? | Status |
|---|---|---|---|---|
| `idempotencyRecords` | Duplicate operation guard | `(scopeId, operationType, idempotencyKey)` | Yes | Proposed; REQ-013 pending. |
| `idempotencyRecords` | Result lookup | `resultReference` | No | Proposed. |
| `idempotencyRecords` | Retention cleanup | `expiresAt` | No | TTL cleanup only; not business state. |
| `emailEvents` | Retry queue view | `(status, attemptCount, createdAt)` | No | Proposed. |
| `emailEvents` | Entity event lookup | `(entityType, entityId, eventType)` | No | Proposed. |
| `emailEvents` | Duplicate success guard | `(entityType, entityId, eventType)` partial on successful state | Conditional unique | Pending REQ-011; do not enforce until email semantics confirmed. |
| `auditEvents` | Entity history | `(entityType, entityId, createdAt)` | No | Proposed. |
| `auditEvents` | Actor history | `(actorId, createdAt)` | No | Proposed. |
| `auditEvents` | Correlation lookup | `correlationId` | No | Proposed. |

---

## 4. Compound Index Rationale

| Compound Index | Why Field Order Matters |
|---|---|
| `(routeId, departureAtUtc, status)` | Route equality first, then time range, then status filter. Supports common search shape. |
| `(trainId, serviceDate, departureAtUtc)` | Identity-like lookup; composite uniqueness under proposed schedule rules. |
| `(inventoryUnitId, seatId, segmentOrdinal)` | Inventory equality first; completes the unique physical claim key. |
| `(claimGroupId)` | High-selectivity lookup for all segments belonging to one reservation/hold. |
| `(state, expiresAt)` | State equality first, then expiry range for future hold expiry. |
| `(scopeId, operationType, idempotencyKey)` | Scope first supports user/actor partitioning and potential shard-key prefix. |
| `(userId, createdAt)` | Owner equality first, then sort by time for booking history. |
| `(bookingId, createdAt)` | Parent equality first, then chronological attempt history. |
| `(provider, providerEventId)` | Provider namespace first if multiple providers are ever approved. |

---

## 5. Unique Constraints Summary

| Constraint | Collection | Purpose | Status |
|---|---|---|---|
| Better Auth identity/session uniqueness | Auth collections | Login/session safety | Adapter-owned. |
| `stations.code` | `stations` | Stable station reference | Conditional; no official code assumed. |
| `trains.number` | `trains` | Train identity | Proposed. |
| `(trainId, code)` | `coaches` | Coach identity | Conditional. |
| `routes.code` | `routes` | Route identity | Proposed. |
| `(trainId, serviceDate, departureAtUtc)` | `schedules` | Schedule identity | Proposed; time rules pending. |
| `scheduleId` | `seatInventory` | One counter doc per proposed inventory unit | Pending REQ-008. |
| `(inventoryUnitId, label)` | `seats` | Seat label identity | Conditional. |
| `(inventoryUnitId, seatId, segmentOrdinal)` | `seatSegmentClaims` | Core overlap-prevention unit | Conditional-critical. |
| `(scopeId, idempotencyKey)` | `holds` | Duplicate hold operations | Future. |
| `reference` | `bookings` | Human-facing booking reference | Format pending. |
| `(scopeId, idempotencyKey)` | `payments` | Duplicate payment request | Proposed. |
| `providerReference` | `payments` | Duplicate provider payment | Conditional. |
| `(provider, providerEventId)` | `paymentEvents` | Duplicate callback | Conditional. |
| `(scopeId, idempotencyKey)` | `refunds` | Duplicate refund request | Future. |
| `(scopeId, operationType, idempotencyKey)` | `idempotencyRecords` | General duplicate guard | Proposed; REQ-013 pending. |

---

## 6. Sharding Considerations

### 6.1 Baseline

- Start with a **MongoDB Atlas replica set**.
- Multi-document transactions are supported on replica sets and are sufficient for the MVP scale.
- Sharding is **not justified** by current requirements; add it only after measured data volume, write throughput, or latency needs.

### 6.2 Why Sharding Is Not Free

| Concern | Impact |
|---|---|
| Transactions | Cross-shard transactions are more expensive and more failure-prone than single-shard transactions. |
| Unique indexes | Global uniqueness requires the shard key to be a prefix of the unique index. |
| `_id` assumption | `_id` uniqueness is not a substitute for a shard-key-compatible unique index on sharded collections. |
| Hot inventory document | Sharding does not split one hot document; contention on one schedule/seat remains. |
| Operational complexity | Chunk balancing, shard key mistakes, and index maintenance add complexity. |

### 6.3 Candidate Shard Keys — Not Approved

| Collection Group | Candidate Shard Key | Benefit | Cost / Constraint |
|---|---|---|---|
| `seatInventory`, `seats`, `seatSegmentClaims` | `inventoryUnitId` ranged | Colocalizes critical claim writes; supports unique claim index | Hot popular schedules remain on one shard. |
| `bookings`, `payments`, `paymentEvents` | `bookingId` or `scopeId` ranged/hashed depending on uniqueness needs | Colocalizes booking/payment lifecycle | May conflict with inventory shard key; cross-shard transaction possible. |
| `idempotencyRecords` | `scopeId` ranged | Supports scoped unique key | Must include shard key in unique index. |
| `schedules`, `routes`, `stations`, `trains` | Usually unsharded | Small catalog/schedule data | No need to shard. |
| Better Auth collections | Avoid sharding initially | Adapter expectations and auth simplicity | Revisit only with evidence. |

### 6.4 Recommended Sharding Posture

If sharding becomes necessary for the booking core:

1. Prefer a **ranged shard key** such as `inventoryUnitId` for inventory/claim collections so the unique claim index `(inventoryUnitId, seatId, segmentOrdinal)` remains globally enforceable.
2. Keep the critical booking/claim/payment transaction as close to **single-shard** as possible.
3. Re-evaluate all unique indexes to include the shard key prefix.
4. Do not use a hashed shard key if it prevents required unique indexes.
5. Re-run concurrency and failure tests in the sharded topology.

---

## 7. Indexes Explicitly Avoided

| Avoided Index | Reason |
|---|---|
| `availableCount` alone | Authoritative counter but low selectivity; update lookup uses `scheduleId`. |
| `status` alone | Low cardinality; use compound indexes only when measured. |
| Passenger name/contact/document fields | PII risk; no confirmed query need. |
| Raw provider payload fields | Security/PII risk; store only safe metadata. |
| Availability cache collection | Explicitly prohibited; causes stale booking decisions. |
| Frontend-driven sort indexes | Add only after server-side query patterns are approved. |
| Global unique business keys without shard-key analysis | Invalid if sharding is introduced later. |

---

## 8. Open Decisions Affecting Indexes

| ID | Decision | Impact |
|---|---|---|
| REQ-001 | Search inputs | Schedule index field order. |
| REQ-003 | Mock vs real payment | Provider reference uniqueness. |
| REQ-008 | Inventory unit granularity | Unique inventory key and shard key. |
| REQ-010 | Passenger fields/seat selection | Passenger/seat indexes. |
| REQ-011 | Email events | Email duplicate guard. |
| REQ-013 | Idempotency mechanism | Unique idempotency key shape. |
| REQ-018 | Time/date rules | Schedule time fields and index order. |
| DB-OPEN-004 | Replica set vs sharded topology | Global uniqueness constraints. |

**Approval gate**: These are logical index proposals only. Do not create indexes or write migration/validator definitions until approvals are recorded.
