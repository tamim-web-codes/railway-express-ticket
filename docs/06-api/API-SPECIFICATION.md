# REST API Specification

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for approval — API contracts only; no endpoint implementation, packages, schemas, migrations, or database operations are defined here
- **Owner**: Project Owner
- **Last updated**: 2026-11-30
- **Related docs**: `docs/04-architecture/SYSTEM-ARCHITECTURE.md`, `docs/04-architecture/ARCHITECTURE-DECISIONS.md`, `docs/05-database/DATABASE-DESIGN.md`, `docs/05-database/INDEXING-STRATEGY.md`, `docs/05-database/TRANSACTION-STRATEGY.md`, `docs/requirements/OPEN_QUESTIONS.md`
- **OpenAPI companion**: `docs/06-api/OPENAPI.yaml`
- **Scope**: REST contracts for authentication/user management, catalog, schedules/search, availability, holds, bookings/cancellation, SSLCommerz checkout/IPN, and admin operations.

---

## 0. Interpretation of “AD-003 through AD-010”

No files named `AD-003` through `AD-010` were found. This document interprets them as the ADRs in `docs/04-architecture/ARCHITECTURE-DECISIONS.md`:

| Short Reference | ADR | API Design Impact | ADR Status |
|---|---|---|---|
| AD-003 | ADR-ARCH-003 — Inventory concurrency | Atomic conditional allocation; `409` conflict semantics; idempotent retries | Accepted in principle |
| AD-004 | ADR-ARCH-004 — Deployment architecture | Separate TypeScript API on Vercel; stateless handlers; CORS/cookie configuration | Accepted direction |
| AD-005 | ADR-ARCH-005 — Payment strategy | SSLCommerz checkout/IPN contracts are defined here as a requested direction, but the ADR still needs update/approval | Proposed / requested change |
| AD-006 | ADR-ARCH-006 — Email integration | Email events are observable via admin API; email failures never change booking/payment responses | Proposed |
| AD-007 | ADR-ARCH-007 — Auth/RBAC | Better Auth session cookie + server-side RBAC | Accepted direction |
| AD-008 | ADR-ARCH-008 — Booking lifecycle | Direct availability-based purchase; no confirmed MVP hold; cancellation/holds conflict with this ADR | Accepted for MVP |
| AD-009 | ADR-ARCH-009 — Hold expiry | Hold endpoints are future-only; expiry mechanism unresolved | Deferred |
| AD-010 | ADR-ARCH-010 — Serverless DB connectivity | Short transactions, no in-memory inventory state, external calls outside DB transactions | Proposed implementation detail |

**Approval requested**: confirm this interpretation before implementation. Tracked as `API-OPEN-001` in `docs/requirements/OPEN_QUESTIONS.md`.

---

## 1. Contract Status Labels

| Label | Meaning |
|---|---|
| `MVP direction` | Contract aligns with confirmed MVP direction; detail may still be blocked by open questions. |
| `Conditional` | Requested but requires a scope/ADR update before implementation. |
| `Future` | Intentionally outside MVP; documented for forward compatibility only. |
| `Blocked` | Cannot be finalized or implemented until referenced open questions are resolved. |

> **No silent scope change**: confirmed MVP scope excludes cancellation, refund, waitlist, and temporary hold/expiry. Those endpoints are documented because they were requested, but they are `Future`/`Blocked` and must not be implemented without owner approval.

### Requested Direction vs. Confirmed ADRs

The API request specifies **SSLCommerz**. Existing ADR-ARCH-005 still says mock vs real provider is unresolved and ADR-ARCH-008 confirms immediate payment with no hold. Therefore:

- SSLCommerz contracts are `Conditional` pending ADR-ARCH-005 update, REQ-003, and REQ-012.
- A real hosted checkout is asynchronous; it conflicts with the current “immediate payment completion” MVP transaction boundary until REQ-012 is resolved.
- Hold and cancellation endpoints are `Future`/`Blocked` pending explicit scope change.

---

## 2. API Conventions

### 2.1 Base URL and Deployment

```text
Server deployment:  Separate TypeScript/Node API project on Vercel
Base path:          /api/v1
Example base URL:   https://{serverHost}/api/v1
Client deployment:  Separate Next.js/React app on Vercel
Database:           MongoDB Atlas
Auth:               Better Auth with server-side RBAC
```

- All paths below are relative to `/api/v1`.
- The server API must be stateless across Vercel invocations.
- No in-memory seat counts, locks, idempotency records, or session state may live in a function instance.
- Catalog/read endpoints may be public only if REQ-001/REQ-006 confirm public discovery. Until then, `Public` in this document means “no business mutation is performed; final visibility is pending approval”.
- Availability responses are authoritative-at-read-time only; booking must revalidate against MongoDB.

### 2.2 Consistent Response Format

All JSON responses use one envelope.

#### Success

```json
{
  "success": true,
  "data": {},
  "meta": {
    "correlationId": "9f9a2d5a-0db4-4a1e-8f43-2f7cf18df6ab"
  }
}
```

#### List success

```json
{
  "success": true,
  "data": [],
  "meta": {
    "pagination": {
      "page": 1,
      "limit": 20,
      "totalItems": 57,
      "totalPages": 3,
      "hasNext": true,
      "hasPrevious": false
    },
    "correlationId": "9f9a2d5a-0db4-4a1e-8f43-2f7cf18df6ab"
  }
}
```

#### Error

```json
{
  "success": false,
  "error": {
    "code": "INSUFFICIENT_AVAILABILITY",
    "message": "Requested seats are no longer available.",
    "retryable": true,
    "details": [
      {
        "field": "quantity",
        "message": "Only 2 seats remain."
      }
    ],
    "correlationId": "9f9a2d5a-0db4-4a1e-8f43-2f7cf18df6ab"
  }
}
```

Rules:

- `success` is always present.
- `data` is present on success; `error` is present on failure.
- `meta.correlationId` mirrors `X-Correlation-Id` when supplied; otherwise the server generates a UUID.
- Error messages must be safe: no stack traces, provider secrets, raw payment payloads, or sensitive passenger data.
- Field-level details are only used for input validation errors and safe business validation errors.
- Amounts are strings such as `"1200.00"`, not JSON numbers, to avoid floating-point precision loss. Persisted storage remains BSON `decimal128` per `DATABASE-DESIGN.md`.

### 2.3 Standard Status Codes

| Code | Meaning | Typical Use |
|---:|---|---|
| `200` | OK | Read, update, idempotent retry returning original result |
| `201` | Created | New resource created |
| `204` | No Content | Logout or other successful effect with no body |
| `302` | Found | SSLCommerz browser return endpoints redirect to the configured client result page |
| `400` | Bad Request | Malformed JSON, invalid types, invalid ID/header format |
| `401` | Unauthenticated | Missing/invalid session |
| `403` | Forbidden | Authenticated but wrong role |
| `404` | Not Found | Unknown resource or resource not owned by caller |
| `409` | Conflict | Idempotency reuse, capacity conflict, invalid state transition, duplicate payment effect |
| `422` | Unprocessable Entity | Well-formed but semantically invalid journey, passenger mismatch, unsupported business rule |
| `429` | Too Many Requests | Proposed rate limiting; exact policy pending REQ-020 |
| `500` | Internal Error | Unexpected server error |
| `502` | Upstream Unavailable | SSLCommerz/email provider unavailable |

### 2.4 Common Error Codes

