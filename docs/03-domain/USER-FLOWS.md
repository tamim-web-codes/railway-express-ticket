# User Flows

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft
- **Owner**: Project Owner
- **Last updated**: 2026-11-30
- **Baseline inputs**: `docs/01-product/PRD.md`, `docs/02-requirements/SRS.md`, `docs/03-domain/USER-STORIES.md`, `docs/requirements/OPEN_QUESTIONS.md`
- **Purpose**: Describe major user/system journeys, including alternatives and failure scenarios. Requirements are referenced by ID to avoid duplication.

## Status Labels

| Label | Meaning |
|---|---|
| `Confirmed` | Aligned with confirmed MVP scope |
| `Proposed` | Suggested flow pending approval |
| `Blocked` | Depends on unresolved open question |
| `Out of Scope (MVP)` | Explicitly excluded in MVP |

## Flow Index

| ID | Flow | Primary Actor(s) | Status | Traceability |
|---|---|---|---|---|
| UF-001 | Passenger account access | Passenger | Blocked | US-PAS-001, FR-A-001/004, REQ-004/014 |
| UF-002 | Search availability | Passenger | Confirmed (detail Blocked) | US-PAS-002, FR-S-001..003, REQ-001/007/008 |
| UF-003 | Seat/ticket selection & booking creation | Passenger | Confirmed (detail Blocked) | US-PAS-003/004, FR-B-001..006, REQ-002/008/010/013 |
| UF-004 | Payment & booking confirmation | Passenger/System | Confirmed (detail Blocked) | US-PAS-005, FR-P-001..005, REQ-002/003/012 |
| UF-005 | Email notification | System/Passenger | Confirmed (detail Blocked) | US-PAS-006, FR-E-001..003, REQ-011 |
| UF-006 | Booking cancellation (excluded) | Passenger | Out of Scope (MVP) | US-PAS-007, OOS-001, FR-B-007 |
| UF-007 | Operator operational flow | Operator | Blocked | US-OPR-001..003, FR-O-001, REQ-005/006/007 |
| UF-008 | Admin governance flow | Admin | Blocked | US-ADM-001..003, FR-O-002, REQ-005/006 |

---

## UF-001 — Passenger Account Access

- **Status**: Blocked
- **Primary actor**: Passenger
- **Preconditions**: Account lifecycle and auth method approved (REQ-004, REQ-014).
- **Postconditions (success)**: Passenger is authenticated/authorized for approved passenger actions.
- **Postconditions (failure)**: No unauthorized access granted; no partial account corruption.

### Main Flow (Proposed)
1. Passenger opens account entry point (register/login).
2. Passenger submits required credentials/information.
3. System validates input.
4. System creates account or authenticates existing account per approved flow.
5. System establishes authenticated session/token per approved method.
6. Passenger is redirected to approved landing area.

### Alternative Flows
- **A1 - Existing user login**: Passenger chooses login instead of registration.
- **A2 - Password reset/recovery**: If approved in REQ-004, user requests reset and completes verified recovery flow.
- **A3 - Email verification**: If approved in REQ-004/REQ-011, account remains limited until verification completes.

### Failure Scenarios
- **F1 - Invalid input**: Validation errors shown; no account created/session issued.
- **F2 - Duplicate identity**: Conflict error; no duplicate account.
- **F3 - Invalid credentials**: Authentication denied; generic safe message.
- **F4 - Auth/session service failure**: Safe error; no protected access.

```mermaid
flowchart TD
    A[Passenger opens account flow] --> B{Register or Login?}
    B -->|Register| C[Submit registration data]
    B -->|Login| D[Submit credentials]
    C --> E{Valid input?}
    D --> F{Credentials valid?}
    E -->|No| E1[Show validation error]
    E -->|Yes| G[Create account per approved rules]
    F -->|No| F1[Show auth error]
    F -->|Yes| H[Create session/token]
    G --> H
    H --> I[Access granted to approved passenger area]
    E1 --> A
    F1 --> A
```

---

## UF-002 — Search Availability

