# Requirement Traceability

## Bangladesh Railway Ticket Booking System

- **Document status**: Draft for owner approval
- **Reviewer role**: Senior Business Analyst / QA Lead
- **Last updated**: 2026-11-30
- **Purpose**: Map confirmed requirements, draft requirements, business rules, use cases, acceptance criteria, and test scenarios into a single auditable chain.
- **Companion documents**: `docs/10-validation/USE-CASE-VALIDATION.md`, `docs/10-validation/ACCEPTANCE-CRITERIA.md`
- **Scope**: Documentation and validation only. No application code, development tasks, endpoints, schemas, migrations, or database operations are defined.

---

## 1. Traceability Authority

No reviewed document has document-level approval. The controlled baseline requested in `VG-001` is therefore **not yet available**. This matrix uses the following authority order and labels every downstream item with its readiness:

1. Confirmed MVP inputs in `AGENTS.md` and `docs/requirements/OPEN_QUESTIONS.md` (`MVP-001..MVP-012`).
2. Explicitly accepted architecture directions in `ADR-ARCH-001..004`, `ADR-ARCH-007`, `ADR-ARCH-008`.
3. Draft PRD/SRS/story/flow/rule requirements as validation candidates.
4. Draft API and database contracts as proposed implementation constraints only.

No official Bangladesh Railway fare, station code, route, timetable, cancellation rule, or policy is inferred.

### 1.1 Readiness labels

| Label | Meaning |
|---|---|
| `Ready` | Requirement and expected result are sufficiently defined for an independent test. |
| `Conditional` | Scenario is prepared but depends on a named unresolved decision or approved fixture. |
| `Blocked` | Requirement conflict or missing detail prevents an implementation-ready test. |
| `Future-only` | Explicitly outside confirmed MVP; must not be implemented or counted as MVP coverage. |
| `Documentation-only` | Satisfied by documentation/review rather than a runtime test. |

### 1.2 ID namespaces

| Prefix | Meaning |
|---|---|
| `MVP-*` | Confirmed MVP input/scope item |
| `G-*`, `P-*`, `OOS-*` | PRD goal, proposed product item, out-of-scope item |
| `FR-*`, `NFR-*` | SRS functional/non-functional requirement |
| `VAL-*`, `SEC-*`, `ERR-*`, `REL-*`, `PERF-*` | SRS validation, security, error, reliability, performance requirement |
| `BR-*`, `INV-*`, `BR-AC-*`, `UBR-*` | Business rule, invariant, critical-rule criterion, unresolved business rule |
| `US-*`, `UF-*` | User story, user flow |
| `ADR-ARCH-*` | Architecture decision record |
| `REQ-*`, `API-OPEN-*`, `DB-OPEN-*`, `VAL-OPEN-*` | Open/clarification question |
| `VUC-*` | Validation use case |
| `VAC-*`, `TS-*` | Gherkin acceptance criterion and matching test scenario |
| `VG-*`, `VA-*` | Validation gap and validation-only assumption |

---

## 2. Use Case to Criteria Index

| Use case | Acceptance criteria | Test scenarios | MVP status |
|---|---|---|---|
| VUC-001 — Passenger account access | VAC-001..VAC-004 | TS-001..TS-004 | Blocked |
| VUC-002 — Search schedules and availability | VAC-005..VAC-008 | TS-005..TS-008 | Conditional |
| VUC-003 — Journey, quantity, booking details | VAC-009..VAC-012 | TS-009..TS-012 | Conditional |
| VUC-004 — Booking creation | VAC-013..VAC-017 | TS-013..TS-017 | Conditional |
| VUC-005 — Pay and confirm purchase | VAC-018..VAC-021 | TS-018..TS-021 | Conflict / blocked |
| VUC-006 — View own booking/payment status | VAC-022..VAC-024 | TS-022..TS-024 | Gap / conditional |
| VUC-007 — Email notifications | VAC-025..VAC-027 | TS-025..TS-027 | Blocked |
| VUC-008 — Concurrent booking safety | VAC-028..VAC-031 | TS-028..TS-031 | Conditional |
| VUC-009 — Journey stops and overlapping segments | VAC-032..VAC-036 | TS-032..TS-036 | Conflict / conditional |
| VUC-010 — Excluded capabilities | VAC-037..VAC-040 | TS-037..TS-040 | Ready |
| VUC-011 — Duplicate booking submissions | VAC-041..VAC-043 | TS-041..TS-043 | Conditional |
| VUC-012 — Failed, duplicate, timed-out payments | VAC-044..VAC-049 | TS-044..TS-049 | Conflict / blocked |
| VUC-013 — Operator access | VAC-050..VAC-052 | TS-050..TS-052 | Blocked |
| VUC-014 — Admin governance | VAC-053..VAC-055 | TS-053..TS-055 | Blocked |
| VUC-015 — Authorization and ownership | VAC-056..VAC-059 | TS-056..TS-059 | Conditional |
| VUC-016 — Dependency failures | VAC-060..VAC-062 | TS-060..TS-062 | Conditional |
| VUC-017 — Temporary holds and expiry | VAC-063..VAC-066 | TS-063..TS-066 | Future-only |
| VUC-018 — SSLCommerz callbacks | VAC-067..VAC-069 | TS-067..TS-069 | Blocked |
| VUC-019 — Booking total and currency | VAC-070..VAC-071 | TS-070..TS-071 | Gap / blocked |

---

## 3. Confirmed MVP Scope Traceability

