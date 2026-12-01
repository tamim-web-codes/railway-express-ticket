# Use Case Validation

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for owner approval
- **Reviewer role**: Senior Business Analyst / QA Lead
- **Last updated**: 2026-11-30
- **Purpose**: Validate every MVP and MVP-adjacent use case against confirmed requirements, business rules, architecture decisions, API contracts, and data-integrity rules.
- **Companion documents**: `docs/10-validation/ACCEPTANCE-CRITERIA.md`, `docs/10-validation/REQUIREMENT-TRACEABILITY.md`
- **Scope**: Validation only. No application code, development tasks, endpoint implementation, schema creation, or database operations are defined here.

---

## 1. Validation Authority

### 1.1 Important approval finding

The request refers to “approved project documentation.” No reviewed document has a document-level approval marker, approval date, or approver signature. The strongest available baseline is the item-level confirmed MVP scope in `AGENTS.md` and `docs/requirements/OPEN_QUESTIONS.md`.

This validation therefore uses the following authority order:

1. **Confirmed MVP inputs** in `AGENTS.md` and `OPEN_QUESTIONS.md` (`MVP-001..MVP-012`).
2. **Accepted architecture direction** in `ADR-ARCH-001..004`, `ADR-ARCH-007..009` where explicitly marked accepted.
3. **Draft requirements and rules** as validation candidates only.
4. **API and database drafts** as proposed contracts, not approved implementations.

No railway policy, fare, route, timetable, station code, or official Bangladesh Railway behavior is invented.

### 1.2 Reviewed document status

| Document | Declared status | Validation treatment |
|---|---|---|
| `AGENTS.md` | Project rules; contains confirmed MVP scope | Authoritative for confirmed scope |
| `docs/01-product/PRD.md` | Draft | Candidate requirements only; several items stale |
| `docs/02-requirements/SRS.md` | Draft | Requirement inventory only; not an approved baseline |
| `docs/03-domain/USER-STORIES.md` | Draft | Use-case inventory only; all AC checkboxes open |
| `docs/03-domain/USER-FLOWS.md` | Draft | Flow inventory only; not approved |
| `docs/03-domain/BUSINESS-RULES.md` | Draft | Rule inventory; several confirmed rules usable temporarily |
| `docs/04-architecture/SYSTEM-ARCHITECTURE.md` | Revised draft; selected stack direction accepted | Direction accepted; detail pending |
| `docs/04-architecture/ARCHITECTURE-DECISIONS.md` | Revised draft | Only explicitly accepted ADR directions used |
| `docs/05-database/DATABASE-DESIGN.md` | Draft for approval | Logical model candidate only |
| `docs/05-database/ERD.md` | Draft for approval | Logical model candidate only |
| `docs/05-database/INDEXING-STRATEGY.md` | Draft for approval | Integrity mechanism candidate only |
| `docs/05-database/TRANSACTION-STRATEGY.md` | Draft for approval | Concurrency strategy candidate only |
| `docs/06-api/API-SPECIFICATION.md` | Draft for approval | Proposed API contract only |
| `docs/06-api/OPENAPI.yaml` | `0.1.0-draft`; structural checks passed | Proposed machine-readable contract only |
| UI/UX documentation | **Not found** | Critical documentation gap (`VG-002`) |
| `docs/README.md`, `ROADMAP.md`, `docs/decisions/README.md` | Index/planning docs | Used for status and consistency checks |

### 1.3 Validation verdict labels

| Label | Meaning |
|---|---|
| `Validated` | All behavior needed for an independent test is confirmed and non-conflicting. |
| `Validated - conditional` | Test can be prepared, but expected behavior depends on a named pending decision. |
| `Blocked` | Missing or contradictory requirements prevent an implementation-ready test. |
| `Conflict` | Two or more approved/confirmed sources disagree; owner decision required. |
| `Gap` | No source requirement, story, flow, or contract exists for a necessary behavior. |

---

## 2. Confirmed MVP Baseline Used

