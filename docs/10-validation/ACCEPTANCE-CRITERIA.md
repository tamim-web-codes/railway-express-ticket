# Acceptance Criteria

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for owner approval
- **Reviewer role**: Senior Business Analyst / QA Lead
- **Last updated**: 2026-11-30
- **Purpose**: Define independently testable Gherkin acceptance criteria for the validated MVP use cases and requested failure/concurrency scenarios.
- **Companion documents**: `docs/10-validation/USE-CASE-VALIDATION.md`, `docs/10-validation/REQUIREMENT-TRACEABILITY.md`
- **Scope**: Acceptance criteria only. No application code, development tasks, providers, schemas, or database operations are defined.

---

## 1. Conventions

### 1.1 Status labels

| Status | Meaning |
|---|---|
| `Ready` | All expected behavior is confirmed and the criterion can be executed as written. |
| `Conditional` | Execution requires a named decision or approved provider fixture; the scenario structure is ready. |
| `Blocked` | Expected behavior is unresolved or conflicting; criterion is included for approval only. |
| `Future-only` | Behavior is explicitly outside MVP and must not be implemented without scope approval. |

### 1.2 Fixture data contract

Test fixtures must use abstract, non-official values. These are test inputs, not business policies.

| Fixture | Meaning |
|---|---|
| `STATION_A`, `STATION_B`, `STATION_C` | Abstract station identifiers |
| `STOP_1..STOP_4` | Abstract ordered stops on `SCHEDULE_A` |
| `SCHEDULE_A` | Test schedule with confirmed capacity `100` |
| `USER_PASSENGER_A`, `USER_PASSENGER_B` | Distinct passenger accounts |
| `USER_OPERATOR_A`, `USER_ADMIN_A` | Accounts with the named role, when role management is approved |
| `BOOKING_A`, `PAYMENT_A` | Existing booking/payment owned by `USER_PASSENGER_A` |
| `AMOUNT_A`, `CURRENCY_C` | Approved test amount and ISO 4217 currency |
| `IDEMPOTENCY_KEY_A` | Stable test idempotency key |
| `EXPIRED_HOLD_A` | Future-only hold fixture with `expiresAt` in the past |
| `APPROVED_*_RULE` | Owner-approved policy value referenced by blocked criteria |

### 1.3 Non-invention rule

No criterion asserts a railway fare, official route, official station code, hold duration, cancellation rule, refund rule, or provider behavior that has not been approved. Where such a value is required, a fixture placeholder is used and the criterion is marked `Conditional` or `Blocked`.

### 1.4 ID index

| Use case | Acceptance criteria | Test scenarios |
|---|---|---|
| VUC-001 | VAC-001..VAC-004 | TS-001..TS-004 |
| VUC-002 | VAC-005..VAC-008 | TS-005..TS-008 |
| VUC-003 | VAC-009..VAC-012 | TS-009..TS-012 |
| VUC-004 | VAC-013..VAC-017 | TS-013..TS-017 |
| VUC-005 | VAC-018..VAC-021 | TS-018..TS-021 |
| VUC-006 | VAC-022..VAC-024 | TS-022..TS-024 |
| VUC-007 | VAC-025..VAC-027 | TS-025..TS-027 |
| VUC-008 | VAC-028..VAC-031 | TS-028..TS-031 |
| VUC-009 | VAC-032..VAC-036 | TS-032..TS-036 |
| VUC-010 | VAC-037..VAC-040 | TS-037..TS-040 |
| VUC-011 | VAC-041..VAC-043 | TS-041..TS-043 |
| VUC-012 | VAC-044..VAC-049 | TS-044..TS-049 |
| VUC-013 | VAC-050..VAC-052 | TS-050..TS-052 |
| VUC-014 | VAC-053..VAC-055 | TS-053..TS-055 |
| VUC-015 | VAC-056..VAC-059 | TS-056..TS-059 |
| VUC-016 | VAC-060..VAC-062 | TS-060..TS-062 |
| VUC-017 | VAC-063..VAC-066 | TS-063..TS-066 |
| VUC-018 | VAC-067..VAC-069 | TS-067..TS-069 |
| VUC-019 | VAC-070..VAC-071 | TS-070..TS-071 |

---

## 2. VUC-001 — Passenger Account Access

### VAC-001 — Valid passenger access under approved lifecycle

- **Use case**: VUC-001 | **Type**: Positive | **Status**: Blocked (`REQ-004`, `REQ-014`)
- **Sources**: US-PAS-001, UF-001, FR-A-001/004, ADR-ARCH-007
- **Test scenario**: TS-001

```gherkin
Scenario: Valid passenger registers or logs in using the approved account lifecycle
  Given the approved account lifecycle fixture "APPROVED_ACCOUNT_FLOW"
  And a valid passenger identity not already registered, or an existing valid passenger credential
  When the passenger completes the approved registration or login flow
  Then an authenticated session is established for the passenger
  And the server assigns the role "passenger" from server-controlled data
  And no client-supplied privileged field is accepted
```

### VAC-002 — Invalid account input or credentials

- **Use case**: VUC-001 | **Type**: Negative | **Status**: Blocked (`REQ-004`, `REQ-014`)
- **Sources**: UF-001 F1/F3, VAL-001, ERR-001/002
- **Test scenario**: TS-002

```gherkin
Scenario: Invalid account data or credentials are rejected safely
  Given a malformed registration request or invalid login credentials
  When the request is submitted
  Then the response is a safe client error
  And no account or session state is created or changed
  And credential failure messaging does not reveal whether the email exists
```

### VAC-003 — Logout invalidates the session

- **Use case**: VUC-001 | **Type**: Security | **Status**: Blocked (`REQ-004`, `REQ-014`)
- **Sources**: FR-A-006, UF-001 lifecycle
- **Test scenario**: TS-003

```gherkin
Scenario: Logout terminates an active session
  Given USER_PASSENGER_A has an active session
  When the passenger logs out
  Then the session is invalidated
  And a subsequent protected request using the previous session returns 401
  And no protected data is returned
```

### VAC-004 — Privileged fields cannot be self-assigned

