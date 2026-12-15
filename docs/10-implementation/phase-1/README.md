# Phase 1 — Project Foundation and Authentication

**Phase ID:** P1  
**Depends on:** nothing (start here)  
**Governing docs:** PRD, FR-AUTH, FR-DASH (shell), NFR-SEC, SEC-001, ARC-001/002, DB-003 (§1–4, 26–27), API-000/001, UX-NAV, screens 01/02/13/14 (profile, security)

## 1. Business Objective

Give the organisation a secure, role-based workspace skeleton. Users can log
in, admins can manage users and roles, and the team has a working development,
CI and database foundation for all later phases.

## 2. Functional Scope

- Login, logout, session expiry, failed-login lockout, password policy.
- Four seeded roles: `admin`, `hr_manager`, `recruiter`, `viewer`, with the
  permission matrix in `docs/07-security-and-compliance/authentication-and-authorization.md`.
- Admin user management: list, create (invite token), edit (name, role,
  status), deactivate/reactivate, reset password.
- Own profile view, change password, reset password with token.
- App shell: top bar, side navigation (role-aware), 403/404 pages, session
  expiry redirect.
- Dashboard **shell**: page with KPI placeholders showing zeros from
  `/dashboard/summary`; real widgets come in Phase 6.
- CSRF protection, request IDs, standard error envelope.
- Audit logging for auth/user events and the audit write service (no viewer UI
  yet; Phase 7 adds the audit viewer).
- `/health` and `/health/ready` endpoints.

## 3. Technical Scope

- Repository layout: `backend/` (FastAPI app, `app/` modules `auth`, `users`,
  `audit`, `core`, `db`), `frontend/` (Next.js app with `app/`, `components`,
  `lib`), `docker-compose.yml` for postgres, redis, minio, `web`, `api`,
  worker placeholder, `.env.example`.
- Python: FastAPI, Pydantic Settings, SQLAlchemy 2.0, Alembic, Redis client,
  argon2-cffi, pytest, ruff, mypy.
- Frontend: Next.js App Router, TypeScript strict, Tailwind CSS, Radix UI,
  ESLint, Prettier, Vitest.
- CI: lint, type check, unit + API tests, frontend tests, builds on every PR.
- Seed command: roles, permissions, role_permissions, `system_settings`
  defaults, one bootstrap admin (password from env or generated once and
  printed by the seed command only).

## 4. Dependencies

None. Requires OQ-11 (SMTP vs manual token) only for the invite delivery
method; default is manual token display.

## 5. Backend Requirements

1. Settings via env vars (`docs/09-deployment/configuration-management.md`),
   validated at startup; fail fast on missing required vars.
2. Session store in Redis: opaque 256-bit ID; idle 8 h / absolute 24 h; CSRF
   token per session; cookie flags per SEC-001.
3. Auth endpoints per `authentication-api.md`: login, logout, me,
   change-password, reset-password.
4. User endpoints: list, create, get, patch, reset-password. Invite/reset
   tokens: random 32 bytes, stored as SHA-256 hash in Redis with TTL (72 h /
   30 min), single use.
5. Authorization dependency: `require_permission(key)` + `require_scope(record)`.
   Every non-public route uses it; deny by default.
6. Structured JSON logging with request ID middleware; error handler producing
   the standard envelope with `error.code`, `message`, `details`, `request_id`.
7. Audit service: `write_audit(action, entity_type, entity_id, metadata)` and
   the Phase 1 actions (`auth.*`, `user.*`, `authz.denied`).
8. `/health`, `/health/ready` (DB, Redis; storage check included if configured).
9. `/api/v1/dashboard/summary` returning zeros (counts wired in Phase 6).
10. Security headers middleware; CORS restricted to `CORS_ORIGINS`.
11. Rate limit on login (10/min/IP) and on reset endpoints.
12. Password policy + common-password blocklist check.

## 6. Frontend Requirements

1. Login page (screen 01) with all states.
2. App shell per `navigation-structure.md`: side nav items filtered by role,
   top bar with user menu, mobile drawer, breadcrumbs.
3. Access-denied (403) and not-found (404) pages; 401 handling redirect to
   `/login?next=`.
