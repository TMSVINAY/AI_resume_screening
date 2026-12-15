# Job Management API

**Document ID:** API-002

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/api/v1/jobs` | List jobs | Auth + scope |
| POST | `/api/v1/jobs` | Create job | HR, Admin |
| GET | `/api/v1/jobs/{id}` | Job detail | Auth + scope |
| PATCH | `/api/v1/jobs/{id}` | Update job | HR, Admin |
| DELETE | `/api/v1/jobs/{id}` | Soft delete (archive) | HR, Admin |
| POST | `/api/v1/jobs/{id}/status` | Change status | HR, Admin |
| GET | `/api/v1/jobs/{id}/scoring-config` | Get active scoring config | Auth + scope |
| PUT | `/api/v1/jobs/{id}/scoring-config` | Update scoring config (new version) | HR, Admin |
| POST | `/api/v1/jobs/suggest-skills` | Suggest skills from JD text | HR, Admin |

## Create / Update Job

Request (`POST /jobs`):
```json
{
  "title": "Senior Backend Engineer",
  "description": "...",
  "department": "Engineering",
  "location": "Remote",
  "min_experience_years": 4,
  "max_experience_years": 8,
  "min_education_level": "bachelor",
  "desired_education_field": "Computer Science",
  "required_skills": ["Python", "PostgreSQL", "REST API design"],
  "preferred_skills": ["Docker", "Kubernetes"],
  "certifications": ["AWS Certified Developer"],
  "other_criteria": ["Experience with high-volume data pipelines"],
  "scoring_weights": null
}
```

Validation:

| Field | Rule |
|---|---|
| title | required, 3–120 chars |
| description | required, 50–20,000 chars |
| min_experience_years | 0–50, default 0 |
| max_experience_years | optional, 0–50, ≥ min |
| min_education_level | `none`, `diploma`, `bachelor`, `master`, `phd` |
| required_skills / preferred_skills | ≤ 50 each; no duplicates within a list (case-insensitive); skill names 1–120 chars |
| certifications | ≤ 20 |
| other_criteria | ≤ 20, each ≤ 300 chars |
| scoring_weights | if given: all six keys present, non-negative, sum = 100 |

`PATCH` accepts any subset; lists replace the full list when provided. Changing
requirement fields creates a new scoring config version only if the job has an
active session using the previous version (otherwise updates in place).

Response 201/200:
```json
{
  "data": {
    "id": "…", "title": "…", "status": "draft", "owner_id": "…",
    "min_experience_years": 4, "max_experience_years": 8,
    "min_education_level": "bachelor",
    "required_skills": [{ "label": "Python", "skill_id": "…", "matched_taxonomy": true }],
    "preferred_skills": [], "certifications": [], "other_criteria": [],
    "scoring_config": { "version": 1, "weights": { "required_skills": 45, "experience": 20, "education": 10, "certifications": 10, "preferred_skills": 10, "other_criteria": 5 } },
    "created_at": "…", "updated_at": "…"
  }
}
```

Errors: 409 duplicate title warning only returned as `meta.warning` on save
(not blocking), 422 validation.

## List Jobs

Query: `search` (title), `status`, `page`, `page_size`, `sort` (`updated_at`,
`-updated_at`, `title`). Scope: recruiter sees own/assigned jobs.

## Status Change

`POST /jobs/{id}/status` body `{ "status": "active" }`. Allowed transitions:

| From | To |
|---|---|
| draft | active, archived |
| active | paused, closed |
| paused | active, closed |
| closed | archived |
| archived | (Admin restore → draft only via `restore`) |

Upload into a non-active job returns 409 `CONFLICT`.

## Delete Job

`DELETE /jobs/{id}`: if the job has sessions → archive (200, status archived).
If no sessions → soft delete (204). Hard delete requires Admin and zero
sessions (query `?hard=true`, Admin only, 409 if sessions exist).

## Scoring Config

`GET /jobs/{id}/scoring-config` → current weights, partial credit value,
version.  
`PUT /jobs/{id}/scoring-config` body:
```json
{ "weights": { "required_skills": 50, "preferred_skills": 5, "experience": 20, "education": 10, "certifications": 10, "other_criteria": 5 }, "partial_credit": 0.5, "weight_reason": "Backend role with strong skill focus" }
```
Validation: sum = 100; each 0–100; `partial_credit` 0–1; `weight_reason`
optional, ≤ 300 chars. Creates a new version. Existing sessions keep their
snapshot. Response 200 with new version.

## Suggest Skills

`POST /jobs/suggest-skills` body `{ "description": "…" }` (50–20,000 chars).  
Response 200:
```json
{ "data": { "required_skill_suggestions": [{ "label": "Python", "skill_id": "…", "confidence": 0.9 }], "preferred_skill_suggestions": [], "source": "taxonomy|llm" } }
```
Suggestions are never saved automatically.