- **Use case**: VUC-001 | **Type**: Security | **Status**: Ready
- **Sources**: FR-A-002, VAL-004, SEC-001, API auth rules
- **Test scenario**: TS-004

```gherkin
Scenario: Passenger cannot self-assign a privileged role or status
  Given an unauthenticated or passenger request body containing role, status, or emailVerified
  When the registration or profile request is submitted
  Then those fields are rejected or ignored by server validation
  And the resulting account role remains "passenger"
  And the account status is not elevated by the client request
```

---

## 3. VUC-002 — Search Schedules and Availability

### VAC-005 — Valid search returns schedules with advisory availability

- **Use case**: VUC-002 | **Type**: Positive | **Status**: Conditional (`REQ-001`, `REQ-007`, `REQ-018`)
- **Sources**: US-PAS-002, UF-002, FR-S-001/003, AC-001
- **Test scenario**: TS-005

```gherkin
Scenario: Valid search returns matching schedules
  Given STATION_A and STATION_B are valid approved test stations
  And SCHEDULE_A is a valid schedule for the requested service date
  When a search request uses the approved required criteria
  Then the response contains matching schedules or an empty result set without error
  And each result includes current availability marked as advisory
  And the response includes pagination metadata
  And the availability response is not cacheable as authoritative
```

### VAC-006 — No-results search

- **Use case**: VUC-002 | **Type**: Boundary | **Status**: Conditional (`REQ-001`)
- **Sources**: US-PAS-002 AC2, UF-002 A1
- **Test scenario**: TS-006

```gherkin
Scenario: Search with no matching schedules returns an empty result
  Given valid search criteria for which no schedule exists
  When the search is submitted
  Then the response is successful with an empty data array
  And pagination metadata reports totalItems 0
  And no server error is returned
```

### VAC-007 — Invalid search input

- **Use case**: VUC-002 | **Type**: Negative | **Status**: Conditional (`REQ-001`, `REQ-018`)
- **Sources**: UF-002 F1, VAL-007, ERR-001
- **Test scenario**: TS-007

```gherkin
Scenario: Invalid search input is rejected before querying business state
  Given a search request with a malformed station identifier or invalid date format
  When the request is submitted
  Then the response is a validation error
  And no booking, inventory, or payment state is changed
  And the error details do not expose internal data
```

### VAC-008 — Unsupported filters and seat-class filters are rejected

- **Use case**: VUC-002 | **Type**: Boundary | **Status**: Conditional (API-OPEN-009)
- **Sources**: MVP-003, FR-S-005, OOS-004
- **Test scenario**: TS-008

```gherkin
Scenario: Search does not accept out-of-scope seat-class filtering
  Given a search request containing a seatClass filter or an unknown sort key
  When the request is submitted
  Then the request is rejected according to the approved unknown-parameter policy
  And no seat class is present in any result
  And limit values above the approved maximum are rejected
```

---

## 4. VUC-003 — Journey, Quantity, and Booking Details

### VAC-009 — Valid journey and quantity proceed to booking

- **Use case**: VUC-003 | **Type**: Positive | **Status**: Conditional (`REQ-008`, `REQ-010`)
- **Sources**: US-PAS-003 AC1, UF-003 steps 1-3, FR-B-001
- **Test scenario**: TS-009

```gherkin
Scenario: Valid journey selection proceeds to booking creation
  Given STOP_1 and STOP_3 are valid ordered stops for SCHEDULE_A
  And quantity 2 is less than or equal to current availability
  When the passenger submits the approved booking detail fixture
  Then input validation passes
  And the request proceeds to atomic availability validation
  And no seat class field is accepted
```

### VAC-010 — Quantity boundaries

- **Use case**: VUC-003 | **Type**: Boundary | **Status**: Ready
- **Sources**: BR-SA-006, VAL-002, API quantity rule
- **Test scenario**: TS-010

```gherkin
Scenario Outline: Quantity is validated against the confirmed integer range
  Given SCHEDULE_A has sufficient availability
  When a booking request is submitted with quantity "<quantity>"
  Then the result is "<result>"

  Examples:
    | quantity | result |
    | 1        | accepted |
    | 100      | accepted |
    | 0        | rejected |
    | -1       | rejected |
    | 101      | rejected |
    | 1.5      | rejected |
```

### VAC-011 — Quantity greater than availability is rejected

- **Use case**: VUC-003 | **Type**: Negative | **Status**: Ready
- **Sources**: BR-SA-007, BR-SA-008, ERR-004, VAL-002
- **Test scenario**: TS-011

```gherkin
Scenario: Booking quantity exceeds current availability
  Given SCHEDULE_A has availableCount 2
  When a passenger requests quantity 3
  Then the request is rejected with an insufficient-availability conflict
  And availability remains 2
  And no booking or payment record is created
```

### VAC-012 — No per-person ticket limit

- **Use case**: VUC-003 | **Type**: Boundary | **Status**: Conditional (REQ-009 risk acceptance)
- **Sources**: MVP-004, BR-SA-004, BR-AC-004
- **Test scenario**: TS-012

```gherkin
Scenario: Same passenger books repeatedly up to remaining availability
  Given USER_PASSENGER_A already owns a booking on SCHEDULE_A
  And SCHEDULE_A still has availableCount greater than 0
  When USER_PASSENGER_A requests another booking within remaining availability
  Then the request is not rejected solely because of a per-person limit
  And availability is reduced only by the new requested quantity
  And the abuse-risk decision "APPROVED_NO_LIMIT_RISK" remains recorded as pending until approved
```

---

## 5. VUC-004 — Booking Creation

### VAC-013 — Valid booking creates an owned booking and allocates seats atomically

- **Use case**: VUC-004 | **Type**: Positive | **Status**: Conditional (`REQ-008`, `REQ-012`)
- **Sources**: US-PAS-004 AC1, FR-B-001/002, BR-BL-001, INV-001/002
- **Test scenario**: TS-013