| Requirement ID | Requirement | Use case(s) | Acceptance criteria | Test scenarios | Readiness |
|---|---|---|---|---|---|
| MVP-001 | Search, book, accounts, payments are in MVP | VUC-001..VUC-008, VUC-011, VUC-012, VUC-015, VUC-016 | VAC-001..VAC-031, VAC-041..VAC-049, VAC-056..VAC-062 | TS-001..TS-031, TS-041..TS-049, TS-056..TS-062 | Conditional |
| MVP-002 | No cancellation, refund, waitlist | VUC-010 | VAC-037..VAC-039 | TS-037..TS-039 | Ready |
| MVP-003 | Max 100 seats; no seat class | VUC-002, VUC-003, VUC-004, VUC-008 | VAC-008, VAC-009..VAC-011, VAC-013..VAC-016, VAC-028..VAC-031 | TS-008..TS-011, TS-013..TS-016, TS-028..TS-031 | Conditional — unit unresolved (`REQ-008`, `VG-005`) |
| MVP-004 | No per-person ticket limit | VUC-003 | VAC-012 | TS-012 | Conditional — risk acceptance pending (`REQ-009`, `VG-034`) |
| MVP-005 | Passenger, Operator, Admin roles | VUC-001, VUC-013, VUC-014, VUC-015 | VAC-004, VAC-050..VAC-059 | TS-004, TS-050..TS-059 | Conditional — capabilities unresolved (`REQ-006`) |
| MVP-006 | Email integration included | VUC-007, VUC-016 | VAC-025..VAC-027, VAC-061 | TS-025..TS-027, TS-061 | Blocked — event list unresolved (`REQ-011`) |
| MVP-007 | Simple Vercel deployment preferred | None at runtime | No runtime VAC | No runtime TS | Documentation-only (`REQ-015`) |
| MVP-008 | Simple-to-medium MVP | All MVP use cases | Scope pressure only | Scope pressure only | Documentation-only |
| MVP-009 | MongoDB Atlas selected | VUC-004, VUC-008, VUC-016 | VAC-013..VAC-017, VAC-028..VAC-031, VAC-060 | TS-013..TS-017, TS-028..TS-031, TS-060 | Conditional — implementation detail pending (`DB-OPEN-003/004`) |
| MVP-010 | Separate client/server deployments on Vercel | VUC-001, VUC-015, VUC-016 | VAC-003, VAC-056..VAC-062 | TS-003, TS-056..TS-062 | Conditional — stateless/error contract pending |
| MVP-011 | No temporary hold/expiry in MVP | VUC-010, VUC-017 | VAC-040, VAC-063..VAC-066 | TS-040, TS-063..TS-066 | Ready for exclusion; future-only for hold criteria |
| MVP-012 | Buy on current availability with immediate payment | VUC-004, VUC-005, VUC-012 | VAC-013..VAC-021, VAC-044..VAC-049 | TS-013..TS-021, TS-044..TS-049 | Conflict — failure/timeout and provider unresolved (`REQ-003`, `REQ-012`) |

---

## 4. SRS Functional Requirement Traceability

| Requirement ID | Use case(s) | Acceptance criteria | Test scenarios | Readiness / dependency |
|---|---|---|---|---|
| FR-A-001 | VUC-001 | VAC-001, VAC-004 | TS-001, TS-004 | Blocked — lifecycle unresolved (`REQ-004`) |
| FR-A-002 | VUC-001, VUC-013, VUC-014 | VAC-004, VAC-050, VAC-053, VAC-054 | TS-004, TS-050, TS-053, TS-054 | Conditional — role values confirmed, capabilities unresolved |
| FR-A-003 | VUC-006, VUC-015 | VAC-024, VAC-056, VAC-059 | TS-024, TS-056, TS-059 | Conditional — protected-action list pending (`REQ-006`, `VAL-OPEN-003`) |
| FR-A-004 | VUC-001 | VAC-001..VAC-003 | TS-001..TS-003 | Blocked (`REQ-004`, `REQ-014`) |
| FR-A-005 | VUC-013, VUC-014 | VAC-050, VAC-053 | TS-050, TS-053 | Blocked (`REQ-005`, `REQ-006`) |
| FR-A-006 | VUC-001, VUC-015 | VAC-003, VAC-059 | TS-003, TS-059 | Blocked (`REQ-004`, `REQ-014`) |
| FR-S-001 | VUC-002 | VAC-005, VAC-006 | TS-005, TS-006 | Conditional (`REQ-001`) |
| FR-S-002 | VUC-002 | VAC-005..VAC-008 | TS-005..TS-008 | Blocked until search criteria confirmed (`REQ-001`) |
| FR-S-003 | VUC-002, VUC-004 | VAC-005, VAC-017 | TS-005, TS-017 | Conditional (`REQ-008`, `VG-022`) |
| FR-S-004 | VUC-002, VUC-013, VUC-014 | VAC-005, VAC-050, VAC-053 | TS-005, TS-050, TS-053 | Blocked (`REQ-007`) |
| FR-S-005 | VUC-002, VUC-003 | VAC-008, VAC-009, VAC-014 | TS-008, TS-009, TS-014 | Ready for no-seat-class assertion |
| FR-B-001 | VUC-003, VUC-004 | VAC-009, VAC-013 | TS-009, TS-013 | Conditional (`REQ-008`, `REQ-012`) |
| FR-B-002 | VUC-003, VUC-004, VUC-008 | VAC-010, VAC-011, VAC-013, VAC-015, VAC-016, VAC-028, VAC-029, VAC-031 | TS-010, TS-011, TS-013, TS-015, TS-016, TS-028, TS-029, TS-031 | Conditional — inventory unit unresolved (`REQ-008`) |
| FR-B-003 | VUC-003 | VAC-012 | TS-012 | Conditional — risk acceptance pending (`REQ-009`) |
| FR-B-004 | VUC-004, VUC-008 | VAC-017, VAC-028..VAC-031 | TS-017, TS-028..TS-031 | Conditional (`REQ-008`, `REQ-013`) |
| FR-B-005 | VUC-004, VUC-005 | VAC-013, VAC-014, VAC-018..VAC-021 | TS-013, TS-014, TS-018..TS-021 | Blocked — lifecycle states unresolved (`REQ-012`) |
| FR-B-006 | VUC-003, VUC-004 | VAC-009, VAC-013, VAC-014 | TS-009, TS-013, TS-014 | Blocked — booking fields unresolved (`REQ-010`) |
| FR-B-007 | VUC-010 | VAC-037..VAC-040 | TS-037..TS-040 | Ready |
| FR-B-008 | VUC-011 | VAC-041..VAC-043 | TS-041..TS-043 | Conditional (`REQ-013`) |
| FR-P-001 | VUC-005 | VAC-018, VAC-021 | TS-018, TS-021 | Conditional (`REQ-003`, `REQ-012`) |
| FR-P-002 | VUC-005, VUC-018 | VAC-018..VAC-020, VAC-067..VAC-069 | TS-018..TS-020, TS-067..TS-069 | Blocked (`REQ-003`, `ADR-ARCH-005`) |
| FR-P-003 | VUC-006, VUC-012 | VAC-022, VAC-044 | TS-022, TS-044 | Conditional (`REQ-012`, `REQ-013`) |
| FR-P-004 | VUC-005, VUC-012 | VAC-019, VAC-020, VAC-044..VAC-049 | TS-019, TS-020, TS-044..TS-049 | Blocked (`REQ-012`) |
| FR-P-005 | VUC-005, VUC-012 | VAC-018, VAC-021, VAC-044 | TS-018, TS-021, TS-044 | Conditional — lifecycle detail pending |
| FR-E-001 | VUC-007 | VAC-025 | TS-025 | Blocked (`REQ-011`) |
| FR-E-002 | VUC-007 | VAC-025 | TS-025 | Blocked (`REQ-011`) |
| FR-E-003 | VUC-007 | VAC-026, VAC-027 | TS-026, TS-027 | Conditional (`REQ-011`, `REQ-017`) |
| FR-O-001 | VUC-013 | VAC-050..VAC-052 | TS-050..TS-052 | Blocked (`REQ-005`, `REQ-006`, `REQ-007`) |
| FR-O-002 | VUC-014 | VAC-053..VAC-055 | TS-053..TS-055 | Blocked (`REQ-005`, `REQ-006`, `REQ-017`) |
| FR-O-003 | VUC-013, VUC-015 | VAC-051, VAC-052, VAC-056..VAC-058 | TS-051, TS-052, TS-056..TS-058 | Conditional (`REQ-006`) |

---

## 5. Non-Functional and Cross-Cutting Traceability

| Requirement ID | Use case(s) | Acceptance criteria | Test scenarios | Readiness / gap |
|---|---|---|---|---|
| NFR-001 | VUC-002 | VAC-005 | TS-005 | Conditional — no approved threshold (`REQ-020`, `VG-028`) |
| NFR-002 | VUC-005 | VAC-018 | TS-018 | Conditional — no approved threshold (`REQ-020`, `VG-028`) |
| NFR-003 | VUC-008 | VAC-028, VAC-029, VAC-031 | TS-028, TS-029, TS-031 | Conditional (`REQ-008`) |
| NFR-004 | VUC-004, VUC-005, VUC-016 | VAC-013, VAC-015, VAC-021, VAC-060 | TS-013, TS-015, TS-021, TS-060 | Conditional (`REQ-012`, `REQ-013`) |
| NFR-005 | VUC-002, VUC-003, VUC-015 | VAC-007, VAC-009, VAC-010, VAC-014, VAC-056..VAC-059 | TS-007, TS-009, TS-010, TS-014, TS-056..TS-059 | Conditional — protected-action list pending |
| NFR-006 | VUC-007, VUC-012, VUC-016 | VAC-027, VAC-045, VAC-046, VAC-062 | TS-027, TS-045, TS-046, TS-062 | Conditional — provider/security contract pending |
| NFR-007 | All documentation | Traceability docs themselves | No runtime TS | Documentation-only |
| NFR-008 | Architecture review | No runtime VAC | No runtime TS | Documentation-only / `VG-028` |
| NFR-009 | VUC-002, VUC-003, VUC-004, VUC-005 | VAC-005, VAC-009, VAC-013, VAC-018 | TS-005, TS-009, TS-013, TS-018 | Conditional — UI/UX document missing (`VG-002`) |
| NFR-010 | VUC-007, VUC-016 | VAC-027, VAC-062 | TS-027, TS-062 | Conditional (`REQ-017`) |
| NFR-011 | None | No VAC | No TS | Blocked — browser/accessibility targets unknown (`REQ-020`, `VG-028`) |
| NFR-012 | VUC-004, VUC-008 | VAC-013, VAC-015..VAC-017, VAC-028, VAC-029, VAC-031 | TS-013, TS-015..TS-017, TS-028, TS-029, TS-031 | Conditional (`REQ-008`) |
| VAL-001 | VUC-002, VUC-003, VUC-004, VUC-015 | VAC-007, VAC-009, VAC-010, VAC-014, VAC-057 | TS-007, TS-009, TS-010, TS-014, TS-057 | Conditional |
| VAL-002 | VUC-003, VUC-004 | VAC-010, VAC-011, VAC-015 | TS-010, TS-011, TS-015 | Ready |
| VAL-003 | VUC-004, VUC-008 | VAC-013, VAC-015, VAC-016, VAC-031 | TS-013, TS-015, TS-016, TS-031 | Conditional (`REQ-008`) |
| VAL-004 | VUC-013, VUC-015 | VAC-051, VAC-052, VAC-057, VAC-058 | TS-051, TS-052, TS-057, TS-058 | Conditional (`REQ-006`) |
| VAL-005 | VUC-003, VUC-004 | VAC-009, VAC-013, VAC-014 | TS-009, TS-013, TS-014 | Blocked (`REQ-010`) |
| VAL-006 | VUC-012, VUC-018 | VAC-045, VAC-046, VAC-067, VAC-069 | TS-045, TS-046, TS-067, TS-069 | Blocked (`REQ-003`, `API-OPEN-004`) |
| VAL-007 | VUC-002, VUC-009 | VAC-005, VAC-007, VAC-008, VAC-032 | TS-005, TS-007, TS-008, TS-032 | Blocked (`REQ-001`, `REQ-018`) |
| SEC-001 | VUC-013, VUC-014, VUC-015 | VAC-050..VAC-059 | TS-050..TS-059 | Conditional (`REQ-006`) |
| SEC-002 | VUC-002, VUC-016 | VAC-007, VAC-062 | TS-007, TS-062 | Conditional |
| SEC-003 | VUC-016 | VAC-062 | TS-062 | Documentation/repository review; no runtime VAC |
| SEC-004 | VUC-001, VUC-015 | VAC-003, VAC-059 | TS-003, TS-059 | Conditional (`REQ-014`) |
| SEC-005 | VUC-005, VUC-012, VUC-018 | VAC-018..VAC-021, VAC-044..VAC-049, VAC-067..VAC-069 | TS-018..TS-021, TS-044..TS-049, TS-067..TS-069 | Blocked (`REQ-003`, `ADR-ARCH-005`) |
| SEC-006 | VUC-006, VUC-007 | VAC-022, VAC-027 | TS-022, TS-027 | Conditional (`REQ-010`) |
| ERR-001 | VUC-002, VUC-003, VUC-016 | VAC-007, VAC-010, VAC-062 | TS-007, TS-010, TS-062 | Conditional — error catalog missing (`VG-032`) |
| ERR-002 | VUC-006, VUC-015 | VAC-024, VAC-056, VAC-059 | TS-024, TS-056, TS-059 | Conditional (`REQ-014`) |
| ERR-003 | VUC-013, VUC-015 | VAC-051, VAC-052, VAC-057 | TS-051, TS-052, TS-057 | Conditional (`REQ-006`) |
| ERR-004 | VUC-003, VUC-004, VUC-008 | VAC-011, VAC-015, VAC-016, VAC-028, VAC-029 | TS-011, TS-015, TS-016, TS-028, TS-029 | Ready at invariant level |
| ERR-005 | VUC-005, VUC-012 | VAC-019, VAC-020, VAC-044..VAC-049 | TS-019, TS-020, TS-044..TS-049 | Blocked (`REQ-012`) |
| ERR-006 | VUC-011, VUC-012, VUC-018 | VAC-041..VAC-044, VAC-068 | TS-041..TS-044, TS-068 | Conditional (`REQ-013`) |
| ERR-007 | VUC-007, VUC-016 | VAC-026, VAC-061 | TS-026, TS-061 | Conditional (`REQ-011`) |
| ERR-008 | VUC-012, VUC-016 | VAC-049, VAC-062 | TS-049, TS-062 | Conditional (`REQ-003`) |
| ERR-009 | VUC-016 | VAC-060, VAC-062 | TS-060, TS-062 | Conditional — error catalog missing |
| REL-001 | VUC-004, VUC-008 | VAC-013, VAC-015, VAC-028..VAC-031 | TS-013, TS-015, TS-028..TS-031 | Conditional (`REQ-013`) |
| REL-002 | VUC-004, VUC-008 | VAC-016, VAC-028, VAC-029 | TS-016, TS-028, TS-029 | Ready at invariant level |
| REL-003 | VUC-005, VUC-012 | VAC-019, VAC-020, VAC-044..VAC-049 | TS-019, TS-020, TS-044..TS-049 | Blocked (`REQ-012`) |
| REL-004 | All critical-path VUCs | VAC-013..VAC-031, VAC-041..VAC-049, VAC-060..VAC-062 | TS-013..TS-031, TS-041..TS-049, TS-060..TS-062 | Documentation-only until approved test phase |
| PERF-001 | VUC-002, VUC-005 | VAC-005, VAC-018 | TS-005, TS-018 | Conditional — no approved threshold |
| PERF-002 | VUC-008 | VAC-029, VAC-030 | TS-029, TS-030 | Conditional (`REQ-013`) |