| ID | Confirmed item | Validation use |
|---|---|---|
| MVP-001 | Core features: search, book, accounts, payments | Defines in-scope use cases |
| MVP-002 | No cancellation, refund, waitlist | Defines negative exclusions |
| MVP-003 | Max 100 seats per train/schedule; no seat class | Defines capacity and no-class checks; unit remains ambiguous |
| MVP-004 | No per-person ticket limit | Defines no-limit boundary check; abuse risk still unaccepted |
| MVP-005 | Passenger, Operator, Admin roles | Defines RBAC scope; capabilities unresolved |
| MVP-006 | Email integration included | Defines notification use case; events unresolved |
| MVP-007 | Simple Vercel deployment preferred | Deployment preference only |
| MVP-008 | Simple-to-medium MVP | Scope pressure only; not directly testable |
| MVP-009 | MongoDB Atlas selected | Data-integrity strategy baseline |
| MVP-010 | Separate client/server deployments on Vercel | Stateless API constraint |
| MVP-011 | No temporary hold/expiry in MVP | Hold scenarios are future-only |
| MVP-012 | Buy on current availability with immediate payment | Payment direction; failure/timeout detail unresolved |

---

## 3. Validation Use Case Inventory

| ID | Use case | Source IDs | Actor | Scope status | Validation verdict | Key gaps |
|---|---|---|---|---|---|---|
| VUC-001 | Create/access passenger account | US-PAS-001, UF-001, FR-A-001/004/006, `/auth/*` | Passenger | MVP, detail blocked | `Blocked` | Account lifecycle, auth method, password policy, guest vs authenticated |
| VUC-002 | Search schedules and view availability | US-PAS-002, UF-002, FR-S-001..005, `/search/schedules`, `/schedules/{id}/availability` | Passenger/Public | MVP, detail blocked | `Blocked` | Search inputs, result fields, data source, date rules |
| VUC-003 | Select journey, quantity, and booking details | US-PAS-003, UF-003 steps 1-3, FR-B-001..003/006 | Passenger | MVP, detail blocked | `Validated - conditional` | Passenger fields, seat assignment meaning, inventory unit |
| VUC-004 | Create booking with atomic availability allocation | US-PAS-004, UF-003, FR-B-001/002/004/008, BR-CB-*, INV-001..004 | Passenger | MVP | `Validated - conditional` | Lifecycle, idempotency mechanism, segment model |
| VUC-005 | Pay and confirm purchase under direct-payment model | US-PAS-005, UF-004, FR-P-001/003/005, BR-PAY-*, ADR-ARCH-008 | Passenger | MVP | `Conflict` | Mock vs real provider, failure/timeout/cancel, SSLCommerz condition |
| VUC-006 | View own booking and payment status | API `GET /bookings`, `GET /bookings/{id}`, `GET /payments/{id}`; no source story | Passenger | MVP implied | `Gap` | Missing user story and acceptance criteria |
| VUC-007 | Receive approved email notifications | US-PAS-006, US-SYS-003, UF-005, FR-E-001..003, BR-EDGE-009 | System/Passenger | MVP | `Blocked` | Email events, templates, provider, retention |
| VUC-008 | Prevent overbooking under concurrent bookings | US-SYS-001, FR-B-004, BR-CB-001..003, BR-AC-002, NFR-003 | System | MVP | `Validated - conditional` | Retry count/status contract, inventory unit |
| VUC-009 | Validate journey stops and overlapping segments | BR-RT-005..008, BR-JS-001..005, BR-AC-008 | Passenger/System | MVP implied | `Conflict` | Segment reuse, intermediate stops, timezone/cutoff |
| VUC-010 | Reject cancellation, refund, waitlist, and MVP holds | US-PAS-007, UF-006, OOS-001..005, BR-CAN-*, BR-REF-* | Passenger/System | MVP exclusion | `Validated` | Future API endpoints create scope confusion |
| VUC-011 | Handle duplicate booking submissions idempotently | US-PAS-004 alternative, UF-003 F3, FR-B-008, BR-CB-004, INV-009 | Passenger/System | MVP | `Validated - conditional` | Key issuance, scope, hash canonicalization, retention |
| VUC-012 | Handle failed, duplicate, and timed-out payments | US-PAS-005 F3, US-SYS-002, UF-004, FR-P-004/005, BR-PAY-004/006 | Passenger/System | MVP | `Conflict` | REQ-012, provider strategy, paid-but-unbooked remedy |
| VUC-013 | Operator access and approved operational actions | US-OPR-001..003, UF-007, FR-O-001, FR-A-005, FR-O-003 | Operator | MVP role, detail blocked | `Blocked` | REQ-005/006/007/017 |
| VUC-014 | Admin governance, user/role management, audit visibility | US-ADM-001..003, UF-008, FR-O-002, FR-A-005 | Admin | MVP role, detail blocked | `Blocked` | REQ-005/006/017 |
| VUC-015 | Enforce authorization and ownership on protected resources | SEC-001, VAL-004, FR-A-003, FR-O-003, API ownership rules | All actors | MVP | `Validated - conditional` | Protected-action list and staff scope unresolved |
| VUC-016 | Handle dependency failures safely | ERR-007..009, UF-001 F4, UF-002 F2, UF-004 F4, UF-005 F1 | All actors | MVP | `Validated - conditional` | Error taxonomy, retry policy, provider strategy |
| VUC-017 | Create/confirm/release/expire temporary holds | `/holds/*`, BR-HOLD-*, DB `holds`, ADR-ARCH-009, API-OPEN-007 | Passenger/System | Future, blocked | `Conflict` | MVP-011 says no holds; user explicitly requested expired-hold scenario |
| VUC-018 | Verify SSLCommerz callbacks and browser returns | `/webhooks/sslcommerz/ipn`, `/payments/sslcommerz/*`, API-OPEN-002..005 | Provider/System | Conditional | `Blocked` | ADR-ARCH-005/REQ-003/012, callback URLs, hash, risk policy |
| VUC-019 | Calculate and validate booking total/currency | `bookings.totalAmount`, `payments.amount`, API-OPEN-008 | System | MVP implied | `Gap` | No SRS requirement or confirmed fare rule |