```gherkin
Scenario: Valid booking request creates exactly one booking
  Given USER_PASSENGER_A has an authenticated session
  And SCHEDULE_A has availability greater than or equal to quantity 2
  And the booking request contains exactly 2 passenger entries
  When the booking request is submitted with a valid idempotency key
  Then one booking owned by USER_PASSENGER_A is created
  And booked count increases by 2
  And available count decreases by 2
  And no count is negative
  And the booking is not confirmed without the approved successful payment outcome
```

### VAC-014 — Client-controlled privileged booking fields are rejected

- **Use case**: VUC-004 | **Type**: Security | **Status**: Ready
- **Sources**: API `POST /bookings`, SEC-001, VAL-001/004
- **Test scenario**: TS-014

```gherkin
Scenario: Booking request cannot set server-owned fields
  Given a booking request containing client values for totalAmount, currency, state, role, or seatClass
  When the request is submitted
  Then those fields are rejected or ignored according to the approved contract
  And the server-derived amount is used
  And the booking state is set only by server lifecycle rules
  And no seat class is created
```

### VAC-015 — Insufficient inventory causes no partial mutation

- **Use case**: VUC-004 | **Type**: Failure | **Status**: Ready
- **Sources**: BR-CB-003, INV-008, ERR-004
- **Test scenario**: TS-015

```gherkin
Scenario: Failed allocation leaves no partial state
  Given SCHEDULE_A has availableCount 1
  When a booking request for quantity 2 is submitted
  Then the request fails with an availability conflict
  And no booking document exists for the request
  And no payment attempt exists for the request
  And availableCount, allocatedCount, and heldCount are unchanged
```

### VAC-016 — Sold-out schedule rejects without waitlist

- **Use case**: VUC-004 | **Type**: Boundary | **Status**: Ready
- **Sources**: MVP-002, BR-EDGE-005, FR-B-007
- **Test scenario**: TS-016

```gherkin
Scenario: Sold-out schedule has no booking or waitlist path
  Given SCHEDULE_A has availableCount 0
  When a passenger requests a booking
  Then the request is rejected
  And no waitlist entry is created
  And no queue position is returned
  And no inventory count changes
```

### VAC-017 — Booking revalidates stale search availability

- **Use case**: VUC-004 | **Type**: Concurrency | **Status**: Conditional (VG-022)
- **Sources**: BR-EDGE-004, BR-AC-003 (Proposed), API concurrency note
- **Test scenario**: TS-017

```gherkin
Scenario: Availability shown by search is not authoritative at booking time
  Given search previously displayed availableCount 5 on SCHEDULE_A
  And current authoritative availableCount is 1
  When the passenger submits a booking for quantity 2
  Then the request is rejected using current availability
  And availableCount remains 1
  And no booking is created
```

---

## 6. VUC-005 — Pay and Confirm Purchase

### VAC-018 — Successful payment confirms the booking

- **Use case**: VUC-005 | **Type**: Positive | **Status**: Conditional (`REQ-003`, `REQ-012`)
- **Sources**: US-PAS-005 AC1, UF-004, FR-P-001/003, BR-PAY-007
- **Test scenario**: TS-018

```gherkin
Scenario: Approved successful payment outcome confirms the booking
  Given BOOKING_A exists in the approved non-confirmed state
  And PAYMENT_A is associated with BOOKING_A
  And the approved payment test double returns outcome "succeeded"
  When the successful outcome is processed
  Then a successful payment record is associated with BOOKING_A
  And BOOKING_A transitions to the approved confirmed booking state
  And exactly one confirmation email event is created if that event is approved
```

### VAC-019 — Failed payment does not confirm the booking

- **Use case**: VUC-005 | **Type**: Failure | **Status**: Blocked (`REQ-012`)
- **Sources**: US-PAS-005 AC2, UF-004 F1, FR-P-004
- **Test scenario**: TS-019

```gherkin
Scenario: Failed payment leaves booking unconfirmed
  Given BOOKING_A exists in the approved non-confirmed state
  And the approved payment test double returns outcome "failed"
  When the failed outcome is processed
  Then BOOKING_A is not confirmed
  And inventory treatment equals "APPROVED_PAYMENT_FAILURE_RULE"
  And the failure outcome is recorded with safe detail
  And no paid booking exists without a successful payment record
```

### VAC-020 — Timeout or cancel follows an approved terminal rule

- **Use case**: VUC-005 | **Type**: Failure | **Status**: Blocked (`REQ-012`)
- **Sources**: UF-004 F2, FR-P-004, BR-AC-005
- **Test scenario**: TS-020

```gherkin
Scenario: Timeout or canceled payment is resolved under the approved rule
  Given PAYMENT_A is in a payment attempt state
  And the approved payment test double returns outcome "APPROVED_TIMEOUT_OR_CANCEL_OUTCOME"
  When the outcome is processed
  Then the payment state equals "APPROVED_PAYMENT_STATE"
  And the booking state equals "APPROVED_BOOKING_STATE"
  And inventory treatment equals "APPROVED_PAYMENT_RELEASE_RULE"
  And no second confirmation can occur later for the same attempt
```

### VAC-021 — No confirmed booking without successful payment

- **Use case**: VUC-005 | **Type**: Security/Integrity | **Status**: Ready
- **Sources**: BR-PAY-007, BR-BL-003, INV-005, FR-P-005
- **Test scenario**: TS-021

```gherkin
Scenario: System invariant rejects confirmed booking without successful payment
  Given a booking state is set to the approved confirmed state
  And no successful payment outcome is associated with the booking
  When state consistency is checked
  Then the state combination is invalid
  And the booking is not exposed as confirmed
  And the inconsistency is logged with safe diagnostic detail
```

---

## 7. VUC-006 — View Own Booking and Payment Status

### VAC-022 — Owner can read own booking and payment

- **Use case**: VUC-006 | **Type**: Positive | **Status**: Conditional (missing source story)
- **Sources**: API `GET /bookings/{bookingId}`, `GET /payments/{paymentId}`, VG-027
- **Test scenario**: TS-022

```gherkin
Scenario: Passenger retrieves a booking they own
  Given BOOKING_A is owned by USER_PASSENGER_A
  And USER_PASSENGER_A has an active session
  When the passenger requests BOOKING_A and its associated payment
  Then the response is 200
  And the returned booking and payment belong to the authenticated user
  And sensitive payment fields are minimized according to the approved contract
```

