# Development Roadmap

**Document ID:** IMP-001

## 1. Phase Overview

| Phase | Name | Main outcome | Depends on |
|---|---|---|---|
| 1 | Project Foundation and Authentication | Secure login, roles, users, working skeleton app | — |
| 2 | Job Management | Jobs with structured requirements and scoring config | 1 |
| 3 | Resume Upload and Processing | Secure bulk upload, text extraction, status tracking | 2 |
| 4 | Candidate Management and Extraction | Structured candidate profiles from resumes | 3 |
| 5 | AI Matching and Screening | Transparent scores, breakdowns, summaries | 4 |
| 6 | Recruiter Workflow and Analytics | Reviews, shortlisting, reports, full dashboard | 5 |
| 7 | Security, Performance and Production Readiness | Hardening, monitoring, backup, final acceptance | 6 |

## 2. Phase Gates

A phase starts only when the previous phase's Definition of Done is met
(acceptance criteria checked, tests green, deliverables present, completion
notes written in the phase file).

```text
Phase 1 ──▶ Phase 2 ──▶ Phase 3 ──▶ Phase 4 ──▶ Phase 5 ──▶ Phase 6 ──▶ Phase 7
```

## 3. Sequencing Reason (why these boundaries)

- **1 before 2:** Everything needs authentication, roles and the DB foundation.
- **2 before 3:** A resume upload belongs to a job and a screening session;
  upload validation depends on job status rules.
- **3 before 4:** Structured extraction needs text extraction, storage and
  processing jobs. Phase 3 creates a candidate stub on upload so Phase 4 can
  fill it without schema surprises.
- **4 before 5:** Matching needs structured candidate data and the skill
  taxonomy. Evaluation of extraction is a Phase 4 gate before matching depends
  on it.
- **5 before 6:** Reviews and reports need match results and breakdowns.
- **7 last:** Hardening and operations need the complete system to test.

## 4. Cross-Cutting Work (owned by one phase, kept working later)

| Concern | Introduced in | Kept working by |
|---|---|---|
| CI (lint, type check, tests, build) | Phase 1 | Every phase |
| Docker Compose local env | Phase 1 | Every phase |
| Audit logging | Phase 1 (auth/user events) | Each phase adds its actions |
| Error format and request ID | Phase 1 | Every phase |
| API schema snapshot test | Phase 1 | Every phase |
| Seed data (roles, permissions, settings) | Phase 1 | Extended by 4 (taxonomy) |
| Design system components | Phase 1 (core) | Extended each phase |

## 5. Schedule Guidance (indicative, not a commitment)

| Phase | Indicative effort |
|---|---|
| 1 | 1–2 weeks |
| 2 | 1 week |
| 3 | 2 weeks |
| 4 | 2–3 weeks |
| 5 | 2–3 weeks |
| 6 | 1–2 weeks |
| 7 | 1–2 weeks |

## 6. Change Control on Phases

- A phase boundary change requires a note here, an update in
  `phase-index.md`, and a `CHANGELOG.md` entry.
- A new requirement that does not belong to any phase is added to
  `open-questions.md` first.

## 7. Definition of Done (all phases)

A phase is done when:

1. Every completion criterion in the phase file is checked and true.
2. Unit, integration and API tests for the phase pass in CI; no regressions in
   earlier phase tests.
3. Security items for the phase in `docs/08-testing/security-testing.md` pass.
4. Lint and type checks pass; builds succeed.
5. No secrets or real personal data added; no PII in logs.
6. API and UI match the documents (differences fixed in code or documented in
   `open-questions.md`).
7. Phase completion notes filled in: what was built, test results, metrics,
   known gaps, decisions made.
8. Product-owner review of the phase output (or recorded acceptance).

## 8. Final Acceptance (Phase 7)

All global acceptance criteria in `docs/08-testing/acceptance-criteria.md`
pass, security checklist has no open high/medium items, performance targets are
measured and recorded, restore drill passed, and the product owner signs off.
