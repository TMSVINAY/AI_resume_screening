# Privacy and Retention

**Document ID:** SEC-003

## 1. Purpose

Define how long candidate data is kept, how it is deleted, and what rights the
organisation needs to support. This is a design baseline, not legal advice.
The organisation that operates the system decides its legal basis and policy
under applicable law.

## 2. Retention Defaults

| Data | Default retention | Basis | Configurable |
|---|---|---|---|
| Resume file | 180 days after `last_activity_at` | `system_settings.retention_days` | Yes (1–3650) |
| Raw resume text | With resume | Same | Same |
| Candidate profile and derived data | With last active resume; deleted when no active resume and past retention | — | Same |
| Match results and breakdowns | With candidate/job record; kept for reporting while job exists | — | No |
| Recruiter notes | With candidate | — | No |
| Audit logs | 365 days | Security review need | Yes (future; default 365) |
| Upload batches | With related resumes; metadata kept 12 months | Reporting | No |

`last_activity_at` updates when: resume uploaded, candidate edited, reviewed,
note added, re-match.

## 3. Retention Cleanup Job

Scheduled daily at 02:00 UTC (Celery beat) and also runnable by Admin
("Run retention cleanup now").

Steps:
1. Select resumes where `deleted_at IS NOT NULL` OR `retention_expires_at < now()`, in batches of 500.
2. Delete object from storage. Record failure and retry on the next run. Do not delete the DB row if the file delete fails.
3. Delete resume row (cascades extraction, processing jobs).
4. For candidates with no remaining active resumes: soft delete, then hard
   delete candidate and children (skills, experience, education, etc.),
   including notes and matches.
5. Keep audit log entries; write one summary audit entry with counts
   (`retention.cleanup_ran`, metadata: counts only).
6. Return summary `{resumes_deleted, candidates_deleted, files_failed}`.

Idempotent: rerunning is safe.

## 4. Manual Deletion

- Recruiter/HR/Admin can delete a resume (FR-RES-09): soft delete immediately,
  file hard delete queued. Candidate hard delete follows the same rule as
  above (when no active resumes remain).
- Admin can delete a candidate record ("Delete candidate data" action in
  candidate profile, Admin only, confirmation) — runs the same cleanup logic.

## 5. Data Subject Requests (Support Model)

The system must let the organisation answer a request to access or delete a
person's data:

| Request | How supported in release 1 |
|---|---|
| Access / copy of data | Admin can view the candidate profile; CSV of candidate profile fields is a manual export by Admin (Phase 7: add "Export candidate data" CSV) |
| Deletion | Admin deletes candidate data (candidate profile action) |
| Correction | Recruiter/HR/Admin edit candidate fields |
| Restriction / objection | Process outside the system: archive the job and delete candidate data |

These are operational procedures. The product does **not** claim automated
compliance with any privacy law.

## 6. Privacy by Design Checklist (per phase)

- Collect only needed fields.
- Purpose limitation: data used only for screening in this system.
- Access control with audit trail.
- Retention with automatic deletion.
- No PII in logs.
- Third-party transfer only if LLM enabled, with masking and notice.
- Privacy notice to candidates is the operating organisation's responsibility.

## 7. Tests

- Retention job deletes files and DB rows, creates audit entry, is idempotent.
- Retention job respects configured days.
- Manual resume delete removes file and updates session ranking.
- Hard delete of candidate removes children rows (no orphans).
- Audit log contains no PII after cleanup.

## 8. Open Items

- Retention default 180 days and audit 365 days need product-owner
  confirmation (OQ-04).
- Whether the organisation needs a per-job retention override (for example
  shorter for GDPR-sensitive roles) is open (OQ-07).