### VAC-023 — Cross-owner access returns not found

- **Use case**: VUC-006 | **Type**: Security | **Status**: Ready
- **Sources**: API ownership rule, VAL-004, VG-021
- **Test scenario**: TS-023

```gherkin
Scenario: Passenger cannot read another passenger's booking
  Given BOOKING_A is owned by USER_PASSENGER_A
  And USER_PASSENGER_B has an active passenger session
  When USER_PASSENGER_B requests BOOKING_A
  Then the response is 404
  And no booking details, passenger details, or payment details are returned
```

### VAC-024 — Unauthenticated read is rejected

- **Use case**: VUC-006 | **Type**: Security | **Status**: Ready
- **Sources**: FR-A-003, ERR-002, API ownership rule
- **Test scenario**: TS-024

```gherkin
Scenario: Unauthenticated request cannot read booking data
  Given BOOKING_A exists
  And the request has no valid session
  When the booking endpoint is called
  Then the response is 401
  And no booking data is returned
```

---

## 8. VUC-007 — Email Notifications

### VAC-025 — Approved email event triggers a send attempt

- **Use case**: VUC-007 | **Type**: Positive | **Status**: Blocked (`REQ-011`)
- **Sources**: US-PAS-006, US-SYS-003, UF-005, FR-E-001
- **Test scenario**: TS-025

```gherkin
Scenario: Approved event produces an email attempt
  Given event type "APPROVED_EMAIL_EVENT" occurs and is included in the approved MVP event list
  And the recipient fixture is valid
  When the event is processed
  Then an email event record is created
  And a send attempt is recorded with a timestamp
  And booking and payment states are unchanged by the email attempt
```

### VAC-026 — Email failure does not corrupt booking or payment

- **Use case**: VUC-007 | **Type**: Failure | **Status**: Ready
- **Sources**: BR-EDGE-009, INV-010, ERR-007
- **Test scenario**: TS-026

```gherkin
Scenario: Email provider failure leaves core state intact
  Given BOOKING_A and PAYMENT_A are in their approved post-success states
  And the email test double fails
  When the email event is processed
  Then the email event status records failure
  And BOOKING_A and PAYMENT_A remain unchanged
  And the user-facing booking/payment result does not fail because of the email failure
```

### VAC-027 — Admin email event view does not expose sensitive content

- **Use case**: VUC-007 | **Type**: Security | **Status**: Conditional (`REQ-011`, `REQ-017`)
- **Sources**: FR-E-003, API `GET /admin/email-events`
- **Test scenario**: TS-027

```gherkin
Scenario: Email event records are safe for admin viewing
  Given an email event exists for BOOKING_A
  And USER_ADMIN_A has an active admin session
  When the admin views email events
  Then only approved minimized metadata is returned
  And no email body, credentials, raw provider payload, or unnecessary PII is exposed
```

---

## 9. VUC-008 — Concurrent Booking Safety

### VAC-028 — Last-seat concurrent booking has exactly one winner

- **Use case**: VUC-008 | **Type**: Concurrency | **Status**: Conditional (`REQ-008`, REQ-013)
- **Sources**: US-SYS-001, FR-B-004, BR-CB-001/002, BR-AC-002
- **Test scenario**: TS-028

```gherkin
Scenario: Two passengers compete for the last seat
  Given SCHEDULE_A has availableCount 1
  And two authenticated passengers submit valid booking requests for quantity 1 concurrently
  When both requests are processed
  Then exactly one request creates a booking
  And the other request returns an availability conflict
  And final availableCount is 0
  And final booked count is 100
  And no partial booking or payment state exists for the losing request
```

### VAC-029 — Over-capacity concurrent requests never exceed capacity

- **Use case**: VUC-008 | **Type**: Concurrency | **Status**: Conditional (`REQ-008`)
- **Sources**: FR-B-004, NFR-003, INV-001/002/008
- **Test scenario**: TS-029

```gherkin
Scenario: Many concurrent requests cannot overbook a schedule
  Given SCHEDULE_A has availableCount 10
  And 20 valid concurrent booking requests each request quantity 1
  When all requests are processed
  Then no more than 10 requests succeed
  And every unsuccessful request returns a safe conflict error
  And final availableCount is not negative
  And final booked count does not exceed 100
```

### VAC-030 — Write conflict uses bounded retry with same idempotency key

- **Use case**: VUC-008 | **Type**: Failure | **Status**: Conditional (`REQ-013`, VG-023)
- **Sources**: BR-CB-005, transaction strategy retry rule, API `CAPACITY_CONFLICT`
- **Test scenario**: TS-030

```gherkin
Scenario: Transient allocation conflict is retried within the approved bound
  Given a booking request has IDEMPOTENCY_KEY_A
  And the first allocation attempt encounters a transient write conflict
  When the system retries within "APPROVED_MAX_RETRIES"
  Then the same idempotency key is used for every retry
  And at most one booking is created
  And if retries are exhausted, the response is "APPROVED_CONFLICT_ERROR"
  And no double inventory decrement occurs
```

### VAC-031 — Mixed success and failure preserves availability arithmetic

- **Use case**: VUC-008 | **Type**: Integrity | **Status**: Ready
- **Sources**: INV-001/002/008, BR-SA-008/009
- **Test scenario**: TS-031

```gherkin
Scenario: Availability count equals capacity minus successful allocations
  Given SCHEDULE_A starts with capacity 100 and availableCount 100
  And a sequence of valid, invalid, failed, and conflicting booking requests is processed
  When all attempts complete
  Then availableCount equals 100 minus the sum of successful quantities
  And heldCount equals 0 in MVP
  And availableCount is never negative
  And booked count never exceeds 100
```

---

## 10. VUC-009 — Journey Stops and Overlapping Segments

### VAC-032 — Invalid stop order or unsupported stop is rejected

- **Use case**: VUC-009 | **Type**: Negative | **Status**: Blocked (`REQ-007`, `REQ-018`)
- **Sources**: BR-RT-007, BR-JS-001, BR-AC-008
- **Test scenario**: TS-032

