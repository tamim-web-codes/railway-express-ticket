# System Architecture

## Bangladesh Railway Ticket Booking System

- **Document status**: Revised draft — selected stack decisions recorded; remaining details pending approval
- **Owner**: Project Owner
- **Last updated**: 2026-11-30
- **Baseline inputs**: `docs/01-product/PRD.md`, `docs/02-requirements/SRS.md`, `docs/03-domain/BUSINESS-RULES.md`, `docs/03-domain/USER-FLOWS.md`, `AGENTS.md`
- **Decision policy**: Major technical decisions are `Proposed` until explicitly approved and recorded in an ADR (`docs/04-architecture/ARCHITECTURE-DECISIONS.md`).

## Owner-Selected Stack Direction

The following direction is accepted and supersedes earlier proposals where they conflict:

```text
Client:      Next.js/React + shadcn/ui, deployed separately on Vercel
Server:      Separate TypeScript/Node API service, deployed separately on Vercel (exact runtime TBD)
Database:    MongoDB Atlas
Auth:        Better Auth with server-side RBAC
Booking:     Direct availability-based purchase with immediate payment; no MVP hold/expiry
Deferred:    10-minute hold, expiry, and deferred/future payment handling
```

> MongoDB-specific concurrency controls are mandatory: atomic inventory updates, idempotency keys, and concurrency tests.

## 1. Architectural Context

### 1.1 Quality Attribute Priorities

| Priority | Quality Attribute | Architecture Implication |
|---:|---|---|
| 1 | Booking accuracy | Inventory and booking/payment state must be transactionally consistent; no overbooking. |
| 2 | Concurrency safety | Availability check + allocation must be atomic; idempotency required for retries/callbacks. |
| 3 | Security | RBAC boundaries, input validation, secret hygiene, safe external integrations. |
| 4 | Maintainability | Clear module boundaries, documented ADRs, minimal dependencies, testable critical paths. |
| 5 | Scalability | Simple MVP architecture that can scale vertically/managed-service-wise without redesigning core invariants. |
| 6 | Simplicity | Avoid queues, microservices, or custom infrastructure unless justified by approved requirements. |

### 1.2 System Context

```mermaid
flowchart LR
    Passenger[Passenger] --> Web[Web Client]
    Operator[Operator] --> Web
    Admin[Admin] --> Web

    Web --> API[Separate Server API]
    API --> DB[(MongoDB Atlas)]
    API --> Mail[Email Integration]
    API --> Pay[Payment Adapter: Mock or Approved Gateway]

    DB --> Reporting[Operational/Admin Views]
    API --> Logs[Logs / Error Monitoring]
```

### 1.3 Scope Boundaries

- **Included MVP**: search, accounts, booking, payment, email, Passenger/Operator/Admin roles, simple deployment.
- **Excluded MVP**: cancellation, refund, waitlist, seat class, official railway integrations/data sync.
- **Resolved direction**: MongoDB, Better Auth, shadcn/ui, Vercel, separate client/server deployment, no MVP hold/expiry.
- **Unresolved domain details** (REQ-001/003/006/007/008/010/011/012/013/018/020 and exact server runtime/cookie strategy) constrain final design; do not implement dependent details until confirmed.

---

## 2. Architecture Style and Module Boundaries

### 2.1 Accepted Style: Separate Client/Server with Modular Server Boundaries

- **Status**: `Accepted direction`
- **Decision**: Build a separate client application and a separate server API application. The server should remain internally modular rather than becoming an unstructured codebase.
- **Rationale**: Provides clear API boundaries and independent deployments while keeping the MVP manageable and portfolio-friendly.

### 2.2 Style Options Considered

| Option | Pros | Cons | Fit |
|---|---|---|---|
| **Separate client/server deployments (selected)** | Clear API boundary; independent deploys; strong portfolio signal | More config: CORS, auth cookies, env vars, two pipelines | **Selected** |
| Modular monolith deployment | Simpler local/dev/deploy; fewer cross-origin issues | Conflicts with owner preference for separate deployments | Superseded |
| Microservices | Independent scaling/deployment; strong service autonomy | High operational complexity; overkill for MVP | Not recommended now |
| Fine-grained serverless functions only | Scales; low ops | Fragmented logic; harder maintainability | Not selected |
| Event-driven/CQRS-heavy | Good for complex workflows/read scaling | Complexity; eventual consistency risks | Deferred |

