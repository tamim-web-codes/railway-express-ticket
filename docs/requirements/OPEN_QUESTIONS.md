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

## Clarification Log

| Date | Item | Change | Confirmed By |
|---|---|---|---|
| 2026-11-30 | MVP-001..MVP-008 | Recorded initial user-confirmed MVP scope and deployment preference | User (chat) |
| 2026-11-30 | MVP-009..MVP-012, REQ-002, REQ-015, REQ-016 | Selected MongoDB, separate client/server deployment on Vercel, no hold/expiry in MVP, direct availability-based purchase with immediate payment | User (chat) |