```gherkin
Scenario: Journey endpoints must be valid for the schedule
  Given STOP_1 and STOP_3 are valid stops on SCHEDULE_A
  When a journey uses STOP_3 as origin and STOP_1 as destination
  Then the journey is rejected as invalid
  And no availability allocation occurs
  And no booking is created
```

### VAC-033 — Capacity-only model consumes one unit per ticket regardless of segment

- **Use case**: VUC-009 | **Type**: Conditional | **Status**: Conditional (`BR-JS-003`, `REQ-008`)
- **Sources**: BR-JS-004, DB capacity-only fallback
- **Test scenario**: TS-033

```gherkin
Scenario: Overlapping journeys under approved full-schedule consumption
  Given the approved model is "FULL_SCHEDULE_CONSUMPTION"
  And SCHEDULE_A has availableCount 10
  And one booking consumes STOP_1 to STOP_2
  When another booking consumes STOP_1 to STOP_3
  Then availability decreases by the full quantity of both bookings
  And no segment reuse is allowed
  And booked count does not exceed 100
```

### VAC-034 — Segment-aware model blocks overlapping claims

- **Use case**: VUC-009 | **Type**: Conditional/Concurrency | **Status**: Conditional (`BR-JS-003`, `REQ-010`)
- **Sources**: INV-007, DB `seatSegmentClaims`
- **Test scenario**: TS-034

```gherkin
Scenario: Overlapping journeys cannot claim the same seat segment
  Given the approved model is "SEGMENT_AWARE_CLAIMS"
  And a claim exists for the same seat on segment STOP_1 to STOP_2
  When a second booking requires that same segment and seat fixture
  Then the second claim is rejected
  And no partial claim group remains
  And availability is not decremented for the rejected booking
```

### VAC-035 — Segment-aware model permits only approved non-overlapping reuse

- **Use case**: VUC-009 | **Type**: Conditional | **Status**: Conditional (`BR-JS-003`)
- **Sources**: DB segment claim model
- **Test scenario**: TS-035

```gherkin
Scenario: Non-overlapping journeys may reuse a seat only if approved
  Given the approved model is "SEGMENT_AWARE_CLAIMS"
  And a claim exists for segment STOP_1 to STOP_2 on a seat fixture
  When another booking requires segment STOP_3 to STOP_4 on the same seat fixture
  Then reuse is allowed only if "APPROVED_SEGMENT_REUSE" is true
  And each required segment claim remains uniquely owned
  And capacity counters remain within approved invariants
```

### VAC-036 — Concurrent overlapping segment claims are deterministic

- **Use case**: VUC-009 | **Type**: Concurrency | **Status**: Conditional (`BR-JS-003`, REQ-013)
- **Sources**: INV-007, transaction strategy claim ordering
- **Test scenario**: TS-036

```gherkin
Scenario: Concurrent overlapping claims produce at most one valid claim group
  Given two booking requests require overlapping segment claims on SCHEDULE_A
  And both requests are submitted concurrently
  When claim processing completes
  Then at most one request owns each contested segment claim
  And losing requests leave no claimed segments
  And inventory and counters are changed only for successful requests
```

---

## 11. VUC-010 — Excluded Capabilities

### VAC-037 — Cancellation is unavailable in MVP

- **Use case**: VUC-010 | **Type**: Negative | **Status**: Ready
- **Sources**: US-PAS-007, UF-006, OOS-001, BR-CAN-001/002
- **Test scenario**: TS-037

```gherkin
Scenario: Passenger cannot cancel a booking in MVP
  Given BOOKING_A is owned by USER_PASSENGER_A
  When the passenger attempts any cancellation action
  Then the capability is unavailable or the request is rejected as not allowed
  And booking state, inventory, and payment state are unchanged
```

### VAC-038 — Refund is unavailable in MVP

- **Use case**: VUC-010 | **Type**: Negative | **Status**: Ready
- **Sources**: OOS-002, BR-REF-001/002, BR-PAY-008
- **Test scenario**: TS-038

```gherkin
Scenario: No refund path exists in MVP
  Given PAYMENT_A is associated with BOOKING_A
  When any refund action or refund state transition is attempted
  Then the action is unavailable or rejected
  And no refund record, calculation, or provider call is created
  And payment and booking states are unchanged
```

### VAC-039 — Waitlist is unavailable on sold-out schedules

- **Use case**: VUC-010 | **Type**: Boundary | **Status**: Ready
- **Sources**: OOS-003, BR-EDGE-005, BR-BL-005
- **Test scenario**: TS-039

```gherkin
Scenario: Sold-out schedule does not create a waitlist entry
  Given SCHEDULE_A has availableCount 0
  When a passenger attempts to book
  Then the request is rejected
  And no waitlist state or queue record exists
```

### VAC-040 — No temporary hold is used in MVP

- **Use case**: VUC-010 | **Type**: Boundary | **Status**: Ready
- **Sources**: MVP-011, ADR-ARCH-008/009, INV-003
- **Test scenario**: TS-040

```gherkin
Scenario: MVP booking path never creates a hold
  Given a passenger starts from search and proceeds through booking
  When the booking and payment flow completes or fails
  Then no hold record is created
  And heldCount is 0 for every inventory unit
  And no expiry timestamp is used by the booking path
```

---

## 12. VUC-011 — Duplicate Booking Submissions

### VAC-041 — Same idempotency key and payload replays original result

- **Use case**: VUC-011 | **Type**: Duplicate | **Status**: Conditional (`REQ-013`)
- **Sources**: FR-B-008, BR-CB-004, INV-009, API idempotency rule
- **Test scenario**: TS-041

```gherkin
Scenario: Duplicate booking request does not create a second booking
  Given a booking request completed with IDEMPOTENCY_KEY_A and request payload P
  When the same key and equivalent payload P is submitted again
  Then the original booking result is returned
  And no second booking exists
  And inventory is decremented only once
```

### VAC-042 — Same key with different payload is rejected

- **Use case**: VUC-011 | **Type**: Negative | **Status**: Conditional (`REQ-013`)
- **Sources**: API `IDEMPOTENCY_KEY_REUSE`, INV-009
- **Test scenario**: TS-042

