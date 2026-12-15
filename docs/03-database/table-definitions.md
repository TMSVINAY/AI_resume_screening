# Table Definitions

**Document ID:** DB-003  
All tables live in schema `public`. Unless stated: `id uuid PK`, `created_at
timestamptz not null default now()`, `updated_at timestamptz not null default
now()`. `CHECK` values are listed under each table.

---

## 1. `roles`

**Purpose:** Role names for RBAC.

| Column | Type | Notes |
|---|---|---|
| id | uuid | PK |
| name | varchar(32) | Unique. Values: `admin`, `hr_manager`, `recruiter`, `viewer` |
| description | varchar(255) | |
| created_at, updated_at | timestamptz | |

Seed rows: `admin`, `hr_manager`, `recruiter`, `viewer`.

## 2. `permissions`

**Purpose:** Atomic permission keys (for example `job.create`, `resume.view`).

| Column | Type | Notes |
|---|---|---|
| id | uuid | PK |
| key | varchar(64) | Unique, matches permission matrix |
| description | varchar(255) | |

## 3. `role_permissions`

**Purpose:** Many-to-many role ↔ permission.

| Column | Type | Notes |
|---|---|---|
| role_id | uuid | FK roles(id) ON DELETE CASCADE |
| permission_id | uuid | FK permissions(id) ON DELETE CASCADE |
| PK | (role_id, permission_id) | composite |

## 4. `users`

**Purpose:** User accounts.

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| role_id | uuid | FK roles(id), not null |
| email | varchar(255) | Unique (lower-cased), not null, CHECK contains `@` |
| password_hash | text | not null (argon2id) |
| full_name | varchar(120) | not null |
| status | varchar(16) | CHECK in (`active`,`inactive`), default `active` |
| failed_login_count | int | default 0 |
| locked_until | timestamptz | null |
| last_login_at | timestamptz | null |
| must_change_password | boolean | default false |
| created_at, updated_at | timestamptz | |

Indexes: unique `email`; `(status)`; `(role_id)`.

## 5. `jobs`

**Purpose:** Job definitions and criteria.

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| title | varchar(120) | not null, length 3–120 |
| description | text | not null |
| department | varchar(120) | |
| location | varchar(120) | |
| status | varchar(16) | CHECK in (`draft`,`active`,`paused`,`closed`,`archived`), default `draft` |
| owner_id | uuid | FK users(id), not null |
| min_experience_years | numeric(4,1) | CHECK 0–50, default 0 |
| max_experience_years | numeric(4,1) | null, CHECK ≥ min and ≤ 50 |
| min_education_level | varchar(16) | CHECK in (`none`,`diploma`,`bachelor`,`master`,`phd`), default `none` |
| desired_education_field | varchar(120) | null |
| deleted_at | timestamptz | null |
| created_at, updated_at | timestamptz | |

Indexes: `(status)`, `(owner_id)`, `(updated_at desc)`, trigram on `title`.

## 6. `job_requirements`

**Purpose:** All requirement items for a job (skills, certifications, other
criteria), stored as list rows.

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| job_id | uuid | FK jobs(id) ON DELETE CASCADE |
| requirement_type | varchar(24) | CHECK in (`required_skill`,`preferred_skill`,`certification`,`other_criteria`) |
| label | varchar(200) | not null (display text, e.g. skill name) |
| skill_id | uuid | FK skills(id), null unless skill type |
| priority | varchar(8) | CHECK in (`must`,`should`), default `must` for required |
| weight_within_factor | numeric(5,2) | null; default equal distribution |
| sort_order | int | default 0 |
| created_at | timestamptz | |

Unique: `(job_id, requirement_type, lower(label))` (case-insensitive uniqueness
via unique index on `(job_id, requirement_type, label)` with lower label).
Limits enforced by app: ≤ 50 required skills, ≤ 50 preferred, ≤ 20
certifications, ≤ 20 other criteria.