- **Status**: Confirmed (detail Blocked)
- **Primary actor**: Passenger (public/authenticated access TBD)
- **Preconditions**: Train/schedule data exists in approved source (REQ-007).
- **Postconditions (success)**: User sees matching results or empty-state.
- **Postconditions (failure)**: No misleading availability shown as authoritative.

### Main Flow
1. Passenger enters search criteria.
2. System validates search input (criteria TBD per REQ-001).
3. System queries approved schedule/inventory data.
4. System returns matching schedules with availability summary.
5. Passenger selects a schedule to view details/book.

### Alternative Flows
- **A1 - No results**: System displays empty-state and allows criteria changes.
- **A2 - Modify search**: Passenger adjusts filters/date/route and resubmits.
- **A3 - View details first**: Passenger opens schedule details before booking (if approved).

### Failure Scenarios
- **F1 - Invalid search input**: Validation error; no query with invalid required fields.
- **F2 - Data unavailable**: Safe service error; do not show stale/incorrect availability as current.
- **F3 - Inventory granularity mismatch**: Blocked until REQ-008 defines "100 seats per train/schedule/departure instance".

```mermaid
flowchart TD
    A[Passenger enters search criteria] --> B{Input valid?}
    B -->|No| B1[Show validation error]
    B -->|Yes| C[Query schedules and availability]
    C --> D{Matches found?}
    D -->|No| D1[Show no-results state]
    D -->|Yes| E[Display schedule results and availability]
    E --> F[Passenger selects schedule]
    F --> G[Proceed to seat/ticket selection]
    B1 --> A
    D1 --> A
```

---

## UF-003 — Seat/Ticket Selection and Booking Creation

- **Status**: Confirmed (detail Blocked)
- **Primary actor**: Passenger
- **Preconditions**: Passenger can access booking flow; schedule has availability; booking lifecycle defined (REQ-002).
- **Postconditions (success)**: Booking created in approved initial state; inventory handled consistently.
- **Postconditions (failure)**: No over-allocation, no duplicate confirmed booking.

### Main Flow (Proposed)
1. Passenger selects schedule from search results.
2. Passenger selects ticket quantity / seat selection (meaning TBD; no seat class confirmed).
3. Passenger provides required booking details (REQ-010).
4. System validates input, role, and current availability.
5. System starts transactional booking operation.
6. System checks inventory atomically and reserves/decrements per approved lifecycle.
7. System creates booking record and returns booking summary.
8. Passenger proceeds to payment.

### Alternative Flows
- **A1 - Quantity adjustment**: User reduces quantity after availability error.
- **A2 - Different schedule**: User returns to search.
- **A3 - Hold/reservation model**: If approved by REQ-002, seats are temporarily held before payment with expiry rules (TBD).
- **A4 - Immediate confirmation model**: If approved by REQ-002, booking confirmed only after successful payment in same controlled flow.

### Failure Scenarios
- **F1 - Insufficient availability**: Reject with availability error; no inventory decrement.
- **F2 - Concurrent last-seat race**: Only capacity-compliant requests succeed; others fail safely.
- **F3 - Duplicate submission**: Idempotency rule prevents duplicate booking/inventory mutation (REQ-013).
- **F4 - Validation failure**: Missing/invalid booking details rejected (REQ-010).
- **F5 - Transaction failure**: Rollback/recovery; no partial confirmed state.

```mermaid
flowchart TD
    A[Select schedule] --> B[Select ticket quantity / seat selection TBD]
    B --> C[Enter required booking details]
    C --> D{Valid request?}
    D -->|No| D1[Show validation error]
    D -->|Yes| E[Begin transactional booking operation]
    E --> F{Sufficient availability?}
    F -->|No| F1[Show availability error]
    F -->|Yes| G[Reserve/decrement inventory per approved lifecycle]
    G --> H[Create booking record]
    H --> I[Show booking summary]
    I --> J[Proceed to payment]
    D1 --> B
    F1 --> A
```

---

## UF-004 — Payment and Booking Confirmation

- **Status**: Confirmed (detail Blocked)
- **Primary actor**: Passenger
- **Secondary actor**: Payment provider/simulation (TBD), System
- **Preconditions**: Booking exists in payable state; payment strategy approved (REQ-003).
- **Postconditions (success)**: Payment recorded; booking confirmed/paid per approved lifecycle.
- **Postconditions (failure)**: No inconsistent paid/confirmed state; inventory handled per approved failure rules.

