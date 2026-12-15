# Test Strategy

**Document ID:** TST-001

## 1. Principles

- Test every requirement with an ID. Every acceptance criterion maps to a
  check.
- Prefer fast, focused tests: unit → integration → API → E2E. Use E2E only for
  main journeys.
- Security and AI behaviour need their own test suites, not only happy-path
  tests.
- Synthetic data only. Never use real resumes in tests.
- A phase is not done until its tests pass and the evidence is recorded in the
  phase file.

## 2. Test Levels

| Level | Tool | Scope | Where |
|---|---|---|---|
| Unit | pytest | Scoring engine, parsing helpers, validators, date/experience math, prompt builders | Backend `tests/unit/` |
| Integration | pytest + testcontainers or Docker services | DB queries, Redis queue, storage adapter, pipeline stage | Backend `tests/integration/` |
| API | pytest + httpx against running API | Auth, RBAC, validation, status codes, envelopes | Backend `tests/api/` |
| AI evaluation | Python script | Extraction and matching metrics on `examples/` | `scripts/evaluate_extraction.py` |
| Frontend unit | Vitest + Testing Library | Components, state, validation display | Frontend `tests/` |
| E2E | Playwright | Main journeys J-01 to J-05 | `e2e/` |
| Security | Manual checklist + automated tests | OWASP checks, authz matrix, upload abuse | `docs/08-testing/security-testing.md` |
| Performance | k6 or locust script | NFR-PERF targets | `tests/perf/` (Phase 7) |

## 3. Thresholds and Gates

| Gate | Requirement |
|---|---|
| Every phase | Unit + integration + API tests pass; no skipped tests without a reason |
| Phase 1 | Auth, RBAC and scope tests pass for all roles |
| Phase 3 | Upload validation and file security tests pass |
| Phase 4 | Extraction evaluation thresholds met (see AI docs) |
| Phase 5 | Matching accuracy, reproducibility, invariance, injection tests pass |
| Phase 6 | E2E main journeys pass |
| Phase 7 | Security checklist passed; performance targets measured |

## 4. Test Data

- `examples/synthetic-resumes/` — synthetic resumes (PDF/DOCX generated in
  Phase 3 scripts, markdown source in repo).
- `examples/sample-job-description/` — synthetic job.
- `examples/expected-screening-results/` — expected outputs.
- Test fixtures generate PDF/DOCX files at test time from synthetic text (no
  binary blobs needed in git for most tests; a few small sample files are
  allowed in `examples/`).
- Database fixtures: per-test transaction rollback or truncation.

## 5. Coverage Targets

| Area | Line coverage target |
|---|---|
| `app/scoring` | ≥ 95% |
| `app/auth`, `app/jobs`, `app/resumes` services | ≥ 85% |
| Pipeline modules | ≥ 80% |
| Overall backend | ≥ 80% (not a substitute for requirement tests) |

## 6. CI Pipeline (Phase 1 onward)

1. Lint and format check (ruff, eslint).
2. Type check (mypy/pyright, tsc).
3. Backend unit + integration + API tests with services.
4. Frontend unit tests.
5. Build both apps.
6. Phase 4+: extraction evaluation script.
7. Phase 7: security tests and E2E.

CI fails on any red step. Do not merge with failing tests.

## 7. Defect Handling

- Bug found → add a failing test first, then fix.
- Flaky tests must be fixed or removed with a note; no `sleep`-based waiting
  where a condition wait exists.

## 8. Test Documentation

Each test file has a module docstring linking the requirement IDs it covers.
Phase test results (pass counts, eval metrics, known gaps) go in the phase
completion notes.

## 9. Related

`test-scenarios.md`, `api-testing.md`, `ai-evaluation-testing.md`,
`security-testing.md`, `acceptance-criteria.md`.
