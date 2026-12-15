# Acceptance Criteria

**Document ID:** TST-006

Global acceptance criteria for release 1. Phase-specific criteria are in each
phase file (`docs/10-implementation/phase-N/README.md`). A phase passes only
when its criteria and the applicable global criteria pass.

## 1. Functional Acceptance

| ID | Criterion | Verified by |
|---|---|---|
| AC-01 | Admin, HR Manager, Recruiter and Viewer can log in; each sees only allowed pages and actions | RBAC API tests + E2E |
| AC-02 | HR Manager can create a job with skills, experience, education, certifications and custom weights; weights must total 100 | API tests + E2E |
| AC-03 | Recruiter can upload 100 PDF/DOCX files; invalid files are reported per file without blocking valid files | API + E2E |
| AC-04 | Duplicate files are detected by hash and linked, not stored twice | API test |
| AC-05 | A resume processes through validation, text extraction (with OCR fallback), structured extraction and matching, with status visible | Integration + E2E |
| AC-06 | Candidate profile shows name, email, phone, location, skills, experience, education, certifications, projects, total experience; missing values show "Not found" and never block | API + E2E |
| AC-07 | Every extracted field with a source stores page + snippet; UI can show evidence | API test |
| AC-08 | Matching produces a 0–100 score with per-factor breakdown, weights, matched, not-found, unverified, evidence, confidence, matcher and config version | API + unit tests |
| AC-09 | Not-found skills are labelled "Not found in resume — verify manually" and never as "lacks skill" | UI check + API text test |
| AC-10 | Job with no requirement for a factor → weight redistributed; sum of max points = 100 | Unit test |
| AC-11 | Re-running matching gives identical scores | Unit test |
| AC-12 | Protected attribute variants give identical scores | Fairness test |
| AC-13 | AI summary is 80–200 words, uses resume facts only, badged AI or Template, falls back on provider failure | Unit + mock tests |
| AC-14 | Recruiter can shortlist, mark maybe, hold, reject with comment; review history records reviewer and time; no automatic changes exist | API + E2E |
| AC-15 | Screening results are ranked by score, then confidence, then upload time; ties share rank | Unit + E2E |
| AC-16 | CSV export contains documented columns, respects filters and scope, and protects against formula injection | API test |
| AC-17 | Dashboard shows total/active jobs, total resumes, candidates screened, shortlisted, processing status, recent activity | E2E |
| AC-18 | Reports show job-wise data, statistics, score distribution, processing performance, recruiter activity (HR/Admin) | E2E |
| AC-19 | Admin can create, edit, deactivate users and manage skills and settings | E2E |
| AC-20 | Retention cleanup deletes old resumes and files, logs the result, and respects settings | Integration test |
| AC-21 | Audit log records the documented actions without PII | API + inspection |
| AC-22 | The system works with LLM disabled and requires no paid AI key | Config test |

## 2. Non-Functional Acceptance

| ID | Criterion | Target |
|---|---|---|
| AC-NF-01 | Read API p95 | ≤ 300 ms at 20 users |
| AC-NF-02 | Upload acceptance p95 | ≤ 2 s per file |
| AC-NF-03 | 50-resume batch to ranked list | ≤ 2 min p95 (4 workers) |
| AC-NF-04 | Extraction metrics on synthetic set | Meet thresholds in evaluation doc |
| AC-NF-05 | No high/critical security findings | Security checklist |
| AC-NF-06 | Accessible primary flows | Keyboard-only main journey works; contrast checked |
| AC-NF-07 | Responsive at 360 px and 1440 px | No horizontal scroll; main actions usable |
| AC-NF-08 | No PII in logs | Log sample inspection |
| AC-NF-09 | Health endpoints behave | `/health`, `/health/ready` |
| AC-NF-10 | Docs match behaviour | API schema snapshot test and doc review |

## 3. Documentation Acceptance

| ID | Criterion |
|---|---|
| AC-DOC-01 | README explains how NAAIORG agents find phase docs and rules |
| AC-DOC-02 | Each phase has scope, dependencies, deliverables, out-of-scope, acceptance criteria, DoD |
| AC-DOC-03 | No contradictions across docs (validated in final check) |
| AC-DOC-04 | No real personal data or secrets in the repository |
| AC-DOC-05 | No application code exists in the repository (specification phase) |

## 4. Release Sign-Off

| Role | Sign-off |
|---|---|
| Product owner | Accepts release scope and quality |
| Tech lead | Confirms technical criteria and security checklist |
| Operations | Confirms deployment, backup and monitoring runbooks |

Record sign-off results in `CHANGELOG.md` with a release entry.
