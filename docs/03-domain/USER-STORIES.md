# User Stories

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft
- **Owner**: Project Owner
- **Last updated**: 2026-11-30
- **Baseline inputs**: `docs/01-product/PRD.md`, `docs/02-requirements/SRS.md`, `docs/requirements/OPEN_QUESTIONS.md`
- **Purpose**: Capture role-based user stories and acceptance criteria for major journeys. This document avoids repeating full requirement text; it references SRS/PRD IDs.

## Status Labels

| Label | Meaning |
|---|---|
| `Confirmed` | Aligned with confirmed MVP scope (MVP-001..MVP-008) |
| `Proposed` | Reasonable MVP story pending owner approval |
| `Blocked` | Depends on unresolved open question |
| `Out of Scope (MVP)` | Explicitly excluded from MVP; included only for traceability |

## Story Conventions

- **ID format**: `US-<ROLE>-<NNN>` (PAS=Passenger, OPR=Operator, ADM=Admin, SYS=System where needed)
- **Traceability**: References `FR-*`, `NFR-*`, `AC-*`, `REQ-*`, `MVP-*`, `OOS-*` from existing docs.
- **Acceptance criteria**: Testable conditions; TBD items are explicitly marked.

---

## 1. Passenger Stories

### US-PAS-001 — Account Registration / Access
- **Status**: Blocked
- **Priority**: High
- **Journey**: Accounts
- **Traceability**: FR-A-001, FR-A-004, REQ-004, REQ-014
- **Story**: As a Passenger, I want to create/access my account so that I can book tickets and manage my bookings.
- **Acceptance Criteria**:
  - [ ] AC1: Given an approved registration/access flow, when a passenger provides valid required information, then an account is created or access is granted.
  - [ ] AC2: Given invalid or missing required information, when submission occurs, then the system shows a validation error and no account is created.
  - [ ] AC3: Given an existing account, when valid credentials are provided, then the passenger is authenticated.
  - [ ] AC4: Account lifecycle details (register/login/logout/reset/verification) are confirmed per REQ-004.
- **Alternative Flows**:
  - Passenger already has an account and chooses login instead of registration.
  - Passenger uses password reset/account recovery if approved in scope (REQ-004).
- **Failure Scenarios**:
  - Invalid credentials: authentication denied, no protected access granted.
  - Duplicate account identifier (email/phone/username - TBD): clear error, no duplicate account created.
  - Auth service/session failure: safe error returned, no partial account state.

### US-PAS-002 — Search Train/Schedule Availability
- **Status**: Confirmed (detail Blocked)
- **Priority**: High
- **Journey**: Search
- **Traceability**: FR-S-001, FR-S-002, FR-S-003, AC-001, REQ-001, REQ-007, REQ-008, REQ-018
- **Story**: As a Passenger, I want to search available trains/schedules so that I can find a suitable trip to book.
- **Acceptance Criteria**:
  - [ ] AC1: Given existing schedule data, when I submit a valid search, then I see matching results or an empty result state.
  - [ ] AC2: Given no matching schedules, when search completes, then I see a clear "no results" message and no error.
  - [ ] AC3: Given matching schedules, when results are shown, then availability information is displayed according to approved rules.
  - [ ] AC4: Search criteria/filters are finalized per REQ-001 (origin, destination, date, etc. TBD).
- **Alternative Flows**:
  - User modifies search criteria and reruns search.
  - User views schedule details before starting booking (if in scope).
- **Failure Scenarios**:
  - Missing/invalid search input: validation error, no search execution with invalid state.
  - Data/service unavailable: safe error message, no stale/incorrect availability presented as authoritative.
  - Date/time rule ambiguity: blocked until REQ-018 resolved.

