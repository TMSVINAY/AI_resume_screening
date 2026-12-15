# Component Architecture

**Document ID:** ARC-003

## 1. Component List

### Frontend (`web`)

| Component | Responsibility |
|---|---|
| Auth pages | Login, session-expired redirect, change password |
| App shell | Top bar, side navigation, role-aware menu, user menu |
| Dashboard | Counts, activity feed, queue summary |
| Jobs module | Job list, job form, job detail, scoring weights editor |
| Upload module | Bulk upload dialog, per-file results, progress |
| Processing status | Queue table, filters by status, retry failed |
| Candidates module | Candidate list, profile, skills comparison, resume viewer |
| Screening module | Session list, ranked results, breakdown panel, bulk actions, export |
| Reports module | Filters, charts, tables, export |
| Admin module | User management, settings, taxonomy, audit log |
| Shared UI kit | Buttons, inputs, selects, modal, toast, table, empty/error/loading states |

### Backend API (`api`)

| Module | Endpoints (see `docs/04-api/`) | Key services |
|---|---|---|
| `auth` | `/auth/*`, `/users/*` | Session service, password service, RBAC guard |
| `jobs` | `/jobs/*` | Job service, scoring config service |
| `resumes` | `/jobs/{id}/screening-sessions/*/resumes`, `/resumes/*` | Upload service, storage service, duplicate detector |
| `processing` | `/processing-jobs/*`, `/resumes/{id}/retry` | Task dispatcher |
| `candidates` | `/candidates/*`, `/candidates/{id}/notes` | Candidate service |
| `matching` | `/screening-sessions/*`, `/matches/*` | Session service, result service |
| `reviews` | `/matches/{id}/review` | Review service |
| `reports` | `/reports/*` | Report service, CSV exporter |
| `audit` | `/audit-logs` | Audit writer (internal), audit reader |
| `settings` | `/settings/*` | Settings service, taxonomy service |

### Worker components (`worker`)

| Task | Input | Output |
|---|---|---|
| `process_resume` | `resume_id`, `session_id` | Extraction rows, match row, summary, status update |
| `extract_text` | stored file | Normalised text + page map |
| `run_ocr` | rendered PDF pages | OCR text with page numbers |
| `extract_candidate_data` | text + page map | Struct candidate fields with confidence and source spans |
| `match_candidate` | candidate + job config snapshot | Match result + breakdown |
| `generate_summary` | candidate + job snapshot | Summary text or fallback |
| `build_report` | report params | Cached report dataset (optional) |
| `retention_cleanup` (beat, daily) | retention setting | Expired resumes/files deleted, audit entry |

### Shared libraries

| Library | Contents |
|---|---|
| `app.core` | Settings, logging, errors, security helpers |
| `app.db` | Session factory, base models |
| `app.ai_gateway` | Provider interface, deterministic provider, LLM provider, timeout/fallback |
| `app.taxonomy` | Skill taxonomy loader, alias matcher, related-skill map |
| `app.scoring` | Scoring engine (pure functions), version constant |

## 2. Component Rules

1. Scoring engine is a pure Python module with no I/O. It is unit-testable.
2. AI providers implement one interface:
   `extract(text) -> ExtractionResult`, `summarize(context) -> str`,
   `embed(texts) -> vectors`. Each has timeout and error type.
3. The frontend never computes scores. It renders API data.
4. Any component that touches a resume logs `resume.viewed` with actor, resume
   ID and purpose.

## 3. Interfaces Between Components

| From | To | Interface |
|---|---|---|
| Web | API | HTTPS JSON, session cookie, CSRF header |
| API | Postgres | SQLAlchemy |
| API | Redis | queue enqueue, session store, rate limit |
| API | Storage | S3 API, presigned URLs |
| API | LLM provider | HTTPS via `ai_gateway`, optional |
| Worker | Postgres | SQLAlchemy via shared services |
| Worker | Storage | S3 API |
| Worker | LLM provider | via `ai_gateway`, optional |

## 4. Module Dependency Diagram

```mermaid
flowchart TD
  auth[auth]
  jobs[jobs]
  resumes[resumes]
  processing[processing]
  candidates[candidates]
  matching[matching]
  reviews[reviews]
  reports[reports]
  audit[audit]
  settings[settings]

  jobs --> auth
  resumes --> auth
  resumes --> jobs
  processing --> resumes
  candidates --> resumes
  matching --> jobs
  matching --> candidates
  reviews --> matching
  reports --> matching
  reports --> reviews
  settings --> auth
  audit -.-> auth
  audit -.-> jobs
  audit -.-> resumes
```
