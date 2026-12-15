# Scope and Exclusions

**Document ID:** SCP-001

## 1. In Scope — Release 1

| Area | Included |
|---|---|
| Access | Login, logout, sessions, user management, 4 roles, audit log |
| Jobs | CRUD, requirements, skills, experience range, education, certifications, scoring config, status lifecycle |
| Uploads | Bulk PDF/DOCX upload, validation, duplicate detection, secure private storage, processing status, retry |
| Parsing | Text extraction (embedded + OCR fallback), structured extraction of personal data, skills, experience, education, certifications, projects, source references, confidence |
| Matching | Deterministic taxonomy + embedding matching, optional LLM assist, factor-based score, breakdown, evidence, confidence, summary |
| Candidates | Profiles, resume access, matching history, notes, shortlist status, review history, search/filter |
| Screening | Sessions, ranking, comparison views, failed-file list, CSV export |
| Reports | Job-wise report, statistics, score distribution, processing performance, recruiter activity, CSV export |
| Platform | Dashboards, responsive UI, Docker deployment, monitoring, backups |

## 2. Out of Scope — Release 1

| Item | Reason | Possible later phase |
|---|---|---|
| Candidate-facing portal or job application page | Not requested; ATS features are separate | Future |
| Email to candidates, automated notifications | Needs SMTP and templates; not core | Future |
| Interview scheduling, calendaring | Out of product goal | Future |
| Offer, onboarding, HRIS or payroll integration | Out of product goal | Future |
| Multi-tenant (multiple organisations in one deployment) | Assumption A-03: single organisation | Assessed in Phase 7 |
| Automatic rejection or ranking-based auto-filter actions | Violates BR-01 | Never |
| Native mobile apps | Responsive web is enough | Future |
| Multi-language UI | English only in release 1 | Future |
| PDF report export | CSV covers the need | Future |
| Video / demo deliverables from the legacy README | Documentation repo; no app yet | N/A |
| Real candidate data in the repository | Privacy | Never |

## 3. Boundary Cases and Decisions

| Case | Decision |
|---|---|
| Resume in language other than English | Process with same pipeline; extraction quality expected low; flag `needs_review`. Stretch goal: language detection. |
| Scanned image PDF with no OCR text | OCR fallback; if still low text, status `needs_review`, reason `low_text`. |
| Resume with multiple columns | Text order may be imperfect; flag low quality; recruiter can edit fields. |
| Candidate applies to two jobs | One candidate record; two match results (one per job session). |
| Same candidate uploads different resume version | New resume record; duplicate face check is out of scope; recruiter may merge later. |
| Job has no required skills | Required skills factor excluded; weights normalised. |
| Job description contains protected criteria ("only male candidates") | System ignores protected attributes in scoring; job description text is shown to the user as entered. A warning is shown if protected terms are detected (Phase 5 stretch). |

## 4. Assumptions (from PRD)

- A-01 Modern desktop browsers; mobile secondary.
- A-02 Resumes in English.
- A-03 Single organisation per deployment.
- A-04 Up to 5,000 resumes/month, 20 concurrent users.
- A-05 Optional LLM key; the product works without it.

## 5. Change Control

Any request to move an excluded item into scope must be recorded in
`docs/10-implementation/open-questions.md` and accepted by the product owner
before a phase document is edited.
