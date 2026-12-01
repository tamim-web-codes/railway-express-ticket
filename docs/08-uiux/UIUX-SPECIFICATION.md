# UI/UX Specification

- **Status**: Draft candidate; `VG-002` remains open. No final layouts, copy, branding, or accessibility targets are approved.
- **Accepted direction**: `shadcn/ui` with a separately deployed client (`ADR-ARCH-001`, `ADR-ARCH-004`, `ADR-ARCH-007`).

## Candidate behavior

- Search results show advisory availability only; they do not reserve seats.
- Booking detail capture must reflect the approved passenger/ticket fields, quantity rules, no seat class, and no per-person limit.
- Checkout return pages for success/fail/cancel are informational only; authoritative state comes from the server.
- Passenger status views are owner-scoped; unauthorized or cross-owner access returns a safe denied/not-found state.
- Operator and Admin surfaces appear only for approved capabilities; exact actions remain pending (`REQ-006`).
- No cancellation, refund, waitlist, hold, physical seat assignment, or segment-aware claim control is exposed in MVP.
- Safe error states must not display stack traces, secrets, raw provider payloads, or unnecessary PII.

## Open decisions

`REQ-001`, `REQ-004`, `REQ-006`, `REQ-010`, `REQ-019`, `REQ-020`, `VAL-OPEN-002`, `VAL-OPEN-003`, `VAL-OPEN-007`, `VAL-OPEN-009`.

## Approval requirement

Owner approval or explicit deferral is required before UI acceptance checks can be treated as release evidence.
