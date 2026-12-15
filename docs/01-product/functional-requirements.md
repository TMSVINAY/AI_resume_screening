# Functional Requirements

**Document ID:** FR-001  
**Status:** Approved for planning  
**Convention:** `Must` = required for release 1. `Should` = required unless a
documented blocker. `Could` = optional. Each requirement must be testable.

---

## A. Authentication and User Management (`FR-AUTH`)

| ID | Requirement | Priority |
|---|---|---|
| FR-AUTH-01 | A user logs in with email and password. On success, the system creates a session with an HTTP-only, secure, SameSite cookie. | Must |
| FR-AUTH-02 | A user logs out. The session is revoked on the server immediately. | Must |
| FR-AUTH-03 | Passwords are stored only as argon2id hashes (minimum parameters in NFR-SEC-04). | Must |
| FR-AUTH-04 | Password policy: minimum 10 characters; reject the 10,000 most common passwords (or equivalent blocklist); no forced special-character rule. | Must |
| FR-AUTH-05 | Five failed logins for the same email within 15 minutes lock login for 15 minutes with a generic error message. | Must |
| FR-AUTH-06 | Sessions expire after 8 hours of inactivity or 24 hours absolute, whichever comes first. Logout and password change revoke all sessions. | Must |
| FR-AUTH-07 | Admin can create, edit, deactivate and reactivate users. Roles: `admin`, `hr_manager`, `recruiter`, `viewer`. | Must |
| FR-AUTH-08 | Inactive users cannot log in; deactivation revokes active sessions immediately. | Must |
| FR-AUTH-09 | Authorisation is enforced on the server for every endpoint and every record (role + ownership/scope check). Hiding UI controls alone is not sufficient. | Must |
| FR-AUTH-10 | Admin can force a password reset for a user (user receives or is given a one-time reset token valid for 30 minutes). | Should |
| FR-AUTH-11 | Optional self-service password reset by email if SMTP is configured; otherwise disabled with no broken UI. | Could |
| FR-AUTH-12 | Every user can view own profile and change own password (requires current password). | Must |

## B. Dashboard (`FR-DASH`)

| ID | Requirement | Priority |
|---|---|---|
| FR-DASH-01 | Dashboard shows total jobs and active jobs (status = Active) for the user's scope. | Must |
| FR-DASH-02 | Dashboard shows total resumes uploaded, candidates screened (completed matches), and candidates shortlisted. | Must |
| FR-DASH-03 | Dashboard shows screening statistics: average processing time per resume (last 7 days), success rate, failed files count. | Must |
| FR-DASH-04 | Dashboard shows the 10 most recent activities for the user's scope with time, actor and target. | Must |
| FR-DASH-05 | Dashboard shows current processing queue summary: queued, processing, failed counts. Clicking opens Processing status. | Must |
| FR-DASH-06 | Counts respect the user's data scope (recruiter sees own jobs; admin sees all). | Must |
| FR-DASH-07 | Dashboard refreshes counts at least every 60 seconds or on manual refresh. | Should |

## C. Job Management (`FR-JOB`)

| ID | Requirement | Priority |
|---|---|---|
| FR-JOB-01 | HR Manager or Admin creates a job with: title (required, 3–120 chars), description (required, 50–20,000 chars), department (optional), location (optional), status (Draft/Active/Paused/Closed/Archived). | Must |
| FR-JOB-02 | A job has required skills as a list (0–50 items). Each item has a skill name and a canonical taxonomy ID when matched. | Must |
| FR-JOB-03 | A job has preferred skills as a list (0–50 items). | Must |
| FR-JOB-04 | A job has minimum experience (years, 0–50, default 0) and maximum experience (years, 0–50, optional). Validation: max ≥ min. | Must |
| FR-JOB-05 | A job has education requirements: minimum level (None, Diploma, Bachelor, Master, PhD) and optional field of study. | Must |
| FR-JOB-06 | A job has required certifications as a list (0–20 items). | Must |
| FR-JOB-07 | A job has optional additional screening criteria (weight 0–100 each if used; text, max 20 items). | Should |
| FR-JOB-08 | A job has a scoring configuration: either the default weights (`docs/06-ai-and-matching/scoring-methodology.md`) or custom weights. Custom weights must total 100. | Must |
| FR-JOB-09 | HR Manager or Admin can edit an active job. Editing criteria affects only new screening sessions; existing session results keep the config version they used. | Must |
| FR-JOB-10 | Delete is a soft delete. A job with screening sessions becomes Archived; hard delete requires Admin and is blocked if sessions exist (must archive instead). | Must |
| FR-JOB-11 | Job listing supports search by title, filter by status, sort by updated date, and pagination (default 20 per page, max 100). | Must |
| FR-JOB-12 | Job detail shows criteria, counts (sessions, candidates), and list of screening sessions. | Must |
| FR-JOB-13 | Duplicate job titles are allowed but the user sees a warning before saving. | Could |
| FR-JOB-14 | HR Manager/Admin can extract suggested skills from pasted job description text into the required/preferred skill lists for review before saving. | Should |

## D. Resume Management (`FR-RES`)

