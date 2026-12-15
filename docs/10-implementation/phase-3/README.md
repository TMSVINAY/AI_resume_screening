# Phase 3 — Resume Upload and Processing

**Phase ID:** P3  
**Depends on:** Phase 2  
**Governing docs:** FR-RES, FR-PARSE-01/02, NFR-PERF-02/03, SEC-004, ARC-006, API-003, screens 06/07, DB-003 (§11–15)

## 1. Business Objective

Let recruiters upload many resumes safely and see reliable processing status,
turning files into clean text ready for structured extraction.

## 2. Functional Scope

- Create a screening session for a job (or continue the open one).
- Bulk upload up to 100 PDF/DOCX files per batch, max 10 MB each.
- Server-side validation (extension, MIME, magic bytes, size, macro/zip-bomb
  checks, encrypted file detection).
- Duplicate detection by SHA-256.
- Private object storage; authorised streaming download and short-lived signed
  URL for PDF preview.
- Processing jobs with statuses: `queued`, `validating`, `extracting_text`,
  `completed`, `needs_review`, `failed` (stages `extracting_data` and
  `matching` are reserved for Phases 4 and 5).
- Text extraction: PDF embedded text (PyMuPDF or pdfplumber per OQ-03), OCR
  fallback with Tesseract, DOCX paragraphs and tables.
- Quality score (text-based version: text coverage and page count; field
  coverage added in Phase 4).
- Retry failed/needs_review (max 3 attempts).
- Delete resume (soft delete + file hard delete queued).
- Upload history endpoint; processing list endpoint.
- Candidate **stub** row created on accepted upload (all fields null,
  `extraction_quality = 0`) because `resumes.candidate_id` is required.
- Processing status page with polling; upload page with per-file results.

## 3. Technical Scope

- Backend modules `resumes`, `processing`, `storage`, `pipeline` (text stage).
- Celery worker with `processing` and `ocr` queues; `acks_late`, retries,
  attempt tracking in `processing_jobs`.
- Storage adapter interface (S3-compatible; MinIO in local).
- Frontend: upload screen, processing status screen, session entry on job
  detail, resume viewer/download.
- Text extraction module with page map; normalisation; quality check.

## 4. Dependencies

Phase 2 (jobs and job status). OQ-03 (PDF library licence) must be resolved
before choosing the PDF library — default `pdfplumber` + `pypdf` if unresolved.

## 5. Backend Requirements

1. Endpoints from `resume-upload-api.md`: create session, upload, list resumes
   in session, upload batches list, resume metadata, file stream, signed URL,
   delete, retry, processing jobs list.
2. Upload handler: per-file validation and results in input order; batch and
   row creation in one transaction; enqueue tasks only after commit; Redis
   unavailable → 503 and no partial rows.
3. Validation pipeline exactly as SEC-004 §2; error codes fixed list.
4. Duplicate rule: partial unique index on `sha256` where `deleted_at IS NULL`;
   duplicate returns `status: duplicate` with `existing_resume_id`.
5. Storage keys random; `Content-Disposition: attachment` on download; signed
   URL ≤ 5 min; audit `resume.viewed` / `resume.downloaded`.
6. Celery task `process_resume`:
   - update status, attempt, timestamps;
   - extract text (with OCR fallback and `text_method`);
   - compute quality (text-based in this phase: `text_coverage` = min(1,
     chars/1500), mapped to 0–1; full formula in Phase 4);
   - persist `resume_extractions` with `raw_text`, `page_map`,
     `extraction_meta`.
   - terminal status `completed` if text quality ok; `needs_review` if
     `low_text`/`low_quality`/`ocr_unavailable`; `failed` for hard errors.
   - error messages contain no PII.
7. Retry endpoint: only for failed/needs_review; attempt ≤ 3; creates new
   processing job.
8. Session status derived: `open` while any resume is non-terminal; then
   `complete` or `partially_complete` if any failed/needs_review.
9. Audit: `resume.uploaded`, `resume.viewed`, `resume.downloaded`,
   `resume.deleted`, `resume.retry`, `processing.completed`,
   `processing.failed`.
10. Celery Beat not needed yet (Phase 7 retention).

## 6. Frontend Requirements

