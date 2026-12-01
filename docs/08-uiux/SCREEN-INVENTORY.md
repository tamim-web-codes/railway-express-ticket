# Screen Inventory

- **Status**: Provisional mapping only; no final navigation, layout, copy, or branding approved.

| Screen / state | Linked use case | Purpose | Status / blocker |
|---|---|---|---|
| Schedule search + results | VUC-002 | Search schedules and show advisory availability | Provisional; `REQ-001`, `REQ-008`, `REQ-018` |
| Registration / login | VUC-001 | Passenger account access | Provisional; `REQ-004`, `REQ-014` |
| Logout result | VUC-015 | Confirm session termination | Provisional; `REQ-004`, `REQ-014` |
| Journey + booking detail selection | VUC-003 | Select journey, quantity, and approved details | Provisional; `REQ-010` |
| Checkout initiation / return result | VUC-005, VUC-012 | Start payment and show non-authoritative return state | Provisional; `REQ-003`, `REQ-012` |
| Booking / payment status | VUC-006 | Owner-safe status read | Provisional; `VAL-OPEN-003` |
| Operator actions | VUC-013 | Approved operational actions | Blocked by `REQ-005`, `REQ-006`, `REQ-007` |
| Admin governance / audit / email metadata | VUC-014 | Approved admin views with minimized data | Blocked by `REQ-006`, `REQ-011`, `REQ-017` |
| Safe error / unauthorized state | VUC-016 | Generic errors with correlation ID | Provisional; `VG-029`, `VG-032` |

Future-only screens for holds, cancellation, refund, waitlist, and physical seat assignment are intentionally excluded.
