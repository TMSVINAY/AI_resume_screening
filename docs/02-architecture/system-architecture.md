# System Architecture

**Document ID:** ARC-001  
**Status:** Baseline for Phase 1–7

## 1. Overview

The system is a **modular monolith** with an asynchronous worker pool.

- **Web app (Next.js):** server-rendered React UI, calls the API with session
  cookie.
- **API service (FastAPI):** authentication, authorisation, business logic,
  REST endpoints, file streaming.
- **Worker pool (Celery):** text extraction, OCR, AI extraction, matching,
  summaries, reports, retention cleanup.
- **PostgreSQL 16 + pgvector:** relational data and vector embeddings.
- **Redis:** task queue, result backend, rate-limit counters, session cache.
- **Object storage (S3-compatible, e.g. MinIO):** private resume files.

```text
Browser
  │ HTTPS
  ▼
┌─────────────────┐        ┌──────────────────────┐
│  Next.js (web)  │───────▶│ FastAPI (api)        │
│  SSR/CSR UI     │ cookie │ auth, RBAC, REST     │
└─────────────────┘        └───────┬──────┬───────┘
                                   │      │
                     ┌─────────────┘      └──────────────┐
                     ▼                                   ▼
             ┌───────────────┐                  ┌─────────────────┐
             │ PostgreSQL 16 │                  │ Redis            │
             │ + pgvector    │                  │ queue/cache      │
             └───────┬───────┘                  └────────┬─────────┘
                     │                                   │ tasks
                     │                          ┌────────▼─────────┐
                     │                          │ Celery workers   │
                     │                          │ extract/OCR/AI/  │
                     │                          │ match/reports    │
                     │                          └────────┬─────────┘
                     │                                   │ files
                     │                          ┌────────▼─────────┐
                     └─────────────────────────▶│ Object storage   │
                                                │ (private bucket) │
                                                └──────────────────┘
```

Optional external service: **LLM provider** (called by the AI gateway inside
workers or API, only when enabled). No other third-party service is required.

## 2. Module Boundaries (modular monolith)

| Module | Owns | Depends on |
|---|---|---|
| `auth` | users, roles, sessions, login | — |
| `jobs` | jobs, requirements, scoring configs | `auth` |
| `resumes` | upload batches, resume records, storage refs | `auth`, `jobs` |
| `processing` | processing jobs, pipeline state, retries | `resumes` |
| `candidates` | candidates, skills, education, experience, notes | `resumes` |
| `matching` | screening sessions, match results, breakdowns, summaries | `jobs`, `candidates` |
| `reviews` | shortlist status, review history | `matching` |
| `reports` | aggregates, exports | all |
| `audit` | audit log | all (write) |
| `settings` | system settings, taxonomy admin | `auth` |

Rule: modules communicate through service interfaces. Cross-module database
writes are not allowed. A module owns its tables.

## 3. Request Flow (example: upload)

1. UI sends `POST /api/v1/jobs/{job_id}/screening-sessions/{id}/resumes` with
   multipart files.
2. API authenticates session, checks role and job ownership/status.
3. API validates each file (extension, MIME, magic bytes, size). Computes
   SHA-256. Checks duplicates.
4. API stores accepted files in private bucket with random key.
5. API creates `resumes` rows and `processing_jobs` rows (`queued`).
6. API enqueues Celery task `process_resume(resume_id)`.
7. API returns per-file results immediately (202 style).
8. Worker runs the pipeline (see `resume-processing-pipeline.md`), updates
   statuses, writes `candidate_*`, `candidate_job_matches`, `audit_logs`.
9. UI polls processing status endpoint and screening results endpoint.

## 4. Authentication and Session Model

- Cookie-based session stored in Redis with an opaque random session ID.
- Cookie flags: `HttpOnly`, `Secure` (production), `SameSite=Lax`, `Path=/`.
- CSRF: double-submit token for state-changing requests (`X-CSRF-Token`).
- Server checks session + role + record scope for every request.

## 5. Data Consistency

- PostgreSQL transactions per request/unit of work.
- Pipeline steps are idempotent. Re-running `process_resume` for an existing
  resume replaces derived data only if not manually edited; manual edits
  (`manually_edited = true`) are preserved.
- Screening session stores config snapshot versions; results never change under
  an old session when job config changes.

## 6. Failure Handling

| Failure | Behaviour |
|---|---|
| OCR unavailable | Resume marked `needs_review`, reason `ocr_unavailable`; text layer used if present |
| LLM provider timeout | Fallback extractor/template summary; `fallback_used = true` |
| Redis down | Upload returns 503 with retry message; no partial DB records |
| Object storage down | Upload rejected with 503; processing pauses |
| Worker crash | Task requeued (acks late + visibility timeout); max 2 retries |

## 7. Deployment Topology

See `docs/09-deployment/deployment-architecture.md`. Containers: `web`, `api`,
`worker`, `beat` (scheduled cleanup), `postgres`, `redis`, `minio`.

## 8. Architecture Constraints

- API is the only component with database access rules; workers use the same
  service layer (shared Python package), not raw ad-hoc SQL.
- No business logic in the frontend beyond display and validation hints.
- AI calls are wrapped in a gateway module (`ai_gateway`) with a provider
  interface; no provider SDK calls elsewhere.

## 9. Related Documents

- `technology-stack.md`, `component-architecture.md`, `data-flow.md`,
  `ai-architecture.md`, `resume-processing-pipeline.md`, `security-architecture.md`
- ADRs: `architecture-decisions/`
