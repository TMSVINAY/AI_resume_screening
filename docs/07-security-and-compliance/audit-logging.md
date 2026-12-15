# Audit Logging

**Document ID:** SEC-005

## 1. Goal

Record who did what and when for security and accountability. Audit records
are append-only and contain no resume text or contact details.

## 2. Audited Actions

| Action key | Trigger | Entity | Metadata (non-PII) |
|---|---|---|---|
| `auth.login.success` | Login success | user | `{ }` |
| `auth.login.failed` | Wrong password or unknown email | user (nullable) | `{ "reason": "bad_credentials" }` |
| `auth.login.locked` | Account locked | user | `{ "minutes": 15 }` |
| `auth.logout` | Logout | user | |
| `auth.password.changed` | Own password change | user | |
| `user.created` | Admin creates user | user | `{ "role": "recruiter" }` |
| `user.updated` | Role/name/status change | user | `{ "fields": ["role"], "old_role": "viewer", "new_role": "recruiter" }` |
| `user.deactivated` | Status inactive | user | |
| `user.reset_requested` | Admin reset | user | |
| `authz.denied` | 403/404 scope denial | entity | `{ "path": "/api/v1/jobs/…" }` |
| `job.created` | Job create | job | `{ "title_hash": null, "status": "draft" }` — title not PII; store `job_id` only |
| `job.updated` | Job edit | job | `{ "fields": [...] }` |
| `job.status_changed` | Status transition | job | `{ "old": "draft", "new": "active" }` |
| `job.archived` / `job.deleted` | Delete/archive | job | |
| `job.scoring_updated` | New config version | job | `{ "version": 3, "weights": {...} }` |
| `resume.uploaded` | Upload accepted | resume | `{ "batch_id": "...", "job_id": "..." }` |
| `resume.viewed` | Preview or file URL issued | resume | `{ "job_id": "..." }` |
| `resume.downloaded` | File stream download | resume | |
| `resume.deleted` | Delete | resume | |
| `resume.retry` | Retry processed | resume | `{ "attempt": 2 }` |
| `processing.completed` | Pipeline completes | resume | `{ "duration_ms": 4200, "quality": 0.86 }` |
| `processing.failed` | Terminal failure | resume | `{ "error_code": "low_text" }` |
| `match.created` | Match persisted | match | `{ "score": 82.5, "matcher_version": "m1.0" }` |
| `match.rematched` | Re-match | session | `{ "count": 20 }` |
| `review.changed` | Shortlist status change | match | `{ "old": "unreviewed", "new": "shortlisted" }` |
| `note.created` / `note.updated` / `note.deleted` | Notes | note | `{ "job_id": "...", "private": true }` |
| `candidate.edited` | Manual field edit | candidate | `{ "fields": ["phone"] }` (no values) |
| `candidate.deleted` | Data deletion | candidate | |
| `report.exported` | CSV export | report | `{ "report": "job", "rows": 49, "filters": {...} }` |
| `settings.updated` | Settings change | setting | `{ "keys": ["retention_days"] }` |
| `skill.created` / `skill.updated` | Taxonomy admin | skill | |
| `retention.cleanup_ran` | Scheduled cleanup | system | `{ "resumes_deleted": 12, "candidates_deleted": 10 }` |
| `summary.reported` | Recruiter flags summary | match | `{ "reason": "inaccurate" }` |

## 3. Record Shape

`audit_logs`: `id`, `actor_id` (nullable for system), `actor_type` (`user` |
`system`), `action`, `entity_type`, `entity_id`, `metadata` (jsonb), `ip_address`,
`created_at`.

## 4. Rules

- Written in the same transaction as the change where possible; for file
  downloads and views write before streaming.
- Append-only: no update or delete endpoint. DB role used by the app should
  not have DELETE on `audit_logs` (retention purge runs as a separate
  privileged task if needed).
- Never store resume text, email, phone or names in metadata.
- Viewer access of reports is not logged (read-only, no personal data);
  candidate/job views by users are logged only for sensitive actions listed.
- Failed audit write must not silently pass sensitive operations (resume
  view/download and review changes fail if audit insert fails).

## 5. Audit Viewer (Admin)

`GET /audit-logs` with filters: actor, action, entity type, entity id, date
range, pagination. CSV export of audit log (Admin) — same formula protection.

## 6. Tests

- Each action writes a row with expected fields.
- No PII in metadata (test with a sample flow).
- Audit row survives user deactivation (actor_id remains; users are not hard
  deleted).
- CSV export logs `report.exported`.