| Code | HTTP | Retryable | Description |
|---|---:|---:|---|
| `VALIDATION_ERROR` | 400/422 | No | Input failed server validation |
| `INVALID_ID` | 400 | No | Path/query identifier malformed |
| `UNAUTHENTICATED` | 401 | No | No valid session |
| `FORBIDDEN` | 403 | No | Role lacks permission |
| `NOT_FOUND` | 404 | No | Resource missing or not owned |
| `IDEMPOTENCY_KEY_MISSING` | 400 | No | Required idempotency header absent |
| `IDEMPOTENCY_KEY_REUSE` | 409 | No | Same key used with different request hash |
| `INSUFFICIENT_AVAILABILITY` | 409 | Yes | Current inventory cannot satisfy quantity |
| `CAPACITY_CONFLICT` | 409 | Yes | Transactional write conflict during allocation |
| `SEAT_CONFLICT` | 409 | Yes | Conditional physical-seat claim failed (conditional model only) |
| `STALE_RESOURCE_VERSION` | 409 | Yes | Resource changed since read; retry with fresh state |
| `INVALID_STATE_TRANSITION` | 409 | No | Requested lifecycle transition not allowed |
| `PAYMENT_ALREADY_INITIATED` | 409 | No | Active payment/checkout already exists |
| `PAYMENT_ALREADY_CONFIRMED` | 409 | No | Duplicate confirmation/callback |
| `PAYMENT_VERIFICATION_FAILED` | 400/422 | No | SSLCommerz verification failed or mismatch |
| `UPSTREAM_UNAVAILABLE` | 502 | Yes | Provider/email/database dependency unavailable |
| `EMAIL_DELIVERY_FAILED` | 502 | Yes | Email attempt failed; booking/payment state unchanged |
| `INTERNAL_ERROR` | 500 | Yes | Unexpected server error |

### 2.5 Authentication and Authorization

| Authorization value | Meaning |
|---|---|
| `Public` | No session required |
| `Session` | Any valid Better Auth session |
| `Passenger/self` | Passenger role; resource must belong to authenticated user |
| `Owner or Staff` | Owner may access own resource; Operator/Admin may access staff-approved resources |
| `Operator/Admin` | Operator or Admin role |
| `Admin` | Admin role only |
| `SSLCommerz server-to-server` | No browser session; authenticity established by provider verification algorithm |

Rules:

- Better Auth owns credential/session storage; this API must not accept a client-supplied `role`, `status`, or privileged identity field.
- RBAC is enforced on the server for every protected operation before business logic.
- Staff capabilities are `Proposed` pending REQ-006. Where a staff role is shown, treat it as a proposed permission until approved.
- Cross-owner access to passenger-owned resources returns `404 NOT_FOUND`, not `403`, to reduce resource enumeration.
- Cross-origin browser clients must send credentials and use an explicitly allowed origin; wildcard CORS with credentials is forbidden.

### 2.6 Standard Headers

| Header | Required | Applies to | Notes |
|---|---|---|---|
| `Content-Type: application/json` | Yes for JSON bodies | All JSON requests | IPN uses `application/x-www-form-urlencoded` |
| `X-Correlation-Id` | No | All | UUID v4 recommended; echoed in response |
| `Idempotency-Key` | Conditional | Mutating effect endpoints | Required where stated; 16–255 chars; unique per operation scope |
| `X-CSRF-Token` | Conditional | Cookie-authenticated mutations | Proposed pending REQ-014; exact Better Auth CSRF config must be confirmed |
| `Cookie` | Yes for protected endpoints | Session auth | Better Auth cookie; exact name/config must be confirmed |

### 2.7 Pagination and Filtering

- `page` is 1-based; default `1`; minimum `1`.
- `limit` default `20`; minimum `1`; maximum `100`.
- `sort` is an allowlisted string per endpoint, for example `-createdAt` or `departureAtUtc`. Unknown sort keys return `400 VALIDATION_ERROR`.
- Filters are query parameters only. Unknown query parameters should be ignored or rejected by explicit policy; rejection is recommended for safer contracts.
- Time ranges use ISO-8601 UTC instants; date-only filters use `YYYY-MM-DD` until REQ-018 is resolved.
- Search/list responses must include `meta.pagination`.

### 2.8 Validation

| Input | Rule |
|---|---|
| Domain IDs | 24-character lowercase hex ObjectId unless the identifier is Better Auth adapter-defined |
| Better Auth user IDs | Adapter-defined string; length 1–255; validated as opaque, never parsed by domain modules |
| `quantity` | Integer `1..100`; must be `<= available` at booking/hold time |
| Stop sequences | Positive integers; `toStopSequence > fromStopSequence`; both must be valid schedule stops |
| Money | Decimal string matching `^[0-9]{1,10}\\.[0-9]{2}$`; currency ISO 4217 alpha-3; BDT expected for SSLCommerz unless approved otherwise |
| Timestamps | RFC 3339 UTC, e.g. `2026-12-01T05:30:00Z` |
| Service date | `YYYY-MM-DD`; timezone/semantics pending REQ-018 |
| Strings | Trimmed; maximum lengths enforced per schema; no HTML rendering of untrusted text |
| Role | Never accepted from clients; admin-only update endpoint |
| Seat class | Not accepted; no seat-class field exists in MVP |
| Passenger fields | Blocked by REQ-010; only the minimum fields shown in shared schemas are proposed |

### 2.9 Booking Idempotency

Idempotency is required for booking creation and all other endpoints that create durable effects. The proposed guard matches `DATABASE-DESIGN.md`:

```text
unique scope: (scopeId, operationType, idempotencyKey)
scopeId:      authenticated user id for passenger operations; provider/system scope for webhooks
operationType: booking_create, hold_create, checkout_create, cancellation_create, payment_confirm
requestHash:  SHA-256 of a canonical, non-sensitive request body
```

Behavior:

1. First request creates an `in_progress` idempotency record before any durable mutation.
2. Concurrent duplicates contend on the unique key; only one performs the effect.
3. Same key + same hash after completion returns the original result with `200 OK` (or `201 Created` if the original response was `201`; this choice must be consistent and documented before implementation).
4. Same key + different hash returns `409 IDEMPOTENCY_KEY_REUSE`.
5. Retry after ambiguous commit must re-read the idempotency record rather than starting a new operation.
6. Key issuance/scope is pending REQ-013; clients must not assume server-generated keys.

### 2.10 Concurrent Reservation Behavior

- Availability shown by search or `GET /schedules/{scheduleId}/availability` is advisory; it is not a reservation.
- Booking/hold creation must atomically recheck and mutate authoritative inventory state. No read-then-write allocation is allowed.
- Capacity-only fallback: conditional update on `seatInventory.availableCount`.
- Conditional physical-seat model: conditional state transitions on `seatSegmentClaim` documents; overlapping journeys contend on the same claim units.
- Failed allocation creates no booking/payment/hold state and returns `409 INSUFFICIENT_AVAILABILITY` or `409 SEAT_CONFLICT`.
- Transaction write conflicts may be retried a bounded number of times with the same idempotency key; exhausted retries return `409 CAPACITY_CONFLICT`.
- No waitlist exists; sold-out schedules do not queue requests.

### 2.11 Payment Callback Verification — SSLCommerz

SSLCommerz contracts are documented from the provider’s official v4-flow: Create/Get Session, IPN, and Order Validation API. The API must never confirm a booking based only on browser redirect parameters or untrusted IPN fields.

Verification sequence for `POST /webhooks/sslcommerz/ipn`:

1. Read the raw `application/x-www-form-urlencoded` body; do not trust JSON rewriting by proxies.
2. Verify `verify_sign` over the provider-specified `verify_key` fields using the merchant credential and the current provider-documented algorithm. Exact algorithm/SDK behavior must be confirmed before implementation.
3. Call the SSLCommerz Order Validation API with `val_id`, `store_id`, `store_passwd`, and `format=json`.
4. Require validation `status` of `VALID` or `VALIDATED`. `VALIDATED` indicates a repeated validation call, not a failed payment.
5. Match `tran_id` to an existing server-created payment; match `amount`/`currency_amount` and `currency` to the booking total; verify correlation values such as `value_a` if used.
6. Apply the approved `risk_level` policy. Until REQ-012/api risk policy is confirmed, high-risk callbacks must not auto-confirm.
7. In one short MongoDB transaction: record a safe `paymentEvent`, update payment state, transition booking/hold state, and mark the idempotency record complete.
8. Record/attempt email after commit only; email failure must not change payment/booking success.
9. Respond with plain text, not the JSON error envelope: `IPN_ACCEPTED`, `IPN_DUPLICATE`, `IPN_REJECTED`, or `IPN_RETRY` depending on outcome.
10. Return `500` with `IPN_RETRY` only for transient upstream/database failures where a provider retry is desired.

Security rules:

- `store_passwd` stays server-side; it is never returned by any API.
- Store only safe provider metadata; never log raw card data, credentials, or full callback payloads.
- Duplicate callbacks are handled by `(provider, providerEventId)` and/or `val_id`/`tran_id` guards.
- Browser success/fail/cancel redirects are non-authoritative; the client must fetch current payment state.

### 2.12 Vercel Runtime Compatibility

| Constraint | API Design Response |
|---|---|
| Stateless invocations | No in-memory inventory, idempotency, session, or payment state |
| Function time limits | Checkout/IPN calls are short; external calls are not held inside MongoDB transactions |
| Connection exhaustion | MongoDB Atlas connection strategy is deferred to ADR-ARCH-010; contract is driver-agnostic |
| Concurrent invocations | Unique indexes and conditional writes, not function-local locks |
| Cross-origin client | Explicit trusted origins, `credentials: true`, secure cross-site cookies, CSRF for mutations |
| Retries/timeouts | Idempotency keys on all effect endpoints; webhook replay-safe design |
| Caching | `Cache-Control: no-store` for availability, booking, payment, auth, and admin responses |
| Payload limits | Keep request bodies small; large passenger lists must be bounded by REQ-010 |
| Background work | No hold-expiry cron in MVP; if holds are approved, Vercel Cron or equivalent needs an ADR |

---

## 3. Endpoint Index

Status legend: `MVP` = MVP direction, `Cond` = conditional/requested but not approved, `Future` = outside MVP, `Blocked` = cannot finalize.

| # | Method | Path | Authorization | Status | Purpose |
|---:|---|---|---|---|---|
| 1 | `POST` | `/auth/register` | Public | Blocked | Passenger self-registration |
| 2 | `POST` | `/auth/login` | Public | Blocked | Session login |
| 3 | `POST` | `/auth/logout` | Session | Blocked | Invalidate session |
| 4 | `GET` | `/auth/session` | Public/Session | Blocked | Current session identity |
| 5 | `POST` | `/auth/password/forgot` | Public | Blocked | Password reset request |
| 6 | `POST` | `/auth/password/reset` | Public | Blocked | Password reset completion |
| 7 | `GET` | `/users/me` | Session | Blocked | Own profile |
| 8 | `PATCH` | `/users/me` | Session | Blocked | Update own profile |
| 9 | `GET` | `/stations` | Public/Staff | Proposed | List stations |
| 10 | `POST` | `/stations` | Operator/Admin | Blocked | Create station |
| 11 | `GET` | `/stations/{stationId}` | Public/Staff | Proposed | Station detail |
| 12 | `PATCH` | `/stations/{stationId}` | Operator/Admin | Blocked | Update station |
| 13 | `GET` | `/trains` | Public/Staff | Proposed | List trains |
| 14 | `POST` | `/trains` | Operator/Admin | Blocked | Create train |
| 15 | `GET` | `/trains/{trainId}` | Public/Staff | Proposed | Train detail |
| 16 | `PATCH` | `/trains/{trainId}` | Operator/Admin | Blocked | Update train |
| 17 | `GET` | `/routes` | Public/Staff | Proposed | List routes |
| 18 | `POST` | `/routes` | Operator/Admin | Blocked | Create route |
| 19 | `GET` | `/routes/{routeId}` | Public/Staff | Proposed | Route detail |
| 20 | `PATCH` | `/routes/{routeId}` | Operator/Admin | Blocked | Update route |
| 21 | `GET` | `/schedules` | Public/Staff | Blocked | List schedules |
| 22 | `POST` | `/schedules` | Operator/Admin | Blocked | Create schedule |
| 23 | `GET` | `/schedules/{scheduleId}` | Public/Staff | Blocked | Schedule detail |
| 24 | `PATCH` | `/schedules/{scheduleId}` | Operator/Admin | Blocked | Update schedule |
| 25 | `GET` | `/search/schedules` | Public/Session | Blocked | Train search |
| 26 | `GET` | `/schedules/{scheduleId}/availability` | Public/Session | Blocked | Current availability |
| 27 | `GET` | `/holds` | Owner or Staff | Future | List holds |
| 28 | `POST` | `/holds` | Passenger/self | Future | Create temporary hold |
| 29 | `GET` | `/holds/{holdId}` | Owner or Staff | Future | Hold detail |
| 30 | `POST` | `/holds/{holdId}/confirm` | Passenger/self | Future | Confirm hold into booking |
| 31 | `POST` | `/holds/{holdId}/release` | Passenger/self | Future | Release hold |
| 32 | `POST` | `/bookings` | Passenger/self | MVP | Create booking |
| 33 | `GET` | `/bookings` | Owner or Staff | MVP | List bookings |
| 34 | `GET` | `/bookings/{bookingId}` | Owner or Staff | MVP | Booking detail |
| 35 | `POST` | `/bookings/{bookingId}/cancellation` | Owner/Staff approval pending | Future | Request cancellation |
| 36 | `GET` | `/bookings/{bookingId}/cancellation` | Owner or Staff | Future | Cancellation status |
| 37 | `POST` | `/bookings/{bookingId}/checkout` | Passenger/self | Cond | Create SSLCommerz session |
| 38 | `GET` | `/bookings/{bookingId}/payments` | Owner or Staff | Cond | Payment attempts for booking |
| 39 | `GET` | `/payments/{paymentId}` | Owner or Staff | Cond | Payment detail |
| 40 | `POST` | `/webhooks/sslcommerz/ipn` | SSLCommerz server-to-server | Cond | Payment IPN callback |
| 41 | `GET` | `/payments/sslcommerz/success` | Public browser callback | Cond | Success return redirect |
| 42 | `GET` | `/payments/sslcommerz/fail` | Public browser callback | Cond | Failure return redirect |
| 43 | `GET` | `/payments/sslcommerz/cancel` | Public browser callback | Cond | Cancel return redirect |
| 44 | `GET` | `/admin/users` | Admin | Proposed | List users |
| 45 | `POST` | `/admin/users` | Admin | Blocked | Provision user |
| 46 | `GET` | `/admin/users/{userId}` | Admin | Proposed | User detail |
| 47 | `PATCH` | `/admin/users/{userId}` | Admin | Blocked | Update role/status |
| 48 | `GET` | `/admin/bookings` | Operator/Admin | Proposed | Operational booking list |
| 49 | `GET` | `/admin/payments` | Operator/Admin | Proposed | Operational payment list |
| 50 | `GET` | `/admin/audit-events` | Admin | Proposed | Audit event list |
| 51 | `GET` | `/admin/email-events` | Admin | Proposed | Email event list |

---

## 4. Shared Schemas

### `User`

| Field | Type | Notes |
|---|---|---|
| `id` | string | Adapter-defined Better Auth user id |
| `name` | string | Required |
| `email` | string | Required; normalized |
| `emailVerified` | boolean | Adapter-owned |
| `role` | enum | `passenger`, `operator`, `admin`; server-controlled |
| `status` | enum | `active`, `disabled`; exact lifecycle pending REQ-004 |
| `createdAt`, `updatedAt` | string(date-time) | UTC |

### `Session`

| Field | Type | Notes |
|---|---|---|
| `user` | `User` | Authenticated identity |
| `expiresAt` | string(date-time) | Adapter-owned |
| `roles` | array[string] | Server-resolved roles; never derived from client input |

### `Station`

`id`, `name`, `code`, `active`, `createdAt`, `updatedAt`.

### `Train`

`id`, `number`, `name?`, `active`, `createdAt`, `updatedAt`.

### `Route` / `RouteStop`

`Route`: `id`, `code`, `name?`, `originStationId`, `destinationStationId`, `active`, `stops[]`, `createdAt`, `updatedAt`.

`RouteStop`: `stationId`, `stopSequence`, `allowsBoarding`, `allowsAlighting`.

### `Schedule` / `ScheduleStop`

`Schedule`: `id`, `trainId`, `routeId`, `serviceDate`, `departureAtUtc`, `arrivalAtUtc?`, `capacity`, `status`, `stops[]`, `createdAt`, `updatedAt`.

`ScheduleStop`: `stationId`, `routeStopSequence`, `scheduleStopSequence`, `arrivalAtUtc?`, `departureAtUtc?`.

### `Availability`

| Field | Type | Notes |
|---|---|---|
| `scheduleId` | string | Domain id |
| `inventoryUnitId` | string | Proposed per-schedule unit; REQ-008 pending |
| `journey` | object | `fromStopSequence`, `toStopSequence` when requested |
| `capacity` | integer | 100 unless approved otherwise |
| `allocatedCount` | integer | Current confirmed allocations |
| `heldCount` | integer | `0` in MVP; future only |
| `availableCount` | integer | Authoritative server-side value |
| `status` | enum | `open`, `sold_out`, `closed` |
| `readAt` | string(date-time) | Server read time; not a future guarantee |

### `Passenger`

Proposed minimum: `passengerId`, `name`, `contact.email?`, `contact.phone?`, `ticketReference?`, `seatLabel?`. Exact fields are blocked by REQ-010; no identity document fields are assumed.

### `Booking`

| Field | Type | Notes |
|---|---|---|
| `id`, `reference` | string | Human-facing reference format pending BR-SA-011 |
| `userId` | string | Owner |
| `scheduleId`, `inventoryUnitId` | string | Domain ids |
| `journey` | object | `fromStopSequence`, `toStopSequence` |
| `quantity` | integer | Matches `passengers.length` |
| `state` | enum | Proposed: `pending_payment`, `confirmed`, `failed`, `expired`; exact states blocked by REQ-012 |
| `totalAmount`, `currency` | string | Server-calculated; pricing rules pending |
| `passengers` | array[`Passenger`] | Embedded owned data |
| `createdAt`, `updatedAt` | string(date-time) | UTC |

### `Hold` — Future Only

`id`, `userId`, `inventoryUnitId`, `journey`, `quantity`, `state`, `expiresAt`, `confirmedBookingId?`, `createdAt`, `updatedAt`.

### `Cancellation` — Future Only

`id`, `bookingId`, `requestedBy`, `reasonCode`, `state`, `refundId?`, `createdAt`, `updatedAt`. No refund behavior is approved.

### `Payment`

`id`, `bookingId`, `amount`, `currency`, `status`, `methodType`, `providerReference?`, `tranId?`, `failureCode?`, `createdAt`, `updatedAt`, `resolvedAt?`.

### `CheckoutSession`

`paymentId`, `bookingId`, `tranId`, `gatewayPageUrl`, `sessionKey?`, `amount`, `currency`, `expiresAt?`. Credentials are never returned.

### `PaymentEvent`, `AuditEvent`, `EmailEvent`

Safe, minimized administrative records described in `DATABASE-DESIGN.md`. No raw provider payloads, card data, tokens, or email bodies are exposed.

---

## 5. Endpoint Contracts

Common errors from §2.4 apply to every endpoint unless overridden. `Validation` refers to §2.8 plus listed endpoint-specific rules.

### 5.1 Authentication and User Management

#### `POST /auth/register`

