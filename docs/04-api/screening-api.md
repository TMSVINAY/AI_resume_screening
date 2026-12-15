# Screening and Review API

**Document ID:** API-005

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/api/v1/screening-sessions` | List sessions | Auth + scope |
| GET | `/api/v1/screening-sessions/{id}` | Session detail + summary counts | Auth + scope |
| GET | `/api/v1/screening-sessions/{id}/results` | Ranked results | Auth + scope |
| POST | `/api/v1/screening-sessions/{id}/rematch` | Re-match candidates with current config | HR, Admin, Rec (scope) |
| GET | `/api/v1/matches/{id}` | Full match with breakdown, comparison, summary | Auth + scope |
| GET | `/api/v1/matches/{id}/breakdown` | Breakdown rows only | Auth + scope |
| POST | `/api/v1/matches/{id}/review` | Change shortlist status | Rec, HR, Admin (scope) |
| POST | `/api/v1/screening-sessions/{id}/bulk-review` | Bulk status change | Rec, HR, Admin (scope) |
| GET | `/api/v1/matches/{id}/reviews` | Review history | Auth + scope |

## Ranked Results

`GET /screening-sessions/{id}/results`

Query: `min_score`, `max_score`, `confidence`, `status` (shortlist status),
`skill` (skill name filter), `missing_only` (boolean: has at least one
not-found required skill), `include_failed` (default false), `page`,
`page_size` (max 100), `sort` (`rank` default, `score`, `-score`, `name`,
`status`, `-created_at`).

Response 200:
```json
{
  "data": {
    "session": {
      "id": "…", "job_id": "…", "job_title": "Senior Backend Engineer",
      "scoring_config_version": "job-12-v3", "matcher_version": "m1.0",
      "status": "partially_complete"
    },
    "counts": { "total": 48, "completed": 45, "failed": 3, "needs_review": 2, "shortlisted": 4, "rejected": 1 },
    "results": [
      {
        "match_id": "…", "rank": 1, "candidate_id": "…", "candidate_name": "…",
        "total_score": 88.5, "confidence": "high", "shortlist_status": "unreviewed",
        "matched_required_count": 5, "required_count": 6,
        "not_found_required_skills": ["Kubernetes"],
        "total_experience_years": 7.2, "review_required": false,
        "fallback_used": false
      }
    ],
    "failed_files": [
      { "resume_id": "…", "filename": "scan.pdf", "error_code": "low_text", "status": "needs_review" }
    ]
  },
  "meta": { "page": 1, "page_size": 20, "total": 45 }
}
```

Ranking rule (BR-04, FR-SCR-04): total_score desc, then confidence
(high > medium > low), then upload time asc. Equal score and confidence = equal
rank.

## Match Detail

`GET /matches/{id}` response 200:
```json
{
  "data": {
    "id": "…", "screening_session_id": "…", "job_id": "…", "candidate_id": "…",
    "total_score": 88.5, "confidence": "high", "shortlist_status": "unreviewed",
    "matcher_version": "m1.0", "scoring_config_version": "job-12-v3",
    "fallback_used": false, "review_required": false,
    "ai_summary": "…", "ai_summary_generated": true,
    "breakdown": [
      {
        "factor": "required_skills", "weight_used": 45, "max_points": 45, "earned_points": 37.5,
        "confidence": "high",
        "matched_items": [{ "label": "Python", "evidence": "Skills: Python, Django (page 1)", "confidence": 0.95 }],
        "not_found_items": [{ "label": "Kubernetes", "note": "Not found in resume — verify manually" }],
        "unverified_items": [],
        "evidence": { "method": "taxonomy+embedding" }
      }
    ],
    "experience_comparison": {
      "required_min": 4, "required_max": 8, "candidate_years": 7.2,
      "status": "verified", "earned_points": 20, "max_points": 20,
      "calculation": "2 employment periods merged (Jan 2019 – present)"
    },
    "education_comparison": {
      "required_level": "bachelor", "candidate_highest": "master",
      "field_match": true, "earned_points": 10, "max_points": 10
    },
    "certifications": {
      "matched": [{ "label": "AWS Certified Developer", "evidence": "…" }],
      "not_found": [],
      "earned_points": 10, "max_points": 10
    }
  }
}
```

## Rematch

`POST /screening-sessions/{id}/rematch` body `{ "resume_ids": [] }` (empty =
all candidates in session). Creates new match rows or replaces existing match
rows for the session (old rows archived in `audit_logs` metadata summary; the
previous match version is kept via new `matcher_version` on new rows). Allowed
for HR/Admin/Rec with scope. Response 202 with task count. Re-matching never
changes shortlist status.

## Review

`POST /matches/{id}/review` body:
```json
{ "new_status": "shortlisted", "comment": "Strong SQL and system design." }
```
Validation: `new_status` in `unreviewed`, `shortlisted`, `maybe`, `rejected`,
`on_hold`; comment ≤ 500 chars. Permission: Rec, HR, Admin with job scope.
Response 200 match summary; creates `recruiter_reviews` row and audit entry
`review.changed`. Cannot be called without a user (BR-01).

## Bulk Review

`POST /screening-sessions/{id}/bulk-review` body:
```json
{ "match_ids": ["…", "…"], "new_status": "maybe", "comment": "…" }
```
Validation: 1–100 ids, all belong to the session. Response 200:
`{ "updated": 12, "skipped": 0 }`. Each update creates its own review row.

## Review History

`GET /matches/{id}/reviews` → rows ordered by `reviewed_at` desc:
`{ reviewer_name, old_status, new_status, comment, reviewed_at }`.

## Errors

| Case | Response |
|---|---|
| Match outside scope | 404 |
| No candidates to match | 409 `CONFLICT` |
| Invalid status | 422 |
| Session still processing for rematch | 409 |
