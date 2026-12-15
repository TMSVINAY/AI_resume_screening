# Relationships

**Document ID:** DB-004

## 1. Relationship Table

| Parent | Child | Type | FK column | On delete | Notes |
|---|---|---|---|---|---|
| roles | users | 1:N | `users.role_id` | RESTRICT | A role with users cannot be deleted |
| roles | role_permissions | 1:N | `role_permissions.role_id` | CASCADE | |
| permissions | role_permissions | 1:N | `role_permissions.permission_id` | CASCADE | |
| users | jobs | 1:N | `jobs.owner_id` | RESTRICT | Owner transfer required before user hard delete (users are deactivated, not deleted) |
| jobs | job_requirements | 1:N | `job_requirements.job_id` | CASCADE | |
| jobs | job_scoring_configs | 1:N | `job_scoring_configs.job_id` | CASCADE | One row per version |
| jobs | screening_sessions | 1:N | `screening_sessions.job_id` | RESTRICT | Blocks hard delete (BR-19) |
| job_scoring_configs | screening_sessions | 1:N | `screening_sessions.scoring_config_id` | RESTRICT | Config used by a session is immutable |
| skills | skill_aliases | 1:N | `skill_aliases.skill_id` | CASCADE | |
| skills | skill_relations | 1:N | source/target skill id | CASCADE | |
| skills | job_requirements | 1:N | `job_requirements.skill_id` | SET NULL | Keep label if taxonomy row removed |
| skills | candidate_skills | 1:N | `candidate_skills.skill_id` | SET NULL | |
| jobs | upload_batches | 1:N | `upload_batches.job_id` | RESTRICT | |
| screening_sessions | upload_batches | 1:N | `upload_batches.screening_session_id` | SET NULL | |
| screening_sessions | resumes | 1:N | `resumes.screening_session_id` | SET NULL | Resume can be reassigned to a new session via re-match |
| upload_batches | resumes | 1:N | `resumes.upload_batch_id` | RESTRICT | |
| users | upload_batches | 1:N | `upload_batches.uploaded_by` | RESTRICT | |
| candidates | resumes | 1:N | `resumes.candidate_id` | CASCADE | Hard delete candidate → remove resumes (files deleted first by service) |
| resumes | processing_jobs | 1:N | `processing_jobs.resume_id` | CASCADE | Attempts history |
| resumes | resume_extractions | 1:1 | `resume_extractions.resume_id` | CASCADE | |
| candidates | candidate_skills | 1:N | `candidate_skills.candidate_id` | CASCADE | |
| candidates | candidate_experience | 1:N | `candidate_experience.candidate_id` | CASCADE | |
| candidates | candidate_education | 1:N | `candidate_education.candidate_id` | CASCADE | |
| candidates | candidate_certifications | 1:N | `candidate_certifications.candidate_id` | CASCADE | |
| candidates | candidate_projects | 1:N | `candidate_projects.candidate_id` | CASCADE | |
| candidates | candidate_notes | 1:N | `candidate_notes.candidate_id` | CASCADE | |
| users | candidate_notes | 1:N | `candidate_notes.author_id` | RESTRICT | |
| jobs | candidate_notes | 1:N | `candidate_notes.job_id` | SET NULL | |
| screening_sessions | candidate_job_matches | 1:N | `candidate_job_matches.screening_session_id` | CASCADE | |
| candidates | candidate_job_matches | 1:N | `candidate_job_matches.candidate_id` | CASCADE | |
| jobs | candidate_job_matches | 1:N | `candidate_job_matches.job_id` | RESTRICT | |
| resumes | candidate_job_matches | 1:N | `candidate_job_matches.resume_id` | RESTRICT | |
| candidate_job_matches | match_score_breakdowns | 1:6 | `match_score_breakdowns.match_id` | CASCADE | Up to 6 factors |
| candidate_job_matches | recruiter_reviews | 1:N | `recruiter_reviews.match_id` | CASCADE | |
| users | recruiter_reviews | 1:N | `recruiter_reviews.reviewer_id` | RESTRICT | |
| users | audit_logs | 1:N | `audit_logs.actor_id` | SET NULL | Audit rows remain if user removed |

## 2. Cardinality Summary

- One job has many requirements and many scoring config versions (only the
  latest is used for new sessions).
- One job has many screening sessions. One screening session has one config
  snapshot and many resumes and matches.
- One candidate has many resumes (versions) but at most one match per session.
- One match has up to six breakdown rows (one per active factor) and many
  review records.

## 3. Ownership and Scope Rules (for API authorisation)

| Entity | Scope rule |
|---|---|
| Job | Visible to Admin, HR Manager, all viewers. Recruiter sees jobs where `owner_id = user.id` or where a `screening_sessions.created_by = user.id` exists. |
| Resume file | Visible to roles that can view the job scope. |
| Candidate | Visible if visible in at least one job the user can see. |
| Notes | `is_private = true` → author only. `is_private = false` → users with job scope. |
| Audit log | Admin only. |

## 4. Deletion Behaviour

- **User:** deactivate only. Hard delete not exposed.
- **Job:** soft delete → `archived`; hard delete only if no sessions.
- **Resume:** soft delete; file hard-deleted by retention job or immediately on
  authorised delete; resume extraction row cascades.
- **Candidate:** soft delete when last resume deleted; hard delete in retention
  job.
- **Audit log:** kept 365 days, purged by retention task.