## 7. `job_scoring_configs`

**Purpose:** Versioned scoring weights for a job.

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| job_id | uuid | FK jobs(id) ON DELETE CASCADE |
| version | int | Unique with job_id; starts at 1 |
| weights | jsonb | keys: `required_skills`, `experience`, `education`, `certifications`, `preferred_skills`, `other_criteria`; non-negative; sum = 100 |
| partial_credit | numeric(3,2) | default 0.5, range 0–1 |
| weight_reason | varchar(300) | null; optional reason for custom weights |
| is_default | boolean | default true (true = system defaults) |
| created_at | timestamptz | |

Rule: a config row is immutable after any session references it. Updates copy
to a new version.

## 8. `skills`

**Purpose:** Canonical skill taxonomy.

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| name | varchar(120) | Unique (case-insensitive) |
| category | varchar(64) | e.g. `language`, `framework`, `database`, `cloud`, `tool`, `soft_skill` |
| description | varchar(255) | |
| embedding | vector(384) | null (pgvector) |
| is_active | boolean | default true |
| created_at, updated_at | timestamptz | |

## 9. `skill_aliases`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| skill_id | uuid | FK skills(id) ON DELETE CASCADE |
| alias | varchar(120) | Unique (case-insensitive) |
| created_at | timestamptz | |

Examples: `Postgres` → `PostgreSQL`; `JS` → `JavaScript`; `K8s` → `Kubernetes`.

## 10. `skill_relations`

**Purpose:** Related skills for `partial` matching.

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| source_skill_id | uuid | FK skills(id) ON DELETE CASCADE |
| target_skill_id | uuid | FK skills(id) ON DELETE CASCADE |
| relation_type | varchar(16) | CHECK in (`related`,`parent`,`child`) |
| created_at | timestamptz | |

Unique `(source_skill_id, target_skill_id)`.

## 11. `upload_batches`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| job_id | uuid | FK jobs(id) |
| screening_session_id | uuid | FK screening_sessions(id), null until session created |
| uploaded_by | uuid | FK users(id) |
| file_count | int | |
| accepted_count | int | |
| rejected_count | int | |
| created_at | timestamptz | |

## 12. `screening_sessions`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| job_id | uuid | FK jobs(id) |
| scoring_config_id | uuid | FK job_scoring_configs(id), not null |
| scoring_config_version | varchar(16) | snapshot, e.g. `job-12-v3` |
| matcher_version | varchar(16) | e.g. `m1.0` |
| status | varchar(24) | CHECK in (`open`,`complete`,`partially_complete`) |
| created_by | uuid | FK users(id) |
| created_at, updated_at | timestamptz | |

## 13. `resumes`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| candidate_id | uuid | FK candidates(id), not null |
| upload_batch_id | uuid | FK upload_batches(id) |
| screening_session_id | uuid | FK screening_sessions(id), null for re-upload only |
| uploaded_by | uuid | FK users(id) |
| original_filename | varchar(255) | not null (display only; never used in storage path) |
| file_type | varchar(8) | CHECK in (`pdf`,`docx`) |
| storage_key | varchar(255) | Unique, not null |
| sha256 | char(64) | not null |
| size_bytes | bigint | CHECK ≤ 10,485,760 |
| processing_status | varchar(24) | CHECK in (`queued`,`validating`,`extracting_text`,`extracting_data`,`matching`,`completed`,`needs_review`,`failed`) |
| error_code | varchar(40) | null; values in pipeline doc |
| quality_score | numeric(3,2) | null |
| retention_expires_at | timestamptz | computed on insert from settings |
| last_activity_at | timestamptz | not null |
| deleted_at | timestamptz | null |
| created_at, updated_at | timestamptz | |

Unique: `sha256` where `deleted_at IS NULL` (partial unique index) — within the
single-tenant deployment this equals "same organisation".

