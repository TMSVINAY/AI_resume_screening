# Product Requirements Document (PRD)

**Document ID:** PRD-001  
**Version:** 0.1.0  
**Status:** Approved for development planning  
**Owner:** Product Owner (TMSVINAY)

## 1. Product Vision

An AI-assisted screening workspace for recruiters. It turns a folder of mixed
resumes into a ranked, explained shortlist for a specific job. The recruiter
remains the decision maker.

## 2. Problem

- A recruiter may receive 50–500 resumes for one job.
- Manual reading takes 2–5 minutes per resume and is inconsistent between
  reviewers.
- Keyword search alone misses synonyms and context (for example "Postgres" and
  "PostgreSQL").
- Black-box AI scores are not trusted and can introduce bias.

## 3. Goals and Success Metrics

| ID | Goal | Metric | Target |
|---|---|---|---|
| BG-1 | Reduce screening time | Time for recruiter to review 50 resumes | ≤ 15 minutes |
| BG-2 | Fast ranked results | Time from last upload to ranked list (50 resumes, ≤ 5 MB each page-equivalent) | ≤ 2 minutes (p95) |
| BG-3 | Consistent scoring | All candidates in one screening session use one scoring config version | 100% |
| BG-4 | Transparency | Matches with a complete score breakdown | 100% |
| BG-5 | Human control | Automatic rejections or hires | 0 |
| BG-6 | Extraction quality | Field-level accuracy on synthetic benchmark set | See `docs/06-ai-and-matching/evaluation-and-benchmarking.md` |

## 4. Personas (summary)

- **Priya, Recruiter** — uploads resumes, reviews rankings, shortlists.
- **Arun, HR Manager** — creates jobs, checks reports, owns outcomes.
- **Meera, Admin** — manages users, roles and settings.
- **Sam, Viewer** — reads reports only.

Full details: `user-personas.md`.

## 5. Scope of Release 1 (MVP)

In scope:

1. Authentication, user management, RBAC, sessions.
2. Dashboard with counts and recent activity.
3. Job CRUD with requirements and screening criteria.
4. Bulk resume upload (PDF, DOCX) with validation, duplicate detection, storage.
5. Resume text extraction, OCR fallback for scanned PDFs, structured extraction.
6. Candidate profiles, search and filter.
7. Transparent candidate-job matching with score breakdown, matched and missing
   skills, unverified items, evidence and confidence.
8. AI candidate summary.
9. Screening results with ranking and human review workflow (shortlist, reject,
   maybe, notes).
10. Reports and CSV export.

Out of scope: see `scope-and-exclusions.md`.

## 6. Functional Modules

Detailed requirements: `functional-requirements.md`.

| Prefix | Module |
|---|---|
| FR-AUTH | Authentication and user management |
| FR-DASH | Dashboard |
| FR-JOB | Job management |
| FR-RES | Resume management |
| FR-PARSE | Resume parsing |
| FR-MATCH | AI candidate matching |
| FR-CAND | Candidate management |
| FR-SCR | Screening results |
| FR-REP | Reports and analytics |
| FR-ADMIN | Administration and settings |

## 7. Non-Functional Summary

Detailed requirements: `non-functional-requirements.md`.

| Area | Key target |
|---|---|
| Performance | API p95 < 300 ms for reads; upload accepted < 2 s |
| Availability | 99.5% per month (target, single region) |
| Security | OWASP ASVS Level 2 as the design baseline |
| Privacy | Resumes private by default; retention configurable |
| Usability | WCAG 2.1 AA target; responsive 360 px to 1920 px |
| Maintainability | Modular monolith; typed API; tests for core logic |

## 8. Key Business Rules

Summary below; full list with rationale in `business-rules.md`.

| ID | Rule |
|---|---|
| BR-01 | AI assists; a human makes every final decision. |
| BR-02 | "Not found" is not "does not have". |
| BR-03 | No protected attributes in scoring. |
| BR-04 | Every score is explainable with a breakdown and version. |
| BR-05 | Resume files are private and access is logged. |
| BR-06 | AI provider failure uses a documented fallback; no silent failure. |

## 9. Assumptions

| ID | Assumption | If wrong |
|---|---|---|
| A-01 | Users access via modern desktop browsers; mobile is secondary | Increase responsive scope |
| A-02 | Resumes are in English | Add language detection; see open question OQ-05 |
| A-03 | Initial deployment is for one organisation (single tenant) | Add tenant isolation; see OQ-06 |
| A-04 | Volume is up to 5,000 resumes per month and 20 concurrent users | Extend workers and storage |
| A-05 | An optional LLM provider key can be supplied | System runs fully on local/offline methods |

## 10. Constraints

- Backend and AI logic in Python (existing team skill and NLP ecosystem).
- The system must not require a paid AI API. Local or free options must work.
- Secrets stay in environment variables; never in the repository.

## 11. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Poor extraction on scanned or multi-column PDFs | Medium | High | OCR fallback, quality score, manual review flag |
| Bias in scoring | Medium | High | Name-blind scoring, bias tests, human review |
| AI provider cost or outage | Medium | Medium | Provider abstraction, deterministic fallback |
| Resume data leak | Low | Critical | Auth, object-level access checks, encryption, audit logs |
| Scope creep into full ATS | Medium | Medium | Out-of-scope list enforced per phase |

## 12. Release Criteria

Release 1 is ready when all Phase 1–7 acceptance criteria pass, the security
checklist has no open high-severity findings, and the product owner signs off
the definition of done in `docs/10-implementation/development-roadmap.md`.