---

## 4. Source Coverage

### 4.1 User stories coverage

| Source story | Mapped validation use case(s) | Note |
|---|---|---|
| US-PAS-001 | VUC-001, VUC-015 | Login/logout detail blocked |
| US-PAS-002 | VUC-002 | Search criteria blocked |
| US-PAS-003 | VUC-003, VUC-009, VUC-019 | Seat selection/fare fields unresolved |
| US-PAS-004 | VUC-003, VUC-004, VUC-008, VUC-011 | Booking lifecycle and idempotency conditional |
| US-PAS-005 | VUC-005, VUC-012, VUC-018 | Payment provider and failure semantics conflicted |
| US-PAS-006 | VUC-007 | Email event list blocked |
| US-PAS-007 | VUC-010 | Cancellation excluded |
| US-OPR-001 | VUC-013, VUC-015 | Operator capabilities blocked |
| US-OPR-002 | VUC-013 | Data source blocked |
| US-OPR-003 | VUC-013, VUC-015 | Operational visibility blocked |
| US-ADM-001 | VUC-014, VUC-015 | Admin governance blocked |
| US-ADM-002 | VUC-014, VUC-015 | Provisioning model blocked |
| US-ADM-003 | VUC-014, VUC-016 | Config/audit behavior blocked |
| US-SYS-001 | VUC-008, VUC-009 | Concurrency invariants |
| US-SYS-002 | VUC-005, VUC-012, VUC-018 | Payment reconciliation blocked |
| US-SYS-003 | VUC-007 | Email event scope blocked |

### 4.2 User flows coverage