---

## 6. Business Rule and Invariant Traceability

Grouped rows below preserve unique rule IDs while mapping shared scenario chains. A grouped readiness label applies to every ID in that row.

| Requirement IDs | Use case(s) | Acceptance criteria | Test scenarios | Readiness / dependency |
|---|---|---|---|---|
| BR-RT-001, BR-RT-003 | VUC-002 | VAC-005, VAC-007 | TS-005, TS-007 | Conditional (`REQ-001`) |
| BR-RT-002, BR-EDGE-001 | VUC-002, VUC-013, VUC-014 | VAC-005, VAC-050, VAC-053 | TS-005, TS-050, TS-053 | Blocked (`REQ-007`) |
| BR-RT-004, BR-AC-010 | Documentation boundary | No runtime VAC | No runtime TS | Documentation-only; abstract fixtures `VA-001` |
| BR-RT-005..BR-RT-008, BR-JS-005, BR-EDGE-003, BR-EDGE-008 | VUC-009 | VAC-032 | TS-032 | Blocked (`REQ-001`, `REQ-007`, `REQ-018`) |
| BR-JS-001, BR-JS-002, BR-AC-008 | VUC-009 | VAC-032 | TS-032 | Conditional |
| BR-JS-003, BR-JS-004 | VUC-009 | VAC-033..VAC-036 | TS-033..TS-036 | Conditional — segment model unresolved (`VG-006`) |
| BR-SA-001, BR-SA-002, BR-SA-005, INV-004 | VUC-002, VUC-003, VUC-004, VUC-008 | VAC-005, VAC-010, VAC-011, VAC-013, VAC-015, VAC-016, VAC-017, VAC-031 | TS-005, TS-010, TS-011, TS-013, TS-015..TS-017, TS-031 | Conditional — unit unresolved (`REQ-008`, `VG-024`) |
| BR-SA-003 | VUC-002, VUC-003 | VAC-008, VAC-009, VAC-014 | TS-008, TS-009, TS-014 | Ready |
| BR-SA-004, BR-AC-004 | VUC-003 | VAC-012 | TS-012 | Conditional — abuse risk pending (`REQ-009`) |
| BR-SA-006..BR-SA-009, INV-001, INV-002 | VUC-003, VUC-004, VUC-008 | VAC-010, VAC-011, VAC-013, VAC-015, VAC-016, VAC-028, VAC-029, VAC-031 | TS-010, TS-011, TS-013, TS-015, TS-016, TS-028, TS-029, TS-031 | Ready at invariant level |
| BR-SA-010, BR-SA-011 | VUC-003, VUC-004, VUC-007 | VAC-009, VAC-013, VAC-014, VAC-025 | TS-009, TS-013, TS-014, TS-025 | Blocked (`REQ-010`, `VG-025`) |
| BR-CB-001..BR-CB-003, BR-AC-001, BR-AC-002 | VUC-004, VUC-008 | VAC-015, VAC-017, VAC-028, VAC-029, VAC-031 | TS-015, TS-017, TS-028, TS-029, TS-031 | Conditional (`REQ-008`) |
| BR-CB-004, INV-009 | VUC-011 | VAC-041..VAC-043 | TS-041..TS-043 | Conditional (`REQ-013`) |
| BR-CB-005 | VUC-008 | VAC-030 | TS-030 | Conditional — retry bound/status pending (`VG-023`) |
| BR-HOLD-001..BR-HOLD-006, BR-AC-009, INV-003 | VUC-010, VUC-017 | VAC-040, VAC-063..VAC-066 | TS-040, TS-063..TS-066 | Future-only — confirmed exclusion (`MVP-011`, `ADR-ARCH-009`, `DB-OPEN-002`, `API-OPEN-007`) |
| BR-BL-001, BR-BL-002, BR-BL-006 | VUC-003, VUC-004, VUC-005 | VAC-009, VAC-013, VAC-014, VAC-018..VAC-020 | TS-009, TS-013, TS-014, TS-018..TS-020 | Blocked (`REQ-010`, `REQ-012`) |
| BR-BL-003, BR-PAY-007, BR-AC-005, INV-005 | VUC-005 | VAC-021 | TS-021 | Conditional — lifecycle states pending |
| BR-BL-004, BR-PAY-004, BR-PAY-005 | VUC-005, VUC-012, VUC-018 | VAC-019, VAC-020, VAC-045, VAC-046, VAC-067, VAC-069 | TS-019, TS-020, TS-045, TS-046, TS-067, TS-069 | Blocked (`REQ-003`, `REQ-012`, `API-OPEN-004`) |
| BR-BL-005, BR-CAN-001, BR-CAN-002, BR-REF-001, BR-REF-002, BR-PAY-008, BR-AC-007 | VUC-010 | VAC-037..VAC-039 | TS-037..TS-039 | Ready |
| BR-CAN-003, BR-REF-003, BR-EDGE-007 | Future scope only | No MVP VAC | No MVP TS | Blocked — future policy; no railway policy invented |
| UBR-001, UBR-002, UBR-011 | VUC-002, VUC-009 | VAC-005, VAC-007, VAC-032 | TS-005, TS-007, TS-032 | Blocked — route/station and time-rule questions (`REQ-001`, `REQ-007`, `REQ-018`) |
| UBR-003, UBR-004, UBR-005 | VUC-003, VUC-004, VUC-008, VUC-009 | VAC-009..VAC-011, VAC-013, VAC-015, VAC-016, VAC-028..VAC-036 | TS-009..TS-011, TS-013, TS-015, TS-016, TS-028..TS-036 | Blocked — inventory, segment, seat, and artifact questions (`REQ-008`, `REQ-010`) |
| UBR-006, UBR-007, UBR-008, UBR-009, UBR-010 | VUC-004, VUC-005, VUC-011, VUC-012, VUC-017, VUC-018 | VAC-013..VAC-021, VAC-041..VAC-049, VAC-063..VAC-069 | TS-013..TS-021, TS-041..TS-049, TS-063..TS-069 | Blocked/future-only — lifecycle, payment, failure, idempotency, and hold questions |
| UBR-012, UBR-013 | No MVP runtime VAC | No MVP VAC | No MVP TS | Blocked — schedule-change and future cancellation/refund policy |
| BR-PAY-001, BR-PAY-003, INV-006 | VUC-005, VUC-006, VUC-012 | VAC-018, VAC-022, VAC-044 | TS-018, TS-022, TS-044 | Conditional (`REQ-012`, `REQ-013`) |
| BR-PAY-002, BR-PAY-006, BR-AC-006 | VUC-005, VUC-012, VUC-018 | VAC-018..VAC-020, VAC-044, VAC-068 | TS-018..TS-020, TS-044, TS-068 | Blocked (`REQ-003`, `REQ-013`) |
| BR-EDGE-002 | No runtime VAC | No runtime VAC | No runtime TS | Blocked — snapshot behavior unresolved (`VG-026`) |
| BR-EDGE-004, BR-AC-003 | VUC-004 | VAC-017 | TS-017 | Conditional — proposed rule requires confirmation (`VG-022`) |
| BR-EDGE-005 | VUC-004, VUC-010 | VAC-016, VAC-039 | TS-016, TS-039 | Ready |
| BR-EDGE-006 | VUC-002 | VAC-007 | TS-007 | Blocked (`REQ-001`, `REQ-007`) |
| BR-EDGE-009, INV-010 | VUC-007, VUC-016 | VAC-026, VAC-061 | TS-026, TS-061 | Conditional (`REQ-011`) |
| INV-007 | VUC-009 | VAC-034..VAC-036 | TS-034..TS-036 | Conditional — segment model unresolved |
| INV-008 | VUC-004, VUC-008, VUC-016 | VAC-015, VAC-028, VAC-030, VAC-060 | TS-015, TS-028, TS-030, TS-060 | Conditional (`REQ-013`) |