### 2.3 Logical Module Boundaries

```mermaid
flowchart TB
    subgraph Client
      UI[Web UI / Pages]
    end

    subgraph Application
      API[API / Route Handlers]
      AUTH[Identity & Access Module]
      SEARCH[Search Module]
      INV[Inventory Module]
      BOOK[Booking Module]
      PAY[Payment Module]
      MAIL[Email Notification Module]
      OPS[Operator/Admin Module]
      AUDIT[Logging/Audit Module]
    end

    subgraph External
      DB[(Transactional DB)]
      EMAIL[Email Provider]
      PAYGW[Mock or Approved Gateway]
    end

    UI --> API
    API --> AUTH
    API --> SEARCH
    API --> BOOK
    API --> PAY
    API --> OPS
    BOOK --> INV
    BOOK --> PAY
    BOOK --> MAIL
    MAIL --> EMAIL
    PAY --> PAYGW
    AUTH --> DB
    SEARCH --> DB
    INV --> DB
    BOOK --> DB
    PAY --> DB
    OPS --> DB
    AUDIT --> DB
```

### 2.4 Module Responsibilities

| Module | Owns | Does Not Own |
|---|---|---|
| Identity & Access | Authentication, role resolution (Passenger/Operator/Admin), RBAC enforcement | Business inventory rules |
| Search | Train/schedule lookup, availability projection, search validation | Inventory mutation |
| Inventory | Capacity (100 per approved unit), availability calculation, atomic allocation/release/hold rules | Payment state |
| Booking | Booking lifecycle, booking records, transition validation, booking detail validation | Gateway-specific payment implementation |
| Payment | Payment attempts, provider/mock adapter, outcome verification, idempotency | Seat allocation logic |
| Email Notification | Event-to-email mapping, provider adapter, send outcome logging | Booking/payment state changes |
| Operator/Admin | Approved operational/admin views and actions | Passenger booking flow |
| Logging/Audit | Safe structured logs, audit events, error correlation | Business decisions |
| Shared Kernel | Domain errors, validation helpers, types/contracts | Module-specific business rules |

### 2.5 Dependency Rules

- API layer orchestrates requests but does not contain core business rules.
- Booking coordinates inventory, payment, and email; it must not bypass transactional invariants.
- Inventory is the **only** module allowed to mutate seat capacity/availability counters.
- Payment is the **only** module allowed to interpret payment-provider/mock outcomes.
- Email failures must not roll back successful booking/payment state (per ERR-007).
- No module may introduce cancellation/refund/waitlist behavior in MVP.

---

## 3. Frontend / Backend Responsibilities

### 3.1 Frontend (Web Client)

- **Status**: `Accepted direction — Next.js/React + shadcn/ui`
- Responsibilities:
  - Render search, booking, authentication, payment, and role-specific views.
  - Enforce UX-level validation only as a convenience; never rely on client validation for security/integrity.
  - Display safe errors and avoid exposing sensitive details.
  - Keep role-based UI minimal and aligned with REQ-006 once confirmed.
- Non-responsibilities:
  - No authoritative availability calculation.
  - No authorization decisions.
  - No payment verification.
  - No direct database access.

### 3.2 Backend (Separate Server API)

- **Status**: `Accepted direction — TypeScript/Node API with Better Auth`
- Responsibilities:
  - Validate all external input (VAL-001..VAL-007).
  - Authenticate and authorize all protected actions (SEC-001/SEC-004).
  - Own all business rules and lifecycle transitions.
  - Own transactional booking/inventory/payment consistency.
  - Integrate with database, email, payment adapter.
  - Produce safe errors and diagnostic logs (ERR-001..ERR-009).
- Non-responsibilities:
  - No business logic in API gateways/CDN config.
  - No long-lived in-memory inventory counters in stateless functions.

---

## 4. Database and External Integrations

### 4.1 Database Strategy

- **Status**: `Accepted — MongoDB Atlas selected`
- **Decision**: Use MongoDB Atlas with application-level invariant enforcement, atomic inventory updates, and MongoDB transactions where multiple documents must commit consistently.
- Rationale:
  - Owner familiarity improves delivery speed and maintainability.
  - MongoDB Atlas fits the Vercel/TypeScript stack.
  - Correctness risk is accepted and mitigated through atomic updates, idempotency, and concurrency tests.
