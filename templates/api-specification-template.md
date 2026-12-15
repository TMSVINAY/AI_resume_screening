# <Domain> API

**Document ID:** API-XXX

## Endpoints Summary

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/api/v1/<resource>` | <purpose> | <role/scope> |

## Conventions

Follow `docs/04-api/api-overview.md` (envelope, error codes, pagination,
CSRF, rate limits).

---

## <METHOD> `/<path>`

**Purpose:** <one sentence>.  
**Auth:** <permission key + scope rule>.

### Request

Path/query parameters:

| Name | Type | Required | Rules |
|---|---|---|---|
| | | | |

Body (if any):
```json
{ }
```

### Validation Rules

| Field | Rule | Error |
|---|---|---|
| | | 422 with `details[].field` |

### Response

Success (status code):
```json
{ "data": { }, "meta": { "request_id": "..." } }
```

### Errors

| HTTP | Code | When |
|---|---|---|
| 401 | UNAUTHENTICATED | No valid session |
| 403 | FORBIDDEN | Role lacks permission |
| 404 | NOT_FOUND | Missing or out of scope |
| 409 | CONFLICT | <state conflict> |
| 422 | VALIDATION_ERROR | Field invalid |

### Side Effects

- Database tables written:
- Audit action:
- Background task (if any):

### Tests

- Happy path:
- Auth/role/scope:
- Validation:
- Edge cases:
