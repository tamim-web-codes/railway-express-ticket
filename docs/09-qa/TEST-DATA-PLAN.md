# Test Data Plan

- **Status**: Draft candidate; fixture values are intentionally not invented.

## Data categories

- Users/roles: Passenger, Operator, Admin, cross-owner access cases.
- Schedules: trains, stops, service dates, and approved inventory unit.
- Inventory: capacity boundaries, sold-out, insufficient availability, and concurrent last-seat cases.
- Bookings/payments: pending/success/failure/terminal states after `REQ-012` is approved.
- Provider events: signed/verified callbacks, duplicate replay, amount/currency mismatch, and high-risk callback.
- Email events: approved trigger events, provider failure, and minimized metadata.
- Audit events: approved event list and fail-open/fail-closed cases.

## Constraints

- Use deterministic demo fixtures; never use real passenger PII, credentials, provider secrets, or live payment/email calls.
- Do not invent official Bangladesh Railway fares, routes, timetables, or station codes.
- No physical seat numbers or segment-aware claims unless a future scope change is approved.
- Fixture expectations must derive from approved requirements and `VAC`/`TS` criteria.

## Open decisions

`REQ-007`, `REQ-008`, `REQ-010`, `REQ-011`, `REQ-012`, `REQ-017`, `API-OPEN-008`, `VAL-OPEN-007`, `VAL-OPEN-010`.