- **Status**: Blocked — REQ-004/REQ-014
- **Authorization**: Public
- **Request schema**: `RegisterRequest` — `name`, `email`, `password`, optional profile fields pending REQ-010/REQ-004
- **Response**: `201 Success<User>` or `200 Success<Session>` if Better Auth auto-signs in; behavior pending REQ-004
- **Validation**: Valid email; password policy pending REQ-004; `role` field rejected; no privileged fields accepted
- **Status codes**: `201`, `200`, `400`, `409` (email exists), `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `EMAIL_ALREADY_EXISTS`, `INTERNAL_ERROR`

#### `POST /auth/login`

- **Status**: Blocked — REQ-004/REQ-014
- **Authorization**: Public
- **Request schema**: `LoginRequest` — `email`, `password`
- **Response**: `200 Success<Session>` with secure Better Auth cookie set
- **Validation**: Valid email/password; generic failure message for bad credentials
- **Status codes**: `200`, `400`, `401`, `429`, `500`
- **Errors**: `VALIDATION_ERROR`, `UNAUTHENTICATED`, `INTERNAL_ERROR`

#### `POST /auth/logout`

- **Status**: Blocked — REQ-004/REQ-014
- **Authorization**: Session
- **Request**: none; CSRF header for cookie-auth mutations
- **Response**: `204 No Content`; session invalidated
- **Validation**: Valid session required
- **Status codes**: `204`, `401`, `500`
- **Errors**: `UNAUTHENTICATED`, `INTERNAL_ERROR`

#### `GET /auth/session`

- **Status**: Blocked — REQ-004/REQ-014
- **Authorization**: Public/Session — returns anonymous-safe payload when no session exists
- **Request**: none
- **Response**: `200 Success<Session | null>`
- **Validation**: None beyond headers
- **Status codes**: `200`, `500`
- **Errors**: `INTERNAL_ERROR`

#### `POST /auth/password/forgot`

- **Status**: Blocked — REQ-004/REQ-011
- **Authorization**: Public
- **Request schema**: `ForgotPasswordRequest` — `email`
- **Response**: `202 Success<null>` — always generic to avoid account enumeration
- **Validation**: Valid email format
- **Status codes**: `202`, `400`, `429`, `500`
- **Errors**: `VALIDATION_ERROR`, `EMAIL_DELIVERY_FAILED`, `INTERNAL_ERROR`

#### `POST /auth/password/reset`

- **Status**: Blocked — REQ-004
- **Authorization**: Public
- **Request schema**: `ResetPasswordRequest` — `token`, `newPassword`
- **Response**: `200 Success<null>`
- **Validation**: Token valid/unexpired; password policy pending REQ-004
- **Status codes**: `200`, `400`, `401`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `UNAUTHENTICATED`, `INTERNAL_ERROR`

#### `GET /users/me`

- **Status**: Blocked detail — REQ-004/REQ-010
- **Authorization**: Session
- **Request**: none
- **Response**: `200 Success<User>`
- **Validation**: Valid session
- **Status codes**: `200`, `401`, `500`
- **Errors**: `UNAUTHENTICATED`, `INTERNAL_ERROR`

#### `PATCH /users/me`

- **Status**: Blocked detail — REQ-004/REQ-010
- **Authorization**: Session
- **Request schema**: `UpdateProfileRequest` — proposed `name`, `contact`; privileged fields rejected
- **Response**: `200 Success<User>`
- **Validation**: Field lengths; no role/status/email-verification mutation via this endpoint unless REQ-004 approves
- **Status codes**: `200`, `400`, `401`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `UNAUTHENTICATED`, `FORBIDDEN`, `INTERNAL_ERROR`

---

### 5.2 Stations, Trains and Routes

Catalog write endpoints are `Blocked` by REQ-007 (data source) and REQ-006 (role capabilities). Demo data must be labeled non-official per BR-RT-004.

#### `GET /stations`

- **Status**: Proposed
- **Authorization**: Public/Staff
- **Query**: `page`, `limit`, `sort` (`name`, `-name`, `code`, `createdAt`, `-createdAt`), `q`, `code`, `active`
- **Response**: `200 Success<Station[]> + pagination`
- **Validation**: Pagination rules; `active` boolean; `q` max length
- **Status codes**: `200`, `400`, `500`
- **Errors**: `VALIDATION_ERROR`, `INTERNAL_ERROR`

#### `POST /stations`

- **Status**: Blocked — REQ-006/REQ-007
- **Authorization**: Operator/Admin
- **Request schema**: `StationCreateRequest` — `name`, `code`, `active?`
- **Response**: `201 Success<Station>`
- **Validation**: Required name/code; unique code; no official code claim
- **Status codes**: `201`, `400`, `401`, `403`, `409`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `UNAUTHENTICATED`, `FORBIDDEN`, `DUPLICATE_RESOURCE`, `INTERNAL_ERROR`

#### `GET /stations/{stationId}`

- **Status**: Proposed
- **Authorization**: Public/Staff
- **Path**: `stationId`
- **Response**: `200 Success<Station>`
- **Validation**: Valid ObjectId
- **Status codes**: `200`, `400`, `404`, `500`
- **Errors**: `INVALID_ID`, `NOT_FOUND`, `INTERNAL_ERROR`

#### `PATCH /stations/{stationId}`

- **Status**: Blocked — REQ-006/REQ-007
- **Authorization**: Operator/Admin
- **Request schema**: `StationUpdateRequest` — optional `name`, `code`, `active`
- **Response**: `200 Success<Station>`
- **Validation**: Valid ObjectId; at least one field; unique code
- **Status codes**: `200`, `400`, `401`, `403`, `404`, `409`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `NOT_FOUND`, `DUPLICATE_RESOURCE`, `STALE_RESOURCE_VERSION`, `INTERNAL_ERROR`

#### `GET /trains`

- **Status**: Proposed
- **Authorization**: Public/Staff
- **Query**: `page`, `limit`, `sort` (`number`, `-number`, `name`, `createdAt`, `-createdAt`), `q`, `number`, `active`
- **Response**: `200 Success<Train[]> + pagination`
- **Validation**: Pagination rules
- **Status codes**: `200`, `400`, `500`
- **Errors**: `VALIDATION_ERROR`, `INTERNAL_ERROR`

#### `POST /trains`

- **Status**: Blocked — REQ-006/REQ-007
- **Authorization**: Operator/Admin
- **Request schema**: `TrainCreateRequest` — `number`, `name?`, `active?`
- **Response**: `201 Success<Train>`
- **Validation**: Unique train number; demo/approved identifier only
- **Status codes**: `201`, `400`, `401`, `403`, `409`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `DUPLICATE_RESOURCE`, `INTERNAL_ERROR`

#### `GET /trains/{trainId}`

- **Status**: Proposed
- **Authorization**: Public/Staff
- **Response**: `200 Success<Train>`
- **Validation**: Valid ObjectId
- **Status codes**: `200`, `400`, `404`, `500`
- **Errors**: `INVALID_ID`, `NOT_FOUND`, `INTERNAL_ERROR`

#### `PATCH /trains/{trainId}`

- **Status**: Blocked — REQ-006/REQ-007
- **Authorization**: Operator/Admin
- **Request schema**: `TrainUpdateRequest`
- **Response**: `200 Success<Train>`
- **Validation**: Valid ObjectId; unique number; schedule-change implications pending BR-EDGE-002
- **Status codes**: `200`, `400`, `401`, `403`, `404`, `409`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `NOT_FOUND`, `DUPLICATE_RESOURCE`, `INTERNAL_ERROR`

#### `GET /routes`

- **Status**: Proposed
- **Authorization**: Public/Staff
- **Query**: `page`, `limit`, `sort` (`code`, `-code`, `createdAt`, `-createdAt`), `code`, `originStationId`, `destinationStationId`, `active`
- **Response**: `200 Success<Route[]> + pagination`
- **Validation**: Pagination rules; station IDs valid if filtered
- **Status codes**: `200`, `400`, `500`
- **Errors**: `VALIDATION_ERROR`, `INTERNAL_ERROR`

#### `POST /routes`

- **Status**: Blocked — REQ-006/REQ-007
- **Authorization**: Operator/Admin
- **Request schema**: `RouteCreateRequest` — `code`, `name?`, `stops[]`
- **Response**: `201 Success<Route>`
- **Validation**: Unique code; ordered stops; first/last match origin/destination; boarding/alighting rules pending REQ-001/REQ-007
- **Status codes**: `201`, `400`, `401`, `403`, `409`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `DUPLICATE_RESOURCE`, `INVALID_JOURNEY`, `INTERNAL_ERROR`

#### `GET /routes/{routeId}`

- **Status**: Proposed
- **Authorization**: Public/Staff
- **Response**: `200 Success<Route>`
- **Validation**: Valid ObjectId
- **Status codes**: `200`, `400`, `404`, `500`
- **Errors**: `INVALID_ID`, `NOT_FOUND`, `INTERNAL_ERROR`

#### `PATCH /routes/{routeId}`

- **Status**: Blocked — REQ-006/REQ-007/BR-EDGE-002
- **Authorization**: Operator/Admin
- **Request schema**: `RouteUpdateRequest`
- **Response**: `200 Success<Route>`
- **Validation**: Ordered stops; editing after bookings exist is unresolved; must not silently invalidate booking snapshots
- **Status codes**: `200`, `400`, `401`, `403`, `404`, `409`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `NOT_FOUND`, `INVALID_STATE_TRANSITION`, `INTERNAL_ERROR`

---

### 5.3 Schedules and Train Search

#### `GET /schedules`

- **Status**: Blocked detail — REQ-007/REQ-018
- **Authorization**: Public/Staff
- **Query**: `page`, `limit`, `sort` (`departureAtUtc`, `-departureAtUtc`, `serviceDate`, `createdAt`, `-createdAt`), `trainId`, `routeId`, `serviceDate`, `departureAfter`, `departureBefore`, `status`
- **Response**: `200 Success<Schedule[]> + pagination`
- **Validation**: Valid IDs; time range ordering; status enum
- **Status codes**: `200`, `400`, `500`
- **Errors**: `VALIDATION_ERROR`, `INVALID_ID`, `INTERNAL_ERROR`

#### `POST /schedules`

- **Status**: Blocked — REQ-006/REQ-007/REQ-008/REQ-018
- **Authorization**: Operator/Admin
- **Request schema**: `ScheduleCreateRequest` — `trainId`, `routeId`, `serviceDate`, `departureAtUtc`, `arrivalAtUtc?`, `capacity`, `status`, `stops[]`
- **Response**: `201 Success<Schedule>`
- **Validation**: Capacity must be 100 unless approved otherwise; unique train/date/departure; stop consistency; inventory creation is part of approved data setup but no database operation is defined here
- **Status codes**: `201`, `400`, `401`, `403`, `409`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `DUPLICATE_RESOURCE`, `INTERNAL_ERROR`

#### `GET /schedules/{scheduleId}`

- **Status**: Blocked detail — REQ-018
- **Authorization**: Public/Staff
- **Response**: `200 Success<Schedule>`
- **Validation**: Valid ObjectId
- **Status codes**: `200`, `400`, `404`, `500`
- **Errors**: `INVALID_ID`, `NOT_FOUND`, `INTERNAL_ERROR`

#### `PATCH /schedules/{scheduleId}`

- **Status**: Blocked — REQ-006/BR-EDGE-002/REQ-018
- **Authorization**: Operator/Admin
- **Request schema**: `ScheduleUpdateRequest`
- **Response**: `200 Success<Schedule>`
- **Validation**: Valid ObjectId; no silent changes to schedules with existing bookings; status transitions blocked by REQ-012
- **Status codes**: `200`, `400`, `401`, `403`, `404`, `409`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `NOT_FOUND`, `INVALID_STATE_TRANSITION`, `INTERNAL_ERROR`

#### `GET /search/schedules`

- **Status**: Blocked — REQ-001/REQ-007/REQ-018
- **Authorization**: Public/Session
- **Query**: `originStationId` (required), `destinationStationId` (required), `serviceDate` (required), `trainId?`, `departureAfter?`, `departureBefore?`, `page`, `limit`, `sort` (`departureAtUtc`, `-departureAtUtc`, `availableCount`, `-availableCount`)
- **Response**: `200 Success<SearchResult[]> + pagination`; each result embeds `Schedule` and `Availability`
- **Validation**: Valid station IDs; different origin/destination; valid date; route direction/stop validity; no seat class filter accepted
- **Status codes**: `200`, `400`, `404` (unknown station only), `500`
- **Errors**: `VALIDATION_ERROR`, `INVALID_ID`, `INVALID_JOURNEY`, `INTERNAL_ERROR`
- **Concurrency note**: availability in results is advisory; booking revalidates atomically.

#### `GET /schedules/{scheduleId}/availability`

- **Status**: Blocked — REQ-008/REQ-010/REQ-018
- **Authorization**: Public/Session
- **Query**: `fromStopSequence?`, `toStopSequence?`
- **Response**: `200 Success<Availability>`
- **Validation**: Valid ObjectId; stop sequences valid for schedule; `to > from`
- **Status codes**: `200`, `400`, `404`, `500`
- **Errors**: `INVALID_ID`, `VALIDATION_ERROR`, `INVALID_JOURNEY`, `NOT_FOUND`, `INTERNAL_ERROR`
- **Caching**: `Cache-Control: no-store`; no Redis/cache collection.

---

### 5.4 Temporary Seat Holds — Future Only

All hold endpoints are `Future`/`Blocked` by MVP-011, ADR-ARCH-008, ADR-ARCH-009, and DB-OPEN-002. They must not be implemented without scope approval.

#### `GET /holds`

- **Status**: Future — blocked
- **Authorization**: Owner or Staff
- **Query**: `state?`, `inventoryUnitId?`, `createdAfter?`, `createdBefore?`, `page`, `limit`, `sort` (`-createdAt`, `expiresAt`)
- **Response**: `200 Success<Hold[]> + pagination`
- **Validation**: Passenger scope forced to own `userId`; staff filters pending REQ-006
- **Status codes**: `200`, `400`, `401`, `403`, `500`
- **Errors**: `VALIDATION_ERROR`, `UNAUTHENTICATED`, `FORBIDDEN`, `INTERNAL_ERROR`

#### `POST /holds`

- **Status**: Future — blocked
- **Authorization**: Passenger/self
- **Headers**: `Idempotency-Key` required; CSRF header
- **Request schema**: `HoldCreateRequest` — `scheduleId`, `journey.fromStopSequence`, `journey.toStopSequence`, `quantity`
- **Response**: `201 Success<Hold>` with server-set `expiresAt`
- **Validation**: Positive quantity; valid journey; client cannot set `expiresAt`; hold duration unknown
- **Status codes**: `201`, `200` on idempotent replay, `400`, `401`, `409`, `422`, `500`
- **Errors**: `IDEMPOTENCY_KEY_MISSING`, `IDEMPOTENCY_KEY_REUSE`, `INSUFFICIENT_AVAILABILITY`, `SEAT_CONFLICT`, `CAPACITY_CONFLICT`, `INVALID_JOURNEY`
- **Concurrency**: atomic conditional allocation; duplicate keys return original hold.

#### `GET /holds/{holdId}`

- **Status**: Future — blocked
- **Authorization**: Owner or Staff
- **Response**: `200 Success<Hold>`
- **Validation**: Valid ObjectId; ownership check
- **Status codes**: `200`, `400`, `401`, `404`, `500`
- **Errors**: `INVALID_ID`, `NOT_FOUND`, `INTERNAL_ERROR`

#### `POST /holds/{holdId}/confirm`

- **Status**: Future — blocked
- **Authorization**: Passenger/self
- **Headers**: `Idempotency-Key` required; CSRF header
- **Request schema**: `HoldConfirmRequest` — optional `paymentId`; payment integration pending REQ-003/REQ-012
- **Response**: `200 Success<Booking>` or `409` if expired
- **Validation**: Hold active and unexpired; payment success required; claims transition exactly once
- **Status codes**: `200`, `400`, `401`, `404`, `409`, `422`, `500`
- **Errors**: `HOLD_EXPIRED`, `INVALID_STATE_TRANSITION`, `PAYMENT_VERIFICATION_FAILED`, `NOT_FOUND`

#### `POST /holds/{holdId}/release`

- **Status**: Future — blocked
- **Authorization**: Passenger/self
- **Headers**: `Idempotency-Key` required; CSRF header
- **Request**: none or safe `reasonCode`
- **Response**: `200 Success<Hold>` with state `released`
- **Validation**: Active hold only; duplicate release is idempotent
- **Status codes**: `200`, `400`, `401`, `404`, `409`, `500`
- **Errors**: `HOLD_EXPIRED`, `INVALID_STATE_TRANSITION`, `NOT_FOUND`

---

### 5.5 Bookings and Cancellation

#### `POST /bookings`

- **Status**: MVP direction — details blocked by REQ-008/REQ-010/REQ-012/REQ-013
- **Authorization**: Passenger/self
- **Headers**: `Idempotency-Key` required; CSRF header
- **Request schema**: `BookingCreateRequest` — `scheduleId`, `journey.fromStopSequence`, `journey.toStopSequence`, `quantity`, `passengers[]`; optional `requestedSeatLabels` only if physical seat selection is approved
- **Response**: `201 Success<Booking>`; idempotent replay returns original result with `200`
- **Validation**: positive quantity; `passengers.length == quantity`; valid journey; server calculates `totalAmount`; no seat class; no client role/state/amount
- **Status codes**: `201`, `200`, `400`, `401`, `409`, `422`, `500`, `502`
- **Errors**: `IDEMPOTENCY_KEY_MISSING`, `IDEMPOTENCY_KEY_REUSE`, `VALIDATION_ERROR`, `INVALID_JOURNEY`, `INSUFFICIENT_AVAILABILITY`, `CAPACITY_CONFLICT`, `SEAT_CONFLICT`, `INTERNAL_ERROR`
- **Concurrency**: atomic conditional inventory/claim write; no partial booking on failure; booking-time revalidation is mandatory.

#### `GET /bookings`

- **Status**: MVP direction — staff scope pending REQ-006
- **Authorization**: Owner or Staff
- **Query**: `state?`, `scheduleId?`, `createdAfter?`, `createdBefore?`, `page`, `limit`, `sort` (`-createdAt`, `createdAt`, `reference`)
- **Response**: `200 Success<Booking[]> + pagination`
- **Validation**: Passenger scope forced to own `userId`; staff `userId` filter pending REQ-006
- **Status codes**: `200`, `400`, `401`, `403`, `500`
- **Errors**: `VALIDATION_ERROR`, `UNAUTHENTICATED`, `FORBIDDEN`, `INTERNAL_ERROR`

#### `GET /bookings/{bookingId}`

- **Status**: MVP direction
- **Authorization**: Owner or Staff
- **Response**: `200 Success<Booking>`
- **Validation**: Valid ObjectId; ownership/staff check
- **Status codes**: `200`, `400`, `401`, `404`, `500`
- **Errors**: `INVALID_ID`, `NOT_FOUND`, `INTERNAL_ERROR`

#### `POST /bookings/{bookingId}/cancellation`

- **Status**: Future/Blocked — cancellation is out of MVP; refund policy unknown
- **Authorization**: Owner/Staff approval pending
- **Headers**: `Idempotency-Key` required if approved; CSRF header
- **Request schema**: `CancellationCreateRequest` — `reasonCode`
- **Response**: `202 Success<Cancellation>` if eligible; otherwise `409`
- **Validation**: Booking must be in an approved cancellable state; no cancellation without an approved policy; no refund calculation in this contract
- **Status codes**: `202`, `200`, `400`, `401`, `403`, `404`, `409`, `422`, `500`
- **Errors**: `INVALID_STATE_TRANSITION`, `NOT_FOUND`, `FORBIDDEN`, `CANCELLATION_NOT_ALLOWED`, `INTERNAL_ERROR`
- **Scope note**: BR-CAN-001/BR-CAN-002 currently require cancellation to be unavailable.

#### `GET /bookings/{bookingId}/cancellation`

- **Status**: Future/Blocked
- **Authorization**: Owner or Staff
- **Response**: `200 Success<Cancellation>` or `404` if none
- **Validation**: Valid ObjectId; ownership/staff check
- **Status codes**: `200`, `400`, `401`, `404`, `500`
- **Errors**: `INVALID_ID`, `NOT_FOUND`, `INTERNAL_ERROR`

---

### 5.6 SSLCommerz Checkout, Payments and IPN

These contracts are `Conditional` on ADR-ARCH-005/REQ-003/REQ-012 approval. They also require a decision on how an asynchronous gateway reconciles with the current immediate-payment MVP direction.

#### `POST /bookings/{bookingId}/checkout`

- **Status**: Conditional — SSLCommerz requested; not approved in ADR-ARCH-005
- **Authorization**: Passenger/self
- **Headers**: `Idempotency-Key` required; CSRF header
- **Request schema**: `CheckoutRequest` — `method` fixed to `sslcommerz`; customer contact fields may be required pending REQ-010/REQ-004
- **Response**: `201 Success<CheckoutSession>` containing `gatewayPageUrl`, `tranId`, `paymentId`, `amount`, `currency`
- **Validation**: Booking owned and payable; no active payment unless retrying same idempotency key; amount matches booking; currency expected BDT; SSLCommerz amount limits from provider docs must be enforced
- **Provider mapping**: server creates SSLCommerz session; `store_id`, `store_passwd`, `success_url`, `fail_url`, `cancel_url`, `ipn_url` are server-configured and never client-controlled
- **Status codes**: `201`, `200`, `400`, `401`, `404`, `409`, `422`, `500`, `502`
- **Errors**: `IDEMPOTENCY_KEY_MISSING`, `IDEMPOTENCY_KEY_REUSE`, `INVALID_STATE_TRANSITION`, `PAYMENT_ALREADY_INITIATED`, `UPSTREAM_UNAVAILABLE`, `NOT_FOUND`
- **Transaction note**: no MongoDB transaction remains open while calling SSLCommerz.

#### `GET /bookings/{bookingId}/payments`

- **Status**: Conditional
- **Authorization**: Owner or Staff
- **Query**: `status?`, `createdAfter?`, `createdBefore?`, `page`, `limit`, `sort` (`-createdAt`, `createdAt`)
- **Response**: `200 Success<Payment[]> + pagination`
- **Validation**: Valid booking id; ownership/staff check
- **Status codes**: `200`, `400`, `401`, `404`, `500`
- **Errors**: `INVALID_ID`, `NOT_FOUND`, `INTERNAL_ERROR`

#### `GET /payments/{paymentId}`

- **Status**: Conditional
- **Authorization**: Owner or Staff
- **Response**: `200 Success<Payment>`
- **Validation**: Valid ObjectId; ownership via booking; staff check
- **Status codes**: `200`, `400`, `401`, `404`, `500`
- **Errors**: `INVALID_ID`, `NOT_FOUND`, `INTERNAL_ERROR`

#### `POST /webhooks/sslcommerz/ipn`

- **Status**: Conditional — verification contract defined; implementation blocked by REQ-003/REQ-012
- **Authorization**: SSLCommerz server-to-server; no browser session
- **Content type**: `application/x-www-form-urlencoded`
- **Request schema**: `SslCommerzIpnPayload` — `tran_id`, `val_id`, `status`, `amount`, `currency`, `currency_type`, `currency_amount`, `store_amount`, `bank_tran_id`, `verify_sign`, `verify_key`, `value_a?..value_d?`, `risk_level`, plus provider fields
- **Response**: `text/plain` — `IPN_ACCEPTED`, `IPN_DUPLICATE`, `IPN_REJECTED`, or `IPN_RETRY`
- **Validation**: provider verification sequence in §2.11; amount/currency/tran_id match; risk policy; replay guard
- **Status codes**: `200` accepted/duplicate/rejected; `400` malformed/unverified; `500` transient retry
- **Errors**: provider verification failure is returned as plain text, not the JSON error envelope
- **Idempotency**: duplicate callbacks must not create a second confirmation, payment event effect, or email trigger.

#### `GET /payments/sslcommerz/success`

- **Status**: Conditional
- **Authorization**: Public browser callback; non-authoritative
- **Query**: `tran_id`, `val_id?`, `value_a?`
- **Response**: `302` redirect to configured client result URL with opaque `paymentId` and `result=success`; no amount/PII in redirect
- **Validation**: Unknown/invalid `tran_id` redirects to client with `result=unknown`; never confirms payment
- **Status codes**: `302`, `400` only for malformed query
- **Errors**: `VALIDATION_ERROR`
- **Client follow-up**: call `GET /payments/{paymentId}` for authoritative state.

#### `GET /payments/sslcommerz/fail`

- **Status**: Conditional
- **Authorization**: Public browser callback; non-authoritative
- **Query**: `tran_id`, `value_a?`
- **Response**: `302` redirect with `result=failure`
- **Validation**: Same as success return
- **Status codes**: `302`, `400`
- **Errors**: `VALIDATION_ERROR`

#### `GET /payments/sslcommerz/cancel`

- **Status**: Conditional
- **Authorization**: Public browser callback; non-authoritative
- **Query**: `tran_id`, `value_a?`
- **Response**: `302` redirect with `result=canceled`
- **Validation**: Same as success return
- **Status codes**: `302`, `400`
- **Errors**: `VALIDATION_ERROR`

---

### 5.7 Admin Operations

All admin/staff capabilities are `Proposed` pending REQ-006. Audit/email event visibility also depends on REQ-017/REQ-011.

#### `GET /admin/users`

- **Status**: Proposed
- **Authorization**: Admin
- **Query**: `role?`, `status?`, `q`, `page`, `limit`, `sort` (`-createdAt`, `email`, `name`)
- **Response**: `200 Success<User[]> + pagination`
- **Validation**: Role/status enums; no password/hash fields returned
- **Status codes**: `200`, `400`, `401`, `403`, `500`
- **Errors**: `VALIDATION_ERROR`, `UNAUTHENTICATED`, `FORBIDDEN`, `INTERNAL_ERROR`

#### `POST /admin/users`

- **Status**: Blocked — REQ-005/REQ-006
- **Authorization**: Admin
- **Request schema**: `AdminUserCreateRequest` — `name`, `email`, `role`, optional `status`
- **Response**: `201 Success<User>`
- **Validation**: Role in `passenger|operator|admin`; provisioning model pending REQ-005; no plaintext password in response
- **Status codes**: `201`, `400`, `401`, `403`, `409`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `DUPLICATE_RESOURCE`, `INTERNAL_ERROR`

#### `GET /admin/users/{userId}`

- **Status**: Proposed
- **Authorization**: Admin
- **Response**: `200 Success<User>`
- **Validation**: Valid adapter-defined user id
- **Status codes**: `200`, `400`, `401`, `403`, `404`, `500`
- **Errors**: `INVALID_ID`, `FORBIDDEN`, `NOT_FOUND`, `INTERNAL_ERROR`

#### `PATCH /admin/users/{userId}`

- **Status**: Blocked — REQ-005/REQ-006
- **Authorization**: Admin
- **Request schema**: `AdminUserUpdateRequest` — optional `role`, `status`, `name`
- **Response**: `200 Success<User>`
- **Validation**: No client-controlled role outside this endpoint; self-demotion/self-disable policy pending REQ-006
- **Status codes**: `200`, `400`, `401`, `403`, `404`, `409`, `422`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `NOT_FOUND`, `INVALID_STATE_TRANSITION`, `INTERNAL_ERROR`

#### `GET /admin/bookings`

- **Status**: Proposed
- **Authorization**: Operator/Admin
- **Query**: `userId?`, `state?`, `scheduleId?`, `createdAfter?`, `createdBefore?`, `page`, `limit`, `sort`
- **Response**: `200 Success<Booking[]> + pagination`
- **Validation**: Pagination; PII minimization; export behavior not defined
- **Status codes**: `200`, `400`, `401`, `403`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `INTERNAL_ERROR`

#### `GET /admin/payments`

- **Status**: Proposed
- **Authorization**: Operator/Admin
- **Query**: `status?`, `bookingId?`, `methodType?`, `createdAfter?`, `createdBefore?`, `page`, `limit`, `sort`
- **Response**: `200 Success<Payment[]> + pagination`
- **Validation**: No raw provider payload/card fields returned
- **Status codes**: `200`, `400`, `401`, `403`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `INTERNAL_ERROR`

#### `GET /admin/audit-events`

- **Status**: Proposed — blocked by REQ-017 detail
- **Authorization**: Admin
- **Query**: `actorId?`, `entityType?`, `entityId?`, `action?`, `createdAfter?`, `createdBefore?`, `page`, `limit`, `sort`
- **Response**: `200 Success<AuditEvent[]> + pagination`
- **Validation**: Safe metadata only; no secrets/PII
- **Status codes**: `200`, `400`, `401`, `403`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `INTERNAL_ERROR`

#### `GET /admin/email-events`

- **Status**: Proposed — blocked by REQ-011/REQ-017 detail
- **Authorization**: Admin
- **Query**: `eventType?`, `entityType?`, `entityId?`, `status?`, `createdAfter?`, `createdBefore?`, `page`, `limit`, `sort`
- **Response**: `200 Success<EmailEvent[]> + pagination`
- **Validation**: Minimized recipient display; no email body exposure
- **Status codes**: `200`, `400`, `401`, `403`, `500`
- **Errors**: `VALIDATION_ERROR`, `FORBIDDEN`, `INTERNAL_ERROR`

---

## 6. Missing Contracts and Open Decisions

The following contracts are missing or unresolved and must be approved before implementation:

| ID | Missing Contract | Blocking Question | API Impact |
|---|---|---|---|
| REQ-001 | Search inputs/filters/result fields | Which criteria and filters are required? | `/search/schedules` contract and indexes |
| REQ-003 | Payment strategy/provider | Is SSLCommerz approved? Sandbox/live credentials? | `/checkout`, `/webhooks/sslcommerz/ipn`, payment states |
| REQ-004 | Account lifecycle | Register/login/logout/reset/verification/profile scope | All auth endpoints |
| REQ-005 | Role provisioning | How are Operator/Admin accounts created? | `/admin/users` |
| REQ-006 | Role capabilities | Exact Passenger/Operator/Admin permissions | Every authorized endpoint |
| REQ-007 | Train/schedule data source | Seed, admin-managed, or imported? | Catalog/schedule write endpoints |
| REQ-008 | Inventory unit granularity | Per schedule/date/departure/segment? | Availability and allocation semantics |
| REQ-010 | Booking/passenger fields and seat selection | What PII/ticket fields exist? Physical seat numbers? | Booking/hold request schemas |
| REQ-011 | Email events/provider | Which emails and templates? | Email event enum and admin view |
| REQ-012 | Payment failure/timeout/cancel | Failure states, inventory release, async callback behavior | SSLCommerz flow conflicts with immediate MVP |
| REQ-013 | Idempotency mechanism | Key issuer, scope, retention, replay response | All effect endpoints |
| REQ-014 | Auth method/cookies/CORS/CSRF | Exact Better Auth config and trusted origins | Session security and browser integration |
| REQ-017 | Audit/log scope | Which events are required? | `/admin/audit-events` |
| REQ-018 | Timezone/date/cutoff rules | Timezone, service date, booking cutoff | Search/schedule validation |
| DB-OPEN-001 | ADR reference interpretation | Confirm AD-005..AD-007 mapping | Traceability |
| DB-OPEN-002 | Hold/refund scope | Future-only or scope change? | Hold/cancellation endpoints |
| DB-OPEN-003 | MongoDB driver/integration | Official driver or approved ODM? | Implementation detail only |
| DB-OPEN-004 | Topology | Replica set only or sharding? | Unique constraints/idempotency |
| API-OPEN-001 | AD range interpretation | Confirm AD-003..AD-010 means ADR-ARCH-003..010 | Traceability |
| API-OPEN-002 | SSLCommerz callback URLs | Exact sandbox/live public HTTPS URLs and dashboard config | Checkout/IPN/return endpoints |
| API-OPEN-003 | SSLCommerz product fields | `product_category`, `product_profile`, `cart`, customer fields | Provider request mapping |
| API-OPEN-004 | SSLCommerz hash/validation algorithm | Exact current `verify_sign` algorithm and SDK behavior | IPN verification |
| API-OPEN-005 | Risk policy | Action for `risk_level = 1` callbacks | Payment confirmation rules |
| API-OPEN-006 | Cancellation policy | Eligibility, timing, inventory release, refund relation | Cancellation endpoints |
| API-OPEN-007 | Hold policy | Duration, expiry mechanism, confirm/release transitions | Hold endpoints if approved |
| API-OPEN-008 | Pricing/fares | How `totalAmount` is calculated | Booking/checkout validation |
| API-OPEN-009 | Pagination/sort defaults | Confirm max limit and allowlisted sorts | Request validation |

---

## 7. Approval Gate

This document defines contracts only. Do not implement endpoints, route handlers, validation middleware, providers, database operations, or package installs until:

1. The AD/ADR interpretation is confirmed.
2. SSLCommerz is approved through an ADR update and REQ-003/REQ-012 are resolved.
3. Hold, cancellation, and any refund behavior are explicitly approved or confirmed as future-only.
4. REQ-008/REQ-010/REQ-013/REQ-014 and role capabilities are resolved sufficiently for implementation.
5. `OPENAPI.yaml` is reviewed as the machine-readable source of truth.
