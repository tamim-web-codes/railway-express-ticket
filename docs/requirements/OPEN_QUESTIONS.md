# Open Questions & Requirements Clarifications

This document tracks unknown, ambiguous, or unconfirmed requirements. **No assumptions should be made** for items listed here until they are confirmed by the project owner.

## Status Labels

- `Confirmed` — approved by project owner
- `Proposed` — suggested, pending approval
- `Unknown` — needs clarification
- `Deferred` — intentionally postponed beyond MVP

## Confirmed MVP Inputs (User-Provided)

| ID | Requirement | Status | Notes |
|---|---|---|---|
| MVP-001 | Core features include search, book, accounts, payments | Confirmed | User-confirmed |
| MVP-002 | No cancellation, no refund, no waitlist in MVP | Confirmed | User-confirmed |
| MVP-003 | Max 100 seats per train/schedule; no seat class | Confirmed | User-confirmed simplicity constraint |
| MVP-004 | No per-person ticket limit per train | Confirmed | User-confirmed simplicity constraint; confirm risk acceptance in REQ-009 |
| MVP-005 | Three user roles: Passenger, Operator, Admin | Confirmed | User-confirmed |
| MVP-006 | Email integration included | Confirmed | Specific email events unknown (see REQ-011) |
| MVP-007 | Simple Vercel deployment preferred | Confirmed (Preference) | Deployment preference only; final architecture requires trade-off analysis and ADR |
| MVP-008 | Overall project should be simple to medium | Confirmed | User-confirmed |
| MVP-009 | MongoDB is selected as the database because the owner has prior experience with it | Confirmed | Owner decision; MongoDB-specific invariants must be enforced |
| MVP-010 | Separate client and server deployments selected; Vercel is the hosting target | Confirmed | Replaces earlier modular-monolith deployment idea |
| MVP-011 | No 10-minute temporary hold/expiry in MVP | Confirmed | Hold/expiry deferred to next iteration |
| MVP-012 | MVP buys tickets based on current availability with immediate payment completion; deferred/future/async payment handling is next iteration | Confirmed | Payment failure/timeout details remain open unless separately confirmed |

## Open Questions