### Main Flow (Proposed)
1. Passenger reviews booking summary and initiates payment.
2. System creates/associates payment attempt with booking.
3. Passenger completes payment through approved method (mock or real gateway).
4. System receives payment outcome.
5. System validates outcome authenticity/association (as applicable).
6. On success, system records payment and transitions booking to approved confirmed/paid state.
7. System triggers approved confirmation email event.

### Alternative Flows
- **A1 - Mock payment success/failure**: Simulated provider returns deterministic outcome for MVP testing (if REQ-003 selects mock).
- **A2 - Real gateway redirect/callback**: User redirected to provider and returns via callback/webhook flow (if REQ-003 selects real gateway).
- **A3 - Retry payment**: Allowed only if approved by REQ-012.

### Failure Scenarios
- **F1 - Payment failed/cancelled**: Record failure; booking/inventory transition follows REQ-012.
- **F2 - Timeout/ambiguous outcome**: Reconciliation/expiry rule applied; no double confirmation.
- **F3 - Duplicate callback/submission**: Idempotent processing; no duplicate state transition.
- **F4 - Provider unavailable**: Safe error; booking not falsely confirmed.

```mermaid
flowchart TD
    A[Passenger initiates payment] --> B[Create payment attempt linked to booking]
    B --> C[Process payment via approved method]
    C --> D{Payment outcome?}
    D -->|Success| E[Record payment success]
    E --> F[Transition booking to approved confirmed/paid state]
    F --> G[Trigger confirmation email event]
    D -->|Failure/Cancel| H[Record payment failure]
    H --> I[Apply approved failure/inventory rule]
    D -->|Timeout/Ambiguous| J[Mark pending/reconciliation per approved rule]
    J --> K[Reconcile outcome]
    K --> D
    G --> L[Show confirmation to passenger]
    I --> M[Show safe failure message]
```

---

## UF-005 — Email Notification

- **Status**: Confirmed (detail Blocked)
- **Primary actor**: System
- **Secondary actor**: Email provider (TBD), Passenger
- **Preconditions**: Approved email-triggering event occurred; email event type configured (REQ-011).
- **Postconditions (success)**: Email sent or queued per approved design; outcome logged.
- **Postconditions (failure)**: Core booking/payment state remains consistent.

### Main Flow
1. System detects approved event (e.g., booking confirmation - TBD).
2. System builds email payload with required non-sensitive content.
3. System sends email via approved integration.
4. System records send outcome.

### Alternative Flows
- **A1 - Retry on transient failure**: If approved, retry with backoff.
- **A2 - In-app fallback**: If approved, user can view confirmation in account/booking view.

### Failure Scenarios
- **F1 - Provider outage**: Email fails; booking/payment remains valid; failure logged.
- **F2 - Invalid recipient address**: Safe failure handling; no sensitive leakage.

```mermaid
flowchart TD
    A[Approved business event occurs] --> B[Build email payload]
    B --> C[Send via approved email integration]
    C --> D{Send successful?}
    D -->|Yes| E[Log success outcome]
    D -->|No| F[Log failure outcome]
    F --> G{Retry approved?}
    G -->|Yes| C
    G -->|No| H[No core booking/payment state change]
    E --> I[Passenger receives email]
```

---

## UF-006 — Booking Cancellation (Excluded from MVP)

- **Status**: Out of Scope (MVP)
- **Primary actor**: Passenger
- **Traceability**: US-PAS-007, OOS-001, MVP-002, FR-B-007
- **Preconditions**: Not applicable in MVP.
- **Postconditions**: No cancellation state transition in MVP.

### Main Flow (MVP Behavior)
1. Passenger looks for cancellation option.
2. System does not offer cancellation capability in MVP.
3. If a direct unsupported request is attempted, system rejects it as unavailable/not allowed.

### Alternative Flows
- **A1 - Future scope**: Cancellation may be considered post-MVP with policy, refund, inventory release, and approval decisions.

