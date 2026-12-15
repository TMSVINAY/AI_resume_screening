# Phase Index

**Document ID:** IMP-002

Use this table to find which phase owns a feature. Details are in each phase
folder's `README.md`.

| Phase | Folder | Owns | Does not own (planned in) |
|---|---|---|---|
| 1 | `phase-1/README.md` | Repo scaffold; dev environment; Docker Compose; CI; DB base migration; roles/permissions/seed; login/logout/sessions; user management; RBAC middleware; audit log write path; app shell + side nav; login page; dashboard shell; profile/security settings; health endpoints; error envelope | Jobs (2); uploads (3); candidate data (4); matching (5); reviews/reports (6); hardening/monitoring (7) |
| 2 | `phase-2/README.md` | Jobs CRUD; requirements; skills lists; experience/education/certifications/other criteria; scoring config versions; job status lifecycle; job list/form/detail screens; suggest skills endpoint (taxonomy-free basic version) | Taxonomy seeding (4); upload (3) |
| 3 | `phase-3/README.md` | Screening session creation; bulk upload; validation; duplicate detection; object storage; processing jobs table + queue; PDF/DOCX text extraction; OCR fallback; quality score; error codes; retry; upload and processing status screens; candidate stub creation; processing UI polling | Structured extraction (4); matching (5) |
| 4 | `phase-4/README.md` | Skill taxonomy seed + admin; structured extraction (contact, skills, experience, education, certifications, projects, summary); source refs + confidence; experience totals; candidate profiles and child tables; manual edits; candidate list/search/filter; profile screen; extraction evaluation | Job matching (5); notes and review actions (6) |
| 5 | `phase-5/README.md` | Matching engine (all factors); weight normalisation; scoring config application; confidence; breakdowns; summaries (template + optional LLM); AI gateway + provider interface + fallback; matching run after extraction; re-match; results screen; breakdown drawer; comparison screen; bias/invariance tests; AI evaluation | Bulk review/bulk actions (6); reports (6); notes (6) |
| 6 | `phase-6/README.md` | Review workflow (shortlist/maybe/hold/reject) with comment and history; candidate notes; bulk review; full dashboard widgets; reports (all five + CSV export); viewer restrictions in UI; export logging | Security hardening, performance tuning, monitoring (7) |
| 7 | `phase-7/README.md` | Security hardening pass; rate limits; headers review; retention cleanup job + settings; system settings tab; persistent audit delete protection; performance tests and optimisation; integration/E2E completeness; monitoring metrics/alerts; backup/restore scripts + drill; deployment runbooks; final acceptance | Anything new in product scope |

## Conflict Rule

If two phase files appear to claim the same item, this index is the tie-breaker.
Report the conflict in `open-questions.md`.

## Legend

- **Phase N** = the only phase allowed to build that feature.
- Earlier phases must not add stubs for later phase features beyond what their
  own API contract needs (for example, Phase 3 creates empty candidate rows
  because `resumes.candidate_id` is required).

## Cross-Phase Requirement Trace

| Requirement prefix | Phase(s) |
|---|---|
| FR-AUTH-01..09, 12 | 1 |
| FR-AUTH-10..11 | 1 (reset token API; email only if SMTP configured) |
| FR-DASH-01..05 | 6 (shell in 1) |
| FR-JOB-01..11, 13 | 2 |
| FR-JOB-12 | 2 (detail), 3 (sessions tab data) |
| FR-JOB-14 | 2 (basic keyword version), enhanced in 5 |
| FR-RES-01..08, 10 | 3 |
| FR-RES-09 | 3 (delete), 7 (retention) |
| FR-PARSE-01..02 | 3 |
| FR-PARSE-03..09, 11..13 | 4 |
| FR-PARSE-10 | 4 |
| FR-MATCH-01..10, 12 | 5 |
| FR-MATCH-11 | 5 |
| FR-CAND-01..04, 08 | 4 |
| FR-CAND-05..07 | 6 |
| FR-CAND-09 | not in release 1 (Could) |
| FR-SCR-01..04, 07 | 5 |
| FR-SCR-05..06 | 5 |
| FR-SCR-08..10 | 6 (10 banner in 5) |
| FR-REP-01..07 | 6 |
| FR-ADMIN-01 | 4 |
| FR-ADMIN-02 | 2 |
| FR-ADMIN-03, 06 | 7 |
| FR-ADMIN-04, 05 | 7 (audit read UI; write path in 1) |
