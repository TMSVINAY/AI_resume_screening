# Indexing and Performance

**Document ID:** DB-005

## 1. Index List

| Table | Index | Type | Purpose |
|---|---|---|---|
| users | `ux_users_email` | btree unique on `lower(email)` | Login lookup, uniqueness |
| users | `ix_users_role` | btree `(role_id)` | Role joins |
| jobs | `ix_jobs_status_updated` | btree `(status, updated_at desc)` | Job listing |
| jobs | `ix_jobs_owner` | btree `(owner_id)` | Scope filter |
| jobs | `ix_jobs_title_trgm` | GIN trigram on `title` | Title search |
| job_requirements | `ix_job_req_job_type` | btree `(job_id, requirement_type)` | Load job criteria |
| job_scoring_configs | `ux_job_cfg_job_version` | unique `(job_id, version)` | Version lookup |
| screening_sessions | `ix_sessions_job` | btree `(job_id, created_at desc)` | Session list |
| resumes | `ux_resumes_sha256_active` | unique partial on `sha256` WHERE `deleted_at IS NULL` | Duplicate detection |
| resumes | `ix_resumes_status` | btree `(processing_status)` | Processing queue view |
| resumes | `ix_resumes_session` | btree `(screening_session_id)` | Session results |
| resumes | `ix_resumes_retention` | btree `(retention_expires_at)` WHERE `deleted_at IS NULL` | Cleanup job |
| processing_jobs | `ix_pjobs_resume_attempt` | btree `(resume_id, attempt)` | Retry history |
| candidates | `ix_candidates_name_trgm` | GIN trigram on `full_name` | Candidate search |
| candidates | `ix_candidates_email` | btree `(lower(email))` | Search (not a unique constraint: same person can apply via different resumes) |
| candidate_skills | `ix_cand_skills_candidate` | btree `(candidate_id)` | Profile load |
| candidate_skills | `ix_cand_skills_skill` | btree `(skill_id)` | Skill filter |
| candidate_experience | `ix_cand_exp_candidate` | btree `(candidate_id)` | Profile load |
| candidate_education | `ix_cand_edu_candidate` | btree `(candidate_id)` | Profile load |
| candidate_certifications | `ix_cand_cert_candidate` | btree `(candidate_id)` | Profile load |
| candidate_projects | `ix_cand_proj_candidate` | btree `(candidate_id)` | Profile load |
| candidate_notes | `ix_notes_candidate_job` | btree `(candidate_id, job_id)` | Notes panel |
| candidate_job_matches | `ux_match_session_candidate` | unique `(screening_session_id, candidate_id)` | One result per candidate per session |
| candidate_job_matches | `ix_match_rank` | btree `(screening_session_id, total_score desc, confidence)` | Ranked results |
| candidate_job_matches | `ix_match_status` | btree `(screening_session_id, shortlist_status)` | Status filter |
| match_score_breakdowns | `ux_breakdown_match_factor` | unique `(match_id, factor)` | One row per factor |
| recruiter_reviews | `ix_reviews_match` | btree `(match_id, reviewed_at desc)` | Review history |
| audit_logs | `ix_audit_created` | btree `(created_at desc)` | Audit listing |
| audit_logs | `ix_audit_actor` | btree `(actor_id, created_at desc)` | Actor filter |
| audit_logs | `ix_audit_entity` | btree `(entity_type, entity_id)` | Entity history |
| skills | `ix_skills_embedding_hnsw` | HNSW on `embedding vector_cosine_ops` | Semantic skill match |
| skills | `ux_skills_name` | unique `lower(name)` | Uniqueness |
| skill_aliases | `ux_alias_lower` | unique `lower(alias)` | Alias lookup |
| upload_batches | `ix_batches_job` | btree `(job_id, created_at desc)` | Upload history |
| system_settings | PK `key` | | |

## 2. Query Performance Rules

1. All list endpoints use keyset or offset pagination with a hard maximum of 100
   rows per page.
2. Candidate profile loads use 1 query per child table (or one query with
   `selectinload`), never N+1.
3. Ranking uses a single query on `candidate_job_matches` joined to `candidates`
   with an index on `(screening_session_id, total_score desc)`.
4. Report aggregates use SQL aggregation, not Python loops over rows.
5. `EXPLAIN ANALYZE` is required in PR review for any new query on tables
   expected to exceed 100k rows.

## 3. Expected Sizes at Target Scale

| Table | Rows at 12 months (5k resumes/month) |
|---|---|
| resumes | 60,000 |
| candidates | ~55,000 |
| candidate_skills | ~700,000 |
| candidate_experience | ~150,000 |
| candidate_job_matches | ~60,000 |
| match_score_breakdowns | ~360,000 |
| audit_logs | ~5,000,000 |
| skills | 500–2,000 |

Sizes are well within a single PostgreSQL instance.

## 4. Maintenance

- `VACUUM (ANALYZE)` runs automatically; tune autovacuum for `audit_logs`.
- Monthly partition or archive for `audit_logs` if it exceeds 10M rows (future,
  not required for release 1).
- Retention cleanup deletes in batches of 500 to avoid long locks.
- Monitor slow queries (> 200 ms) via PostgreSQL `pg_stat_statements`.

## 5. Performance Targets for DB

| Operation | Target |
|---|---|
| Ranked results query (100 candidates) | < 50 ms |
| Candidate profile (all child tables) | < 100 ms |
| Job listing page | < 50 ms |
| Candidate search with filter | < 150 ms |
| Skill alias lookup | < 5 ms |
