# Test Strategy

- **Status**: Draft candidate; no test runner, commands, or approved baseline exist.

## Proposed levels

- **Unit/domain**: pure booking, payment, RBAC, and invariant rules where no infrastructure is required.
- **API/contract**: validation, auth/RBAC, owner scoping, error shape, and status-code behavior against the approved API contract.
- **Integration**: MongoDB atomic allocation, idempotency replay, transaction rollback, and provider-adapter boundaries.
- **End-to-end**: search → booking → payment outcome → owner status, using approved fixtures only.
- **Security/concurrency**: protected actions, callback forgery/replay, high-risk callbacks, last-seat races, and secret/PII redaction.

## Highest-risk scenarios

- Concurrent bookings never exceed capacity; losing requests leave no partial state.
- Duplicate booking submissions and duplicate provider events create no second effect.
- Stale search availability cannot overbook at booking time.
- No booking is confirmed without an approved successful payment outcome.
- Failed, timed-out, or cancelled payments follow approved terminal rules.
- Email failure never changes booking/payment state.
- No cancellation, refund, waitlist, or hold path is exposed.

## Proposed verification order once tooling exists

`lint -> typecheck -> unit -> integration -> e2e -> security/concurrency -> traceability sign-off`

This order is not executable today and must be replaced by real scripts when a manifest/CI is approved.

## Gate

Test evidence may be treated as release evidence only after `VG-001`, `VAL-OPEN-001`, and linked `VAC`/`TS` approval.