- **Mandatory safeguards**:
  - atomic conditional inventory updates,
  - unique idempotency keys,
  - short transactions,
  - no read-then-write availability allocation,
  - concurrency tests for last-seat scenarios.

### 4.2 Database Options

| Option | Pros | Cons | Fit |
|---|---|---|---|
| **MongoDB Atlas (selected)** | Team familiarity; flexible documents; managed service; good TypeScript stack fit | Weaker declarative constraints than relational; requires strict app-level invariants and tests | **Selected** |
| Managed PostgreSQL-compatible | Strong declarative constraints; mature transactional locking | Less familiar to owner; still requires serverless pooling | Superseded |
| MySQL-compatible managed | ACID; widely known | Similar pooling needs; not selected | Superseded |
| SQLite | Simple local demo | Unsafe for multi-instance serverless booking | Not recommended |

### 4.3 Data Domains (Logical)

| Data Domain | Contains | Integrity Notes |
|---|---|---|
| Identity | Users, roles, credentials/session metadata | Least privilege; no secrets in logs |
| Catalog | Stations, trains, schedules, routes, stops | Data source TBD (REQ-007); demo-labeled unless approved |
| Inventory | Inventory units, capacity, allocated counts | Capacity invariant 100; unit definition TBD (REQ-008); no MVP hold counters needed |
| Booking | Bookings, booking details, lifecycle state | Direct purchase with immediate payment; failure/timeout behavior still open (REQ-012) |
| Payment | Payment attempts/outcomes, provider refs | Immediate payment direction; real vs mock/provider TBD (REQ-003); idempotency TBD (REQ-013) |
| Notification | Email events/outcomes/templates | Event types TBD (REQ-011); no sensitive payloads in logs |
| Audit/Log | Safe audit/event records | Scope TBD (REQ-017) |

### 4.4 External Integrations

| Integration | Status | Architecture Approach | Approval Needed |
|---|---|---|---|
| Email | Included (REQ-011 details unknown) | Provider adapter behind Email Notification module; log outcomes; no core state dependency | Email event types/provider choice |
| Payment | Included (strategy unknown) | Payment adapter with mock/real implementations behind one interface; no provider invented | REQ-003 + provider if real |
| Train/schedule data | Source unknown | Seed/admin-managed/import via Catalog module; no official data sync assumed | REQ-007 |
| Observability | Proposed | Structured logs + error monitoring; redact sensitive fields | Logging scope/REQ-017 |

---

## 5. Booking and Payment Workflows

### 5.1 Search Flow

```mermaid
sequenceDiagram
    participant U as Passenger
    participant UI as Web Client
    participant API as API Layer
    participant S as Search Module
    participant DB as Database

    U->>UI: Enter search criteria
    UI->>API: Search request
    API->>API: Validate input (REQ-001/018 TBD)
    API->>S: Search schedules
    S->>DB: Read catalog + availability
    DB-->>S: Matching schedules
    S-->>API: Results with availability projection
    API-->>UI: Results or empty state
    UI-->>U: Display results
```

### 5.2 Booking Flow — Direct Purchase, No Hold

MVP uses a direct purchase approach based on current availability. There is no temporary hold and no 10-minute expiry step.

```mermaid
sequenceDiagram
    participant U as Passenger
    participant UI as Web Client
    participant API as Server API
    participant B as Booking Module
    participant I as Inventory Module
    participant DB as MongoDB Atlas

    U->>UI: Select schedule + quantity/details
    UI->>API: Submit purchase request
    API->>B: Validate request + authorization
    B->>I: Revalidate and allocate availability atomically
    I->>DB: Atomic conditional inventory update
    DB-->>I: Allocation result
    alt Allocation success
        I-->>B: Availability allocated
        B->>DB: Create booking/payment records consistently
        B-->>API: Confirmation summary
        API-->>UI: Ticket/payment success
    else Insufficient availability
        I-->>B: Capacity error
        B-->>API: Availability error
        API-->>UI: Safe error
    end
```

### 5.3 Payment Flow — Immediate Completion, Details TBD