1. Screen 06 bulk upload: dropzone, client pre-checks, per-file results,
   error labels, navigation to processing/results (results disabled until
   Phase 5 with note "Matching is available in the next phase" — hide the
   button in Phase 3).
2. Screen 07 processing status: summary chips, filter, table, retry, retry all
   failed, polling every 3 s while active, pause when hidden.
3. Job detail sessions tab: list sessions with counts and actions (open
   processing, upload more continues open session).
4. Resume viewer/download action on processing status (authorised).
5. Role visibility per screens.

## 7. Database Requirements

- Migration 3: `upload_batches`, `resumes`, `processing_jobs`,
  `resume_extractions`, `candidates` (table per DB-003 §16; only stub rows
  written), indexes from DB-005 for these tables.
- Partial unique index `ux_resumes_sha256_active`.
- Check constraints: status values, file_type, size limit.

## 8. API Requirements

All endpoints in `docs/04-api/resume-upload-api.md`. Note: session creation is
listed in both API-003 and referenced from job flow; implement in this phase.
Update OpenAPI snapshot.

## 9. Security Requirements

- SEC-004 complete: upload validation, storage rules, serving rules, limits.
- Authorisation and scope on every file/resume endpoint.
- Rate limit: 100 files/hour/user, 300 req/min user.
- Security tests SEC-T3-01..13 pass.
- Append-only audit for file access.
- No PII in logs (log resume_id only, never original filename).

## 10. Testing Requirements

- Unit: magic-byte checks, zip-bomb limits, MIME allowlist, quality score,
  status transitions, retry limits.
- Integration: pipeline on generated digital PDF, scanned PDF (OCR), DOCX with
  table; encrypted PDF; corrupted file; storage adapter against MinIO test
  container.
- API: upload results ordering, duplicates, size limits, 101 files, scope,
  signed URL expiry, delete, retry, processing list.
- Frontend: upload component pre-checks, processing table states.
- E2E: upload valid + invalid files to an active job; see statuses complete;
  retry a failed file; delete a resume.
- Performance check: 50 two-page PDFs through text stage ≤ 2 min with 4
  workers (record in notes).

## 11. Deliverables

- Backend storage, upload, processing modules + Celery tasks + migration 3.
- Frontend upload and processing screens; job detail sessions tab.
- Example generator script for synthetic PDF/DOCX test files
  (`scripts/generate_examples.py`) producing files from
  `examples/synthetic-resumes/`.
- `phase-3/implementation-notes.md` with test results, throughput, gaps.

## 12. Out of Scope

- Structured extraction of candidate fields (Phase 4).
- Taxonomy seeding and skill extraction (Phase 4).
- Matching, scores, summaries (Phase 5).
- Review actions and reports (Phase 6).
- Retention cleanup job and system settings tab (Phase 7).
- Virus scanning (documented gap; OQ-08).

## 13. Acceptance Criteria

- [ ] Recruiter can start a session on an active job and upload mixed files;
      per-file results are correct and ordered.
- [ ] Rejected files do not block accepted files; reasons match the label map.
- [ ] Duplicate file by content is flagged and linked; only one file stored.
- [ ] Files are stored privately with random keys; no public access; download
      and preview require authorisation and are logged.
- [ ] Digital PDF and DOCX produce text and `completed`; scanned PDF uses OCR
      or becomes `needs_review` with the right code.
- [ ] Processing status page shows statuses live and stops polling when done.
- [ ] Retry works for failed/needs_review up to 3 attempts; 4th returns 409.
- [ ] Delete removes the resume from the list and hard-deletes the file.
- [ ] Format checks: wrong type, oversized, encrypted, zip-bomb rejected.
- [ ] Unauthorised access to file endpoints returns 403/404.
- [ ] Audit rows written for upload/view/download/delete/retry/processing.
- [ ] No PII in logs.
- [ ] CI green; security checklist SEC-T3 passed; snapshot updated.

## 14. Definition of Done

All section 13 items checked; tests pass; security items pass; performance
observation recorded; notes written; no Phase 4+ features implemented.

## 15. Completion Notes (fill on completion)

```text
Status: done | partial | blocked
Tests: <command> — N passed, M failed
Security checklist: <pass/fail per item>
Throughput: <seconds for 50 files, workers count>
Known gaps:
Decisions made:
```
