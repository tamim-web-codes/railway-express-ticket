# Product Requirements Document (PRD)

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft
- **Owner**: Project Owner
- **Last updated**: 2026-11-30
- **Related docs**: `AGENTS.md`, `ROADMAP.md`, `docs/requirements/OPEN_QUESTIONS.md`

## 1. Problem Statement

### Confirmed Context
Bangladesh Railway-inspired ticket booking is a domain with high operational importance: passengers need to find trips and book tickets, while operators/admins need to manage service operations. For this project, the goal is not to replicate official systems or policies, but to build a professional portfolio-quality system that demonstrates realistic engineering practices for a booking domain.

### Problem (Proposed Framing — Pending Approval)
Potential passengers need a simple, reliable digital way to search available train schedules, create accounts, book tickets, and complete payments. The system must handle booking operations accurately under concurrent use, while remaining simple enough for a small-to-medium MVP portfolio project.

> **Note**: This framing is derived from the confirmed MVP feature set. Specific user pain points, market research, and official Bangladesh Railway operational problems have **not** been validated and are not assumed.

## 2. Product Vision

### Vision Statement (Proposed — Pending Approval)
Deliver a simple, secure, and reliable Bangladesh Railway-inspired ticket booking MVP that demonstrates production-minded full-stack engineering: correct booking behavior, safe concurrency handling, clear role boundaries, and maintainable documentation-driven development.

### Vision Boundaries
- **Portfolio system, not official product**: No claim of affiliation with Bangladesh Railway.
- **Realistic engineering, simple scope**: Production-level practices where they matter (security, integrity, concurrency), without unnecessary MVP complexity.
- **No invented policy/integration**: Official railway rules, fares, schedules, payment providers, and integrations are not assumed.

## 3. Stakeholders and User Roles

### Stakeholders

| Stakeholder | Interest / Responsibility | Status |
|---|---|---|
| Project Owner | Defines scope, approves decisions, evaluates portfolio outcome | Confirmed |
| Passenger | Searches and books tickets, manages account, receives emails | Confirmed (role) |
| Operator | Operational user role for system/train/schedule operations (exact scope TBD) | Confirmed (role exists; capabilities Unknown) |
| Admin | Administrative user role for system/user management (exact scope TBD) | Confirmed (role exists; capabilities Unknown) |
| Development Team / AI Assistants | Design, implement, test, document, and maintain the system | Confirmed (project context) |
| Portfolio Reviewers / Recruiters | Evaluate engineering quality, clarity, and realism | Proposed |

### User Roles (Confirmed)

| Role | Confirmed | Capabilities | Status |
|---|---|---|---|
| **Passenger** | End user who uses core booking features | Search, book, account, payment-related actions; exact permissions TBD | Confirmed role; details Unknown (REQ-006) |
| **Operator** | Operational role | Exact responsibilities TBD (e.g., schedule/inventory management) | Confirmed role; details Unknown (REQ-005, REQ-006) |
| **Admin** | Administrative role | Exact responsibilities TBD (e.g., user/system management) | Confirmed role; details Unknown (REQ-005, REQ-006) |

## 4. Product Goals and Success Metrics

### Product Goals

| ID | Goal | Priority | Status |
|---|---|---|---|
| G-001 | Enable passengers to search train availability and complete a booking flow | High | Confirmed (aligned with MVP-001) |
| G-002 | Ensure booking/inventory accuracy under concurrent use | High | Confirmed (core priority) |
| G-003 | Provide secure account and payment-related flows appropriate for MVP | High | Confirmed (core priority + MVP scope) |
| G-004 | Support role-based access for Passenger, Operator, and Admin | High | Confirmed (MVP-005) |
| G-005 | Deliver a maintainable, well-documented portfolio project | High | Confirmed (project purpose) |
| G-006 | Keep MVP simple to medium and deployable with a simple strategy | Medium | Confirmed (MVP-008, MVP-007 preference) |

### Success Metrics (Proposed — Pending Approval)

No success metrics have been confirmed by the project owner. The following are proposed for MVP evaluation:

| ID | Metric | Target (Proposed) | Measurement | Status |
|---|---|---|---|---|
| M-001 | Booking correctness | 0 double-bookings in test scenarios; inventory never negative; booked <= 100 | Automated concurrency/integration tests | Proposed |
| M-002 | Core flow completion | Passenger can complete search → book → pay → confirmation in demo environment | Manual E2E demo + automated tests | Proposed |
| M-003 | Authorization correctness | 100% of protected role-specific actions blocked for unauthorized roles in tests | Automated authz tests | Proposed |
| M-004 | Critical-path test coverage | Critical booking/payment/auth flows covered by automated tests | Test suite/report | Proposed |
| M-005 | Security baseline | No hardcoded secrets; input validation on external boundaries; basic OWASP checks pass | Checklist/code review/CI | Proposed |
| M-006 | Documentation completeness | AGENTS, ROADMAP, PRD, ADRs, architecture, setup/runbook present and current | Documentation review | Proposed |
| M-007 | Deployment readiness | MVP deployable in approved environment with documented setup | Deployment verification | Proposed |

## 5. MVP Features and Out-of-Scope Features

### 5.1 MVP Features (Confirmed)

| ID | Feature | Description | Status | Open Questions |
|---|---|---|---|---|
| F-001 | Search | Users can search for train/schedule availability | Confirmed | REQ-001, REQ-007, REQ-008, REQ-018 |
| F-002 | Book | Users can book tickets for available trains/schedules | Confirmed | REQ-002, REQ-008, REQ-009, REQ-010, REQ-012, REQ-013 |
| F-003 | Accounts | Users can have accounts for system access | Confirmed | REQ-004, REQ-005, REQ-014 |
| F-004 | Payments | Booking flow includes payment | Confirmed | REQ-002, REQ-003, REQ-012, REQ-013 |
| F-005 | Role-based access | System supports Passenger, Operator, Admin roles | Confirmed | REQ-005, REQ-006 |
| F-006 | Email integration | System sends emails for relevant events | Confirmed | REQ-011 |
| F-007 | Simple deployment | Simple Vercel deployment preferred | Confirmed preference | REQ-015, REQ-016 |

### 5.2 MVP Feature Details (Proposed / Needs Confirmation)

The following details are **not confirmed** and are listed to make approval decisions explicit:

| ID | Proposed Detail | Status | Decision Needed |
|---|---|---|---|
| P-001 | Search by origin, destination, and journey date | Proposed | Confirm required search fields/filters (REQ-001) |
| P-002 | Booking creates a pending booking, reserves seats temporarily, confirms after payment success | Proposed | Confirm booking/payment lifecycle (REQ-002, REQ-012) |
| P-003 | Payment is simulated/mock for MVP to reduce complexity/compliance risk | Proposed | Confirm real vs. mock payment (REQ-003) |
| P-004 | Passenger self-registration/login; Operator/Admin provisioned by Admin or seed | Proposed | Confirm account lifecycle and provisioning (REQ-004, REQ-005) |
| P-005 | Email events include booking confirmation and payment receipt | Proposed | Confirm MVP email events (REQ-011) |
| P-006 | Train/schedule data is seeded/admin-managed for demo | Proposed | Confirm data source/management approach (REQ-007) |
| P-007 | Inventory is tracked per train schedule/departure instance with 100-seat capacity | Proposed | Confirm inventory granularity (REQ-008) |

### 5.3 Out-of-Scope Features (Confirmed for MVP)

| ID | Out of Scope | Status | Notes |
|---|---|---|---|
| OOS-001 | Cancellation | Confirmed | No cancellation flow in MVP |
| OOS-002 | Refund | Confirmed | No refund flow in MVP |
| OOS-003 | Waitlist | Confirmed | No waitlist/queueing for sold-out trains |
| OOS-004 | Seat class | Confirmed | No seat class differentiation |
| OOS-005 | Per-person ticket limit | Confirmed exclusion | No per-person limit per train (simplicity constraint; risk acceptance TBD) |

### 5.4 Potential Future / Deferred (Proposed)

| ID | Item | Status | Notes |
|---|---|---|---|
| D-001 | Cancellation/refund workflows | Deferred candidate | Requires policy, payment reversal, and inventory rules |
| D-002 | Waitlist and auto-allocation | Deferred candidate | Adds complexity and concurrency/state rules |
| D-003 | Seat classes/quotas/coach layouts | Deferred candidate | Significant domain/model complexity |
| D-004 | Real payment gateway integration | Deferred/Unknown | Depends on REQ-003 decision |
| D-005 | SMS/push notifications | Deferred candidate | Email only confirmed as included |
| D-006 | Official Bangladesh Railway integration/data sync | Out of scope unless explicitly approved | No official integrations invented |

## 6. Constraints, Assumptions, and Open Questions

### 6.1 Constraints

