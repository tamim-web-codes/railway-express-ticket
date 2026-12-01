# Frontend Application

- **Status**: Documentation placeholder only. No application code, dependencies, or build tooling exists yet.
- **Deployment boundary**: Independently deployable client target on Vercel, per `ADR-ARCH-001` and `ADR-ARCH-004`.
- **Ownership**: UI routes, components, client-side state, and client-side validation. It consumes the documented HTTP API only.
- **Must not**: import backend code, store secrets, or enforce trusted authorization/business rules.
- **Configuration anticipated**: client API base URL and public config names only; values and secrets are TBD and must not be committed.
- **Blocking decisions**: `VG-002`, `REQ-001`, `REQ-006`, `REQ-019`, `REQ-020`, `VAL-OPEN-002`.
- **Start condition**: Stage 4 scaffold approval plus an approved UI/UX baseline or explicit owner deferral.
- **Verification**: No commands are available yet; do not invent `dev`, `build`, `test`, `lint`, or `typecheck` scripts.
