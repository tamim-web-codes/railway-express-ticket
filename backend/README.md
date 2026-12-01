# Backend Application

- **Status**: Documentation placeholder only. No application code, dependencies, or build tooling exists yet.
- **Deployment boundary**: Independently deployable server/API target on Vercel, per `ADR-ARCH-001` and `ADR-ARCH-004`. The server remains internally modular.
- **Ownership**: HTTP API, authentication/RBAC, domain invariants, MongoDB access, booking/payment consistency, email adapter, and audit events.
- **Trust boundary**: Validate input, enforce ownership/roles, derive amounts, verify provider callbacks, and redact errors server-side.
- **Configuration anticipated**: MongoDB connection, Better Auth settings, trusted origins/cookie domain, payment provider settings, and email provider settings. Names only; no values or secrets may be committed.
- **Blocking decisions**: `REQ-003`, `REQ-008`, `REQ-012`, `REQ-013`, `REQ-017`, `ADR-ARCH-005`, `ADR-ARCH-006`, `ADR-ARCH-010`, and cross-origin cookie/CORS strategy.
- **Start condition**: Stage 4 scaffold approval and resolution of implementation-blocking decisions.
- **Verification**: No commands are available yet; do not invent `dev`, `build`, `test`, `lint`, or `typecheck` scripts.