| ID | Requirement | Priority |
|---|---|---|
| FR-RES-01 | A Recruiter, HR Manager or Admin uploads up to 100 files per batch. Accepted formats: PDF (`.pdf`) and DOCX (`.docx`). Maximum size 10 MB per file. | Must |
| FR-RES-02 | Each file is validated by extension, MIME type and content signature. A file with a mismatched type is rejected. | Must |
| FR-RES-03 | A file that is password-protected or corrupt is marked Failed with a specific reason code. Other files in the batch continue. | Must |
| FR-RES-04 | Duplicate detection: SHA-256 hash of file content within the same organisation/account. A duplicate is flagged and linked to the existing resume instead of stored again. | Must |
| FR-RES-05 | Upload history lists batches with: batch ID, uploader, timestamp, job, file count, accepted/rejected counts, processing status. | Must |
| FR-RES-06 | Processing status per file: `queued`, `validating`, `extracting_text`, `extracting_data`, `matching`, `completed`, `needs_review`, `failed`. Error reasons use the fixed code list in `docs/02-architecture/resume-processing-pipeline.md`. | Must |
| FR-RES-07 | Resume files are stored in private object storage; download or preview requires an authorised, short-lived signed URL or streamed endpoint. | Must |
| FR-RES-08 | A recruiter can retry a failed file (new processing job). Retry count and attempt history are recorded. | Must |
| FR-RES-09 | A recruiter can delete a resume before processing completes, or archive it per retention policy. Deletion is soft delete plus scheduled hard delete of file. | Should |
| FR-RES-10 | A recruiter can upload one resume directly to a candidate record for a specific job session. | Should |

## E. Resume Parsing (`FR-PARSE`)

| ID | Requirement | Priority |
|---|---|---|
| FR-PARSE-01 | Extract text from PDF: try embedded text layer first. If text layer has < 100 characters per page on average or the document is image-only, run OCR. | Must |
| FR-PARSE-02 | Extract text from DOCX including paragraphs and tables. | Must |
| FR-PARSE-03 | Extract: full name (or "Not found"), email, phone, location (city/region/country where present), links (LinkedIn/GitHub/portfolio) where present. | Must |
| FR-PARSE-04 | Extract technical skills and soft skills, normalised to the skill taxonomy, with source text span and confidence. | Must |
| FR-PARSE-05 | Extract professional experience: total years and a list of employment entries (company, title, start, end, current flag, duration, summary). | Must |
| FR-PARSE-06 | Extract education: list of entries (institution, degree level, field, start year, end year, grade if present). | Must |
| FR-PARSE-07 | Extract certifications: list (name, issuer where present, year where present). | Must |
| FR-PARSE-08 | Extract projects: list (name, description, technologies where present). | Should |
| FR-PARSE-09 | Every extracted item stores a source reference: page number and text snippet (B-box or character offset for PDF; paragraph index for DOCX) where available, and a confidence score 0.0–1.0. | Must |
| FR-PARSE-10 | "Not found" values are stored as null with extraction status `not_found`. They never count as negative evidence. | Must |
| FR-PARSE-11 | A recruiter can manually edit extracted fields; edits are stored with reviewer identity and timestamp and flagged `manually_edited = true`. | Must |
| FR-PARSE-12 | Total experience calculation: sum of work periods, merging overlaps, rounded to 0.1 year. If dates are missing, mark total experience as unverified and do not guess. | Must |
| FR-PARSE-13 | Extraction quality score per resume (based on text length, field coverage, confidence). Low quality sets status `needs_review`. | Must |

## F. AI Candidate Matching (`FR-MATCH`)

| ID | Requirement | Priority |
|---|---|---|
| FR-MATCH-01 | On completion of extraction, the system matches the candidate against the job of the screening session, using the session's scoring config version. | Must |
| FR-MATCH-02 | Matched skills: a required/preferred job skill is `matched` if found in candidate skills (exact or taxonomy synonym/alias match), `partial` if a related or parent/child skill exists (for example "React" vs "React Native" needs explicit rule), `not_found` if no evidence in resume. | Must |
| FR-MATCH-03 | Match score 0–100 with per-factor breakdown for: required skills, preferred skills, experience, education, certifications, other criteria. | Must |
| FR-MATCH-04 | Default weights: required skills 45, experience 20, education 10, certifications 10, preferred skills 10, other criteria 5. Weights are normalised over active factors. A factor with no job requirement is excluded and its weight is redistributed proportionally. | Must |
| FR-MATCH-05 | A `not_found` skill contributes 0 points but is labelled "Not found in resume — verify manually". It is not shown as "candidate lacks skill". | Must |
| FR-MATCH-06 | Each factor stores: earned points, max points, matched items, not-found items, unverified items, evidence snippets, and confidence. | Must |
| FR-MATCH-07 | Score is reproducible: same resume extraction, same job config version and same matcher version produces the same score. Matcher version is stored on the result. | Must |
| FR-MATCH-08 | AI usage is optional per deployment. The matcher runs fully with deterministic methods (taxonomy + embeddings). LLM enhances extraction/summary only, with fallback. | Must |
| FR-MATCH-09 | AI candidate summary: 80–200 words, generated from resume content only, neutral tone, no inferred sensitive traits. Factual claims limited to extracted data. Each summary is marked `ai_generated = true`. | Must |
| FR-MATCH-10 | Confidence per match: `high`, `medium`, `low`, derived from extraction quality, field coverage and evidence strength. Low confidence candidates are flagged for manual review. | Must |
| FR-MATCH-11 | Protected attributes (name, photo, age, gender, nationality, marital status, address) are not inputs to scoring. The scoring input model excludes them. | Must |
| FR-MATCH-12 | A recruiter can trigger a re-match of one or all candidates in a session after job criteria change (new matcher version). Old results are kept in history. | Should |