```gherkin
Scenario: Idempotency key cannot be reused for a different request
  Given IDEMPOTENCY_KEY_A was used with request payload P
  When the same key is submitted with materially different payload Q
  Then the response is an idempotency-key reuse conflict
  And no booking, payment, or inventory state is changed
```

### VAC-043 — Concurrent duplicates produce one effect

- **Use case**: VUC-011 | **Type**: Concurrency | **Status**: Conditional (`REQ-013`)
- **Sources**: BR-CB-004, INV-009
- **Test scenario**: TS-043

```gherkin
Scenario: Concurrent duplicate requests create at most one booking
  Given two identical booking requests use IDEMPOTENCY_KEY_A
  And both are submitted concurrently
  When processing completes
  Then at most one booking exists
  And inventory is decremented only once
  And every response is either the original result or an approved conflict response
```

---

## 13. VUC-012 — Failed, Duplicate, and Timed-Out Payments

### VAC-044 — Duplicate successful callbacks confirm once

- **Use case**: VUC-012 | **Type**: Duplicate | **Status**: Conditional (`REQ-013`, `REQ-012`)
- **Sources**: US-SYS-002, BR-PAY-006, BR-AC-006, INV-006
- **Test scenario**: TS-044

```gherkin
Scenario: Repeated successful payment callback does not double-confirm
  Given PAYMENT_A has one successful verified callback
  When the same callback or provider event is delivered again
  Then the duplicate is acknowledged without a second state transition
  And BOOKING_A is confirmed only once
  And only one effective successful payment effect is recorded
```

### VAC-045 — Unverified callback is rejected

- **Use case**: VUC-012 | **Type**: Security | **Status**: Conditional (`REQ-003`, API-OPEN-004)
- **Sources**: BR-PAY-005, API IPN verification sequence
- **Test scenario**: TS-045

```gherkin
Scenario: Payment callback with invalid signature is rejected
  Given a callback payload with an invalid verify_sign value
  When the callback is submitted
  Then it is rejected
  And no payment confirmation occurs
  And BOOKING_A remains unconfirmed
  And no sensitive callback data is logged
```

### VAC-046 — Callback mismatch is rejected

- **Use case**: VUC-012 | **Type**: Security | **Status**: Conditional (`API-OPEN-008`)
- **Sources**: API IPN amount/tran/currency match rule
- **Test scenario**: TS-046

```gherkin
Scenario: Callback amount or transaction reference does not match booking
  Given PAYMENT_A is linked to BOOKING_A with AMOUNT_A and CURRENCY_C
  When a verified callback reports a different transaction reference, amount, or currency
  Then the callback is rejected
  And no booking confirmation occurs
  And the mismatch is logged with safe detail
```

### VAC-047 — High-risk callback is not auto-confirmed

- **Use case**: VUC-012 | **Type**: Security/Failure | **Status**: Blocked (`API-OPEN-005`)
- **Sources**: API risk policy requirement
- **Test scenario**: TS-047

```gherkin
Scenario: High-risk callback follows the approved risk policy
  Given a verified callback reports risk_level 1
  When the callback is processed
  Then the booking is not auto-confirmed
  And the outcome equals "APPROVED_HIGH_RISK_POLICY"
  And no inventory or payment effect occurs beyond the approved policy
```

### VAC-048 — Browser return is non-authoritative

- **Use case**: VUC-012 | **Type**: Security | **Status**: Conditional (`REQ-012`)
- **Sources**: API browser return endpoints
- **Test scenario**: TS-048

```gherkin
Scenario: Success redirect does not confirm payment
  Given BOOKING_A is unconfirmed
  When the browser success return endpoint is called with a valid transaction reference
  Then the response redirects to the client result page
  And no payment or booking state changes
  And the client must fetch authoritative state
```

### VAC-049 — Payment provider unavailable returns a safe failure

- **Use case**: VUC-012 | **Type**: Failure | **Status**: Conditional (`REQ-003`)
- **Sources**: ERR-008, API `UPSTREAM_UNAVAILABLE`
- **Test scenario**: TS-049

```gherkin
Scenario: Checkout provider is unavailable
  Given BOOKING_A is owned by USER_PASSENGER_A and payable
  And the payment test double is unavailable
  When checkout is initiated
  Then the response is a safe upstream-unavailable error
  And BOOKING_A is not confirmed
  And retry remains safe under the approved idempotency contract
```

---

## 14. VUC-013 — Operator Access

### VAC-050 — Operator can perform only approved actions

- **Use case**: VUC-013 | **Type**: Positive | **Status**: Blocked (`REQ-005`, `REQ-006`)
- **Sources**: US-OPR-001..003, UF-007, FR-O-001
- **Test scenario**: TS-050

```gherkin
Scenario: Operator performs an approved operational action
  Given USER_OPERATOR_A has an active operator session
  And action "APPROVED_OPERATOR_ACTION" is included in the approved role matrix
  When the operator submits a valid request for that action
  Then the action succeeds
  And the change is visible in the approved operational view
  And an audit event is recorded if required by "APPROVED_AUDIT_POLICY"
```

### VAC-051 — Non-operator cannot perform operator actions

- **Use case**: VUC-013 | **Type**: Security | **Status**: Conditional (`REQ-006`)
- **Sources**: US-OPR-001 AC2, UF-007 F1, FR-O-003
- **Test scenario**: TS-051

```gherkin
Scenario: Passenger is denied operator action
  Given USER_PASSENGER_A has an active passenger session
  When the passenger attempts an operator-only action
  Then the response is 403
  And no state is changed
  And the denial is safe and non-revealing
```

### VAC-052 — Operator cannot perform admin-only action

- **Use case**: VUC-013 | **Type**: Security | **Status**: Conditional (`REQ-006`)
- **Sources**: US-OPR-001 F2, US-ADM-001 F2, SEC-001
- **Test scenario**: TS-052

```gherkin
Scenario: Operator is denied admin-only action
  Given USER_OPERATOR_A has an active operator session
  When the operator attempts an admin-only action
  Then the response is 403
  And no user, role, audit, or system state is changed
```

---

## 15. VUC-014 — Admin Governance

### VAC-053 — Admin can perform approved governance actions

- **Use case**: VUC-014 | **Type**: Positive | **Status**: Blocked (`REQ-005`, `REQ-006`)
- **Sources**: US-ADM-001..003, UF-008, FR-O-002
- **Test scenario**: TS-053

```gherkin
Scenario: Admin performs an approved governance action
  Given USER_ADMIN_A has an active admin session
  And action "APPROVED_ADMIN_ACTION" is included in the approved role matrix
  When the admin submits a valid request
  Then the action succeeds
  And only approved fields are changed
  An audit event is recorded if required by "APPROVED_AUDIT_POLICY"
```

### VAC-054 — Role values are restricted and self-elevation is blocked

- **Use case**: VUC-014 | **Type**: Security | **Status**: Ready
- **Sources**: FR-A-002, US-ADM-002 AC1/2, SEC-001
- **Test scenario**: TS-054

```gherkin
Scenario: Invalid or self-elevating role assignment is rejected
  Given a user update request contains a role outside passenger, operator, or admin
  Or a passenger attempts to assign admin role to self
  When the request is submitted
  Then the request is rejected or ignored by server authorization
  And no role value outside the approved enum exists
  And the caller's role remains unchanged
```

### VAC-055 — Audit events are admin-only and minimized

- **Use case**: VUC-014 | **Type**: Security | **Status**: Blocked (`REQ-017`)
- **Sources**: US-ADM-003, UF-008 F3, FR-O-002
- **Test scenario**: TS-055

```gherkin
Scenario: Audit visibility follows the approved audit policy
  Given an audit event exists for "APPROVED_AUDIT_EVENT"
  When USER_ADMIN_A requests audit events
  Then only approved safe metadata is returned
  And non-admin roles are denied
  And audit write failure behavior equals "APPROVED_AUDIT_FAIL_POLICY"
```

---

## 16. VUC-015 — Authorization and Ownership

### VAC-056 — Protected endpoints require authentication

- **Use case**: VUC-015 | **Type**: Security | **Status**: Conditional (`REQ-006` action list)
- **Sources**: FR-A-003, SEC-001, VAL-004, NFR-005
- **Test scenario**: TS-056

```gherkin
Scenario: Unauthenticated request is denied for every protected endpoint
  Given a request has no valid session
  When any endpoint in "APPROVED_PROTECTED_ENDPOINT_LIST" is called
  Then the response is 401
  And no business state is changed
```

### VAC-057 — Wrong role is denied before business logic

- **Use case**: VUC-015 | **Type**: Security | **Status**: Conditional (`REQ-006`)
- **Sources**: FR-O-003, VAL-004, SEC-001
- **Test scenario**: TS-057

```gherkin
Scenario: Role check happens before business validation or mutation
  Given USER_PASSENGER_A has an active session
  When the passenger submits an otherwise valid request for a role-restricted action
  Then the response is 403
  And no inventory, booking, payment, user, or catalog state is changed
```

### VAC-058 — Cross-owner passenger resource returns not found

- **Use case**: VUC-015 | **Type**: Security | **Status**: Ready
- **Sources**: API ownership rule, VG-021
- **Test scenario**: TS-058

```gherkin
Scenario: Non-owner cannot enumerate passenger-owned resources
  Given BOOKING_A is owned by USER_PASSENGER_A
  And USER_PASSENGER_B is authenticated
  When USER_PASSENGER_B requests BOOKING_A or its payment
  Then the response is 404
  And the response does not reveal that the resource exists
```

### VAC-059 — Expired or logged-out session is rejected

- **Use case**: VUC-015 | **Type**: Security | **Status**: Conditional (`REQ-014`)
- **Sources**: FR-A-006, SEC-004
- **Test scenario**: TS-059

```gherkin
Scenario: Expired or logged-out session cannot access protected data
  Given a session is expired or explicitly logged out
  When a protected endpoint is called with that session
  Then the response is 401
  And no protected data is returned
```

---

## 17. VUC-016 — Dependency Failures

### VAC-060 — Database transaction failure leaves no partial state

- **Use case**: VUC-016 | **Type**: Failure | **Status**: Conditional (`REQ-013`)
- **Sources**: INV-008, transaction strategy rollback rules, ERR-009
- **Test scenario**: TS-060

```gherkin
Scenario: Critical transaction fails before commit
  Given a valid booking request has acquired an idempotency key
  And the transaction test double fails before commit
  When the request is processed
  Then no booking, payment, or inventory mutation remains
  And the idempotency outcome is failed or retryable per "APPROVED_IDEMPOTENCY_FAILURE_RULE"
  And the response is safe
```

### VAC-061 — Email dependency failure does not alter core result

- **Use case**: VUC-016 | **Type**: Failure | **Status**: Ready
- **Sources**: BR-EDGE-009, INV-010, ERR-007
- **Test scenario**: TS-061

```gherkin
Scenario: Email provider outage does not fail booking or payment
  Given a booking and payment have completed successfully
  And the email provider test double is unavailable
  When the notification attempt runs
  Then the booking and payment remain successful
  And the email event records the failure
  And the response to the passenger is unchanged
```

### VAC-062 — Unexpected server error is generic and safe

- **Use case**: VUC-016 | **Type**: Failure | **Status**: Ready
- **Sources**: ERR-009, SEC-002, NFR-006/010
- **Test scenario**: TS-062

```gherkin
Scenario: Unexpected server error does not leak details
  Given a request triggers an unexpected server error
  When the response is returned
  Then the status is a generic server error
  And the body contains a safe error code, message, retryable flag, and correlationId
  And no stack trace, secret, credential, raw payment payload, or sensitive passenger data is exposed
```

---

## 18. VUC-017 — Temporary Holds and Expiry (Future-Only)

> These criteria are included at owner request. Confirmed MVP scope excludes holds and expiry (`MVP-011`, `ADR-ARCH-009`), so none may be implemented without a scope change.

### VAC-063 — Future hold lifecycle is exactly-once

- **Use case**: VUC-017 | **Type**: Future-only/Conditional | **Status**: Future-only (`API-OPEN-007`)
- **Sources**: `/holds/*`, BR-HOLD-002/006
- **Test scenario**: TS-063