## 14. `processing_jobs`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| resume_id | uuid | FK resumes(id) ON DELETE CASCADE |
| status | varchar(24) | ordered subset of resume statuses |
| attempt | int | default 1, CHECK 1–3 |
| error_code | varchar(40) | null |
| error_message | varchar(255) | null (no PII) |
| started_at | timestamptz | null |
| finished_at | timestamptz | null |
| created_at | timestamptz | |

Indexes: `(status)`, `(resume_id, attempt)`.

## 15. `resume_extractions`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| resume_id | uuid | FK resumes(id) ON DELETE CASCADE, Unique |
| raw_text | text | not null |
| page_map | jsonb | array of `{page,start,end}` |
| text_method | varchar(16) | CHECK in (`pdf_text`,`docx`,`ocr`,`mixed`) |
| extraction_meta | jsonb | parser name, warnings, fallback flags, llm_used |
| created_at, updated_at | timestamptz | |

## 16. `candidates`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| full_name | varchar(200) | null (status `not_found` if null) |
| email | varchar(255) | null |
| phone | varchar(32) | null |
| location | varchar(200) | null |
| links | jsonb | `{linkedin, github, portfolio}` |
| total_experience_years | numeric(4,1) | null |
| experience_status | varchar(16) | CHECK in (`verified`,`unverified`) |
| extraction_quality | numeric(3,2) | 0–1 |
| deleted_at | timestamptz | null |
| last_activity_at | timestamptz | |
| created_at, updated_at | timestamptz | |

Indexes: trigram on `full_name`, `email`; `(deleted_at)`.
Note: `full_name`, `email`, `phone`, `location` are not used by scoring.

## 17. `candidate_skills`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| candidate_id | uuid | FK candidates(id) ON DELETE CASCADE |
| skill_id | uuid | FK skills(id), null if unmatched free-text skill |
| display_name | varchar(120) | not null |
| skill_type | varchar(16) | CHECK in (`technical`,`soft`,`domain`) |
| confidence | numeric(3,2) | 0–1 |
| match_source | varchar(16) | CHECK in (`exact`,`alias`,`embedding`,`llm`,`manual`) |
| source_ref | jsonb | `{page, snippet, offset}` |
| manually_edited | boolean | default false |
| created_at, updated_at | timestamptz | |

Unique: `(candidate_id, lower(display_name))`.

## 18. `candidate_experience`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| candidate_id | uuid | FK candidates(id) ON DELETE CASCADE |
| company | varchar(200) | null |
| title | varchar(200) | null |
| start_date | date | null |
| end_date | date | null |
| is_current | boolean | default false |
| duration_years | numeric(4,1) | null, CHECK ≥ 0 |
| summary | text | null |
| source_ref | jsonb | |
| created_at, updated_at | timestamptz | |

Check: `end_date IS NULL OR start_date IS NULL OR end_date >= start_date`.

## 19. `candidate_education`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| candidate_id | uuid | FK candidates(id) ON DELETE CASCADE |
| institution | varchar(200) | null |
| degree_level | varchar(16) | CHECK in (`diploma`,`bachelor`,`master`,`phd`,`other`) |
| field_of_study | varchar(150) | null |
| start_year | int | null, CHECK 1950–2100 |
| end_year | int | null, CHECK ≥ start_year |
| grade | varchar(40) | null |
| source_ref | jsonb | |
| created_at, updated_at | timestamptz | |

## 20. `candidate_certifications`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| candidate_id | uuid | FK candidates(id) ON DELETE CASCADE |
| name | varchar(200) | not null |
| issuer | varchar(150) | null |
| year | int | null |
| source_ref | jsonb | |
| created_at | timestamptz | |

## 21. `candidate_projects`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| candidate_id | uuid | FK candidates(id) ON DELETE CASCADE |
| name | varchar(200) | not null |
| description | text | |
| technologies | jsonb | array of strings |
| source_ref | jsonb | |
| created_at | timestamptz | |

