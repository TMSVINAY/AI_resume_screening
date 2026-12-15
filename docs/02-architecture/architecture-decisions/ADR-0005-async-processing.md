# ADR-0005 — Async Processing: Redis + Celery

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

Uploads must return quickly (NFR-PERF-02). Text extraction, OCR, structured
extraction, matching and summaries can take seconds to tens of seconds per
file. A batch of 50 resumes must finish in ≤ 2 minutes (NFR-PERF-04). Failures
need retries and status visibility.

## Options

| Option | Pros | Cons |
|---|---|---|
| A. Synchronous in request | Simple | Slow uploads, timeouts, no retry |
| B. FastAPI `BackgroundTasks` | No new service | Work lost on restart, no retry, no scaling, status only in memory |
| C. Redis + Celery | Mature retries, scheduling, routing, visibility, multiple queues | Extra service; Celery quirks |
| D. Redis + RQ / Dramatiq | Simpler than Celery | Smaller ecosystem; Celery already covers scheduled cleanup |

## Decision

Choose **Option C**: Redis 7 broker and result backend, Celery workers.

- Queues: `processing` (default), `ocr`, `ai` (optional LLM), `reports`.
- `acks_late = True`, `task_reject_on_worker_lost = True`, max 2 automatic
  retries with exponential backoff (2 s, 10 s).
- `processing_jobs` table is the source of truth for status; Celery result
  storage is not used for user-facing state.
- Celery beat runs the daily retention cleanup task.

## Consequences

- Deploy one `worker` service and one `beat` service (or beat embedded in one
  worker process).
- Processing status is persisted in PostgreSQL and updated by tasks; UI polls
  the API.
- If Redis is unavailable, upload endpoints return 503 and no partial rows are
  committed.
