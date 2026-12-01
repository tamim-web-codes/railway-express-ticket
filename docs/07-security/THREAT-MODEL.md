# Threat Model

- **Status**: Draft candidate; pending approval. Controls below are proposed, not verified.

## Trust boundaries

- Browser client → backend API.
- Backend API → MongoDB Atlas.
- Backend API → auth/session mechanism.
- Backend API → payment provider callbacks and verification APIs.
- Backend API → email provider.
- Vercel runtime → environment variables and secrets.

## Threat and control register

| Threat | Candidate control | Gate / unresolved item |
|---|---|---|
| Credential abuse | Secure session/cookie defaults and rate limiting | `REQ-014`, `REQ-020`, `VAL-OPEN-009` |
| Privilege escalation | Server-derived roles; reject client privilege fields | `REQ-005`, `REQ-006`, `VAL-OPEN-003` |
| Cross-owner data access | Owner-scoped reads; staff scope only if approved | `VAL-OPEN-003` |
| Duplicate booking or payment effect | Scoped idempotency keys and replay handling | `REQ-013` |
| Overbooking under concurrency | Atomic conditional inventory update; short transactions | `REQ-008`, `ADR-ARCH-003`, `VG-024` |
| Amount tampering | Server-derived amount/currency and callback matching | `API-OPEN-008` |
| Forged or replayed callbacks | Signature/verification value, Order Validation, event uniqueness | `API-OPEN-002`..`004`, `REQ-013` |
| High-risk payment confirmation | No automatic confirmation for `risk_level = 1` | `API-OPEN-005` |
| PII overexposure | Data minimization in booking, email, admin, and audit views | `REQ-010`, `REQ-017`, `VAL-OPEN-007` |
| Secret leakage | Env substitution, redaction, and safe logging | Secure-default policy in `AGENTS.md` |
| Email failure coupling | Isolate email failures from booking/payment state | `REQ-011`, `ADR-ARCH-006` |
| Future scope leakage | No exposed hold/cancel/refund/waitlist actions | `VG-018`, `VG-019` |

## Verification note

Risk acceptance cannot be signed off until implementation evidence, test evidence, and the approved validation baseline exist.
