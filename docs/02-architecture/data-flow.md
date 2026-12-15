# Data Flow

**Document ID:** ARC-004

## 1. High-Level Flow

```mermaid
flowchart LR
  A[Recruiter: login] --> B[Create/select job]
  B --> C[Upload resumes]
  C --> D[Validate + dedupe]
  D --> E[(Object storage)]
  D --> F[processing_jobs queued]
  F --> G[Celery worker]
  G --> H[Text extraction / OCR]
  H --> I[Structured extraction]
  I --> J[(candidates + child tables)]
  J --> K[Matching engine]
  K --> L[(candidate_job_matches + breakdowns)]
  L --> M[Summary generation]
  M --> N[Recruiter review: rank, filter, shortlist]
  N --> O[Reports and exports]
```

## 2. Step-by-Step Data Movement

| Step | Data in | Processing | Data out |
|---|---|---|---|
| Login | email, password | Verify hash, create session | Redis session, `users.last_login_at`, audit |
| Create job | job fields, skill lists | Validate, resolve taxonomy IDs, snapshot config | `jobs`, `job_requirements`, `job_scoring_configs` |
| Upload | multipart files | Validate, hash, dedupe, store | `resumes`, `processing_jobs`, object storage, audit |
| Queue | `processing_job` row | Enqueue task | Redis queue |
| Text extraction | file bytes | PyMuPDF / python-docx / OCR fallback | `resume_extractions.raw_text`, page map |
| Structured extraction | raw text, page map | Deterministic rules + optional LLM | `candidates`, `candidate_skills`, `candidate_education`, `candidate_experience`, `candidate_certifications`, `candidate_projects`, `resume_extractions` |
| Matching | candidate fields + job config snapshot | Factor scoring | `candidate_job_matches`, `match_score_breakdowns` |
| Summary | extracted candidate data + job title | LLM or template | `candidate_job_matches.ai_summary` |
| Review | decision, note | Authorise, record | `recruiter_reviews`, `recruiter_notes`, `audit_logs` |
| Report | filters | Aggregate query | JSON or CSV download |

## 3. Personal Data Flow

| Data | Where stored | Sent to external LLM? |
|---|---|---|
| Name | `candidates.full_name`, `resumes.original_filename` may contain it | Not needed for matching; excluded from scoring input. For summary, only if LLM mode on and redaction rule allows; see below |
| Email, phone | `candidates` | No |
| Resume text | `resume_extractions.raw_text`, object storage | Only if LLM mode is enabled by admin; a notice is shown in settings |
| Skills, experience, education | `candidate_*` tables | Yes (non-personal structured fields) when LLM mode enabled |
| Photos | Not extracted | No |

Redaction rule for LLM calls (Phase 5): before sending text to an external LLM
for extraction, mask email, phone, and URL patterns; strip header images. When
LLM mode is off (default), no data leaves the deployment.

## 4. State Transitions

### Resume processing status
```text
queued → validating → extracting_text → extracting_data → matching → completed
                 ↘ failed(reason)     ↘ needs_review(reason)   ↘ failed(reason)
```
A `failed` or `needs_review` resume can be retried (new processing job).

### Screening session status
```text
open → partially_complete (some files failed) → complete
     ↘ complete (all files complete)
```
Derived from file statuses.

### Candidate shortlist status (per match)
```text
unreviewed → shortlisted | maybe | rejected | on_hold
any → any (with review record)
```

## 5. Event Logging

Every state change writes an `audit_logs` entry with actor (user or `system`),
action, entity type, entity ID, and a summary. Resume text is not written to
logs.

## 6. Data Retention Flow

Daily scheduled task:
1. Find resumes with `last_activity_at < now - retention_days`.
2. Soft-delete and mark file for hard delete.
3. Delete file from object storage.
4. Redact PII columns in `candidates`/`resume_extractions` if candidate has no
   other active resume.
5. Write audit entry with counts.
