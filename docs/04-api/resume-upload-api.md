# Resume Upload and Processing API

**Document ID:** API-003

| Method | Path | Purpose | Auth |
|---|---|---|---|
| POST | `/api/v1/jobs/{job_id}/screening-sessions` | Create screening session | HR, Admin, Rec (job scope) |
| POST | `/api/v1/screening-sessions/{session_id}/resumes` | Bulk upload resumes | HR, Admin, Rec (job scope) |
| GET | `/api/v1/screening-sessions/{session_id}/resumes` | List resumes with status | Auth + scope |
| GET | `/api/v1/upload-batches` | Upload history | Auth + scope |
| GET | `/api/v1/resumes/{id}` | Resume metadata + extraction summary | Auth + scope |
| GET | `/api/v1/resumes/{id}/file` | Stream file (authorised) | Auth + scope |
| GET | `/api/v1/resumes/{id}/file-url` | Signed URL (≤ 5 min) for preview | Auth + scope |
| DELETE | `/api/v1/resumes/{id}` | Delete resume (soft) | HR, Admin, Rec (owner/scope) |
| POST | `/api/v1/resumes/{id}/retry` | Retry processing | HR, Admin, Rec (scope) |
| GET | `/api/v1/processing-jobs` | Queue/status list | Auth + scope |

## Create Screening Session

`POST /jobs/{job_id}/screening-sessions`, body:
```json
{ "name": "December batch", "resume_ids": [] }
```
`resume_ids` optional: if provided, existing processed resumes can be matched
(re-match). Job must be `active` or `paused` for new uploads; re-match allowed
for `closed` too. Response 201: session object with id, job_id,
scoring_config_version, matcher_version.

## Bulk Upload

`POST /screening-sessions/{session_id}/resumes`, `multipart/form-data`, field
`files` repeated (1–100 files). Max 10 MB each. Max total request 200 MB.

Response 202 (always per-file results):
```json
{
  "data": {
    "batch_id": "…",
    "results": [
      { "filename": "jane_doe_resume.pdf", "status": "accepted", "resume_id": "…", "processing_job_id": "…" },
      { "filename": "scan.pdf", "status": "accepted", "resume_id": "…", "processing_job_id": "…" },
      { "filename": "old.doc", "status": "rejected", "reason": "invalid_type" },
      { "filename": "dup.pdf", "status": "duplicate", "existing_resume_id": "…" },
      { "filename": "big.pdf", "status": "rejected", "reason": "too_large" }
    ],
    "summary": { "accepted": 2, "rejected": 2, "duplicate": 1 }
  }
}
```

Rejection reasons: `invalid_type`, `too_large`, `empty_file`, `corrupt_file`,
`encrypted_file`, `duplicate` (status `duplicate`), `job_not_active`.

Validation: extension `.pdf`/`.docx`; MIME `application/pdf` or
`application/vnd.openxmlformats-officedocument.wordprocessingml.document`;
magic bytes `%PDF-` or ZIP header with `word/document.xml`; size > 0 and
≤ 10 MB. Errors at request level: 401, 403, 409 (job not active), 413, 415,
422, 429.

## List Resumes in Session

Query: `status`, `page`, `page_size`, `sort` (`created_at`, `-created_at`).
Response items:
```json
{ "id": "…", "original_filename": "…", "file_type": "pdf", "size_bytes": 234001,
  "processing_status": "completed", "error_code": null, "quality_score": 0.86,
  "candidate_id": "…", "candidate_name": "…", "uploaded_by": "…", "created_at": "…" }
```
No personal data beyond display name; the list does not return email or phone.

## Get Resume File

- `GET /resumes/{id}/file` streams bytes with
  `Content-Disposition: attachment; filename="resume.pdf"` and
  `X-Content-Type-Options: nosniff`. Only authorised users.
- `GET /resumes/{id}/file-url` returns `{ "url": "https://…", "expires_at": "…" }`
  valid ≤ 5 minutes, only for PDF preview. DOCX is download-only.
- Both log `resume.viewed` / `resume.downloaded` in `audit_logs`.
- Deleted resume → 404 `NOT_FOUND`.

## Delete Resume

`DELETE /resumes/{id}`: soft delete now (`deleted_at`), file hard delete queued
immediately. If resume is in a session, its match is removed from the ranking
and the session status is recalculated. Response 204.

## Retry Processing

`POST /resumes/{id}/retry`: allowed if status is `failed` or `needs_review`.
Creates a new processing job (attempt + 1, max 3). Response 202 with
`processing_job_id`. If max attempts reached → 409.

## Processing Jobs List

Query: `status`, `job_id`, `session_id`, `page`, `page_size` (max 100),
`sort`. Response items: processing_job_id, resume_id, filename, status,
error_code, attempt, started_at, finished_at, duration_ms.

## Status Polling

UI polls `GET /screening-sessions/{id}/resumes` every 3 s while any resume is
not terminal; after 60 s, every 10 s. Server may add `ETag` for caching.