```mermaid
sequenceDiagram
    participant U as Passenger
    participant UI as Web Client
    participant API as API Layer
    participant B as Booking Module
    participant P as Payment Module
    participant GW as Mock/Approved Gateway
    participant DB as Database
    participant M as Email Module

    U->>UI: Confirm payment
    UI->>API: Payment request
    API->>P: Create/validate payment attempt
    P->>GW: Process via approved adapter
    GW-->>P: Success / failure / timeout
    P->>DB: Record payment outcome (idempotent)
    alt Success verified
        P->>B: Transition booking to paid/confirmed state
        B->>DB: Commit consistent booking/payment/inventory state
        B->>M: Trigger approved confirmation email
        M-->>U: Email (if configured)
        B-->>API: Confirmation
    else Failure / timeout / cancel
        P->>B: Apply approved failure rule (REQ-012 TBD)
        B-->>API: Safe failure/pending state
    end
    API-->>UI: Result
```

> Payment occurs immediately in MVP. Real vs mock/provider is still unresolved. Deferred/future/async payment handling and payment timeout reconciliation are next iteration; failure/timeout behavior for MVP must still be confirmed under REQ-012.

---

## 6. Concurrency and Transaction Strategy

### 6.1 Invariants

- MVP has **no active holds**; availability is based on current allocated seats.
- `available = capacity - allocated` (hold counters excluded in MVP).
- `0 <= allocated <= capacity`.
- `capacity = 100` per approved inventory unit (unit TBD).
- No confirmed paid booking without a successful immediate payment outcome.
- Failed/rejected requests leave no partial inventory/booking/payment mutation.

### 6.2 Concurrency Options

| Option | Pros | Cons | Status |
|---|---|---|---|
| **MongoDB atomic conditional inventory update (selected)** | Prevents overbooking without read-then-write races; fits document model | Requires careful update filters and unique indexes | **Selected** |
| MongoDB multi-document transaction | Keeps booking/reservation/payment docs consistent | Must be short; not for long external calls | Selected where needed |
| Optimistic version checks | Good for low-conflict updates | More retry logic; conflicts under high contention | Alternative |
| Queue/serialized booking worker | Clear ordering | Extra infra; overkill for MVP | Deferred |
| Application-level mutex/in-memory counter | Simple locally | Broken across serverless/deployed instances | Rejected |

### 6.3 MongoDB Transaction Boundary (MVP Direction)

1. Validate authorization and request idempotency context.
2. Atomically update the inventory document only if current availability permits the quantity.
3. If the update does not match, return an availability error immediately.
4. Create booking, reservation/allocation, and payment records consistently.
5. Use a MongoDB transaction if multiple documents must commit together.
6. Keep external payment/email calls out of long database transactions.
7. Use unique idempotency keys to prevent duplicate purchase effects.

> Exact field/index mechanics depend on REQ-008, REQ-012, and REQ-013. No physical schema is defined here.

### 6.4 Idempotency and Retry Strategy

- Use stable idempotency identifiers for booking creation/payment outcome processing (mechanism TBD with REQ-013).
- Lock/conditional update conflicts should fail safely with a retryable/availability error as appropriate.
- Duplicate callbacks/submissions must be detected before mutating state.
- Email delivery is at-least-once attempted; must never affect booking correctness.

---

## 7. Security Architecture

### 7.1 Security Controls

| Area | Control | Status |
|---|---|---|
| Authentication | Better Auth at server boundary; protected actions require valid identity | Accepted direction (REQ-004/014 details TBD) |
| Authorization | Server-side RBAC for Passenger/Operator/Admin; never trust client role UI | Confirmed requirement; Better Auth integration required |
| Input validation | Validate all external inputs server-side | Confirmed |
| Data protection | Minimize PII in logs/emails/errors; classify fields after REQ-010 | Proposed |
| Secrets | Environment-based secrets; no committed credentials | Confirmed |
| Payment security | Adapter-specific verification; no invented provider rules | Blocked (REQ-003) |
| Transport/browser | HTTPS, secure cookies/token handling, CSRF/XSS protections per stack | Proposed |
| Audit/logging | Safe structured logs; audit events per REQ-017 | Proposed |

### 7.2 Security Boundaries