## G. Candidate Management (`FR-CAND`)

| ID | Requirement | Priority |
|---|---|---|
| FR-CAND-01 | Candidate profile shows contact info, summary, skills, experience, education, certifications, projects, total experience. | Must |
| FR-CAND-02 | Candidate profile links to the original resume (authorised preview/download). | Must |
| FR-CAND-03 | Candidate profile shows matching history: every job and session the candidate was matched against, with score and status. | Must |
| FR-CAND-04 | Skill comparison view: job skill vs candidate evidence, status (`matched`/`partial`/`not_found`), and source snippet. | Must |
| FR-CAND-05 | Recruiter notes: create, edit, delete own notes; Admin/HR can delete any note (soft delete). Notes are private to the job team unless shared. | Must |
| FR-CAND-06 | Shortlisting status per candidate per job session: `unreviewed`, `shortlisted`, `maybe`, `rejected`, `on_hold`. Default `unreviewed`. | Must |
| FR-CAND-07 | Human review history: every status change and field edit records reviewer, timestamp, old value, new value. | Must |
| FR-CAND-08 | Candidate search: by name, email, skill, minimum score, status, job. Paginated. | Must |
| FR-CAND-09 | Manual candidate creation is not required; candidates enter only through resume upload. Recruiter can merge two duplicate candidate records. | Could |

## H. Screening Results (`FR-SCR`)

| ID | Requirement | Priority |
|---|---|---|
| FR-SCR-01 | A screening session groups the results of one job and one batch upload (or a set of uploads). It is created automatically with the first upload for a job, or explicitly started by the recruiter. | Must |
| FR-SCR-02 | Results table: rank, candidate name, score, confidence, matched skills count, missing skills count, status, processing status. Sort by rank default; allow sort by score, status, date. | Must |
| FR-SCR-03 | Score breakdown panel per candidate: factor, earned/max, weight used, matched items, not-found items, unverified items, evidence. | Must |
| FR-SCR-04 | Ranking: candidates ordered by total score descending, then confidence, then upload time. Ties are shown with equal rank. | Must |
| FR-SCR-05 | Experience comparison: candidate total vs job minimum/maximum, with the calculation shown. | Must |
| FR-SCR-06 | Education comparison: candidate highest level vs required level, with field info. | Must |
| FR-SCR-07 | Failed files listed in a separate section with error reasons; not counted in ranking. | Must |
| FR-SCR-08 | Recruiter can change candidate status from the list (bulk shortlist/reject/maybe with confirmation). | Must |
| FR-SCR-09 | Export screening results as CSV (UTF-8 with BOM option) with defined columns (`docs/04-api/reporting-api.md`). | Must |
| FR-SCR-10 | A banner on every results view: "Scores are decision support only. Review candidates before making decisions." | Must |

## I. Reports and Analytics (`FR-REP`)

| ID | Requirement | Priority |
|---|---|---|
| FR-REP-01 | Job-wise candidate report: candidates, scores, status, review dates. | Must |
| FR-REP-02 | Screening statistics per job: total resumes, completed, failed, average processing time, average score, shortlist rate. | Must |
| FR-REP-03 | Candidate matching distribution: histogram of scores in bins of 10 (0–9 … 90–100). | Must |
| FR-REP-04 | Processing performance report: average time per stage (extraction, matching), failure counts by error code. | Should |
| FR-REP-05 | Recruiter activity report: uploads, reviews, status changes per user per date range (Admin/HR only). | Should |
| FR-REP-06 | Export reports to CSV. PDF export is out of scope for release 1. | Must (CSV) |
| FR-REP-07 | All reports respect the user's data scope and date filters. | Must |

## J. Administration and Settings (`FR-ADMIN`)

| ID | Requirement | Priority |
|---|---|---|
| FR-ADMIN-01 | Admin manages the skill taxonomy: view, add, edit aliases, deactivate. Seed taxonomy is provided in the implementation. | Should |
| FR-ADMIN-02 | Admin/HR configures default scoring weights for new jobs. | Must |
| FR-ADMIN-03 | Admin configures AI provider settings (provider name, model, enabled/disabled) via environment variables. UI displays current non-secret configuration. | Should |
| FR-ADMIN-04 | Admin configures resume retention period (default 180 days) and runs a manual cleanup. | Must |
| FR-ADMIN-05 | Admin views and exports audit log (filter by actor, action, date, entity). | Must |
| FR-ADMIN-06 | Settings page shows application version, matcher version and environment name. | Must |
