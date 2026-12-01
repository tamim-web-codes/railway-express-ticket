# Security Requirements

- **Status**: Draft candidate; pending approval. No approved test baseline exists (`VG-001`).

## Candidate constraints

- Validate and sanitize external input at API boundaries.
- Enforce authentication, roles, and ownership server-side; never trust client-supplied role, amount, or privilege fields.
- Apply least privilege to Passenger, Operator, and Admin actions; exact capability matrix is pending (`REQ-006`, `VAL-OPEN-003`).
- Never commit secrets, credentials, raw provider payloads, or unnecessary personal data; use environment substitution when integrations are approved.
- Derive booking totals and currency server-side; reject client overrides (`API-OPEN-008`).
- Verify payment callbacks before any state transition; duplicate events must not produce a second effect (`REQ-013`, `API-OPEN-004`).
- Never auto-confirm callbacks with `risk_level = 1` until `API-OPEN-005` is resolved.
- Email delivery failure must not change or reverse booking/payment state.
- Error responses must be generic, correlate via ID, and omit stack traces, secrets, raw payloads, and unnecessary PII.
- Audit events and fail-open/fail-closed behavior are pending (`REQ-017`, `VAL-OPEN-010`).

## Open decisions

`REQ-004`, `REQ-005`, `REQ-006`, `REQ-011`, `REQ-012`, `REQ-013`, `REQ-014`, `REQ-017`, `REQ-020`, `API-OPEN-002`..`005`, `VAL-OPEN-003`, `VAL-OPEN-006`, `VAL-OPEN-008`, `VAL-OPEN-010`, `ADR-ARCH-005`, `ADR-ARCH-006`, `ADR-ARCH-010`.

## Evidence required before release

- Approved protected-action list and role capability matrix.
- Approved error code/correlation contract.
- Callback verification and high-risk policy approval.
- Test evidence against linked `VAC`/`TS` after the validation baseline is approved.