### US-PAS-003 — Select Seats / Ticket Quantity
- **Status**: Blocked
- **Priority**: High
- **Journey**: Seat selection / booking preparation
- **Traceability**: FR-B-001, FR-B-002, FR-B-003, MVP-003, MVP-004, REQ-008, REQ-009, REQ-010
- **Story**: As a Passenger, I want to select the number of tickets/seats for an available schedule so that I can proceed to booking.
- **Acceptance Criteria**:
  - [ ] AC1: Given a schedule with remaining availability, when I select a valid ticket quantity, then I can proceed to the next booking step.
  - [ ] AC2: Given quantity greater than remaining availability, when I submit, then the system rejects the selection with a clear capacity/availability error.
  - [ ] AC3: Given the MVP rule of no per-person ticket limit, when I select any quantity up to remaining availability, then the system does not reject solely due to per-person limit (REQ-009 risk acceptance).
  - [ ] AC4: "Seat selection" meaning is confirmed: quantity-only selection vs. specific seat assignment (TBD; no seat class confirmed).
- **Alternative Flows**:
  - User adjusts quantity after seeing availability/capacity error.
  - User returns to search to choose another schedule.
- **Failure Scenarios**:
  - Availability changes between search and selection: system revalidates and shows current availability error.
  - Invalid quantity (0, negative, non-integer): validation error.
  - Inventory unit ambiguity (per train vs schedule/departure instance): blocked until REQ-008 resolved.

### US-PAS-004 — Create Booking
- **Status**: Confirmed (detail Blocked)
- **Priority**: High
- **Journey**: Booking
- **Traceability**: FR-B-001, FR-B-004, FR-B-005, FR-B-006, AC-002, REQ-002, REQ-010, REQ-012, REQ-013
- **Story**: As a Passenger, I want to create a booking for selected tickets so that I can reserve/purchase them through the approved flow.
- **Acceptance Criteria**:
  - [ ] AC1: Given valid selection and sufficient availability, when I submit a booking request, then the system creates a booking record following the approved lifecycle.
  - [ ] AC2: Given insufficient availability, when I submit, then booking is rejected and inventory is not over-allocated.
  - [ ] AC3: Given concurrent requests for the same last seats, when processed, then only capacity-compliant bookings succeed.
  - [ ] AC4: Booking lifecycle (immediate confirmation vs hold/reservation) is confirmed per REQ-002.
  - [ ] AC5: Required booking/passenger details are confirmed per REQ-010.
- **Alternative Flows**:
  - User reviews booking summary before confirming/payment.
  - User retries after recoverable failure with idempotent behavior (REQ-013).
- **Failure Scenarios**:
  - Concurrent overbooking attempt: one or more requests fail gracefully; inventory remains consistent.
  - Duplicate submission/double-click: no duplicate confirmed booking or double inventory decrement (REQ-013).
  - System failure mid-booking: no partial confirmed state; transaction rolled back/recovered per approved design.

### US-PAS-005 — Complete Payment
- **Status**: Confirmed (detail Blocked)
- **Priority**: High
- **Journey**: Payment
- **Traceability**: FR-P-001, FR-P-002, FR-P-003, FR-P-004, FR-P-005, AC-007, REQ-002, REQ-003, REQ-012
- **Story**: As a Passenger, I want to pay for my booking so that my ticket purchase is confirmed according to the approved flow.
- **Acceptance Criteria**:
  - [ ] AC1: Given a booking requiring payment, when I complete an approved successful payment, then payment is recorded and booking reaches the approved confirmed/paid state.
  - [ ] AC2: Given payment failure/cancel/timeout, when the outcome is received, then booking/inventory follow the approved failure behavior (REQ-012).
  - [ ] AC3: Given any payment outcome, when processed, then no inconsistent booking/payment state is persisted.
  - [ ] AC4: Payment method is confirmed as simulated/mock or real gateway per REQ-003.
- **Alternative Flows**:
  - User retries payment if approved by lifecycle (REQ-012).
  - User returns to booking summary before payment submission.