#### Confirmed Constraints
- MVP scope limited to search, book, accounts, payments (MVP-001).
- No cancellation, refund, or waitlist (MVP-002).
- Max 100 seats per train/schedule; no seat class (MVP-003).
- No per-person ticket limit per train (MVP-004).
- Three roles: Passenger, Operator, Admin (MVP-005).
- Email integration included (MVP-006).
- Simple Vercel deployment preferred (MVP-007, preference only).
- Simple-to-medium overall complexity (MVP-008).
- No package installation or application code before approved stages (AGENTS.md).
- No major technical decisions without trade-off analysis and approval (AGENTS.md).

#### Proposed/Project Constraints (Pending Approval)
- No real official Bangladesh Railway policies, branding claims, or integrations unless explicitly provided and approved.
- Portfolio/demo context: use seed/demo data and clearly labeled simulated flows where appropriate.
- Security, booking accuracy, and concurrency safety take precedence over feature breadth.

### 6.2 Assumptions

> **Rule**: Assumptions are not requirements. They must be validated before implementation decisions depend on them.

| ID | Assumption | Impact if Wrong | Status | Validation Needed |
|---|---|---|---|---|
| A-001 | The system is a portfolio/demo product, not a production official railway system | Could change compliance, integration, and policy requirements | Proposed | Project owner confirmation |
| A-002 | “Train/schedule” availability can be modeled simply for MVP (no complex coach/berth/quota rules) | Data model and booking logic may need major redesign | Proposed | Confirm domain rules (REQ-007, REQ-008) |
| A-003 | Mock/simulated payment is acceptable for MVP unless owner requests real gateway | Affects security/compliance/integration scope | Proposed | REQ-003 |
| A-004 | Email integration can be limited to transactional emails for core flows | May miss required notifications | Proposed | REQ-011 |
| A-005 | English documentation is acceptable; UI language/localization requirements are unspecified | May affect UI/content scope | Proposed | Owner confirmation |
| A-006 | Basic accessibility and responsive design are expected for portfolio quality | Adds UI implementation effort | Proposed | REQ-020 / owner confirmation |

### 6.3 Open Questions

The canonical open-question tracker is `docs/requirements/OPEN_QUESTIONS.md`. PRD-critical questions requiring early resolution:

| ID | Question | Priority | Blocks |
|---|---|---|---|
| REQ-001 | What search fields/filters are required? | High | Search UX, data model, API |
| REQ-002 | Immediate confirmation after payment, or temporary hold/reservation? | High | Booking lifecycle, concurrency design |
| REQ-003 | Real payment gateway or simulated/mock payment? | High | Payments, security/compliance, architecture |
| REQ-006 | What can Passenger/Operator/Admin do in MVP? | High | Authz, UI, APIs, acceptance criteria |
| REQ-007 | Train/schedule data source/management? | High | Admin/operator scope, seed strategy |
| REQ-008 | Inventory granularity for “100 seats per train”? | High | Data model, booking correctness |
| REQ-010 | What booking/passenger details are captured? | High | Data model, privacy, validation, emails |
| REQ-011 | Which email events are required? | Medium | Email integration scope |
| REQ-012 | Payment failure/timeout/cancel behavior? | High | Booking integrity, inventory release |
| REQ-013 | Duplicate submission/idempotency protection? | High | Payment/booking integrity |

## 7. Important Decisions for Approval

The following decisions should be reviewed and approved before Stage 2 deliverables are finalized:

1. **Approve PRD framing**: Accept the problem statement and vision as proposed framing for a portfolio MVP (not official Bangladesh Railway).
2. **Approve proposed success metrics** (M-001..M-007) or provide replacements.
3. **Confirm booking lifecycle direction** (REQ-002): immediate payment confirmation vs. temporary hold/reservation.
4. **Confirm payment strategy for MVP** (REQ-003): simulated/mock vs. real gateway.
5. **Confirm role capabilities** (REQ-006) and role provisioning (REQ-005).
6. **Confirm inventory granularity** (REQ-008) for the “100 seats per train” rule.
7. **Confirm email scope** (REQ-011): which transactional emails are in MVP.
8. **Confirm Vercel as preference only** (MVP-007): final deployment architecture decided later by ADR after trade-off review.

## 8. PRD Acceptance Criteria (for this document)

This PRD is considered ready for Stage 2 baseline when:

- [ ] Project owner approves the problem/vision framing.
- [ ] Confirmed requirements are accepted as accurately captured.
- [ ] Assumptions are reviewed; accepted assumptions are marked confirmed or removed.
- [ ] High-priority open questions have owners and target resolution.
- [ ] Success metrics are approved or revised.
- [ ] No official railway policies/integrations are invented or implied as confirmed.
