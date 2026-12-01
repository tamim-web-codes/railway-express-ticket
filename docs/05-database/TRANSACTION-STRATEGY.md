# Transaction Strategy

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for approval — logical transaction and concurrency design only; no driver code, migrations, or database operations
- **Related docs**: `docs/05-database/DATABASE-DESIGN.md`, `docs/05-database/ERD.md`, `docs/05-database/INDEXING-STRATEGY.md`
- **Technology baseline**: MongoDB Atlas; official MongoDB Node.js driver or approved integration; replica set first; no Redis or availability cache in MVP.
- **Scope**: Atomic writes, transaction boundaries, rollback, idempotency, hold expiry (future), and sharding considerations.

---

## 0. Interpretation of “AD-005 through AD-007”

No separate `AD-005..AD-007` files were found. This document treats them as:

- `ADR-ARCH-005` — Payment strategy: immediate payment direction; mock vs real provider unresolved.
- `ADR-ARCH-006` — Email integration: event logging; email failure does not affect booking/payment success.
- `ADR-ARCH-007` — Auth/RBAC: Better Auth with server-side role enforcement.

Approval of this interpretation is requested.

---

## 1. Core Invariants

These invariants must hold before and after every critical operation:

| ID | Invariant |
|---|---|
| INV-001 | `0 <= allocatedCount + heldCount <= capacity`. |
| INV-002 | `availableCount == capacity - allocatedCount - heldCount`. |
| INV-003 | `heldCount == 0` in MVP because no temporary hold is approved. |
| INV-004 | Capacity is 100 per approved inventory unit; unit granularity pending REQ-008. |
| INV-005 | No confirmed booking exists without a recorded successful payment outcome. |
| INV-006 | A successful payment does not create two confirmed bookings. |
| INV-007 | No two active claim groups may claim the same `(inventoryUnitId, seatId, segmentOrdinal)`. |
| INV-008 | Rejected, failed, or timed-out operations leave no partial booking/inventory/payment state. |
| INV-009 | Duplicate requests with the same scoped idempotency key produce at most one effective result. |
| INV-010 | Email delivery outcome never determines booking/payment state. |

---

## 2. Topology Recommendation: Replica Set First

### 2.1 Decision

Start with a **MongoDB Atlas replica set**.

Rationale:

- Multi-document ACID transactions are supported on replica sets.
- Current scale is simple-to-medium MVP/demo volume.
- Sharding adds shard-key, unique-index, and cross-shard transaction complexity without a measured need.
- Hot inventory contention is not solved by sharding a single document.

### 2.2 Critical Read/Write Settings — Proposed

| Setting | Direction | Reason |
|---|---|---|
| Read preference for booking/inventory checks | Primary | Avoid stale availability decisions. |
| Read concern for transactional reads | Snapshot where applicable | Consistent multi-document view inside transactions. |
| Write concern for critical commits | Majority | Durability under replica-set failover. |
| Secondary reads | Non-critical searches/reports only | Never use for booking-time authority. |

Exact MongoDB driver configuration is an implementation detail for Stage 4 and requires approval.

---

## 3. MongoDB Protection Mechanisms

### 3.1 Single-Document Atomicity

A single MongoDB document update is atomic. This is the primary inventory guard:

- `seatInventory` counter document changes via conditional update.
- `seatSegmentClaim` document state changes via conditional update.
- Idempotency uniqueness is enforced by a unique index.

### 3.2 Multi-Document Transactions

Transactions coordinate multiple documents when all must succeed or all must fail:

- Inventory counter + seat segment claims + booking + payment record.
- Hold state + held claims + held counter (future).
- Payment outcome + booking state transition.

MongoDB transactions provide all-or-nothing commit/rollback, but they are not a substitute for careful conditional writes. Two concurrent transactions writing the same documents can produce write conflicts; one must abort and be retried safely.

### 3.3 Unique Indexes

Unique indexes are the database-enforced duplicate guard for:

- Booking/payment/hold/refund idempotency keys.
- Provider payment/event references when a real provider is approved.
- Physical seat claim units.
- Business references where confirmed.

Unique index shapes and shard-key constraints are defined in `INDEXING-STRATEGY.md`.

---

## 4. Critical Write Primitives

These are logical predicates and mutations, not implementation code.

### 4.1 Idempotency Guard

