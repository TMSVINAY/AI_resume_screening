# Authentication API

**Document ID:** API-001

## Endpoints

| Method | Path | Purpose | Auth |
|---|---|---|---|
| POST | `/api/v1/auth/login` | Log in | Public |
| POST | `/api/v1/auth/logout` | Log out and revoke session | Auth |
| GET | `/api/v1/auth/me` | Current user profile and permissions | Auth |
| POST | `/api/v1/auth/change-password` | Change own password | Auth |
| GET | `/api/v1/users` | List users | Admin |
| POST | `/api/v1/users` | Create user | Admin |
| GET | `/api/v1/users/{id}` | Get user | Admin |
| PATCH | `/api/v1/users/{id}` | Update user (name, role, status) | Admin |
| POST | `/api/v1/users/{id}/reset-password` | Force password reset | Admin |

---

### POST `/auth/login`

Request:
```json
{ "email": "recruiter@example.org", "password": "correct horse battery" }
```

Validation: valid email format; password 1–200 chars.

Response 200:
```json
{
  "data": {
    "user": { "id": "…", "email": "…", "full_name": "…", "role": "recruiter" },
    "csrf_token": "…"
  }
}
```
Sets `session_id` (HttpOnly) and `csrf_token` (readable by JS) cookies.

Errors: 401 `UNAUTHENTICATED` ("Invalid email or password" — same message for
unknown email and wrong password), 423 not used — use 401 with
`details[0].issue = "Account locked. Try again later."` and 429 on rate limit.
After 5 failures within 15 minutes, login is locked 15 minutes (FR-AUTH-05).

### POST `/auth/logout`

No body. Response 204. Revokes session in Redis. Requires CSRF header.

### GET `/auth/me`

Response 200:
```json
{
  "data": {
    "id": "…", "email": "…", "full_name": "…", "role": "recruiter",
    "permissions": ["job.read", "resume.upload", "candidate.review"],
    "must_change_password": false
  }
}
```

### POST `/auth/change-password`

Request: `{ "current_password": "…", "new_password": "…" }`  
Validation: current password correct; new password policy (≥ 10 chars, not in
blocklist, not same as current). Response 200 `{ "data": { "status": "ok" } }`.
Revokes all other sessions.

### GET `/users`

Query: `page`, `page_size`, `role`, `status`, `search` (name/email).  
Permission: Admin. Response list of users without password fields.

### POST `/users`

Request:
```json
{ "email": "new@example.org", "full_name": "New Recruiter", "role": "recruiter" }
```
Validation: email unique; role must exist; name 1–120.  
Response 201: user object plus `"invite_token"` (one-time, valid 72 h) shown
once to the admin. If SMTP is not configured, the admin shares the invite link
manually. Admin never sees or sets the user's password directly.
Errors: 409 `CONFLICT` email exists.

### PATCH `/users/{id}`

Request fields (any subset): `full_name`, `role`, `status` (`active`/`inactive`).
Deactivating revokes all sessions for that user immediately. Cannot deactivate
your own last-admin account (409). Response 200 user object.

### POST `/users/{id}/reset-password`

Creates a one-time reset token (30 min) and returns it once in the response
(shown to admin). Revokes active sessions. Response 200
`{ "data": { "reset_token": "…", "expires_at": "…" } }`.

### POST `/auth/reset-password` (token flow)

Request: `{ "reset_token": "…", "new_password": "…" }`. Public (rate limited).
Response 200. Token is single use.

## Session Rules

- Idle timeout 8 h, absolute 24 h.
- Password change, logout, deactivation and admin reset revoke sessions.
- 401 responses include `error.code = "UNAUTHENTICATED"`; the UI redirects to
  login.

## Audit Events

`auth.login.success`, `auth.login.failed`, `auth.logout`, `auth.password.changed`,
`user.created`, `user.updated`, `user.deactivated`, `user.reset_requested`.
