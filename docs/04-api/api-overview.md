# API Overview

**Document ID:** API-000

## 1. Conventions

| Item | Rule |
|---|---|
| Base URL | `/api/v1` |
| Format | JSON (UTF-8); file uploads `multipart/form-data` |
| Auth | Session cookie (`session_id`) issued at login; `HttpOnly; Secure; SameSite=Lax` |
| CSRF | State-changing requests (`POST`, `PUT`, `PATCH`, `DELETE`) must send header `X-CSRF-Token` matching the `csrf_token` cookie |
| Time | ISO 8601 UTC, e.g. `2026-12-15T10:30:00Z` |
| IDs | UUID strings |
| Unknown fields | Rejected with 422 |
| Pagination | Query `page` (default 1), `page_size` (default 20, max 100) |
| Sorting | `sort=-updated_at` (prefix `-` = descending); allowed fields per endpoint |
| Filtering | Query parameters per endpoint; unknown filters ignored is NOT allowed — return 422 |

## 2. Response Envelope

Success (resource):
```json
{ "data": { ... }, "meta": { "request_id": "..." } }
```

Success (list):
```json
{
  "data": [ ... ],
  "meta": { "page": 1, "page_size": 20, "total": 134, "request_id": "..." }
}
```

Error:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human readable message",
    "details": [ { "field": "title", "issue": "must be 3 to 120 characters" } ],
    "request_id": "..."
  }
}
```

## 3. Error Codes

| HTTP | `error.code` | Meaning |
|---|---|---|
| 400 | `BAD_REQUEST` | Malformed request |
| 401 | `UNAUTHENTICATED` | No valid session |
| 403 | `FORBIDDEN` | Authenticated but not allowed |
| 404 | `NOT_FOUND` | Resource missing or outside user scope |
| 409 | `CONFLICT` | State conflict (duplicate, job status, version) |
| 413 | `PAYLOAD_TOO_LARGE` | File or body too large |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | Wrong content type |
| 422 | `VALIDATION_ERROR` | Field validation failed |
| 429 | `RATE_LIMITED` | Too many requests; `Retry-After` header |
| 500 | `INTERNAL_ERROR` | Unexpected server error |
| 503 | `SERVICE_UNAVAILABLE` | Dependency down (Redis/storage) |

## 4. Common Headers

| Header | When |
|---|---|
| `X-Request-ID` | Response echoes request ID (generated if missing) |
| `Retry-After` | 429 responses |
| `X-CSRF-Token` | Required on mutations |

## 5. Permission Levels Used Below

`Admin` = admin; `HR` = hr_manager; `Rec` = recruiter; `Viewer` = viewer;
`Auth` = any authenticated user. `Scope` = record must be within the user's
data scope (see `docs/03-database/relationships.md` §3).

## 6. Document Map

| File | Domain |
|---|---|
| `authentication-api.md` | Auth, sessions, users |
| `job-management-api.md` | Jobs and scoring config |
| `resume-upload-api.md` | Upload batches, resumes, processing |
| `candidate-api.md` | Candidates, fields, notes |
| `screening-api.md` | Sessions, matches, reviews |
| `reporting-api.md` | Reports, exports, dashboard, audit |

## 7. Rate Limits

| Scope | Limit |
|---|---|
| Login | 10 per minute per IP |
| Upload | 100 files per hour per user |
| API general | 300 requests per minute per user |
| Report export | 10 per hour per user |