| ID | Topic | Question | Why It Matters | Status | Owner Confirmation |
|---|---|---|---|---|---|
| REQ-001 | Search scope | What search inputs/filters are required for MVP (origin, destination, date, train name/number, etc.)? | Defines search UX, data model, and query/index design | Unknown | Pending |
| REQ-002 | Booking flow | Is booking immediately confirmed after successful payment, or is there a temporary hold/reservation step before payment? | Critical for concurrency control, inventory consistency, and payment failure handling | Confirmed (MVP direction) | No temporary hold in MVP; buy based on current availability and complete payment immediately. Hold/expiry and deferred payment flows are next iteration. |
| REQ-003 | Payment type | Should MVP use a real payment gateway or a simulated/mock payment flow? If real, which provider? | Affects security, compliance, integration complexity, and deployment | Unknown | Payment occurs immediately in MVP direction; real vs mock/provider remains pending. |
| REQ-004 | Account lifecycle | What account flows are required (register, login, logout, profile, password reset, email verification)? | Affects auth scope, data model, and email requirements | Unknown | Pending |
| REQ-005 | Role provisioning | How are Operator and Admin accounts created/managed (seeded, admin-created, self-register with approval, etc.)? | Affects authorization model and admin tooling | Unknown | Pending |
| REQ-006 | Role capabilities | What specific actions can Passenger, Operator, and Admin perform in MVP? | Defines permissions, endpoints/UI, and acceptance criteria | Unknown | Pending |
| REQ-007 | Train/schedule data | Is train/schedule data static seed data, admin-managed CRUD, or imported from an external source? | Determines MVP scope and operational workflows | Unknown | Pending |
| REQ-008 | Inventory granularity | Does “100 seats per train” mean per train, per schedule/date, or per train+route+departure instance? | Fundamental to booking correctness and data model | Proposed | Recommended MVP simplification: per schedule/departure instance. Owner confirmation still needed. |
| REQ-009 | Ticket limit risk | Confirm acceptance that no per-person ticket limit allows one user to book all remaining seats for a train/schedule. | Business rule risk; impacts abuse/fairness even in simple MVP | Unknown | Pending |
| REQ-010 | Booking details | What passenger/ticket information is captured per booking (name, phone, NID/passport, seat count only, etc.)? | Affects data model, validation, privacy, and ticket/email content | Unknown | Pending |
| REQ-011 | Email events | Which emails are required in MVP (account verification, booking confirmation, payment receipt, admin alerts, etc.)? | Affects email integration scope and provider choice | Unknown | Pending |
| REQ-012 | Payment failure handling | What happens on payment failure/timeout/cancel during checkout? | Critical for booking accuracy and inventory release | Partially resolved | Immediate payment confirmed for MVP; failure/timeout/cancel behavior still pending. |
| REQ-013 | Duplicate submission/idempotency | Should the system protect against duplicate booking/payment submissions (double-click, retries)? | Required for booking/payment integrity | Proposed requirement | Strongly recommended; exact idempotency mechanism TBD. |
| REQ-014 | Authentication method | Session-based auth, JWT, or provider-managed auth? Any social login? | Major technical/security decision; requires trade-off analysis | Unknown | Pending |
| REQ-015 | Deployment architecture | Given Vercel preference, should backend be serverless on Vercel, split deployment, or another simple managed option? | Major decision with concurrency/transaction/operations trade-offs | Confirmed direction | Separate client and server deployments on Vercel selected; exact server runtime remains TBD. |
| REQ-016 | Database choice | Which database/data store will be used? Must support transactional integrity for booking/inventory. | Core architecture decision affecting concurrency and consistency | Confirmed | MongoDB Atlas selected by owner; requires atomic inventory controls and idempotency safeguards. |
| REQ-017 | Audit/logging | What audit logs are required (booking events, payment events, admin actions)? | Supports security, debugging, and portfolio-grade professionalism | Unknown | Pending |
| REQ-018 | Time/date rules | What timezone and date/time rules apply to schedules, booking cutoffs, and display? | Affects correctness and user experience | Unknown | Pending |
| REQ-019 | Branding/UI scope | How closely should UI/content mimic Bangladesh Railway vs. being inspired by it? Any branding/legal constraints? | Portfolio presentation and legal/ethical clarity | Unknown | Pending |
| REQ-020 | Non-functional targets | Any basic targets for performance, availability, accessibility, browser/device support, or demo data volume? | Guides architecture and testing scope | Unknown | Pending |
| DB-OPEN-001 | ADR reference interpretation | Does “AD-005 through AD-007” mean `ADR-ARCH-005` (payment), `ADR-ARCH-006` (email), and `ADR-ARCH-007` (auth/RBAC) in `docs/04-architecture/ARCHITECTURE-DECISIONS.md`? | Database docs must trace to the intended decisions; no separate `AD-005..007` files were found | Unknown | Pending |
| DB-OPEN-002 | Hold/refund scope conflict | The database design request asks for temporary holds and refunds, but confirmed MVP scope excludes both. Are they future-conditional only, or is scope changing? | Determines whether hold/refund collections and transaction paths are implemented | Unknown | Pending; docs currently treat them as future-only |
| DB-OPEN-003 | MongoDB integration | Use the official MongoDB Node.js driver directly, or an approved integration/ODM layer? Better Auth uses its own MongoDB adapter. | Affects connection strategy, transaction handling, validation, and Stage 4 scaffolding | Unknown | Pending |
| DB-OPEN-004 | MongoDB topology | Use a replica set only for MVP, or is a sharded cluster required now? | Affects transaction boundaries, shard keys, and global unique-index constraints | Proposed | Replica set first; sharding only after measured need |
| API-OPEN-001 | ADR reference range | Does “AD-003 through AD-010” mean `ADR-ARCH-003` through `ADR-ARCH-010` in `docs/04-architecture/ARCHITECTURE-DECISIONS.md`? | API docs must trace to the intended decisions; no separate `AD-003..AD-010` files were found | Unknown | Pending |
| API-OPEN-002 | SSLCommerz callback URLs | What are the exact HTTPS sandbox/live `success_url`, `fail_url`, `cancel_url`, and `ipn_url` values for the separate Vercel deployment? | Checkout session creation and provider dashboard configuration | Unknown | Pending; URLs must be configured server-side, never client-supplied |
| API-OPEN-003 | SSLCommerz product fields | Which `product_category`, `product_profile`, `cart`, and customer fields should be sent to SSLCommerz for railway tickets? | Provider request mapping and sandbox/live acceptance | Unknown | Pending; no official railway product mapping assumed |
| API-OPEN-004 | SSLCommerz verification algorithm | Which current provider SDK/algorithm should verify `verify_sign` and `verify_key` before Order Validation API calls? | IPN authenticity and replay protection | Unknown | Pending; provider docs v4 reviewed, exact implementation contract still needs approval |
| API-OPEN-005 | SSLCommerz risk policy | What action should be taken when IPN/validation returns `risk_level = 1`? | Prevents automatic confirmation of risky payments | Unknown | Pending; high-risk callbacks must not auto-confirm until resolved |
| API-OPEN-006 | Cancellation policy | If cancellation is approved, what are eligibility, timing, inventory release, audit, and refund relationships? | Cancellation endpoint contract and scope change from confirmed MVP exclusion | Unknown | Pending; cancellation currently out of MVP |
| API-OPEN-007 | Hold policy | If temporary holds are approved, what are duration, expiry mechanism, and confirm/release transitions? | Hold endpoints and ADR-ARCH-009 update | Unknown | Pending; holds currently out of MVP |
| API-OPEN-008 | Pricing/fares | How is `booking.totalAmount` calculated for demo data? | Booking validation and SSLCommerz amount matching | Unknown | Pending; no fares invented |
| API-OPEN-009 | Pagination/sort defaults | Confirm maximum `limit` and per-endpoint allowed sort keys | Request validation and predictable list responses | Proposed | Default max 100 proposed in API spec |
| VAL-OPEN-001 | Approved test baseline | Which document versions constitute the controlled, owner-approved requirement baseline for validation? | Acceptance criteria cannot be certified as a release test suite without an approved baseline | Unknown | Pending; see `VG-001` in `docs/10-validation/USE-CASE-VALIDATION.md` |
| VAL-OPEN-002 | UI/UX and branding scope | Should a UI/UX specification be created for MVP, and what branding constraints apply (`REQ-019`, `NFR-011`)? | UI behavior, accessibility, result pages, error states, and branding claims cannot be validated | Unknown | Pending; no UI/UX document found; see `VG-002` |
| VAL-OPEN-003 | Protected action and staff scope | What exact endpoints/actions require authentication, and may Operator/Admin access passenger-owned bookings or payments? | RBAC and ownership tests need a final action list and staff-scope rule | Unknown | Pending; see `VG-012`, `VG-021` |
| VAL-OPEN-004 | Capacity authority | Which field/unit is authoritative for capacity: `schedules.capacity`, `seatInventory.capacity`, or another approved source? | Counter drift and overbooking assertions cannot be finalized | Unknown | Pending; see `VG-024` |
| VAL-OPEN-005 | Search-to-booking revalidation | Is mandatory booking-time revalidation of stale search availability confirmed, and what request context is required? | Stale-availability overbooking behavior must be independently testable | Proposed | Pending; see `VG-022` |
| VAL-OPEN-006 | Error taxonomy and retry policy | Which error codes/messages, retryable flags, retry counts, and dependency timeouts are approved? | “Clear error”, retry, and 429 behavior cannot be asserted consistently | Unknown | Pending; see `VG-006`, `VG-029`, `VG-032`, `VG-036` |
| VAL-OPEN-007 | Booking artifact format | Are physical seat numbers assigned, and what ticket/reference format and content are required? | Booking validation, PII checks, ticket display, and email content tests cannot finalize | Unknown | Pending; see `VG-013`, `VG-025` |
| VAL-OPEN-008 | Paid-but-unbooked remedy | If payment succeeds but booking confirmation fails, what approved recovery or communication rule applies given no MVP refund? | Payment recovery tests cannot define expected booking/inventory outcome | Unknown | Pending; see `VG-009`, `VG-020` |
| VAL-OPEN-009 | Payload and rate limits | What maximum passenger-array/request size and rate-limit policy apply to booking/search endpoints? | Boundary and 429 tests lack a pass/fail threshold | Unknown | Pending; see `VG-035`, `VG-036` |
| VAL-OPEN-010 | Audit failure policy | Which audit events are required, and do audit writes fail open or fail closed? | Admin audit failure-path tests cannot be written | Unknown | Pending; see `VG-017`, `VG-033` |
| PLAN-OPEN-001 | Development capacity | What actual team size, daily availability, sprint length, and validated velocity apply? | Sprint point totals cannot become commitments and no calendar duration can be estimated without real capacity inputs | Unknown | Pending; sprint plan remains capacity-neutral |
| PLAN-OPEN-002 | Planning baseline approval | Which document versions constitute the owner-approved planning baseline for epics, backlog, tasks, sprints, and roadmap? | The backlog cannot become a committed execution baseline while `VG-001` and planning drafts lack approval | Unknown | Pending; see `VG-001` |
| PLAN-OPEN-003 | MoSCoW deferral approval | Which `Should` stories may be deferred or removed without changing the accepted MVP demo scope? | Sprint totals and release criteria depend on whether governance, retry, NFR evidence, and admin visibility are mandatory | Unknown | Pending; no `Should` story has been deferred by this plan |
| PLAN-OPEN-004 | Story-point acceptance | Does the owner accept Fibonacci-style relative story points and the rule that blocked-story points are re-estimated after material scope changes? | Prioritization depends on relative estimates without invented hours | Proposed | Pending; `1,2,3,5,8,13` used in planning drafts |
| PLAN-OPEN-005 | Solo sequence validation | If development is solo, is the dependency-based sequence in `docs/11-planning/SPRINT-PLAN.md` accepted as an unvalidated ordering only? | The sequence must not be interpreted as a capacity-validated schedule | Unknown | Pending; no solo schedule is implied |
| PLAN-OPEN-006 | Milestone evidence format | What evidence format, approver, and sign-off record are required for milestone completion? | Milestone completion criteria need an auditable acceptance mechanism | Unknown | Pending; traceability checklist proposed |