| Source flow | Mapped validation use case(s) | Note |
|---|---|---|
| UF-001 | VUC-001 | Account access detail blocked |
| UF-002 | VUC-002 | Search criteria blocked |
| UF-003 | VUC-003, VUC-004, VUC-008, VUC-009, VUC-011 | Includes A1-A4 and F1-F5 concepts |
| UF-004 | VUC-005, VUC-012, VUC-018 | Timeout loop has no terminal rule |
| UF-005 | VUC-007 | Email provider/events blocked |
| UF-006 | VUC-010 | Cancellation excluded |
| UF-007 | VUC-013, VUC-015 | Operator action list blocked |
| UF-008 | VUC-014, VUC-015, VUC-016 | Admin audit fail-open/closed blocked |

### 4.3 Requested special scenario coverage

| Requested scenario | Covered by | Coverage status |
|---|---|---|
| Authorization checks | VUC-001, VUC-013, VUC-014, VUC-015 | Conditional; action list blocked |
| Ownership checks | VUC-006, VUC-015 | Conditional; source story missing |
| Concurrent seat booking | VUC-008, VUC-011 | Conditional; capacity Math confirmed, retry contract incomplete |
| Overlapping journey segments | VUC-009 | Conflict; segment reuse unresolved |
| Expired holds | VUC-017 | Conflict; holds excluded from MVP; future-only criteria provided |
| Duplicate payments | VUC-012, VUC-018 | Conditional/blocked; provider and idempotency unresolved |
| Failed payments | VUC-005, VUC-012 | Conflict; failure/timeout/cancel policy unresolved |

---

## 5. Detailed Validation Findings by Use Case

### VUC-001 — Passenger account access

- **Validated elements**: Three roles exist; clients must not supply role/status; Better Auth and server-side RBAC are accepted directions.
- **Cannot validate independently**: Exact account lifecycle, login path, registration fields, password policy, verification, logout behavior, session expiry, and guest access.
- **Blocking IDs**: REQ-004, REQ-014, API-OPEN-009.
- **Verdict**: `Blocked`.

### VUC-002 — Search schedules and availability

- **Validated elements**: Search is a confirmed MVP feature; no seat class filter; availability is advisory and must be rechecked at booking.
- **Cannot validate independently**: Required search inputs, result fields, filters, sort keys, service-date semantics, station data source, and public vs authenticated access.
- **Blocking IDs**: REQ-001, REQ-007, REQ-008, REQ-018, API-OPEN-009.
- **Verdict**: `Blocked`.

### VUC-003 — Journey, quantity, and booking details

- **Validated elements**: Quantity is a positive integer; no seat class; no per-person limit; booking quantity should match passenger count.
- **Cannot validate independently**: Passenger fields, identity document rules, ticket artifact format, physical seat labels, and exact inventory unit.
- **Blocking IDs**: REQ-008, REQ-010, BR-SA-010, BR-SA-011, REQ-009 risk acceptance.
- **Verdict**: `Validated - conditional`.

### VUC-004 — Booking creation

- **Validated elements**: Booking must use current availability; check and mutation are atomic; failed over-capacity attempts leave no partial state; sold-out does not waitlist.
- **Cannot validate independently**: Initial booking state, allowed transitions, idempotency key issuance, request hash canonicalization, and capacity authority.
- **Blocking IDs**: REQ-012, REQ-013, VG-024.
- **Verdict**: `Validated - conditional`.

### VUC-005 — Pay and confirm purchase

- **Validated elements**: Payment is part of the booking flow; no confirmed booking without successful payment; booking/payment states must be consistent.
- **Conflict**: Direct/immediate payment is accepted, but the API specifies asynchronous SSLCommerz checkout/IPN while ADR-ARCH-005 remains Proposed and REQ-012 is unresolved.
- **Cannot validate independently**: Provider, failure/timeout/cancel rules, amount/currency rules, browser-return behavior, and paid-but-unbooked remedy.
- **Blocking IDs**: REQ-003, REQ-012, ADR-ARCH-005, API-OPEN-002..005, API-OPEN-008.
- **Verdict**: `Conflict`.

### VUC-006 — View own booking/payment status

