# Project Overview

## 1. Identity

| Field | Value |
|---|---|
| Project name | AI Resume Screening & Candidate Matching System |
| Category | AI-powered recruitment / HR technology |
| Repository | https://github.com/TMSVINAY/AI_resume_screening |
| Development branch | `dev` |
| Owner | TMSVINAY (product owner) |
| Development organisation | NAAIORG (autonomous AI development agents) |
| Current stage | Specification complete; implementation not started |

## 2. Problem Statement

Recruiters receive many resumes for each open role. Manual screening is slow and
inconsistent. Reviewers read resumes one by one, note skills and experience by
hand, and compare them against a job description from memory or a checklist.
Good candidates can be missed, and two reviewers can judge the same resume
differently.

## 3. Solution

A web platform where recruiters:

1. Create a job with requirements (skills, experience, education, certifications).
2. Upload resumes in bulk (PDF or DOCX).
3. Let the system extract candidate data with AI and NLP.
4. See a transparent match score per candidate, with matched skills, missing
   skills, unverified items, evidence, and confidence.
5. Read an AI-generated summary and add their own notes.
6. Shortlist or reject candidates. **The recruiter always decides.**

## 4. Business Goals (Measurable)

| ID | Goal | Target (first release) |
|---|---|---|
| BG-1 | Reduce screening time | Recruiter reviews 50 resumes in less than 15 minutes (manual baseline: about 2–3 hours) |
| BG-2 | Faster shortlist | Top 10 ranked candidates for a job visible within 2 minutes of upload completion for 50 resumes |
| BG-3 | Consistent evaluation | Every candidate for the same job is scored with the same versioned scoring configuration |
| BG-4 | Transparency | Every match score shows a factor-by-factor breakdown and the evidence behind it |
| BG-5 | Human control | Zero automatic hires or automatic rejections |

## 5. Core Business Rules (summary)

The full list is in `docs/01-product/business-rules.md`. The non-negotiable rules:

- **BR-01 Human decision.** AI output is an aid. A recruiter must shortlist or
  reject every candidate. No automatic rejection exists in the product.
- **BR-02 Not found is not absent.** A skill that was not extracted means "not
  found in this resume", not "candidate does not have it". The UI must say so.
- **BR-03 No protected attributes.** Names, photos, age, gender, nationality,
  religion, marital status and similar data must not affect the score.
- **BR-04 Explainable score.** Every score has a breakdown, matched and
  unverified items, confidence, and a scoring-config version.
- **BR-05 Private resumes.** Resume files are private. Access requires
  authentication and authorization, and every access is logged.
- **BR-06 No silent AI failure.** If an AI provider is unavailable, the system
  uses the documented fallback and marks the result with lower confidence or a
  per-factor "not assessed" status.

## 6. Primary Users

| Role | Description | Main goals |
|---|---|---|
| Admin | Manages users, roles, system settings | Control access, audit activity |
| HR Manager | Owns jobs and hiring outcomes | See job-wise pipeline and reports |
| Recruiter | Screens candidates for jobs | Upload resumes, review rankings, shortlist |
| Viewer (optional) | Read-only stakeholder | See reports only |

Details: `docs/01-product/user-personas.md`.

## 7. Modules

| Module | Purpose | Phase |
|---|---|---|
| Authentication and User Management | Login, logout, users, roles, sessions | 1 |
| Dashboard | Counts, recent activity, processing status | 6 (basic shell in 1) |
| Job Management | CRUD for jobs and requirements | 2 |
| Resume Management | Bulk upload, validation, dedupe, storage | 3 |
| Resume Parsing | Text extraction and structured candidate data | 3–4 |
| AI Candidate Matching | Scoring, explanation, summary | 5 |
| Candidate Management | Profiles, notes, history, resume view | 4 and 6 |
| Screening Results | Ranking and review workspace | 5–6 |
| Reports and Analytics | Job-wise reports, exports | 6 |

## 8. Out of Scope (first release)

- Job board posting, career-site hosting, email to candidates.
- Interview scheduling, offer management, onboarding.
- Payroll or HRIS integration.
- Automatic hiring or rejection decisions.
- Mobile native apps (the web UI is responsive).
- Multi-language UI (English only). Multi-language resume parsing is a stretch
  goal and not guaranteed in Phase 4.

## 9. Success Measures

- All Phase 1–7 acceptance criteria pass.
- Extraction accuracy on the synthetic evaluation set meets the thresholds in
  `docs/06-ai-and-matching/evaluation-and-benchmarking.md`.
- No high-severity security findings in `docs/08-testing/security-testing.md`.
- Recruiter can complete the full flow (job → upload → review → shortlist →
  export) without errors.

## 10. Key Decisions and Open Questions

See `docs/02-architecture/architecture-decisions/` for accepted decisions and
`docs/10-implementation/open-questions.md` for items that need product-owner
answers before or during a phase.

## 11. Document Relationships

| This document | Detailed in |
|---|---|
| Goals and rules | `docs/01-product/` |
| Architecture and stack | `docs/02-architecture/` |
| Data model | `docs/03-database/` and `docs/04-api/` |
| UI | `docs/05-ui-ux/` |
| AI behaviour | `docs/06-ai-and-matching/` |
| Security | `docs/07-security-and-compliance/` |
| Quality | `docs/08-testing/` |
| Operations | `docs/09-deployment/` |
| Delivery plan | `docs/10-implementation/` |
