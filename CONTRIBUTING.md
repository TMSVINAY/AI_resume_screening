# Contributing

This repository is the single source of truth for requirements, architecture
and development instructions.

## 1. Who Can Change What

| Area | Change allowed by | Notes |
|---|---|---|
| `docs/01-product`, `docs/06-ai-and-matching` business rules | Product owner | Others propose changes via issues or `open-questions.md` |
| `docs/02-architecture`, `03-database`, `04-api` | Architects / tech leads | Record decisions as an ADR |
| `docs/10-implementation/phase-N` | Product owner + tech lead | Scope changes need a changelog entry |
| Application code (future `backend/`, `frontend/`) | NAAIORG agents | Only after the relevant phase is approved |
| `examples/` | Anyone | Synthetic data only |

## 2. Branch Policy (proposed)

- `main` — reviewed and released documentation.
- `dev` — integration branch for active work. NAAIORG agents work from `dev`.
- Feature branches — `docs/<topic>` or `phase-N/<task>`, merged into `dev` by
  pull request.

## 3. Documentation Rules

1. Write in short sentences. Use active voice. One idea per sentence.
2. Requirements must be specific and testable. Use IDs (`FR-JOB-03`,
   `NFR-SEC-02`). Do not use vague words like "good", "modern" or "fast"
   without a measurable target.
3. Do not state compliance (GDPR, SOC 2, ISO 27001) as fact. This project has
   not been certified or audited. Say "consider" or "map to".
4. Do not put real personal data in the repository. Use synthetic examples.
5. Do not put secrets or keys in the repository.
6. Keep cross-references valid. If you rename a file, update all links.
7. Do not create empty placeholder files. A file must have real content.

## 4. Adding an Architecture Decision

1. Copy `templates/architecture-decision-template.md` to a new file in
   `docs/02-architecture/architecture-decisions/` named `ADR-<number>-<short-title>.md`
   (for example `ADR-0006-audit-export-format.md`).
2. Use the next free number.
3. Set status: `Proposed`, `Accepted`, `Superseded` or `Rejected`.
4. Link the ADR from `docs/02-architecture/architecture-decisions/README.md`.

## 5. Unresolved Questions

If a requirement is unclear, add it to `docs/10-implementation/open-questions.md`
with the fields given there. Do not guess.

## 6. Code Rules (for future phases)

- Backend: Python 3.12, FastAPI, SQLAlchemy, Alembic, Pydantic.
- Frontend: Next.js (App Router) with TypeScript and Tailwind CSS.
- Formatting: see `.editorconfig`. Python uses ruff. TS uses ESLint and Prettier.
- Tests: pytest for backend, Vitest and Playwright for frontend.
- No secrets in code. Use environment variables and `.env.example`.
- Never log resume text or personal data.

## 7. Commit Messages (for future phases)

```
<phase>: <short imperative summary>

<optional body: what changed and why>
```

Example: `phase-2: add job requirements validation`

## 8. Pull Request Checklist

- [ ] The change matches an approved phase or document.
- [ ] No real personal data or secrets added.
- [ ] Cross-references updated.
- [ ] Acceptance criteria met (for code PRs).
- [ ] Changelog updated for notable changes.