- **Validated elements**: API defines owner-or-staff reads and cross-owner `404` behavior.
- **Gap**: No user story or flow covers the passenger’s need to retrieve a booking/ticket or check payment state after redirect.
- **Blocking IDs**: VG-027, REQ-006 staff scope.
- **Verdict**: `Gap`.

### VUC-007 — Email notifications

- **Validated elements**: Email integration is included; email failure must not corrupt booking/payment state.
- **Cannot validate independently**: Required event types, recipient source, templates, provider, retry policy, and admin event visibility.
- **Blocking IDs**: REQ-011, REQ-017.
- **Verdict**: `Blocked`.

### VUC-008 — Concurrent booking safety

- **Validated elements**: No overbooking; availability never negative; booked seats never exceed capacity; failed attempts cause no partial mutation.
- **Cannot validate independently**: Bounded retry count, exact conflict status after exhaustion, concurrency load profile, and authoritative inventory unit.
- **Blocking IDs**: REQ-008, REQ-013, REQ-020, BR-CB-005.
- **Verdict**: `Validated - conditional`.

### VUC-009 — Journey stops and overlapping segments

- **Validated elements**: Invalid journeys should be rejected; search availability can become stale; booking-time revalidation is required for correctness even though currently only Proposed.
- **Conflict**: `BR-JS-003` leaves segment reuse unknown; `BR-JS-004` proposes full-schedule consumption; database docs describe a segment-claim model if physical seats/reuse are approved.
- **Cannot validate independently**: Whether one ticket consumes capacity for the full schedule or only claimed segments.
- **Blocking IDs**: REQ-007, REQ-008, REQ-010, REQ-018, BR-JS-003.
- **Verdict**: `Conflict`.

### VUC-010 — Excluded capabilities

- **Validated elements**: Cancellation, refund, waitlist, seat class, and temporary holds are excluded from confirmed MVP scope.
- **Risk**: API contains future hold/cancellation endpoints, which can be mistaken for MVP functionality.
- **Verdict**: `Validated`, provided future endpoints remain unavailable or explicitly rejected in MVP.

### VUC-011 — Duplicate booking submissions

- **Validated elements**: Duplicate submissions must not create duplicate bookings or double inventory decrement.
- **Cannot validate independently**: Client/server key issuance, scope, request hash rules, retention window, and replay response status.
- **Blocking IDs**: REQ-013, API Idempotency section.
- **Verdict**: `Validated - conditional`.

### VUC-012 — Failed/duplicate/timed-out payments

- **Validated elements**: Duplicate callbacks must not double-confirm; no confirmed booking without a successful payment outcome.
- **Cannot validate independently**: Failed payment inventory treatment, timeout terminal state, cancellation semantics, retry rules, reconciliation owner, and remedy for paid-but-unbooked cases under a no-refund scope.
- **Blocking IDs**: REQ-012, REQ-003, API-OPEN-005, VAL-OPEN-008.
- **Verdict**: `Conflict`.

### VUC-013 — Operator access

- **Validated elements**: Operator role exists; unauthorized role attempts must be denied; sensitive data should be minimized.
- **Cannot validate independently**: Which operational actions are allowed, whether operator CRUD exists, and audit behavior.
- **Blocking IDs**: REQ-005, REQ-006, REQ-007, REQ-017.
- **Verdict**: `Blocked`.

### VUC-014 — Admin governance

- **Validated elements**: Admin role exists; client cannot self-assign privileged roles.
- **Cannot validate independently**: Provisioning model, role-change rules, self-demotion/self-disable policy, audit event list, and fail-open/fail-closed behavior.
- **Blocking IDs**: REQ-005, REQ-006, REQ-017.
- **Verdict**: `Blocked`.

### VUC-015 — Authorization and ownership

- **Validated elements**: Server-side RBAC; valid session required for protected actions; cross-owner passenger resources return `404`; wrong role returns `403`.
- **Cannot validate independently**: Full protected-action list and staff scope.
- **Blocking IDs**: REQ-006, VAL-OPEN-003.
- **Verdict**: `Validated - conditional`.

