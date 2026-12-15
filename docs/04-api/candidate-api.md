# Candidate API

**Document ID:** API-004

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/api/v1/candidates` | Search/list candidates | Auth + scope |
| GET | `/api/v1/candidates/{id}` | Full profile | Auth + scope |
| PATCH | `/api/v1/candidates/{id}` | Edit candidate fields | Rec, HR, Admin |
| PATCH | `/api/v1/candidates/{id}/skills/{skill_row_id}` | Edit one skill | Rec, HR, Admin |
| POST | `/api/v1/candidates/{id}/skills` | Add skill manually | Rec, HR, Admin |
| DELETE | `/api/v1/candidates/{id}/skills/{skill_row_id}` | Remove skill | Rec, HR, Admin |
| GET | `/api/v1/candidates/{id}/matches` | Matching history | Auth + scope |
| GET | `/api/v1/candidates/{id}/notes` | List notes | Auth + scope |
| POST | `/api/v1/candidates/{id}/notes` | Add note | Rec, HR, Admin |
| PATCH | `/api/v1/notes/{note_id}` | Edit own note | Author (Admin any) |
| DELETE | `/api/v1/notes/{note_id}` | Delete note (soft) | Author, Admin |

## List Candidates

Query: `search` (name or email substring), `skill` (skill name; exact alias
match), `job_id`, `session_id`, `min_score`, `status` (shortlist status),
`confidence`, `page`, `page_size` (max 100), `sort` (`score`, `-score`,
`created_at`). Scope applies.

Response items:
```json
{ "id": "…", "full_name": "…", "email_masked": "j***@example.com",
  "total_experience_years": 5.5, "extraction_quality": 0.86,
  "top_skills": ["Python", "PostgreSQL", "AWS"],
  "latest_match": { "job_id": "…", "job_title": "…", "score": 82.5, "confidence": "high", "shortlist_status": "unreviewed" },
  "created_at": "…" }
```
List view masks email except for users who can see candidate details (all
authenticated roles with candidate scope see masked email in lists; full
profile shows full email).

## Get Candidate Profile

Response 200 includes:

- contact: full_name, email, phone, location, links
- summary: total_experience_years, experience_status, extraction_quality
- skills: `[{ id, display_name, skill_id, skill_type, confidence, match_source, manually_edited, source_ref: { page, snippet } }]`
- experience: `[{ id, company, title, start_date, end_date, is_current, duration_years, summary, source_ref }]`
- education: `[{ id, institution, degree_level, field_of_study, start_year, end_year, grade, source_ref }]`
- certifications: `[{ id, name, issuer, year, source_ref }]`
- projects: `[{ id, name, description, technologies, source_ref }]`
- resumes: `[{ id, original_filename, file_type, processing_status, created_at }]`

Fields with no extracted value are returned as `null` and appear in
`not_found_fields: ["phone", "location"]`.

## Edit Candidate

`PATCH /candidates/{id}` body (subset):
```json
{ "full_name": "…", "email": "…", "phone": "…", "location": "…",
  "total_experience_years": 6.0, "experience_status": "verified" }
```
Validation: email format if given; phone 5–32 chars; total_experience 0–60.
Every edit sets `manually_edited = true`, stores the previous value in
`audit_logs.metadata` (field name, old value hash — not full old PII in logs;
old values are kept in `resume_extractions.extraction_meta.manual_edits`), and
adds a review-history entry. Response 200 updated candidate.

## Skills

- `PATCH /candidates/{id}/skills/{row_id}` body `{ "display_name": "…", "confidence": 1.0, "match_source": "manual" }`
- `POST /candidates/{id}/skills` body `{ "display_name": "Go" }` → tries taxonomy
  match, else free-text skill.
- `DELETE /candidates/{id}/skills/{row_id}` removes the row.  
All manual changes set `manually_edited = true`. A re-parse keeps manual edits.

## Matching History

`GET /candidates/{id}/matches` → list of
`{ match_id, job_id, job_title, screening_session_id, score, confidence, shortlist_status, matcher_version, created_at }`
sorted by date desc.

## Notes

`POST /candidates/{id}/notes` body `{ "body": "Strong on data modelling.", "job_id": "…", "is_private": true }`.  
Validation: body 1–4,000 chars; `job_id` must exist and be in scope.  
`GET /candidates/{id}/notes?job_id=` returns only notes visible to the caller.  
Response 201 note object with author name and timestamp.

## Errors

| Case | Response |
|---|---|
| Candidate outside scope | 404 `NOT_FOUND` |
| Invalid email/phone | 422 |
| Note too long | 422 |
| Delete another user's private note as non-admin | 403 |