### Failure Scenarios
- **F1 - Unsupported cancellation attempt**: Request rejected; no booking/inventory/payment mutation.

```mermaid
flowchart TD
    A[Passenger attempts cancellation] --> B{Cancellation in MVP scope?}
    B -->|No - Confirmed MVP exclusion| C[Show unavailable/not supported in MVP]
    C --> D[No state change]
    B -->|Future scope only after approval| E[Out of current flow]
```

---

## UF-007 — Operator Operational Flow

- **Status**: Blocked
- **Primary actor**: Operator
- **Preconditions**: Operator role capabilities and data management model approved (REQ-005, REQ-006, REQ-007).
- **Postconditions (success)**: Approved operational task completed with authorization/audit as required.
- **Postconditions (failure)**: No unauthorized or invalid operational mutation.

### Main Flow (Proposed)
1. Operator authenticates.
2. System verifies Operator role.
3. Operator accesses approved operational area.
4. Operator performs approved action (e.g., view/manage schedule data - TBD).
5. System validates input and authorization.
6. System persists change and returns outcome.

### Alternative Flows
- **A1 - Read-only operations**: Operator views schedules/bookings if CRUD is not in scope.
- **A2 - Seeded data model**: No operator CRUD; data managed by seed/admin process (TBD).

### Failure Scenarios
- **F1 - Unauthorized action**: Access denied.
- **F2 - Invalid operational data**: Validation error; no corrupt data saved.
- **F3 - Conflict/concurrent edit**: If CRUD in scope, conflict handling required before implementation.

```mermaid
flowchart TD
    A[Operator logs in] --> B{Authorized Operator?}
    B -->|No| B1[Access denied]
    B -->|Yes| C[Open approved operational area]
    C --> D[Perform approved action TBD]
    D --> E{Valid and authorized?}
    E -->|No| E1[Reject with safe error]
    E -->|Yes| F[Persist/log approved change]
    F --> G[Show outcome]
```

---

## UF-008 — Admin Governance Flow

- **Status**: Blocked
- **Primary actor**: Admin
- **Preconditions**: Admin capabilities and provisioning approved (REQ-005, REQ-006).
- **Postconditions (success)**: Approved governance action completed with least privilege and traceability.
- **Postconditions (failure)**: No unauthorized privilege escalation or invalid configuration.

### Main Flow (Proposed)
1. Admin authenticates.
2. System verifies Admin role.
3. Admin opens governance area (users/roles/approved config - TBD).
4. Admin submits approved action.
5. System validates authorization, input, and business rules.
6. System applies change and records audit/log entry as approved.

### Alternative Flows
- **A1 - User/role management**: Create/disable/assign role if in scope.
- **A2 - Operational oversight**: View approved reports/logs/schedule data if in scope.
- **A3 - Bootstrap/seed admin**: Initial admin created by approved setup process.

### Failure Scenarios
- **F1 - Unauthorized action**: Denied; no mutation.
- **F2 - Invalid role/config change**: Validation error.
- **F3 - Audit/log failure**: Define fail-open/fail-closed behavior before implementation (security/ops decision; TBD).

```mermaid
flowchart TD
    A[Admin logs in] --> B{Authorized Admin?}
    B -->|No| B1[Access denied]
    B -->|Yes| C[Open governance area]
    C --> D[Submit approved admin action]
    D --> E{Valid, authorized, in scope?}
    E -->|No| E1[Reject action]
    E -->|Yes| F[Apply change]
    F --> G[Record audit/log per approved policy]
    G --> H[Show outcome]
```

## Cross-Flow Integrity Rules (Referenced)

- **Booking accuracy/concurrency**: UF-003 and UF-004 must preserve inventory invariants (FR-B-002/004, NFR-003/004/012).
- **Payment consistency**: UF-004 must not produce inconsistent booking/payment states (FR-P-005).
- **Scope boundaries**: UF-006 cancellation remains out of MVP unless scope change is approved (OOS-001, FR-B-007).
- **Unknowns**: Any flow detail marked TBD/Blocked must be resolved in `docs/requirements/OPEN_QUESTIONS.md` before implementation.