| Step | Rule |
|---|---|
| Predicate | No record exists for `(scopeId, operationType, idempotencyKey)`. |
| Guard | Unique index on `(scopeId, operationType, idempotencyKey)`. |
| On success | Create record in `in_progress`; store `requestHash`. |
| On duplicate | If hash matches, return/settle on original result; if hash differs, reject key misuse. |

### 4.2 Inventory Counter Allocation — Capacity-Only Model

| Step | Rule |
|---|---|
| Predicate | Inventory doc exists, status is open, and `availableCount >= quantity`. |
| Mutation | `availableCount -= quantity`, `allocatedCount += quantity`, `version += 1`. |
| Failure | Do not create booking/reservation; return availability error. |
| Atomicity | Predicate and mutation are one conditional document write. |

This prevents two users from both observing and consuming the last seats.

### 4.3 Seat Segment Claim — Physical Seat Model (Conditional)

For a journey from stop `S` to stop `E`, the required segment claim documents are those whose segment range is inside that journey.

| Step | Rule |
|---|---|
| Predicate | Every required `(inventoryUnitId, seatId, segmentOrdinal)` doc has `state == available`. |
| Mutation | Set each required doc to `claimed`, with the same `claimGroupId`, `holderType = booking`, `holderId = bookingId`. |
| Ordering | Process claim docs in deterministic order to reduce contention/deadlocks. |
| Failure | If any required doc fails the predicate, abort the transaction. |
| Overlap result | Competing journeys sharing a segment contend on the same document; only one succeeds. |

Non-overlapping journeys do not share claim documents, so they may use the same physical seat without conflict.

### 4.4 Booking and Payment Record Creation

| Step | Rule |
|---|---|
| Predicate | Idempotency guard acquired; inventory/claims succeeded. |
| Mutation | Create `bookings` with embedded passengers and create initial `payments` record. |
| Consistency | Booking confirmed state requires successful payment outcome. |
| External calls | Payment/email network calls are not held inside the transaction. |

---

## 5. MVP Direct Purchase Transaction Boundary — No Hold

### 5.1 Preconditions

- Authenticated user with server-side authorization.
- Validated request at server boundary: schedule, stop sequences, quantity, passenger fields.
- Journey endpoints valid for the schedule.
- Scoped idempotency key present or generated by the approved mechanism.
- Payment strategy approved: mock/synchronous outcome; real async provider is next iteration.

### 5.2 Logical Sequence

```mermaid
sequenceDiagram
    participant Client
    participant API as Server API
    participant Idem as Idempotency Records
    participant DB as MongoDB Atlas
    participant Pay as Payment Adapter
    participant Email as Email Adapter

    Client->>API: Purchase request with idempotency key
    API->>API: Authenticate, authorize, validate input
    API->>Idem: Acquire scoped operation guard
    alt Duplicate completed request
        Idem-->>API: Existing result
        API-->>Client: Original result
    else New request
        API->>Pay: Resolve immediate mock/synchronous outcome
        Pay-->>API: Success or failure
        alt Payment success
            API->>DB: Begin short transaction
            API->>DB: Conditional inventory/claim writes
            API->>DB: Create booking with passengers
            API->>DB: Create payment record
            API->>Idem: Mark completed with result
            API->>DB: Commit
            API->>Email: Record/send approved email event after commit
            API-->>Client: Confirmed ticket
        else Payment failure
            API->>Idem: Record failed outcome
            API-->>Client: Safe failure result
        end
    end
```

### 5.3 Why Payment Is Handled This Way

- No real money should be charged before inventory is known to be available unless an approved authorization/void flow exists.
- No long external call should occur inside a MongoDB transaction.
- With a mock payment adapter, the outcome can be resolved without external money movement; if inventory allocation then fails, no real-world compensation is needed.
- With a real provider or async webhook, the MVP boundary is **blocked** until REQ-012 and a future hold/reservation decision are approved.

### 5.4 Commit and Rollback

| Condition | Outcome |
|---|---|
| Idempotency acquired, payment success, inventory/claims succeed, writes succeed | Commit booking/payment/inventory state. |
| Insufficient availability or seat conflict | Abort; no booking/payment confirmed state. |
| Any write fails | Abort; all transaction writes roll back. |
| Email fails after commit | Booking/payment remains valid; record `emailEvents` failure. |
| Commit result ambiguous | Reread idempotency record using same key; do not blindly retry as new request. |