## Clarification Log

| Date | Item | Change | Confirmed By |
|---|---|---|---|
| 2026-11-30 | MVP-001..MVP-008 | Recorded initial user-confirmed MVP scope and deployment preference | User (chat) |
| 2026-11-30 | MVP-009..MVP-012, REQ-002, REQ-015, REQ-016 | Selected MongoDB, separate client/server deployment on Vercel, no hold/expiry in MVP, direct availability-based purchase with immediate payment | User (chat) |
| 2026-11-30 | DB-OPEN-001..004 | Recorded database-design interpretation/scope questions: AD references, hold/refund conflict, driver choice, and topology | Database design review |
| 2026-11-30 | API-OPEN-001..009 | Recorded API-contract interpretation and unresolved SSLCommerz, hold, cancellation, pricing, verification, and pagination questions | API design review |
| 2026-11-30 | SSLCommerz request | User requested SSLCommerz in API technology direction; ADR-ARCH-005/REQ-003 still require explicit update/approval before implementation | User (API design request) |
| 2026-11-30 | VAL-OPEN-001..010 | Recorded validation-specific approval, UI/UX, RBAC scope, capacity authority, revalidation, error/retry, artifact, payment-recovery, payload/rate-limit, and audit-policy questions | Validation review |
| 2026-12-01 | PLAN-OPEN-001..006 | Recorded planning capacity, baseline approval, MoSCoW deferral, story-point acceptance, solo-sequence validation, and milestone evidence questions | Planning review |