- **Failure Scenarios**:
  - Payment provider/simulation unavailable: safe error; no false confirmation.
  - Payment timeout/ambiguous outcome: system follows approved reconciliation/failure rule; no double confirmation.
  - Duplicate payment callback/submission: idempotent handling; no duplicate confirmation.

### US-PAS-006 — Receive Booking/Payment Email
- **Status**: Confirmed (detail Blocked)
- **Priority**: Medium
- **Journey**: Email notification
- **Traceability**: FR-E-001, FR-E-002, FR-E-003, AC-008, REQ-011
- **Story**: As a Passenger, I want to receive email notifications for approved booking/payment events so that I have confirmation and records.
- **Acceptance Criteria**:
  - [ ] AC1: Given an approved email-triggering event, when the event occurs, then the system attempts to send the corresponding email.
  - [ ] AC2: Given email delivery failure, when booking/payment already succeeded, then core booking/payment state remains correct and failure is logged.
  - [ ] AC3: MVP email event types are confirmed per REQ-011.
- **Alternative Flows**:
  - User views booking confirmation in-app/account area if such capability is approved (REQ-006).
- **Failure Scenarios**:
  - Email provider unavailable: booking not corrupted; send failure logged.
  - Invalid recipient email: handled safely; no sensitive leak in error response.

### US-PAS-007 — Cancel Booking
- **Status**: Out of Scope (MVP)
- **Priority**: N/A
- **Journey**: Cancellation
- **Traceability**: OOS-001, MVP-002, FR-B-007
- **Story**: As a Passenger, I want to cancel a booking so that I can release tickets I no longer need.
- **Acceptance Criteria**:
  - [ ] AC1: Given MVP scope, when a passenger looks for cancellation, then no cancellation capability is available.
  - [ ] AC2: Any future cancellation behavior requires scope change, policy decisions, refund/inventory rules, and approval.
- **Alternative Flows**:
  - None in MVP.
- **Failure Scenarios**:
  - User attempts cancellation via direct API/UI manipulation: request rejected/unavailable; no state change.

---

## 2. Operator Stories

### US-OPR-001 — Operator Account Access
- **Status**: Blocked
- **Priority**: High
- **Journey**: Accounts / access
- **Traceability**: FR-A-002, FR-A-005, FR-O-001, REQ-005, REQ-006
- **Story**: As an Operator, I want to access the system with operator privileges so that I can perform approved operational tasks.
- **Acceptance Criteria**:
  - [ ] AC1: Given an approved Operator account, when valid credentials are provided, then operator access is granted.
  - [ ] AC2: Given a non-operator account, when operator-only actions are attempted, then access is denied.
  - [ ] AC3: Operator provisioning method is confirmed per REQ-005.
- **Alternative Flows**:
  - Admin provisions/reset Operator account per approved process (TBD).
- **Failure Scenarios**:
  - Invalid credentials or disabled account: access denied.
  - Unauthorized role escalation attempt: denied and logged/auditable per approved rules.

### US-OPR-002 — Manage Train/Schedule Data
- **Status**: Blocked
- **Priority**: Medium
- **Journey**: Operations / search data management
- **Traceability**: FR-S-004, FR-O-001, REQ-006, REQ-007
- **Story**: As an Operator, I want to manage approved train/schedule data so that passengers can search accurate availability.
- **Acceptance Criteria**:
  - [ ] AC1: Given approved Operator permissions, when schedule data is created/updated by an approved method, then search results reflect valid data.
  - [ ] AC2: Data source/management model is confirmed per REQ-007 (seeded, admin-managed, operator-managed, import).
  - [ ] AC3: Unauthorized users cannot modify schedule data.
- **Alternative Flows**:
  - Seed/demo data loaded by system process if admin/operator CRUD is out of MVP (TBD).
- **Failure Scenarios**:
  - Invalid schedule data: validation error, no corrupt record saved.
  - Concurrent edits (if CRUD in scope): conflict handling defined before implementation.

