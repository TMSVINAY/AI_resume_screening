# AI Resume Screening & Candidate Matching System

A specification repository for an AI-powered recruitment platform. HR teams and
recruiters upload resumes, create jobs, extract candidate information, and
compare candidates with job requirements. The system produces a transparent
match score, matched and missing skills, and an AI summary. **Recruiters make
all hiring decisions.**

> **This repository contains documentation only. No application code exists yet.**
> Do not add application code, database migrations or dependencies until a phase
> in `docs/10-implementation/` is approved for development.

---

## 1. For NAAIORG Development Agents — Start Here

NAAIORG agents receive this repository URL and branch (`dev`). Read the files in
this order before writing any code.

| Step | Read this | Why |
|---|---|---|
| 1 | This README | Rules, boundaries, map |
| 2 | `PROJECT_OVERVIEW.md` | One-page product summary and goals |
| 3 | `docs/10-implementation/phase-index.md` | Which phase you are in, and what each phase owns |
| 4 | `docs/10-implementation/development-roadmap.md` | Phase order, dependencies and gates |
| 5 | `docs/10-implementation/phase-N/README.md` | The full requirement for your phase |
| 6 | Referenced docs in `docs/01-*` to `docs/09-*` | Detailed rules for your phase |
| 7 | `docs/02-architecture/architecture-decisions/` | Decisions that are already fixed |
| 8 | `docs/10-implementation/phase-N/README.md` → "Acceptance Criteria" and "Definition of Done" | How your work is judged |

**Rules for agents:**

1. Work on **one phase only**. Each phase lists explicit out-of-scope items. Do
   not build them early.
2. Follow the documents. Do not invent business behaviour. If a requirement is
   unclear or missing, record it in `docs/10-implementation/open-questions.md`
   and stop that item. Do not guess silently.
3. Do not change files in `docs/` to match your code. Docs are the source of
   truth. If a doc is wrong, log it in `open-questions.md`.
4. Do not calculate suitability from protected or personal traits: name, photo,
   age, gender, nationality, religion, marital status, address details beyond
   region, or any proxy. See `docs/06-ai-and-matching/bias-and-fairness.md`.
5. AI output helps recruiters. It never auto-rejects or auto-hires.
6. Never commit real resumes, personal data, API keys, passwords or secrets.
   Use synthetic data from `examples/synthetic-resumes/` only.
7. Every phase must pass its own acceptance criteria and Definition of Done
   before the next phase starts.

**Branch policy (proposed):** `dev` is the integration branch for development.
`main` is for reviewed, released documentation. Open a pull request from a
feature branch into `dev`. See `CONTRIBUTING.md`.

---

## 2. Repository Map

```text
.
├── README.md                      This file
├── PROJECT_OVERVIEW.md            Product summary, goals, core rules
├── CHANGELOG.md                   Change history of the documentation
├── CONTRIBUTING.md                How to change docs and code
├── LICENSE                        MIT (proposed — see open questions)
├── .gitignore  .editorconfig      Repository hygiene
│
├── docs/
│   ├── legacy/                    Archived original README
│   ├── 01-product/                PRD, personas, journeys, FRs, NFRs, rules, scope
│   ├── 02-architecture/           System, stack, components, data flow, AI, security, ADRs
│   ├── 03-database/               Schema, ER diagram, tables, relationships, indexing
│   ├── 04-api/                    REST API contract per domain
│   ├── 05-ui-ux/                  Design system, navigation, pages, components
│   ├── 06-ai-and-matching/        Parsing, extraction, matching, scoring, ethics
│   ├── 07-security-and-compliance/ Auth, data protection, retention, uploads, audit
│   ├── 08-testing/                Strategy, scenarios, API, AI, security, acceptance
│   ├── 09-deployment/             Environments, config, deployment, backup, monitoring
│   └── 10-implementation/         Roadmap, phase index, phases 1–7, open questions
│
├── design/                        Wireframe/mockup/screenshot/asset registers
│   └── diagrams/                  Mermaid source diagrams
├── examples/                      Synthetic JD, resumes and expected outputs
└── templates/                     Reusable document templates
```

---

## 3. Product Summary

- **Who uses it:** HR managers, recruiters, system administrators.
- **Main flow:** create job → upload resumes (PDF/DOCX) → parse and extract
  candidate data → match against job requirements → review scores, skills gap
  and AI summary → shortlist or reject (human decision) → view reports.
- **Core rules:**
  - Human-in-the-loop. The system assists; it does not decide.
  - Transparent scoring with a breakdown and evidence for every score.
  - "Not found in resume" is never treated as "candidate lacks this skill".
  - Configurable scoring weights, documented defaults, and an explanation of
    why each weight exists.
- **Target stack (recommended, see ADR-0001):** Next.js (TypeScript) frontend,
  FastAPI (Python) backend, PostgreSQL 16 + `pgvector`, Redis + Celery workers,
  S3-compatible object storage. Details in
  `docs/02-architecture/technology-stack.md`.

---

## 4. Documentation Index

| Folder | Key documents |
|---|---|
| `docs/01-product` | `product-requirements.md`, `functional-requirements.md`, `non-functional-requirements.md`, `business-rules.md` |
| `docs/02-architecture` | `system-architecture.md`, `technology-stack.md`, `ai-architecture.md`, `resume-processing-pipeline.md`, `security-architecture.md` |
| `docs/03-database` | `database-design.md`, `entity-relationship-diagram.md`, `table-definitions.md` |
| `docs/04-api` | `api-overview.md`, plus one file per domain |
| `docs/05-ui-ux` | `design-guidelines.md`, `navigation-structure.md`, `page-specifications.md`, `screens/*` |
| `docs/06-ai-and-matching` | `matching-algorithm.md`, `scoring-methodology.md`, `explainability.md`, `bias-and-fairness.md` |
| `docs/07-security-and-compliance` | `authentication-and-authorization.md`, `resume-data-protection.md`, `file-upload-security.md`, `audit-logging.md` |
| `docs/08-testing` | `test-strategy.md`, `acceptance-criteria.md`, `ai-evaluation-testing.md` |
| `docs/09-deployment` | `environment-strategy.md`, `deployment-architecture.md`, `backup-and-recovery.md` |
| `docs/10-implementation` | `development-roadmap.md`, `phase-index.md`, `phase-1`…`phase-7`, `open-questions.md` |

---

## 5. Project Status

| Item | Value |
|---|---|
| Stage | Specification complete; implementation not started |
| Branch | `dev` |
| Phases defined | 7 |
| Phases implemented | 0 |
| Sample data | `examples/` (synthetic only) |

See `CHANGELOG.md` for the history of this repository.