---

## 7. PRD Item Traceability

| PRD ID | Use case(s) | Acceptance criteria | Test scenarios | Readiness / note |
|---|---|---|---|---|
| G-001 | VUC-002, VUC-004, VUC-005 | VAC-005..VAC-008, VAC-013..VAC-021 | TS-005..TS-008, TS-013..TS-021 | Conditional — lifecycle/payment unresolved |
| G-004 | VUC-013, VUC-014, VUC-015 | VAC-050..VAC-059 | TS-050..TS-059 | Conditional — role matrix unresolved |
| G-006 | Architecture review | No runtime VAC | No runtime TS | Documentation-only |
| P-001 | VUC-002 | VAC-005..VAC-008 | TS-005..TS-008 | Proposed; conflicts with unresolved `REQ-001` |
| P-002 | VUC-004, VUC-005, VUC-017 | VAC-013..VAC-021, VAC-063..VAC-066 | TS-013..TS-021, TS-063..TS-066 | Superseded conflict — hold model conflicts with `MVP-011`/`MVP-012` (`VG-030`) |
| P-003 | VUC-005, VUC-018 | VAC-018..VAC-020, VAC-067..VAC-069 | TS-018..TS-020, TS-067..TS-069 | Proposed conflict — mock assumption conflicts with SSLCommerz direction (`VG-008`) |
| P-004 | VUC-001, VUC-013, VUC-014 | VAC-001..VAC-004, VAC-050..VAC-055 | TS-001..TS-004, TS-050..TS-055 | Proposed (`REQ-004`, `REQ-005`) |
| P-005 | VUC-007 | VAC-025 | TS-025 | Proposed (`REQ-011`) |
| P-006 | VUC-002, VUC-013, VUC-014 | VAC-005, VAC-050, VAC-053 | TS-005, TS-050, TS-053 | Proposed (`REQ-007`) |
| P-007 | VUC-003, VUC-004, VUC-008 | VAC-010, VAC-011, VAC-013, VAC-015, VAC-016, VAC-028..VAC-031 | TS-010, TS-011, TS-013, TS-015, TS-016, TS-028..TS-031 | Proposed (`REQ-008`) |
| OOS-001 | VUC-010 | VAC-037 | TS-037 | Ready |
| OOS-002 | VUC-010 | VAC-038 | TS-038 | Ready |
| OOS-003 | VUC-010 | VAC-039 | TS-039 | Ready |
| OOS-004 | VUC-002, VUC-003 | VAC-008, VAC-009, VAC-014 | TS-008, TS-009, TS-014 | Ready |
| OOS-005 | VUC-003 | VAC-012 | TS-012 | Conditional — risk acceptance pending (`REQ-009`) |