### US-OPR-003 — Monitor Booking/Operational Status
- **Status**: Blocked
- **Priority**: Medium
- **Journey**: Operations
- **Traceability**: FR-O-001, REQ-006, REQ-017
- **Story**: As an Operator, I want to view approved operational booking/schedule information so that I can support day-to-day operations.
- **Acceptance Criteria**:
  - [ ] AC1: Operator-visible data fields and actions are confirmed per REQ-006.
  - [ ] AC2: Access is limited to authorized operator/admin roles.
  - [ ] AC3: Sensitive passenger/payment data is minimized/redacted per approved rules.
- **Alternative Flows**:
  - Operator filters/searches bookings or schedules if in scope (TBD).
- **Failure Scenarios**:
  - Unauthorized access attempt: denied.
  - Data unavailable: safe error; no partial sensitive data leak.

---

## 3. Admin Stories

### US-ADM-001 — Admin Account Access and Governance
- **Status**: Blocked
- **Priority**: High
- **Journey**: Accounts / administration
- **Traceability**: FR-A-002, FR-A-005, FR-O-002, REQ-005, REQ-006
- **Story**: As an Admin, I want secure administrative access so that I can manage approved system and user operations.
- **Acceptance Criteria**:
  - [ ] AC1: Given an approved Admin account, when valid credentials are provided, then admin access is granted.
  - [ ] AC2: Admin-only actions are inaccessible to Passenger/Operator unless explicitly approved.
  - [ ] AC3: Admin provisioning and governance responsibilities are confirmed per REQ-005/REQ-006.
- **Alternative Flows**:
  - Initial admin account created through seed/bootstrap process (TBD).
- **Failure Scenarios**:
  - Unauthorized access attempt: denied and logged per approved policy.
  - Privilege misconfiguration: least-privilege defaults prevent unintended access.

### US-ADM-002 — Manage Users and Roles
- **Status**: Blocked
- **Priority**: Medium
- **Journey**: Administration
- **Traceability**: FR-O-002, FR-A-002, REQ-005, REQ-006
- **Story**: As an Admin, I want to manage user accounts and role assignments so that system access follows least privilege.
- **Acceptance Criteria**:
  - [ ] AC1: Given approved admin capability, when Admin assigns/updates a role, then role is one of Passenger/Operator/Admin.
  - [ ] AC2: Role changes take effect according to approved security rules.
  - [ ] AC3: Specific user-management actions (create/disable/reset/assign) are confirmed per REQ-005/REQ-006.
- **Alternative Flows**:
  - Admin disables/suspends account if in scope (TBD).
- **Failure Scenarios**:
  - Attempt to assign invalid role: validation error.
  - Unauthorized role change attempt: denied; no mutation.

### US-ADM-003 — Oversee System Configuration / Operational Data
- **Status**: Blocked
- **Priority**: Medium
- **Journey**: Administration / operations
- **Traceability**: FR-O-002, FR-S-004, REQ-006, REQ-007, REQ-017
- **Story**: As an Admin, I want to oversee approved operational data and system settings so that the MVP runs reliably.
- **Acceptance Criteria**:
  - [ ] AC1: Admin-manageable entities/settings are confirmed per REQ-006.
  - [ ] AC2: Any configuration affecting booking/payment/inventory follows approval and audit rules.
  - [ ] AC3: No out-of-scope capabilities (cancellation/refund/waitlist) are introduced without scope change.
- **Alternative Flows**:
  - Admin reviews audit/log information if in scope (REQ-017).
- **Failure Scenarios**:
  - Invalid configuration change: rejected with validation error.
  - Unauthorized or unsafe change: blocked; no inconsistent system state.

---

## 4. Cross-Cutting / System Stories