### VUC-016 — Dependency failures

- **Validated elements**: Failed critical operations must not leave partial state; email failure must not change booking/payment state; safe errors must avoid sensitive data.
- **Cannot validate independently**: Error taxonomy, retry counts, upstream timeout thresholds, and whether `502` is returned consistently across all affected endpoints.
- **Blocking IDs**: REQ-020, VAL-OPEN-006, API contract inconsistencies.
- **Verdict**: `Validated - conditional`.

### VUC-017 — Temporary holds and expiry

- **Validated elements**: Future hold endpoints and conditional invariants exist in API/database drafts; expiry must be idempotent if holds are ever approved.
- **Conflict**: Confirmed MVP excludes holds and expiry, and ADR-ARCH-009 defers them.
- **Cannot validate as MVP**: Duration, expiry mechanism, confirm/release transitions, and whether expiry is lazy or scheduled.
- **Blocking IDs**: MVP-011, ADR-ARCH-009, DB-OPEN-002, API-OPEN-007.
- **Verdict**: `Conflict`; future-only criteria are included at owner request.

### VUC-018 — SSLCommerz callbacks

- **Validated elements**: API draft defines verification sequence, replay guard, risk policy requirement, and non-authoritative browser redirects.
- **Cannot validate independently**: Provider approval, callback URLs, verification algorithm, product fields, risk-level action, and asynchronous lifecycle reconciliation.
- **Blocking IDs**: REQ-003, REQ-012, ADR-ARCH-005, API-OPEN-002..005.
- **Verdict**: `Blocked`.

### VUC-019 — Booking total and currency

- **Gap**: No SRS requirement defines fare calculation, currency, positive amount, or who computes the total.
- **Cannot validate independently**: Expected amount and currency for any booking.
- **Blocking IDs**: API-OPEN-008, REQ-003, REQ-010.
- **Verdict**: `Gap`.

---

## 6. Validation Gaps for Approval

