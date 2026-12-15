# Authentication and Authorization

**Document ID:** SEC-001

## 1. Authentication

| Item | Rule |
|---|---|
| Method | Email + password with server-side session |
| Cookie | `session_id`, opaque 256-bit random, `HttpOnly; Secure (prod); SameSite=Lax; Path=/` |
| Storage | Redis key `sess:{id}` → `{user_id, role, created_at, last_seen_at, csrf_token}` |
| Expiry | Idle 8 h, absolute 24 h; `last_seen_at` updated at most once per minute |
| Logout | Delete Redis key, clear cookie |
| Password hash | argon2id (memory ≥ 64 MB, iterations ≥ 3, parallelism 4) |
| Password policy | ≥ 10 chars; not in blocklist of common passwords; no forced composition rule |
| Lockout | 5 failed attempts per email in 15 min → locked 15 min (counter in Redis and `users.locked_until`) |
| Login errors | Same message for wrong password and unknown email |
| Password change | Requires current password; revokes all sessions except current (or all — see FR-AUTH-12/06: revoke all others) |
| Reset flow | One-time token, 30 min, single use, stored hashed in Redis |
| Invite flow | Admin creates user → one-time invite token (72 h); user sets password via reset page |
| MFA | Out of scope for release 1; noted as a future enhancement |

## 2. CSRF

- `csrf_token` cookie (readable by JS) + header `X-CSRF-Token` on every
  `POST`/`PUT`/`PATCH`/`DELETE`.
- Server compares header with session's CSRF token using constant-time compare.
- Missing or wrong token → 403 `FORBIDDEN` with code `CSRF_FAILED`.
- `GET` requests never change state.

## 3. Authorization Model

Server-side checks on every request: (1) session valid → user; (2) role has
permission; (3) record is within user scope. UI hiding is not authorization.

### Permission Keys

`user.manage`, `audit.view`, `job.read`, `job.create`, `job.update`,
`job.delete`, `job.status`, `job.scoring.update`, `resume.upload`,
`resume.view`, `resume.delete`, `resume.retry`, `candidate.read`,
`candidate.edit`, `candidate.review`, `note.create`, `note.edit`,
`note.delete`, `report.view`, `report.export`, `report.activity`,
`settings.view`, `settings.update`, `skill.manage`, `dashboard.view`.

### Role → Permission Matrix

| Permission | Admin | HR Manager | Recruiter | Viewer |
|---|---|---|---|---|
| user.manage | ✓ | | | |
| audit.view | ✓ | | | |
| job.read | ✓ | ✓ | ✓ scope | ✓ |
| job.create | ✓ | ✓ | | |
| job.update | ✓ | ✓ | | |
| job.delete | ✓ | ✓ (archive) | | |
| job.status | ✓ | ✓ | | |
| job.scoring.update | ✓ | ✓ | | |
| resume.upload | ✓ | ✓ | ✓ scope | |
| resume.view | ✓ | ✓ | ✓ scope | |
| resume.delete | ✓ | ✓ | ✓ scope | |
| resume.retry | ✓ | ✓ | ✓ scope | |
| candidate.read | ✓ | ✓ | ✓ scope | |
| candidate.edit | ✓ | ✓ | ✓ scope | |
| candidate.review | ✓ | ✓ | ✓ scope | |
| note.create | ✓ | ✓ | ✓ scope | |
| note.edit | ✓ | ✓ | own | |
| note.delete | ✓ | ✓ (any) | own | |
| report.view | ✓ | ✓ | ✓ scope | ✓ |
| report.export | ✓ | ✓ | ✓ scope | |
| report.activity | ✓ | ✓ | | |
| settings.view | ✓ | ✓ | | |
| settings.update | ✓ | | | |
| skill.manage | ✓ | | | |
| dashboard.view | ✓ | ✓ | ✓ | ✓ |

### Scope Rules

| Record | Scope for Recruiter |
|---|---|
| Job | `owner_id = user.id` OR exists session with `created_by = user.id` |
| Resume / candidate / match | within a job in scope |
| Notes | private notes: author only; shared notes: job scope |
| Reports | jobs in scope |
| Users/audit/settings/taxonomy | not accessible |

Admin and HR Manager: all records. Viewer: all jobs and reports, read-only, no
resume file, no candidate profile.

### Not Found vs Forbidden

- Resource exists but is outside scope → 404 `NOT_FOUND` (does not reveal
  existence).
- Role lacks the permission for an endpoint → 403 `FORBIDDEN`.
- Direct access to a forbidden route → 403 page.

## 4. Session Revocation Events

Logout; password change; admin reset; user deactivated; user role changed
(sessions refreshed to new role on next request, or revoked — choose: role
change revokes all sessions of that user).

## 5. Audit Events

`auth.login.success`, `auth.login.failed`, `auth.login.locked`, `auth.logout`,
`auth.password.changed`, `user.created`, `user.updated`, `user.deactivated`,
`user.reset_requested`, `authz.denied`.

## 6. Tests

- Each role against each endpoint: allowed and forbidden cases.
- Scope: recruiter cannot read another recruiter's job, resume, candidate, note.
- Deactivation revokes access immediately.
- CSRF missing → 403.
- Lockout after 5 failures.
- Session expiry (idle and absolute).
- Password change revokes other sessions.