---

## 8. Story and Flow Traceability

| Source ID | Use case(s) | Acceptance criteria | Test scenarios | Note |
|---|---|---|---|---|
| US-PAS-001 | VUC-001 | VAC-001..VAC-004 | TS-001..TS-004 | Auth lifecycle blocked |
| US-PAS-002 | VUC-002 | VAC-005..VAC-008 | TS-005..TS-008 | Search fields blocked |
| US-PAS-003 | VUC-003 | VAC-009..VAC-012 | TS-009..TS-012 | Seat/ticket fields blocked |
| US-PAS-004 | VUC-003, VUC-004, VUC-011 | VAC-009, VAC-013..VAC-017, VAC-041..VAC-043 | TS-009, TS-013..TS-017, TS-041..TS-043 | Lifecycle/idempotency conditional |
| US-PAS-005 | VUC-005, VUC-012 | VAC-018..VAC-021, VAC-044..VAC-049 | TS-018..TS-021, TS-044..TS-049 | Provider/failure conflict |
| US-PAS-006 | VUC-007 | VAC-025..VAC-027 | TS-025..TS-027 | Email events blocked |
| US-PAS-007 | VUC-010 | VAC-037 | TS-037 | Explicitly excluded |
| US-OPR-001 | VUC-013, VUC-015 | VAC-050..VAC-052, VAC-056..VAC-058 | TS-050..TS-052, TS-056..TS-058 | Operator actions blocked |
| US-OPR-002 | VUC-013 | VAC-050 | TS-050 | Data source blocked |
| US-OPR-003 | VUC-013 | VAC-050, VAC-052 | TS-050, TS-052 | Operational visibility blocked |
| US-ADM-001 | VUC-014, VUC-015 | VAC-053..VAC-055, VAC-056..VAC-058 | TS-053..TS-055, TS-056..TS-058 | Admin actions blocked |
| US-ADM-002 | VUC-014 | VAC-053, VAC-054 | TS-053, TS-054 | Provisioning blocked |
| US-ADM-003 | VUC-014, VUC-016 | VAC-055, VAC-062 | TS-055, TS-062 | Audit/config blocked |
| US-SYS-001 | VUC-008 | VAC-028..VAC-031 | TS-028..TS-031 | Concurrency conditional |
| US-SYS-002 | VUC-012, VUC-018 | VAC-044..VAC-049, VAC-067..VAC-069 | TS-044..TS-049, TS-067..TS-069 | Reconciliation blocked |
| US-SYS-003 | VUC-007 | VAC-025..VAC-027 | TS-025..TS-027 | Events blocked |
| UF-001 | VUC-001 | VAC-001..VAC-004 | TS-001..TS-004 | Account access blocked |
| UF-002 | VUC-002 | VAC-005..VAC-008 | TS-005..TS-008 | Search detail blocked |
| UF-003 | VUC-003, VUC-004, VUC-008, VUC-011 | VAC-009..VAC-017, VAC-028..VAC-031, VAC-041..VAC-043 | TS-009..TS-017, TS-028..TS-031, TS-041..TS-043 | Booking detail conditional |
| UF-004 | VUC-005, VUC-012, VUC-018 | VAC-018..VAC-021, VAC-044..VAC-049, VAC-067..VAC-069 | TS-018..TS-021, TS-044..TS-049, TS-067..TS-069 | Timeout terminal rule missing |
| UF-005 | VUC-007 | VAC-025..VAC-027 | TS-025..TS-027 | Email detail blocked |
| UF-006 | VUC-010 | VAC-037 | TS-037 | Excluded |
| UF-007 | VUC-013, VUC-015 | VAC-050..VAC-052, VAC-056..VAC-058 | TS-050..TS-052, TS-056..TS-058 | Operator flow blocked |
| UF-008 | VUC-014, VUC-015, VUC-016 | VAC-053..VAC-055, VAC-056..VAC-062 | TS-053..TS-055, TS-056..TS-062 | Admin/audit blocked |

---

## 9. Contract and Decision Traceability

### 9.1 API contract groups