| ID | Type | Gap | Impact | Decision requested |
|---|---|---|---|---|
| VG-001 | Approval | No reviewed document has document-level approval | Cannot certify a test baseline | Approve a controlled requirement baseline |
| VG-002 | Missing | No UI/UX document exists | UI behavior, accessibility, result pages, and error states cannot be validated | Approve UI/UX scope and create a UI specification |
| VG-003 | Unknown | Search criteria and result fields unresolved (`REQ-001`) | Search tests cannot define valid input/output | Confirm required search fields and result fields |
| VG-004 | Unknown | Train/schedule data source unresolved (`REQ-007`) | Search/catalog tests cannot define setup authority | Confirm seeded, admin-managed, or imported data model |
| VG-005 | Unknown | Inventory unit unresolved (`REQ-008`) | Capacity assertions cannot bind to a unit | Confirm per schedule/departure or other approved unit |
| VG-006 | Conflict | Segment reuse unresolved (`BR-JS-003` vs `BR-JS-004`) | Overlapping-journey expectations differ | Approve full-schedule consumption or segment reuse |
| VG-007 | Unknown | Booking lifecycle states/transitions unresolved (`REQ-012`) | State-transition tests cannot be written | Approve state names and transition table |
| VG-008 | Conflict | Payment strategy unresolved; mock assumption conflicts with SSLCommerz direction (`REQ-003`, ADR-ARCH-005) | Payment tests need different providers and setup | Approve mock, real provider, or phase split |
| VG-009 | Unknown | Payment failure/timeout/cancel behavior unresolved (`REQ-012`) | Failure tests have no expected inventory/booking outcome | Approve failure rules |
| VG-010 | Proposed only | Idempotency mechanism unresolved (`REQ-013`) | Duplicate-submission tests lack key/scope/hash rules | Approve idempotency contract |
| VG-011 | Unknown | Account lifecycle/auth method unresolved (`REQ-004`, `REQ-014`) | Auth tests cannot define flows | Approve account and session contract |
| VG-012 | Unknown | Role provisioning/capabilities unresolved (`REQ-005`, `REQ-006`) | RBAC matrix cannot be finalized | Approve role permissions |
| VG-013 | Unknown | Passenger/ticket fields and physical seat meaning unresolved (`REQ-010`) | Booking validation and PII tests cannot finalize | Approve minimum booking data |
| VG-014 | Gap | Fare/currency/total calculation missing (`API-OPEN-008`) | Payment amount assertions impossible | Approve pricing rule or explicit fixture-only demo rule |
| VG-015 | Unknown | Email events/provider/templates unresolved (`REQ-011`) | Email positive tests cannot define trigger set | Approve MVP email event list |
| VG-016 | Unknown | Timezone/date/cutoff rules unresolved (`REQ-018`) | Date-boundary and search tests are non-deterministic | Approve time semantics |
| VG-017 | Unknown | Audit scope unresolved (`REQ-017`) | Admin/audit tests cannot define required events | Approve audit event list |
| VG-018 | Conflict | Hold scope conflict (`MVP-011` vs BR/API hold content) | Expired-hold tests are future-only | Confirm holds remain deferred or approve scope change |
| VG-019 | Conflict | Future cancellation/refund API endpoints coexist with exclusions | Negative-scope tests ambiguous | Confirm future endpoints remain unavailable in MVP |
| VG-020 | Conflict | SSLCommerz async flow conflicts with immediate-payment direction | Payment confirmation tests can contradict each other | Update ADR-ARCH-005 and resolve REQ-012 |
| VG-021 | Missing | Ownership/IDOR criteria absent from stories/flows | Cross-owner access may be untested | Approve ownership rule as a requirement |
| VG-022 | Proposed only | Search-to-booking revalidation not confirmed | Stale-availability overbooking risk | Confirm as mandatory MVP behavior |
| VG-023 | Unknown | Concurrency retry count and exhausted-conflict status unspecified | Concurrency test pass/fail boundary missing | Approve retry/conflict contract |
| VG-024 | Conflict | Two capacity authorities: `schedules.capacity` and `seatInventory.capacity` | Counter drift cannot be validated | Choose authoritative field |
| VG-025 | Unknown | Booking/ticket reference formats unresolved (`BR-SA-011`) | Format tests impossible; uniqueness can still be tested | Approve format or confirm opaque reference |
| VG-026 | Unknown | Schedule edits after bookings unresolved (`BR-EDGE-002`) | Snapshot/consistency tests impossible | Approve behavior |
| VG-027 | Gap | No passenger story for viewing own booking/payment status | Required post-payment user journey untested | Approve VUC-006 as an MVP story |
| VG-028 | Unknown | NFR targets and accessibility/browser scope unresolved (`REQ-020`, NFR-011) | Performance/usability tests lack thresholds | Approve measurable targets |
| VG-029 | Conflict | API inconsistencies: `502` on `POST /bookings` spec but not OpenAPI; `422` differences; CSRF marked required while proposed | Contract tests will disagree | Reconcile API spec and OpenAPI |
| VG-030 | Conflict | PRD/SRS stale: P-002 hold, mock-payment assumption, REQ-002/015/016 status | Testers may follow obsolete expectations | Refresh PRD/SRS from confirmed decisions |
| VG-031 | Conflict | ERD/DB design drift (`failureCode`, `resultSnapshot`, nested `journey`, phantom `ROLE`) | Data validation may target wrong shape | Reconcile ERD with database design |
| VG-032 | Missing | Error taxonomy and safe message catalog missing | “Clear error” cannot be asserted | Approve error-code/message contract |
| VG-033 | Unknown | Admin audit fail-open vs fail-closed unresolved | Failure-path admin tests cannot be written | Approve audit failure behavior |
| VG-034 | Unknown | No-per-person-limit abuse risk not accepted (`REQ-009`) | Abuse tests lack risk boundary | Confirm accepted or add an approved rule |
| VG-035 | Missing | Maximum request size/passenger array limit not confirmed beyond 100 seats | Payload boundary test has no explicit cap | Confirm request-size policy |
| VG-036 | Unknown | Rate limiting policy unresolved (`REQ-020`) | 429 behavior cannot be asserted | Approve rate-limit policy |