### US-SYS-001 — Prevent Overbooking Under Concurrency
- **Status**: Confirmed
- **Priority**: Critical
- **Journey**: Booking/payment integrity
- **Traceability**: FR-B-002, FR-B-004, NFR-003, NFR-004, NFR-012, AC-003
- **Story**: As the system, I must process concurrent booking requests safely so that seat inventory remains accurate.
- **Acceptance Criteria**:
  - [ ] AC1: Concurrent requests for the same inventory unit never result in booked seats > 100.
  - [ ] AC2: Availability never becomes negative.
  - [ ] AC3: Failed over-capacity requests return clear errors and do not partially mutate inventory.
- **Alternative Flows**:
  - Last-seat race: one request succeeds, others fail with availability error.
- **Failure Scenarios**:
  - Transaction conflict/deadlock: safe retry or fail-safe error; inventory remains consistent.

### US-SYS-002 — Handle Payment Outcome Consistently
- **Status**: Blocked
- **Priority**: Critical
- **Journey**: Payment
- **Traceability**: FR-P-003, FR-P-004, FR-P-005, ERR-005, REQ-002, REQ-012
- **Story**: As the system, I must reconcile payment outcomes with booking state so that bookings are never inconsistently confirmed.
- **Acceptance Criteria**:
  - [ ] AC1: Each payment attempt is associated with a booking and recorded outcome.
  - [ ] AC2: Success/failure/timeout transitions follow approved lifecycle rules.
  - [ ] AC3: No confirmed paid booking exists without corresponding payment success record per approved rules.
- **Alternative Flows**:
  - Payment retry allowed if approved (TBD).
- **Failure Scenarios**:
  - Timeout/ambiguous provider response: reconciliation rule applied; no double confirmation.
  - Duplicate callback/webhook: idempotent processing.

### US-SYS-003 — Send Approved Emails
- **Status**: Confirmed (detail Blocked)
- **Priority**: Medium
- **Journey**: Email
- **Traceability**: FR-E-001, FR-E-002, FR-E-003, REQ-011
- **Story**: As the system, I must send approved transactional emails so that users receive required notifications.
- **Acceptance Criteria**:
  - [ ] AC1: Approved event triggers email send attempt.
  - [ ] AC2: Email success/failure is logged without sensitive data leakage.
  - [ ] AC3: Email event types and templates are confirmed per REQ-011.
- **Alternative Flows**:
  - Provider retry/backoff if approved (TBD).
- **Failure Scenarios**:
  - Provider outage: core booking flow remains consistent; failure recorded.

## 5. Out-of-Scope Journey Traceability

| Journey | MVP Status | Story | Notes |
|---|---|---|---|
| Cancellation | Out of Scope (MVP) | US-PAS-007 | No cancellation behavior implemented in MVP; requires future scope/policy approval. |
| Refund | Out of Scope (MVP) | N/A (no story implemented) | OOS-002/MVP-002; payment reversal rules undefined. |
| Waitlist | Out of Scope (MVP) | N/A (no story implemented) | OOS-003/MVP-002. |

## 6. Open Questions Affecting Stories

| Question | Affected Stories | Decision Needed |
|---|---|---|
| REQ-001 | US-PAS-002 | Search criteria/filters |
| REQ-002 | US-PAS-004, US-PAS-005, US-SYS-002 | Booking lifecycle / hold vs immediate confirmation |
| REQ-003 | US-PAS-005, US-SYS-002 | Mock vs real payment |
| REQ-004/REQ-005 | US-PAS-001, US-OPR-001, US-ADM-001, US-ADM-002 | Account lifecycle/provisioning |
| REQ-006 | US-OPR-001..003, US-ADM-001..003 | Role capabilities |
| REQ-007 | US-OPR-002, US-ADM-003 | Schedule/train data source/management |
| REQ-008 | US-PAS-002..004, US-SYS-001 | Inventory granularity |
| REQ-010 | US-PAS-003, US-PAS-004 | Booking/passenger data fields |
| REQ-011 | US-PAS-006, US-SYS-003 | Email event types |
| REQ-012/REQ-013 | US-PAS-004, US-PAS-005, US-SYS-002 | Failure handling/idempotency |
