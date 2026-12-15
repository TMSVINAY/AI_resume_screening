# Entity-Relationship Diagram

**Document ID:** DB-002

The diagram is Mermaid source. Render it in GitHub, VS Code or a Mermaid live
editor. A copy is also in `design/diagrams/er-diagram.mmd`.

```mermaid
erDiagram
  ROLES ||--o{ USERS : "has"
  ROLES ||--o{ ROLE_PERMISSIONS : ""
  PERMISSIONS ||--o{ ROLE_PERMISSIONS : ""

  USERS ||--o{ JOBS : "creates/owns"
  USERS ||--o{ UPLOAD_BATCHES : "uploads"
  USERS ||--o{ RECRUITER_REVIEWS : "reviews"
  USERS ||--o{ CANDIDATE_NOTES : "writes"
  USERS ||--o{ AUDIT_LOGS : "acts"

  JOBS ||--o{ JOB_REQUIREMENTS : "has"
  JOBS ||--|| JOB_SCORING_CONFIGS : "has"
  JOBS ||--o{ SCREENING_SESSIONS : "has"

  SKILLS ||--o{ SKILL_ALIASES : "has"
  SKILLS ||--o{ SKILL_RELATIONS : "source"
  SKILLS ||--o{ JOB_REQUIREMENTS : "referenced by"
  SKILLS ||--o{ CANDIDATE_SKILLS : "referenced by"

  SCREENING_SESSIONS ||--o{ UPLOAD_BATCHES : "groups"
  SCREENING_SESSIONS ||--o{ RESUMES : "processes"
  SCREENING_SESSIONS ||--o{ CANDIDATE_JOB_MATCHES : "produces"

  UPLOAD_BATCHES ||--o{ RESUMES : "contains"
  RESUMES ||--o{ PROCESSING_JOBS : "has attempts"
  RESUMES ||--|| RESUME_EXTRACTIONS : "produces"
  RESUMES }o--|| CANDIDATES : "belongs to"

  CANDIDATES ||--o{ CANDIDATE_SKILLS : "has"
  CANDIDATES ||--o{ CANDIDATE_EXPERIENCE : "has"
  CANDIDATES ||--o{ CANDIDATE_EDUCATION : "has"
  CANDIDATES ||--o{ CANDIDATE_CERTIFICATIONS : "has"
  CANDIDATES ||--o{ CANDIDATE_PROJECTS : "has"
  CANDIDATES ||--o{ CANDIDATE_NOTES : "has"
  CANDIDATES ||--o{ CANDIDATE_JOB_MATCHES : "matched in"

  CANDIDATE_JOB_MATCHES ||--o{ MATCH_SCORE_BREAKDOWNS : "breaks down"
  CANDIDATE_JOB_MATCHES ||--o{ RECRUITER_REVIEWS : "reviewed in"

  ROLES {
    uuid id PK
    varchar name UK
    varchar description
  }
  USERS {
    uuid id PK
    uuid role_id FK
    varchar email UK
    varchar password_hash
    varchar full_name
    varchar status
    timestamptz last_login_at
  }
  JOBS {
    uuid id PK
    varchar title
    text description
    varchar status
    uuid owner_id FK
    int min_experience_years
    int max_experience_years
    varchar min_education_level
  }
  JOB_REQUIREMENTS {
    uuid id PK
    uuid job_id FK
    varchar requirement_type
    varchar label
    uuid skill_id FK
    varchar priority
    numeric weight_within_factor
  }
  JOB_SCORING_CONFIGS {
    uuid id PK
    uuid job_id FK
    int version
    jsonb weights
    boolean is_default
  }
  SCREENING_SESSIONS {
    uuid id PK
    uuid job_id FK
    uuid scoring_config_id FK
    varchar scoring_config_version
    varchar matcher_version
    varchar status
    uuid created_by FK
  }
  RESUMES {
    uuid id PK
    uuid candidate_id FK
    uuid upload_batch_id FK
    uuid screening_session_id FK
    varchar original_filename
    varchar storage_key UK
    varchar sha256
    bigint size_bytes
    varchar processing_status
    varchar error_code
    numeric quality_score
    timestamptz last_activity_at
  }
  PROCESSING_JOBS {
    uuid id PK
    uuid resume_id FK
    varchar status
    int attempt
    varchar error_code
    timestamptz started_at
    timestamptz finished_at
  }
  RESUME_EXTRACTIONS {
    uuid id PK
    uuid resume_id FK
    text raw_text
    jsonb page_map
    varchar text_method
    jsonb extraction_meta
  }
  CANDIDATES {
    uuid id PK
    varchar full_name
    varchar email
    varchar phone
    varchar location
    jsonb links
    numeric total_experience_years
    varchar experience_status
    numeric extraction_quality
    timestamptz last_activity_at
  }
  CANDIDATE_SKILLS {
    uuid id PK
    uuid candidate_id FK
    uuid skill_id FK
    varchar display_name
    varchar skill_type
    numeric confidence
    varchar match_source
    jsonb source_ref
    boolean manually_edited
  }
  CANDIDATE_EXPERIENCE {
    uuid id PK
    uuid candidate_id FK
    varchar company
    varchar title
    date start_date
    date end_date
    boolean is_current
    numeric duration_years
    text summary
    jsonb source_ref
  }
  CANDIDATE_EDUCATION {
    uuid id PK
    uuid candidate_id FK
    varchar institution
    varchar degree_level
    varchar field_of_study
    int start_year
    int end_year
    jsonb source_ref
  }
  CANDIDATE_CERTIFICATIONS {
    uuid id PK
    uuid candidate_id FK
    varchar name
    varchar issuer
    int year
    jsonb source_ref
  }
  CANDIDATE_PROJECTS {
    uuid id PK
    uuid candidate_id FK
    varchar name
    text description
    jsonb technologies
    jsonb source_ref
  }
  CANDIDATE_NOTES {
    uuid id PK
    uuid candidate_id FK
    uuid author_id FK
    uuid job_id FK
    text body
    boolean is_private
  }
  CANDIDATE_JOB_MATCHES {
    uuid id PK
    uuid screening_session_id FK
    uuid candidate_id FK
    uuid job_id FK
    numeric total_score
    varchar confidence
    varchar shortlist_status
    varchar matcher_version
    text ai_summary
    boolean ai_summary_generated
    boolean fallback_used
  }
  MATCH_SCORE_BREAKDOWNS {
    uuid id PK
    uuid match_id FK
    varchar factor
    numeric weight_used
    numeric max_points
    numeric earned_points
    jsonb matched_items
    jsonb not_found_items
    jsonb unverified_items
    jsonb evidence
    varchar confidence
  }
  RECRUITER_REVIEWS {
    uuid id PK
    uuid match_id FK
    uuid reviewer_id FK
    varchar old_status
    varchar new_status
    timestamptz reviewed_at
  }
  UPLOAD_BATCHES {
    uuid id PK
    uuid job_id FK
    uuid screening_session_id FK
    uuid uploaded_by FK
    int file_count
    int accepted_count
    int rejected_count
  }
  AUDIT_LOGS {
    bigserial id PK
    uuid actor_id FK
    varchar action
    varchar entity_type
    uuid entity_id
    jsonb metadata
    timestamptz created_at
  }
```