4. User management screen (screen 13) with add/edit/reset/deactivate modals.
5. Settings screen tabs Profile and Security (screen 14; System/Integrations
   tabs hidden until Phase 7).
6. Dashboard shell page (screen 02, placeholder widgets) and change-password.
7. Shared UI primitives: Button, Input, Select, Modal, Toast, Table basics,
   Badge, EmptyState.
8. No business logic beyond display; all data from API.

## 7. Database Requirements

- Base Alembic setup and migration 1 creating: `roles`, `permissions`,
  `role_permissions`, `users`, `audit_logs`, `system_settings`, plus indexes in
  `indexing-and-performance.md` for these tables.
- Seed: four roles; permission keys; role_permissions matrix; settings
  `retention_days=180`, `default_scoring_weights` (45/20/10/10/10/5),
  `max_upload_mb=10`.
- Unique lower(email) index; check constraints for status and role name.

## 8. API Requirements

Implement and test every endpoint in `docs/04-api/authentication-api.md` plus
`/health`, `/health/ready`, `/dashboard/summary`. OpenAPI schema exported and
snapshot-tested. Response envelopes per `api-overview.md`.

## 9. Security Requirements

- SEC-001 complete (sessions, CSRF, lockout, permission and scope matrix).
- Password hashing argon2id with parameters in NFR-SEC-04.
- Security headers per NFR-SEC-08.
- No secrets in repo; `.env.example` with placeholders.
- Security tests SEC-T1-01..18 (storage items excepted) pass.
- Audit log append-only at application level (no update/delete endpoint).

## 10. Testing Requirements

- Unit: password policy, lockout counter, token hashing/expiry, permission
  checks.
- API: login/logout/me/reset/change-password, users CRUD, role matrix for
  Admin vs others, scope stubs (no jobs yet), CSRF, 401/403/404/422 cases.
- Frontend unit: login form validation, role-based nav rendering.
- E2E: login → dashboard → user management → logout; deactivated user cannot
  log in.
- CI green; `docker compose up` starts API, web, postgres, redis, minio.

## 11. Deliverables

- Backend service with auth, users, audit, core modules + tests.
- Frontend app with login, shell, user management, settings (profile/security),
  dashboard shell, 403/404 pages.
- `docker-compose.yml`, `.env.example`, `Makefile` or task scripts, CI config.
- Migration 1 and seed command.
- Short `docs/10-implementation/phase-1/implementation-notes.md` (created by
  the implementing team) with setup steps, test results and known gaps.

## 12. Out of Scope

- Jobs, uploads, candidates, matching, reviews, reports (Phases 2–6).
- Audit viewer UI, system settings tab, retention job (Phase 7).
- Email sending (SMTP) unless OQ-11 is resolved to use it.
- MFA, SSO (future).
- Real candidate data.

## 13. Acceptance Criteria

- [ ] Login with seeded admin works; invalid credentials show generic error.
- [ ] 5 failed logins lock the account for 15 minutes.
- [ ] Logout revokes the session; old cookie returns 401.
- [ ] Session expires after 8 h idle.
- [ ] Admin can create a user with a one-time invite token; user sets password
      with the token and logs in.
- [ ] Admin can deactivate a user; that user's active session fails immediately.
- [ ] Admin cannot deactivate or demote the last active admin.
- [ ] Role matrix enforced on server: recruiter/viewer get 403 on `/users`.
- [ ] Every mutation requires CSRF token; missing → 403.
- [ ] Password storage verified as argon2id; policy enforced.
- [ ] Security headers present in responses.
- [ ] `/health` 200 and `/health/ready` reports DB and Redis; returns 503 if
      Redis stops.
- [ ] Audit rows exist for login success/failure, logout, password change,
      user create/update/deactivate, authorization denial.
- [ ] CI passes all checks; apps build; compose stack starts.
- [ ] Login, shell, user management, settings screens render all states.

## 14. Definition of Done

All section 13 items checked; tests pass in CI; security checklist SEC-T1
passed; no PII in logs; no secrets in repo; API schema snapshot committed;
phase completion notes written with test results and known gaps.

## 15. Completion Notes (fill on completion)

```text
Status: done | partial | blocked
Tests: <command> — N passed, M failed
Security checklist: <pass/fail per item>
Known gaps:
Decisions made:
```
