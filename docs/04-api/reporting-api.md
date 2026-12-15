# Reporting, Dashboard, Settings and Audit API

**Document ID:** API-006

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/api/v1/dashboard/summary` | Dashboard counts | Auth + scope |
| GET | `/api/v1/dashboard/activities` | Recent activities | Auth + scope |
| GET | `/api/v1/reports/jobs/{job_id}` | Job-wise candidate report | Auth + scope |
| GET | `/api/v1/reports/screening-statistics` | Screening stats (filter by job, date range) | Auth + scope |
| GET | `/api/v1/reports/score-distribution` | Score histogram | Auth + scope |
| GET | `/api/v1/reports/processing-performance` | Processing times and errors | HR, Admin |
| GET | `/api/v1/reports/recruiter-activity` | Activity per user | HR, Admin |
| GET | `/api/v1/reports/{report}/export` | CSV export | per report |
| GET | `/api/v1/settings` | System settings (non-secret) | Auth (display), HR/Admin edit |
| PUT | `/api/v1/settings` | Update settings | Admin |
| GET | `/api/v1/audit-logs` | Audit log | Admin |
| GET | `/api/v1/skills` | Skill taxonomy search | Auth |
| POST | `/api/v1/skills` | Add skill | Admin |
| PATCH | `/api/v1/skills/{id}` | Edit skill/aliases | Admin |
| GET | `/health`, `/health/ready` | Liveness / readiness | Public |

## Dashboard

`GET /dashboard/summary` response:
```json
{
  "data": {
    "total_jobs": 14, "active_jobs": 6,
    "total_resumes": 320, "candidates_screened": 298, "candidates_shortlisted": 24,
    "processing": { "queued": 3, "processing": 2, "failed": 5 },
    "last_7_days": { "avg_processing_seconds": 7.4, "success_rate": 0.96, "failed_files": 5 }
  }
}
```
Counts respect scope: recruiter sees only own jobs (by `owner_id` or
`screening_sessions.created_by`); Admin/HR see all; Viewer sees all aggregate
counts.

`GET /dashboard/activities?limit=10`:
```json
{ "data": [ { "action": "resume.uploaded", "summary": "5 resumes uploaded to Senior Backend Engineer", "actor_name": "Priya", "created_at": "…" } ] }
```

## Job-wise Report

`GET /reports/jobs/{job_id}?from=&to=`:
```json
{
  "data": {
    "job": { "id": "…", "title": "…", "status": "active" },
    "totals": { "resumes": 52, "completed": 49, "failed": 3, "shortlisted": 6, "rejected": 10, "maybe": 4, "unreviewed": 29, "avg_score": 64.2 },
    "candidates": [
      { "candidate_id": "…", "name": "…", "score": 82.5, "confidence": "high", "status": "shortlisted", "reviewed_by": "Priya", "reviewed_at": "…" }
    ]
  },
  "meta": { "page": 1, "page_size": 50, "total": 49 }
}
```

## Screening Statistics

`GET /reports/screening-statistics?job_id=&from=2026-11-01&to=2026-12-15`:
total resumes, completed, failed, needs_review, average processing seconds,
average score, median score, shortlist rate (shortlisted / completed),
selection funnel counts.

## Score Distribution

`GET /reports/score-distribution?job_id=&session_id=` returns buckets:
`[{ "range": "0-9", "count": 0 }, … { "range": "90-100", "count": 4 }]` using
10-point bins.

## Processing Performance

`GET /reports/processing-performance?from=&to=`: per-stage average and p95
duration (text, extraction, matching), failure counts by `error_code`, retry
count, queue wait average.

## Recruiter Activity

`GET /reports/recruiter-activity?from=&to=&user_id=`: per user: uploads, resumes
processed, reviews made, status changes, notes added. HR/Admin only.

## CSV Export

`GET /reports/{report}/export?format=csv` with the same filters. Response
`text/csv; charset=utf-8` with `Content-Disposition: attachment`. Header row
defined per report:

- Job report columns: `rank,candidate_id,name,email,score,confidence,shortlist_status,matched_required,required_total,not_found_required_skills,years_experience,highest_education,matcher_version,reviewed_by,reviewed_at`
- Screening statistics: `job,resumes,completed,failed,avg_score,shortlist_rate,avg_processing_seconds`
- Score distribution: `range,count`
- Recruiter activity: `user,uploads,reviews,status_changes,notes`

CSV rules: UTF-8, RFC 4180 quoting, formula-injection protection (cells that
start with `=`, `+`, `-`, `@` are prefixed with `'`), max 50,000 rows.

## Settings

`GET /settings` → retention_days, default_scoring_weights, max_upload_mb,
ai_llm_enabled (read-only mirror of env), app_version, matcher_version,
environment.  
`PUT /settings` (Admin) body subset of: `retention_days` (1–3650),
`default_scoring_weights` (must sum to 100), `max_upload_mb` (1–25). Validation
with 422. Changes audited.

## Audit Logs

`GET /audit-logs?actor_id=&action=&entity_type=&entity_id=&from=&to=&page=&page_size=`
(Admin). Response rows: `{ id, actor_name, actor_type, action, entity_type,
entity_id, metadata, ip_address, created_at }`. `metadata` contains no personal
data; values are counts, ids, statuses.

## Skills Taxonomy

`GET /skills?search=&category=&page=` (Auth).  
`POST /skills` (Admin) `{ "name": "…", "category": "…", "aliases": ["…"] }`.  
`PATCH /skills/{id}` updates name, category, aliases, `is_active`. Adding an
alias that exists on another skill → 409.

## Health

`GET /health` → 200 `{ "status": "ok" }` if process is alive.  
`GET /health/ready` → checks DB, Redis and storage; 200 if all ready, 503 with
component statuses otherwise. No auth; no sensitive detail in response.