| API contract group | Use case(s) | Acceptance criteria | Test scenarios | Contract status |
|---|---|---|---|---|
| `/auth/*` | VUC-001, VUC-015 | VAC-001..VAC-004, VAC-056..VAC-059 | TS-001..TS-004, TS-056..TS-059 | Proposed; method/lifecycle details blocked by `REQ-004`, `REQ-014` |
| `/search/schedules`, `/schedules/{scheduleId}/availability` | VUC-002 | VAC-005..VAC-008 | TS-005..TS-008 | Proposed; fields blocked by `REQ-001` |
| `POST /bookings` | VUC-003, VUC-004, VUC-011 | VAC-009..VAC-017, VAC-041..VAC-043 | TS-009..TS-017, TS-041..TS-043 | Proposed; status-code conflict `VG-029` |
| `GET /bookings`, `GET /bookings/{bookingId}` | VUC-006, VUC-015 | VAC-022..VAC-024, VAC-058 | TS-022..TS-024, TS-058 | Proposed; no source story (`VG-027`) |
| `/payments/*` checkout and status | VUC-005, VUC-012, VUC-019 | VAC-018..VAC-021, VAC-044..VAC-049, VAC-070..VAC-071 | TS-018..TS-021, TS-044..TS-049, TS-070..TS-071 | Conditional on `REQ-003`, `REQ-012`, `API-OPEN-008` |
| `/webhooks/sslcommerz/ipn`, `/payments/sslcommerz/*` | VUC-018 | VAC-067..VAC-069 | TS-067..TS-069 | Blocked by `ADR-ARCH-005`, `REQ-003`, `API-OPEN-002..005` |
| `/holds/*` | VUC-017 | VAC-063..VAC-066 | TS-063..TS-066 | Future-only; must not be exposed in MVP |
| Future cancellation endpoints | VUC-010 | VAC-037, VAC-038 | TS-037, TS-038 | Future-only; conflicts with `MVP-002` if exposed |
| Catalog and admin endpoints | VUC-013, VUC-014, VUC-015 | VAC-050..VAC-059 | TS-050..TS-059 | Blocked by `REQ-006`, `REQ-007` |
| Email event endpoints | VUC-007 | VAC-025..VAC-027 | TS-025..TS-027 | Blocked by `REQ-011`, `REQ-017` |

### 9.2 Architecture decisions

| ADR ID | Status | Use case(s) | Acceptance criteria | Validation note |
|---|---|---|---|---|
| ADR-ARCH-001 | Accepted direction (revised) | All | All | Domain-aligned module boundaries; no runtime VAC |
| ADR-ARCH-002 | Accepted | VUC-004, VUC-008, VUC-016 | VAC-013..VAC-017, VAC-028..VAC-031, VAC-060 | MongoDB direction; implementation details remain open |
| ADR-ARCH-003 | Accepted in principle | VUC-004, VUC-008 | VAC-013..VAC-017, VAC-028..VAC-031 | Concurrency expectations conditional on inventory unit |
| ADR-ARCH-004 | Accepted direction | VUC-001, VUC-015, VUC-016 | VAC-003, VAC-056..VAC-062 | Separate Vercel deployments |
| ADR-ARCH-005 | Proposed | VUC-005, VUC-012, VUC-018 | VAC-018..VAC-021, VAC-044..VAC-049, VAC-067..VAC-069 | Payment strategy unresolved; requires update/approval |
| ADR-ARCH-006 | Proposed | VUC-007 | VAC-025..VAC-027 | Email included but provider/events unresolved |
| ADR-ARCH-007 | Accepted direction | VUC-001, VUC-013, VUC-014, VUC-015 | VAC-001..VAC-004, VAC-050..VAC-059 | Better Auth/server-side RBAC direction |
| ADR-ARCH-008 | Accepted for MVP | VUC-004, VUC-005 | VAC-013..VAC-021 | Immediate payment; failure/timeout detail unresolved |
| ADR-ARCH-009 | Deferred | VUC-017 | VAC-063..VAC-066 | Hold expiry future-only |
| ADR-ARCH-010 | Proposed implementation detail | VUC-016 | VAC-060, VAC-062 | Serverless DB connectivity not testable at validation stage |

---

## 10. Requested Special Scenario Coverage

| Requested scenario | Requirement / rule IDs | Use case | Acceptance criteria | Test scenarios | Readiness |
|---|---|---|---|---|---|
| Authorization checks | FR-A-003, FR-O-003, VAL-004, SEC-001, NFR-005 | VUC-013, VUC-014, VUC-015 | VAC-050..VAC-059 | TS-050..TS-059 | Conditional (`REQ-006`) |
| Ownership checks | API ownership rule, `VG-021` | VUC-006, VUC-015 | VAC-022..VAC-024, VAC-058 | TS-022..TS-024, TS-058 | Conditional/Ready; source story gap |
| Concurrent seat booking | FR-B-004, BR-CB-001..003, BR-AC-002, INV-001/002/008, NFR-003 | VUC-004, VUC-008 | VAC-013, VAC-015, VAC-017, VAC-028..VAC-031 | TS-013, TS-015, TS-017, TS-028..TS-031 | Conditional (`REQ-008`, `REQ-013`) |
| Overlapping journey segments | BR-RT-005..008, BR-JS-001..005, BR-AC-008, INV-007 | VUC-009 | VAC-032..VAC-036 | TS-032..TS-036 | Conflict — segment reuse unresolved (`VG-006`) |
| Expired holds | BR-HOLD-004, BR-AC-009, `API-OPEN-007`, `MVP-011` | VUC-017 | VAC-063..VAC-066 | TS-063..TS-066 | Future-only; scope conflict (`VG-018`) |
| Duplicate payments | FR-B-008, BR-PAY-006, BR-AC-006, INV-006, `REQ-013` | VUC-011, VUC-012, VUC-018 | VAC-041..VAC-044, VAC-068 | TS-041..TS-044, TS-068 | Conditional/blocked |
| Failed payments | FR-P-004, ERR-005, BR-BL-004, BR-PAY-004/005 | VUC-005, VUC-012 | VAC-019, VAC-020, VAC-044..VAC-049 | TS-019, TS-020, TS-044..TS-049 | Blocked (`REQ-012`) |
| Duplicate booking submissions | FR-B-008, BR-CB-004, INV-009 | VUC-011 | VAC-041..VAC-043 | TS-041..TS-043 | Conditional (`REQ-013`) |
| Server/data dependencies failure | ERR-007..009, INV-010 | VUC-016 | VAC-060..VAC-062 | TS-060..TS-062 | Conditional (`REQ-020`) |