---

## 7. Unresolved Questions Relevant to Validation

| Existing ID | Question |
|---|---|
| REQ-001 | What search inputs, filters, and result fields are required? |
| REQ-003 | Is the payment provider mock or real, and which provider if real? |
| REQ-004 | Which account lifecycle flows are required? |
| REQ-005 | How are Operator and Admin accounts provisioned? |
| REQ-006 | What exact actions can each role perform? |
| REQ-007 | What is the approved train/schedule data source? |
| REQ-008 | What is the authoritative inventory unit? |
| REQ-009 | Is the no-per-person-limit abuse risk accepted? |
| REQ-010 | What passenger/ticket fields are captured? Are physical seats assigned? |
| REQ-011 | Which email events are required? |
| REQ-012 | What happens on payment failure, timeout, or cancel? |
| REQ-013 | What is the idempotency key/scope/hash/retention contract? |
| REQ-014 | What auth method, cookies, CORS, and CSRF behavior are approved? |
| REQ-017 | Which audit events are required? |
| REQ-018 | What timezone, service-date, and cutoff rules apply? |
| REQ-020 | What performance, rate-limit, accessibility, and browser targets apply? |
| DB-OPEN-002 | Are holds/refunds future-only or is scope changing? |
| API-OPEN-002..005 | What are the SSLCommerz URLs, field mapping, hash algorithm, and risk policy? |
| API-OPEN-008 | How is `totalAmount` calculated? |
| VAL-OPEN-001..010 | Validation-specific questions recorded in `OPEN_QUESTIONS.md` |

---

## 8. Validation Assumptions

These assumptions are limited to test setup and do not create business or railway policy.

| ID | Assumption | Constraint |
|---|---|---|
| VA-001 | Test stations, trains, and schedules use abstract fixture IDs such as `STATION_A` and `SCHEDULE_A` | No official Bangladesh Railway data or policy is assumed |
| VA-002 | Monetary values and currency are injected as approved test fixture values `AMOUNT_A` and `CURRENCY_C` | No fare calculation policy is assumed |
| VA-003 | Expired-hold fixtures set `expiresAt` directly to a past timestamp | No 10-minute or other hold duration is assumed |
| VA-004 | Segment tests use abstract ordinals `STOP_1..STOP_4` | No real route or boarding policy is assumed |
| VA-005 | Payment callbacks use an approved sandbox/test double only after provider approval | No live credentials, card data, or real money is used |
| VA-006 | Draft API status codes are used as proposed expectations where the spec and OpenAPI agree | Conflicting codes are marked `VG-029` |
| VA-007 | Capacity 100 is used as a confirmed cap; the inventory unit remains a fixture parameter until `REQ-008` | No inventory granularity is invented |

---

## 9. Approval Request

Owner approval is requested for:

1. A controlled baseline of approved requirements (`VG-001`).
2. The inventory-unit and segment-reuse decisions (`VG-005`, `VG-006`).
3. Booking lifecycle, payment failure, timeout, and cancel rules (`VG-007`, `VG-009`).
4. Payment strategy and SSLCommerz status (`VG-008`, `VG-020`).
5. Idempotency contract (`VG-010`).
6. Account, role, and ownership contracts (`VG-011`, `VG-012`, `VG-021`).
7. Pricing/currency rule (`VG-014`).
8. Email, audit, timezone, and NFR targets (`VG-015`..`VG-017`, `VG-028`).
9. Confirmation that holds, cancellation, and refunds remain future-only (`VG-018`, `VG-019`).
10. Approval of UI/UX documentation scope (`VG-002`).

Until these decisions are recorded, the acceptance criteria in `ACCEPTANCE-CRITERIA.md` are validation candidates, not a release-approved test suite.
