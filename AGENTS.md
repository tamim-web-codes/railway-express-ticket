# AGENTS.md — Bangladesh Railway Ticket Booking System

Last verified: 2026-12-01. Re-check before relying on the current-state claims below.

## Repo state

- Documentation-only repository: root has `AGENTS.md`, `ROADMAP.md`, and `docs/`; there is no package manifest, lockfile, source tree, test runner, formatter, linter, build config, CI, or repo-local OpenCode config.
- No other instruction files exist (`CLAUDE.md`, `.cursorrules`, `.cursor/`, `copilot-instructions.md`, `.opencode/`).
- Global OpenCode config only sets `shell: powershell`; do not assume project-specific agents, commands, skills, or plugins.
- `docs/README.md` is the documentation index; `ROADMAP.md` is the stage-gate authority.
- `ROADMAP.md` lists planned `docs/requirements/MVP_SCOPE.md` and `DOMAIN_MODEL.md`; neither exists yet.
- No UI/UX specification exists (`VG-002`); treat frontend details as provisional until approved or explicitly deferred.

## Read order

1. `AGENTS.md`, `ROADMAP.md`, `docs/README.md`.
2. `docs/requirements/OPEN_QUESTIONS.md` — status and IDs for `MVP-*`, `REQ-*`, `DB-OPEN-*`, `API-OPEN-*`, `VAL-OPEN-*`, `PLAN-OPEN-*`.
3. `docs/04-architecture/ARCHITECTURE-DECISIONS.md` — accepted vs proposed ADR status.
4. `docs/10-validation/ACCEPTANCE-CRITERIA.md` and `REQUIREMENT-TRACEABILITY.md` — candidate baselines only.
5. `docs/11-planning/` — epics, backlog, tasks, sprints, and milestones; drafts only.

When code/config appears, prefer manifests, scripts, CI, and entrypoints over prose. If docs conflict with executable sources, trust the executable source and update docs or this file only after verification.

## Confirmed MVP intent

- Search, book, accounts, payments; roles Passenger, Operator, Admin.
- Max 100 seats per approved inventory unit; no seat class; no per-person ticket limit.
- No cancellation, refund, waitlist, or hold/expiry in MVP.
- Email integration is in scope; exact events and provider are unknown.
- Accepted directions: MongoDB Atlas, separate client/server Vercel deployment, Better Auth with server-side RBAC, shadcn/ui, direct availability-based purchase with immediate payment.
- Exact server runtime, CORS/cookie strategy, DB pooling, payment provider, booking lifecycle states, and idempotency mechanics are not approved.
- Anything not confirmed above remains unknown until recorded as `Confirmed` in `docs/requirements/OPEN_QUESTIONS.md`.

## Hard gates

- Explicit owner approval is required before stage transitions, major technical decisions, scope changes, scaffolding/code, package installs, external integrations, or destructive operations.
- Stage 4 “Project Scaffold & Tooling” is `Not Started`; do not scaffold or install packages without approval.
- No controlled approved requirement/test baseline exists (`VG-001`, `VAL-OPEN-001`); validation artifacts are not release-approved.
- Planning artifacts are candidate baselines until `PLAN-OPEN-002` is resolved.
- Do not implement SSLCommerz until `REQ-003`, `REQ-012`, and `ADR-ARCH-005` are updated and approved; `risk_level = 1` must never auto-confirm.
- Do not implement holds, cancellation, refund, waitlist, physical seat assignment, or segment-aware claims; all are future-only pending scope decisions.

## Working rules

- Record unknowns in `docs/requirements/OPEN_QUESTIONS.md` instead of guessing; include decision ID and date when a decision changes.
- Major decisions require an ADR in `docs/04-architecture/ARCHITECTURE-DECISIONS.md` or `docs/decisions/` before implementation.
- Booking/payment changes must preserve: availability never negative, booked seats never exceed capacity, critical transitions atomic, no duplicate booking/payment effects, and no confirmed booking without an approved successful payment outcome.
- Enforce authorization, ownership, roles, amounts, and payment-callback trust server-side; never trust client-supplied privileged fields.
- Critical planning blockers: `TASK-034`, `TASK-045`, `TASK-049`, `TASK-055`, `TASK-062`, `TASK-072`, `TASK-085`.
- Keep secrets out of source and config; use environment substitution when integrations are approved.
- Keep status labels explicit: `Confirmed`, `Proposed`, `Unknown`, `Deferred`, `Draft`, `Superseded`.

## Commands

- None are currently executable; no root manifest, scripts, lockfile, test runner, formatter, linter, or CI config exists.
- Do not claim `npm`, `pnpm`, `bun`, `test`, `lint`, or `typecheck` commands until a manifest/script is added and verified.