---

## 6. Capacity-Only vs Physical Seat Paths

| Model | Authority | Atomic Guard | Status |
|---|---|---|---|
| Capacity-only per schedule/departure | `seatInventory.availableCount` | Conditional counter update | Proposed fallback pending REQ-008. |
| Segment counters without physical seats | Optional `segmentInventory` counters | Conditional update per affected segment | Conditional; needs REQ-008/BR-JS-003 approval. |
| Physical seat claims | `seatSegmentClaims` | Conditional state transition per seat segment | Conditional; needs REQ-010/seat-number approval. |

The critical overlapping-seat requirement is fully enforced by the physical seat claim model. The capacity-only model prevents over-capacity but does not assign physical seats.

---

## 7. Future Hold Flow — Not MVP

### 7.1 Hold Creation

| Step | Rule |
|---|---|
| Predicate | Availability/claim units support the requested quantity and journey. |
| Mutation | Create `holds` doc with `state = active`, `expiresAt`; mark claims `held` with `holderType = hold`. |
| Counter | `heldCount += quantity`, `availableCount -= quantity`. |
| Idempotency | Unique scoped hold key. |

### 7.2 Hold Confirmation

| Step | Rule |
|---|---|
| Predicate | Hold is `active` and not expired; payment success recorded. |
| Mutation | Claims transition `held → claimed`; hold becomes `confirmed`; booking created. |
| Counter | `heldCount -= quantity`, `allocatedCount += quantity`; `availableCount` unchanged if both counters move together. |
| Idempotency | Duplicate confirm returns original result. |

### 7.3 Hold Expiry

| Step | Rule |
|---|---|
| Predicate | Hold `state == active` and `expiresAt <= now`. |
| Mutation | Hold `active → expired`; matching held claims become `available`; `heldCount -= quantity`. |
| Exactly-once | State transition and claim release guarded by `holdId`, `claimGroupId`, and claim state. |
| Duplicate expiry | Ignored if hold no longer active. |
| Mechanism | Lazy expiry on access is preferred initially; scheduled cleanup only if approved. |
| TTL caution | TTL deletion may clean terminal documents but must not be the release mechanism. |

---

## 8. Duplicate Booking and Payment Prevention

| Scenario | Protection |
|---|---|
| User double-clicks purchase | Unique idempotency key; one effective booking. |
| Network retry after timeout | Same key returns original result after idempotency lookup. |
| Same key with modified payload | Reject due to different `requestHash`. |
| Concurrent identical requests | One acquires unique key; others observe in-progress/completed result. |
| Duplicate payment callback | Unique provider event reference; duplicate marked `ignored_duplicate`. |
| Duplicate seat claim | Unique claim unit plus conditional state transition. |
| Duplicate email trigger | Proposed event guard pending REQ-011. |

---

## 9. Rollback and Failure Matrix

| Failure | Database Action | User/Business Outcome |
|---|---|---|
| Validation failure | No transaction started. | Safe validation error. |
| Authorization failure | No transaction started. | Forbidden/auth error; no state change. |
| Duplicate idempotency key, same hash | No new transaction. | Original result returned. |
| Duplicate idempotency key, different hash | No transaction. | Key misuse rejected. |
| Insufficient inventory | Conditional write fails; transaction aborts. | Availability error. |
| Seat segment conflict | Conditional claim fails; transaction aborts. | Seat/journey unavailable error. |
| Payment failure | No confirmed booking created. | Safe failure outcome. |
| DB write error | Transaction aborts. | Retry allowed with same idempotency key. |
| Commit uncertainty | Idempotency record is authoritative. | Resolve before retrying. |
| Email failure | Booking/payment unchanged. | Email event records failure. |
| Future hold expiry duplicate | Conditional transition fails harmlessly. | No double release. |

---

## 10. Concurrency Examples

### 10.1 Last Two Seats

```text
availableCount = 2
Request A: quantity 2
Request B: quantity 2
```

Acceptable outcomes:

```text
A succeeds; availableCount = 0; B fails.
B succeeds; availableCount = 0; A fails.
```

Unacceptable:

```text
Both succeed; availableCount < 0.
```

The conditional inventory predicate ensures only one allocation succeeds.