```gherkin
Scenario: Future hold can only be confirmed or released once
  Given holds are explicitly approved
  And an active hold reserves the approved quantity on SCHEDULE_A
  When the hold is confirmed once and then confirmed or released again
  Then the first transition succeeds
  And every later transition is rejected or idempotently returns the original result
  And availability is restored or consumed exactly once
```

### VAC-064 — Expired hold releases availability exactly once

- **Use case**: VUC-017 | **Type**: Future-only/Expiry | **Status**: Future-only (`API-OPEN-007`)
- **Sources**: BR-HOLD-004, BR-AC-009 (Blocked)
- **Test scenario**: TS-064

```gherkin
Scenario: Expired hold releases seats exactly once
  Given holds are explicitly approved
  And EXPIRED_HOLD_A is active with an expiresAt timestamp in the past
  And its seat claims still reserve the approved quantity
  When expiry processing is triggered by the approved mechanism
  Then the hold state becomes expired according to "APPROVED_EXPIRED_HOLD_STATE"
  And heldCount decreases by the hold quantity exactly once
  And the same expiry event processed again causes no further release
```

### VAC-065 — Expired hold cannot create a booking

- **Use case**: VUC-017 | **Type**: Future-only/Negative | **Status**: Future-only
- **Sources**: BR-HOLD-004, API `/holds/{holdId}/confirm`
- **Test scenario**: TS-065

```gherkin
Scenario: Expired hold cannot be confirmed into a booking
  Given holds are explicitly approved
  And EXPIRED_HOLD_A has passed its expiresAt timestamp
  When the passenger attempts to confirm the hold
  Then the request is rejected as expired or invalid state
  And no booking is created
  And no additional inventory mutation occurs
```

### VAC-066 — TTL deletion is not the release mechanism

- **Use case**: VUC-017 | **Type**: Future-only/Integrity | **Status**: Future-only
- **Sources**: Database design hold-expiry rule
- **Test scenario**: TS-066

```gherkin
Scenario: Hold document deletion does not silently release seats
  Given holds are explicitly approved
  And an active hold document is removed by a retention or TTL process
  When availability is checked
  Then seat claims or counters are not released solely by document deletion
  And release occurs only through the approved expiry transition
  And no seat is double-released
```

---

## 19. VUC-018 — SSLCommerz Callback Verification (Conditional)

### VAC-067 — Valid IPN follows the full verification sequence

- **Use case**: VUC-018 | **Type**: Conditional/Positive | **Status**: Blocked (`REQ-003`, `API-OPEN-004`)
- **Sources**: API IPN verification section
- **Test scenario**: TS-067

```gherkin
Scenario: Verified IPN is accepted only after full validation
  Given SSLCommerz is approved as the payment provider
  And a sandbox callback has a valid signature and val_id
  And Order Validation returns status VALID or VALIDATED
  And tran_id, amount, currency, and correlation values match PAYMENT_A
  When the IPN is submitted
  Then the callback is accepted
  And payment and booking states transition only through the approved lifecycle
  And a safe payment event is recorded
```

### VAC-068 — Duplicate provider event is acknowledged without duplicate effect

- **Use case**: VUC-018 | **Type**: Conditional/Duplicate | **Status**: Blocked (`REQ-013`, `API-OPEN-004`)
- **Sources**: API replay guard, BR-PAY-006
- **Test scenario**: TS-068

```gherkin
Scenario: Repeated provider event does not create a second payment effect
  Given one provider event for PAYMENT_A was accepted
  When the same provider event identifier or val_id is delivered again
  Then the callback is acknowledged as duplicate
  And no second booking confirmation occurs
  And no second payment success effect is recorded
```

### VAC-069 — Invalid signature cannot confirm payment

- **Use case**: VUC-018 | **Type**: Conditional/Security | **Status**: Blocked (`API-OPEN-004`)
- **Sources**: API IPN verification step 2, BR-PAY-005
- **Test scenario**: TS-069

```gherkin
Scenario: Invalid provider signature is rejected before confirmation
  Given SSLCommerz is approved as the payment provider
  And a callback has an invalid verify_sign value
  When the IPN is submitted
  Then the callback is rejected
  And BOOKING_A remains unconfirmed
  And no payment success record is created
```

---

## 20. VUC-019 — Booking Total and Currency

### VAC-070 — Amount is server-calculated and immutable by client

- **Use case**: VUC-019 | **Type**: Security/Integrity | **Status**: Blocked (`API-OPEN-008`)
- **Sources**: `bookings.totalAmount`, API booking contract, VG-014
- **Test scenario**: TS-070

```gherkin
Scenario: Booking amount is derived by the server from approved pricing data
  Given an approved test pricing fixture produces AMOUNT_A and CURRENCY_C for a booking
  When a booking request is submitted with a different client-supplied amount or currency
  Then the stored booking amount is AMOUNT_A
  And the stored currency is CURRENCY_C
  And the client-supplied amount and currency are rejected or ignored
```

### VAC-071 — Checkout amount must match booking amount

- **Use case**: VUC-019 | **Type**: Negative | **Status**: Conditional (`API-OPEN-008`)
- **Sources**: API checkout and IPN amount-match rule
- **Test scenario**: TS-071

```gherkin
Scenario: Checkout or callback with mismatched amount is rejected
  Given BOOKING_A has amount AMOUNT_A and currency CURRENCY_C
  When checkout or callback data reports a different amount or currency
  Then the request is rejected
  And no payment confirmation is created
  And BOOKING_A remains unconfirmed
```

---

## 21. Approval Gate

These acceptance criteria are a validation deliverable only. Before they become an approved test baseline:

1. Resolve every `Blocked` and `Conditional` dependency listed in the criterion headers.
2. Approve the controlled document baseline (`VG-001`).
3. Approve the UI/UX document scope (`VG-002`) or explicitly defer UI validation.
4. Reconcile conflicting API, PRD, SRS, business-rule, and database documents.
5. Confirm that future-only hold/cancellation/refund criteria are not treated as MVP scope.
