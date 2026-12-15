# Resume Data Protection

**Document ID:** SEC-002

## 1. Data Classification

Resume content contains personal data. Treat resumes and extracted candidate
data as **confidential — personal data** (highest handling class in this
project).

| Data | Class | Where |
|---|---|---|
| Resume file (PDF/DOCX) | Confidential | Object storage, private bucket |
| Raw resume text | Confidential | `resume_extractions.raw_text` |
| Name, email, phone, location, links | Personal | `candidates` |
| Skills, experience, education, certifications, projects | Personal (career data) | `candidate_*` tables |
| Match scores and breakdowns | Internal (linked to personal data) | `candidate_job_matches`, `match_score_breakdowns` |
| Recruiter notes | Confidential | `candidate_notes` |
| Audit logs | Internal | `audit_logs` (no resume text, no contact details) |
| Application logs | Internal | No personal data |

## 2. Storage Protection

- Object storage: private bucket, block public access, random object keys,
  encryption at rest (SSE or encrypted volume). No original filename in the
  path.
- Database: encryption at rest at the volume/disk level (deployment
  responsibility). TDE/pgcrypto is optional, not required.
- Backups: encrypted, access limited to operators, same retention as data.
- Transport: TLS 1.2+ for all traffic, including internal connections where the
  platform supports it.

## 3. Access Control

- Every resume access requires: valid session → permission `resume.view` →
  record scope.
- File downloads are logged (`resume.downloaded`), previews logged
  (`resume.viewed`) with actor, resume ID, timestamp, IP.
- Signed URLs: valid ≤ 5 minutes, generated only after authorisation; URL
  includes a random token; logs record issuance.
- No public links. No email attachments of resumes in release 1.
- No candidate photos are extracted or displayed.

## 4. Minimisation

- Extract only fields listed in FR-PARSE-03..08.
- Do not store full header blocks separately; `raw_text` is required for
  evidence and is deleted with the resume.
- `audit_logs.metadata` must not contain email, phone, name or resume text.
- LLM calls: only structured facts and masked text; name excluded from summary
  input.

## 5. Masking in Logs

Application logs record IDs, counts, durations, status and error codes.
Forbidden in logs: filename (may contain a name — log `resume_id` instead),
email, phone, raw text, snippets, score breakdown content.

Error tracking (if added): scrub request bodies and file content.

## 6. Retention and Deletion

See `privacy-and-retention.md`. Key points:

- Soft delete hides data; hard delete removes file and personal data.
- Manual delete by Recruiter/HR/Admin per FR-RES-09.
- Scheduled cleanup daily (retention setting, default 180 days).
- Deletion is logged without personal data.

## 7. Data Export

- CSV exports contain candidate names and emails because the recruiter needs
  them. Export requires `report.export`, respects scope, and is logged
  (`report.exported`) with row count and filters.
- CSV formula-injection protection applied.

## 8. Incidents

If a resume data exposure is suspected: revoke sessions, rotate storage
credentials, review `audit_logs` for `resume.viewed`/`downloaded`, preserve
logs, notify the product owner. (Process detail is operational and outside
this document; the audit trail must support it.)

## 9. Tests

- Unauthorised user cannot fetch resume file or signed URL (403/404).
- Signed URL expires after 5 minutes.
- Deleted resume returns 404 and file removed from storage.
- Logs contain no PII (grep test in CI for sample log output).
- CSV export blocked for Viewer and out-of-scope jobs.