### 10.2 Overlapping Physical Seat Segments

```text
Seat X has claim units for segments 1, 2, 3.
Journey A: stop 2 → stop 4 needs segments 2 and 3.
Journey B: stop 2 → stop 3 needs segment 2.
```

Only one journey can claim Seat X because both require segment 2 claim units.

### 10.3 Non-Overlapping Physical Seat Segments

```text
Journey A: stop 1 → stop 2 needs segment 1.
Journey B: stop 3 → stop 4 needs segment 3.
```

Both may claim Seat X because they use different claim units.

---

## 11. Transaction Limitations and Discipline

| Limitation | Design Response |
|---|---|
| Transactions should be short | Keep external payment/email calls outside transactions. |
| Write conflicts can abort transactions | Retry bounded using same idempotency key. |
| Cross-shard transactions are costlier | Prefer replica set; colocate critical docs if sharding. |
| Unique indexes may not be globally enforced when sharded | Include shard key in unique indexes. |
| `_id` is not a global uniqueness guarantee on sharded collections | Use shard-key-compatible unique constraints for business keys. |
| Large/long transactions increase risk | Keep documents small and transaction scope narrow. |
| TTL timing is nondeterministic | Never use TTL as the business expiry/release mechanism. |

---

## 12. Sharding Considerations

### 12.1 Current Position

No sharding in MVP. Replica set first.

### 12.2 If Sharding Becomes Necessary

| Area | Consideration |
|---|---|
| Inventory/claims | Ranged `inventoryUnitId` shard key keeps claim uniqueness compatible with `(inventoryUnitId, seatId, segmentOrdinal)`. |
| Bookings/payments | Choose shard key based on whether critical transaction colocation or user-history queries dominate. Critical correctness wins. |
| Idempotency | Unique key must include shard key prefix, e.g., `(scopeId, operationType, idempotencyKey)`. |
| Auth collections | Avoid sharding initially; validate adapter compatibility first. |
| Catalog | Keep unsharded unless data volume proves otherwise. |
| Cross-shard transactions | Re-test concurrency, rollback, and retry behavior after sharding. |

### 12.3 Hashed Shard Keys

A hashed shard key may distribute data well but can conflict with required unique indexes. Do not choose a hashed key until uniqueness requirements are revalidated.

---

## 13. Required Concurrency Tests

Before implementation is considered complete:

| Test | Expected Result |
|---|---|
| Parallel last-seat purchases | Only capacity-compliant requests succeed. |
| Same idempotency key submitted concurrently | One booking/payment effect. |
| Same idempotency key with different payload | Rejected. |
| Overlapping segment claims for one seat | Only one active claim group. |
| Non-overlapping segment claims for one seat | Both succeed. |
| Transaction abort mid-flow | No partial booking/inventory/payment state. |
| Payment success followed by DB failure (mock) | Retry with same key does not duplicate booking. |
| Email failure after commit | Booking/payment unchanged; email failure recorded. |
| Future hold expiry repeated | Seats released exactly once. |
| Sharded topology (if introduced) | All above tests pass with shard-key-compatible uniqueness. |

---

## 14. Open Decisions and Approval Requests

| ID | Decision | Impact |
|---|---|---|
| DB-OPEN-001 | Confirm AD-005..AD-007 interpretation. | ADR traceability. |
| DB-OPEN-002 | Confirm holds/refunds remain future-only. | Whether hold/refund transaction paths are implemented. |
| REQ-003 | Mock vs real payment provider. | Payment transaction boundary and compensation needs. |
| REQ-008 | Inventory unit granularity. | Conditional update target. |
| REQ-010 | Physical seat selection/seat numbers. | Need for `seatSegmentClaims`. |
| BR-JS-003 | Segment-level seat reuse. | Claim-unit model vs full-schedule counters. |
| REQ-012 | Payment failure/timeout/cancel behavior. | Rollback/compensation rules. |
| REQ-013 | Idempotency mechanism and key issuance. | Duplicate guard shape. |
| DB-OPEN-003 | Official driver vs approved integration. | Transaction/connection configuration. |
| DB-OPEN-004 | Replica set only vs eventual sharded topology. | Shard key and unique index constraints. |

**Approval gate**: Do not implement transactions, conditional update operations, validators, or indexes until these decisions are resolved or explicitly deferred.
