# API Testing

**Document ID:** TST-003

## 1. Approach

- Test through HTTP against a running API (httpx or pytest + TestClient for
  fast checks). Database seeded per test module.
- Each endpoint has tests for: success, validation (422), auth (401), role
  (403), scope (404), not found (404), conflict where applicable (409).
- Assert the response envelope (`data`, `meta`, `error`) and the HTTP status.
- Assert that error responses contain `error.code`, `error.message`,
  `error.request_id` and never stack traces.
- Assert pagination meta and sort/filter behaviour.

## 2. Test Matrix

For every endpoint in `docs/04-api/`:

| Case | Check |
|---|---|
| Happy path | 200/201/202/204, response schema (Pydantic model validation) |
| Unauthenticated | 401 `UNAUTHENTICATED` |
| Wrong role | 403 `FORBIDDEN` |
| Out-of-scope record | 404 `NOT_FOUND` |
| Invalid field | 422 `VALIDATION_ERROR` with `details[].field` |
| Unknown field in body | 422 |
| Missing CSRF on mutation | 403 `CSRF_FAILED` |
| Rate limit exceeded | 429 with `Retry-After` |
| Resource missing | 404 |
| Conflict (duplicate, state) | 409 `CONFLICT` |
| Pagination | `meta.total`, page bounds, max page_size 100 |
| Sorting | Order verified with seed data |
| Filtering | Only matching rows returned; unknown filter → 422 |

## 3. Contract Checks

- Export OpenAPI from FastAPI; validate a snapshot test (`openapi.json`) so
  unintended changes fail CI. Snapshot is updated deliberately in the PR.
- Response fields are checked against the documented schemas. Any difference is
  a documentation bug or a code bug; fix the correct side.

## 4. Auth and CSRF Test Details

1. Login helper returns cookies + CSRF token.
2. Helper `client_for(role)` creates clients for admin, hr, recruiter, viewer.
3. Scope fixtures: recruiter A owns job 1; recruiter B owns job 2. Test that A
   gets 404 on B's job, session, resume, candidate, match, note.
4. Deactivation test: login, admin deactivates, next call returns 401.

## 5. File Upload API Tests

- Multipart with multiple files; check per-file results array order matches
  input order.
- Oversized request → 413.
- 101 files → 422.
- Wrong content type → 415.
- Duplicate flow with two requests.
- Signed URL: fetch URL, confirm file bytes match; tamper token → 403; wait
  expiry (or mock clock) → 403.

## 6. Report and Export Tests

- CSV parses with Python `csv`; header row matches documented columns.
- Formula prefix test: candidate named `=cmd()` is exported as `'=cmd()`.
- Row count equals filtered count.
- Export rate limit (10/hour) returns 429.

## 7. Pipeline and Worker Tests

- Enqueue and run task synchronously in test mode; statuses transition as in
  the pipeline document.
- Retry: force an exception; confirm attempt increments and terminal failure
  after 3.
- Idempotency: run twice; single candidate; manual edit preserved.

## 8. Health

- `/health` 200 when up.
- `/health/ready` 200 with all deps; simulate Redis down → 503.

## 9. Non-Functional

- Response times asserted loosely in tests (not brittle): read endpoints under
  500 ms in the test environment. Real targets are in Phase 7 performance
  tests.
- No PII in log capture (caplog test).

## 10. Test File Organisation

```text
backend/tests/
├── unit/
├── integration/
├── api/
│   ├── test_auth_api.py
│   ├── test_users_api.py
│   ├── test_jobs_api.py
│   ├── test_resumes_api.py
│   ├── test_candidates_api.py
│   ├── test_screening_api.py
│   ├── test_reports_api.py
│   └── test_conftest_fixtures.py
└── conftest.py
```