---

## 11. Coverage Summary

| Metric | Result |
|---|---:|
| Validation use cases | 19 (`VUC-001..VUC-019`) |
| Acceptance criteria | 71 (`VAC-001..VAC-071`) |
| Test scenarios | 71 (`TS-001..TS-071`) |
| Use cases with at least one acceptance criterion | 19 / 19 |
| Criteria with matching one-to-one test scenario ID | 71 / 71 |
| MVP use cases or negative-scope checks with `Ready` criteria | VUC-004 partial, VUC-010, VUC-016 partial |
| Use cases blocked by unresolved decisions | VUC-001, VUC-005, VUC-007, VUC-013, VUC-014, VUC-018, VUC-019 |
| Use cases with conflicts | VUC-005, VUC-009, VUC-012, VUC-017 |
| Future-only use cases | VUC-017 |
| UI/UX-derived criteria | 0 — no UI/UX document exists (`VG-002`) |

### 11.1 Requirements with no independent runtime test

| Requirement ID(s) | Reason | Gap |
|---|---|---|
| MVP-007, MVP-008, NFR-007, NFR-008, ADR-ARCH-001, ADR-ARCH-004, ADR-ARCH-010 | Architecture/scope decisions verified by document review, not runtime behavior | Documentation-only |
| NFR-001, NFR-002, PERF-001 | No approved performance threshold | `VG-028` |
| NFR-011, REQ-019 | Browser, device, accessibility, and branding scope unresolved | `VG-002`, `VG-028` |
| BR-RT-004, BR-AC-010 | Boundary/documentation rule; safeguarded by `VA-001` and source labeling | Documentation-only |
| BR-CAN-003, BR-REF-003, BR-EDGE-007 | Future policy requires scope change; no railway policy invented | `VG-018`, `VG-019` |
| BR-EDGE-002 | Schedule-edit consistency unresolved | `VG-026` |
| SEC-003 | Secret management verified by repository/config review | Documentation-only |

### 11.2 Conflicts requiring reconciliation before test baseline approval

| Gap ID | Conflict |
|---|---|
| VG-008 | Mock payment in PRD/`P-003` vs SSLCommerz API direction and `ADR-ARCH-005` proposed status |
| VG-018 | `MVP-011` no holds vs hold endpoints, rules, and requested expired-hold scenarios |
| VG-019 | Cancellation/refund exclusions vs future API endpoints |
| VG-020 | Immediate-payment direction vs asynchronous SSLCommerz checkout/IPN |
| VG-024 | `schedules.capacity` vs `seatInventory.capacity` authority |
| VG-029 | API spec/OpenAPI status-code and validation-code inconsistencies |
| VG-030 | Stale PRD/SRS hold and payment assumptions versus confirmed decisions |
| VG-031 | ERD/database-design field-shape drift |
| VG-006 | Full-schedule consumption vs segment-aware reuse |

---

## 12. Validation Assumptions

These assumptions are for test setup only and do not create business or railway policy.

| ID | Assumption | Constraint |
|---|---|---|
| VA-001 | Fixtures use abstract IDs such as `STATION_A`, `SCHEDULE_A`, `STOP_1` | No official station, train, route, or timetable is asserted |
| VA-002 | Amount/currency are injected as `AMOUNT_A` and `CURRENCY_C` | No fare policy is invented |
| VA-003 | Future expired-hold fixtures set `expiresAt` directly to a past timestamp | No hold duration is assumed |
| VA-004 | Segment tests use abstract ordinals | No boarding/alighting policy is assumed |
| VA-005 | Payment callbacks use an approved sandbox/test double only after provider approval | No live credentials, card data, or real money is used |
| VA-006 | Draft API status codes are used only where the API spec and OpenAPI agree | Conflicting codes remain `VG-029` |
| VA-007 | Capacity 100 is confirmed; inventory unit is a fixture parameter until `REQ-008` is resolved | No granularity invented |

---

## 13. Unresolved Questions and Approval Gate

### 13.1 Existing unresolved IDs

`REQ-001`, `REQ-003`..`REQ-014`, `REQ-017`..`REQ-020`, `DB-OPEN-001`..`DB-OPEN-004`, `API-OPEN-001`..`API-OPEN-009`, `VAL-OPEN-001`..`VAL-OPEN-010`, and `VG-001`..`VG-036` remain unresolved.

### 13.2 Approval requested

Owner approval is requested for:

1. Controlled requirement baseline and document-status sign-off (`VG-001`, `VAL-OPEN-001`).
2. UI/UX and branding scope, or explicit deferral from MVP validation (`VG-002`, `REQ-019`, `NFR-011`, `VAL-OPEN-002`).
3. Search inputs, result fields, station source, inventory unit, and timezone rules (`VG-003`..`VG-005`, `VG-016`).
4. Segment reuse/full-schedule consumption and booking-time revalidation (`VG-006`, `VG-022`, `VAL-OPEN-005`).
5. Booking lifecycle, payment provider, failure/timeout/cancel rules, and paid-but-unbooked remedy (`VG-007`..`VG-009`, `VG-020`, `VAL-OPEN-008`).
6. Idempotency, retry bounds, conflict status, error taxonomy, and rate limiting (`VG-010`, `VG-023`, `VG-029`, `VG-032`, `VG-036`, `VAL-OPEN-006`).
7. Account lifecycle, role capabilities, protected-action list, ownership, audit behavior, and payload limits (`VG-011`..`VG-012`, `VG-017`, `VG-021`, `VG-033`..`VG-035`, `VAL-OPEN-003`, `VAL-OPEN-009`, `VAL-OPEN-010`).
8. Pricing, currency, booking fields, ticket/reference format, and physical-seat meaning (`VG-013`..`VG-014`, `VG-025`, `VAL-OPEN-007`).
9. Confirmation that holds, cancellation, and refunds remain future-only (`VG-018`, `VG-019`).
10. Reconciliation of PRD/SRS, API spec/OpenAPI, and ERD/database-design conflicts (`VG-029`..`VG-031`).

Until these decisions are recorded, this matrix is a validation baseline candidate, not an approved release test plan.