```mermaid
flowchart LR
    Internet[Untrusted Client] --> Edge[HTTPS / Platform Edge]
    Edge --> App[Trusted Server-Side App]
    App --> DB[(Trusted DB)]
    App --> PayGW[External Payment Adapter]
    App --> Email[External Email Provider]

    App -. RBAC + validation .-> App
    DB -. transactional invariants .-> DB
```

---

## 8. Deployment Architecture

### 8.1 Deployment Decision

- **Accepted direction**: Vercel hosting with **separate client and server deployments** (MVP-007, MVP-010).
- **Database**: MongoDB Atlas (MVP-009).
- **Runtime detail**: Exact server runtime on Vercel remains TBD during scaffolding.

### 8.2 Deployment Options

| Option | Pros | Cons | Fit |
|---|---|---|---|
| **Separate client + server on Vercel (selected)** | Matches owner preference; clear API boundary; independent deploys | CORS/cookies/env config; two pipelines | **Selected** |
| Vercel client + managed backend service | Easier long-running server/background jobs | More platforms/config | Alternative if Vercel server runtime is limiting |
| Single full-stack monolith deployment | Simplest auth/CORS/deploy | Conflicts with separate deployment preference | Superseded |
| Static-only frontend + external backend | Simple CDN | Cannot host core booking logic client-side | Not suitable |

### 8.3 Deployment Shape

```mermaid
flowchart TB
    User[Browser] --> ClientApp[Client App on Vercel]
    ClientApp -->|HTTPS/API| ServerAPI[Separate Server API on Vercel]
    ServerAPI --> DB[(MongoDB Atlas)]
    ServerAPI --> Email[Email Provider]
    ServerAPI --> Payment[Mock or Approved Payment Adapter]
    ServerAPI --> Observability[Logs / Error Monitoring]
```

### 8.4 Operational Notes

- Configure environment-specific secrets via platform environment variables for both apps.
- Define CORS, trusted origins, and secure cookie/cross-origin auth settings before scaffolding.
- Use MongoDB Atlas backups and migration strategy (to be defined in Stage 4/5).
- No hold expiry/cleanup in MVP; hold/expiry deferred to next iteration.
- Deployment verification must include booking concurrency tests and email/payment adapter smoke tests.

---

## 9. Scalability Approach

- Start with managed DB scaling and efficient indexes on search/availability/booking lookups.
- Keep stateless server-side handlers; no in-process inventory counters.
- Use MongoDB Atlas-compatible connection strategy to avoid serverless connection exhaustion.
- Monitor critical flows: booking failure rate, capacity conflicts, payment outcome failures, email failures.
- Add queues/workers only if approved by explicit scaling/workload evidence.

## 10. Traceability to Requirements

| Architecture Area | Requirements/Questions |
|---|---|
| Module boundaries | NFR-007, FR-B-*, FR-P-*, FR-E-*, FR-O-* |
| DB/transaction strategy | FR-B-002/004, FR-P-005, NFR-003/004/012, REQ-008/016 |
| Auth/RBAC | FR-A-*, FR-O-003, SEC-001/004, REQ-004/005/006/014 |
| Search | FR-S-*, REQ-001/007/018 |
| Payment | FR-P-*, REQ-002/003/012/013 |
| Email | FR-E-*, REQ-011 |
| Deployment | MVP-007, NFR-008, REQ-015 |
| Scope exclusions | FR-B-007, OOS-001..005 |

## 11. Accepted Decisions and Remaining Approval Requests

### Accepted
1. Separate client/server deployment, not monolith deployment.
2. MongoDB Atlas selected as database.
3. Better Auth + server-side RBAC selected as auth direction.
4. shadcn/ui selected for client UI.
5. Vercel hosting selected for client and server direction.
6. No MVP hold/expiry; direct availability-based purchase with immediate payment.
7. Hold/expiry and deferred/future payment handling moved to next iteration.

### Still Need Confirmation Before Implementation
1. **REQ-003**: mock vs real payment, and provider if real.
2. **REQ-008**: inventory unit granularity.
3. **REQ-010**: booking/passenger fields and whether physical seat selection exists.
4. **REQ-011**: email event types/provider.
5. **REQ-012**: payment failure/timeout/cancel behavior.
6. **REQ-013**: idempotency mechanism.
7. Exact server runtime and MongoDB connection strategy on Vercel.
8. CORS/trusted-origin/cookie strategy for separate client/server auth.