## 22. `candidate_notes`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| candidate_id | uuid | FK candidates(id) ON DELETE CASCADE |
| job_id | uuid | FK jobs(id), null for general notes |
| author_id | uuid | FK users(id) |
| body | text | not null, 1–4,000 chars |
| is_private | boolean | default true (visible only to author; false = job team) |
| deleted_at | timestamptz | null |
| created_at, updated_at | timestamptz | |

## 23. `candidate_job_matches`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| screening_session_id | uuid | FK screening_sessions(id) ON DELETE CASCADE |
| candidate_id | uuid | FK candidates(id) |
| job_id | uuid | FK jobs(id) |
| resume_id | uuid | FK resumes(id) |
| total_score | numeric(4,1) | CHECK 0–100 |
| confidence | varchar(8) | CHECK in (`high`,`medium`,`low`) |
| shortlist_status | varchar(16) | CHECK in (`unreviewed`,`shortlisted`,`maybe`,`rejected`,`on_hold`), default `unreviewed` |
| matcher_version | varchar(16) | not null |
| scoring_config_version | varchar(16) | not null |
| ai_summary | text | null |
| ai_summary_generated | boolean | default false (true = LLM; false = template) |
| fallback_used | boolean | default false |
| review_required | boolean | default false (true when confidence = low) |
| rank | int | null (computed on read or stored on update) |
| created_at, updated_at | timestamptz | |

Unique: `(screening_session_id, candidate_id)`.

## 24. `match_score_breakdowns`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| match_id | uuid | FK candidate_job_matches(id) ON DELETE CASCADE |
| factor | varchar(24) | CHECK in (`required_skills`,`preferred_skills`,`experience`,`education`,`certifications`,`other_criteria`) |
| weight_used | numeric(5,2) | normalised weight (0–100) |
| max_points | numeric(5,2) | |
| earned_points | numeric(5,2) | CHECK 0 ≤ earned ≤ max |
| matched_items | jsonb | list of `{label, evidence, source_ref, confidence}` |
| not_found_items | jsonb | list of `{label, note: "not found in resume"}` |
| unverified_items | jsonb | list of `{label, reason}` |
| evidence | jsonb | free structure per factor |
| confidence | varchar(8) | CHECK in (`high`,`medium`,`low`,`not_assessed`) |
| created_at | timestamptz | |

Unique: `(match_id, factor)`.

## 25. `recruiter_reviews`

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| match_id | uuid | FK candidate_job_matches(id) ON DELETE CASCADE |
| reviewer_id | uuid | FK users(id) |
| old_status | varchar(16) | |
| new_status | varchar(16) | |
| comment | varchar(500) | null |
| reviewed_at | timestamptz | not null default now() |

## 26. `audit_logs`

| Column | Type | Constraints |
|---|---|---|
| id | bigserial | PK |
| actor_id | uuid | FK users(id), null for system |
| actor_type | varchar(8) | CHECK in (`user`,`system`) |
| action | varchar(64) | e.g. `auth.login`, `job.created`, `resume.viewed`, `review.changed` |
| entity_type | varchar(32) | e.g. `job`, `resume`, `match` |
| entity_id | uuid | null |
| metadata | jsonb | non-PII details only (status transitions, counts) |
| ip_address | inet | null |
| created_at | timestamptz | not null default now() |

Indexes: `(created_at desc)`, `(actor_id, created_at desc)`, `(entity_type, entity_id)`.
No update or delete (append-only).

## 27. `system_settings`

| Column | Type | Constraints |
|---|---|---|
| key | varchar(64) | PK |
| value | jsonb | not null |
| description | varchar(255) | |
| updated_by | uuid | FK users(id) |
| updated_at | timestamptz | |

Keys: `retention_days` (default 180), `default_scoring_weights`,
`ai_llm_enabled` (display mirror; real switch is env var), `max_upload_mb` (10).
