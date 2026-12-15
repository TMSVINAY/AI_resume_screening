# Configuration Management

**Document ID:** DEP-002

## 1. Rules

- All configuration is read from environment variables at process start.
- The repository contains `.env.example` with names and safe placeholder
  values only. Real `.env` files are git-ignored.
- Secrets are never placed in Docker images, frontend bundles, or logs.
- Invalid or missing required config stops startup with a clear error naming
  the variable (no values printed).

## 2. Backend Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `APP_ENV` | yes | `local` | `local`, `dev`, `staging`, `production` |
| `APP_VERSION` | no | `dev` | Shown in settings |
| `SECRET_KEY` | yes | — | Random 32+ bytes, used for signing tokens (CSRF HMAC etc.) |
| `DATABASE_URL` | yes | — | `postgresql+psycopg://user:pass@host:5432/dbname` |
| `REDIS_URL` | yes | — | `redis://host:6379/0` |
| `S3_ENDPOINT_URL` | yes | — | MinIO/S3 endpoint (internal) |
| `S3_BUCKET` | yes | `resumes` | Private bucket name |
| `S3_ACCESS_KEY` | yes | — | Secret |
| `S3_SECRET_KEY` | yes | — | Secret |
| `S3_REGION` | no | `us-east-1` | |
| `CORS_ORIGINS` | yes | `http://localhost:3000` | Comma-separated allowed origins |
| `SESSION_IDLE_HOURS` | no | `8` | |
| `SESSION_ABSOLUTE_HOURS` | no | `24` | |
| `MAX_UPLOAD_MB` | no | `10` | 1–25 |
| `MAX_FILES_PER_BATCH` | no | `100` | |
| `MATCHER_VERSION` | no | `m1.0` | Constant, changed with code |
| `EMBEDDING_MODEL` | yes (Phase 5) | `all-MiniLM-L6-v2` | Local path or model name |
| `EMBEDDING_MODEL_VERSION` | no | `v1` | Stored in evidence |
| `AI_LLM_ENABLED` | no | `false` | Master switch for LLM |
| `AI_LLM_BASE_URL` | if enabled | — | OpenAI-compatible endpoint or Ollama |
| `AI_LLM_API_KEY` | no | — | Optional for local endpoints; secret |
| `AI_LLM_MODEL` | if enabled | — | Model name |
| `AI_LLM_TIMEOUT_SECONDS` | no | `10` | |
| `LOG_LEVEL` | no | `INFO` | |
| `TRUSTED_PROXY_COUNT` | no | `1` | For real client IP behind proxy |
| `RETENTION_DAYS` | no | `180` | Initial default; settings override after first run |
| `BOOTSTRAP_ADMIN_EMAIL` | bootstrap only | — | Used by seed command |
| `BOOTSTRAP_ADMIN_PASSWORD` | bootstrap only | random | Never commit |

## 3. Frontend Variables

| Variable | Required | Description |
|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | yes | URL of API visible to the browser (e.g. `/api` proxy or full URL) |
| `NEXT_PUBLIC_APP_ENV` | yes | For display only |

No secrets in `NEXT_PUBLIC_*` variables. They are public.

## 4. Validation on Startup

Pydantic `Settings` class validates types, ranges and required values. List of
vars printed in error message when validation fails (names only).

## 5. Secrets Management by Environment

| Environment | Storage |
|---|---|
| Local | `.env` file (git-ignored) |
| Dev/staging/prod | Secret manager or platform secret store, injected as env vars |

Rotation: rotate `SECRET_KEY`, DB and storage credentials on schedule and after
any suspected exposure. Note that rotating `SECRET_KEY` invalidates CSRF/sign
tokens (sessions in Redis stay valid).

## 6. Configuration Changes in Runtime

| Setting | Stored | Change effect |
|---|---|---|
| Retention days | `system_settings` (API) | Next cleanup run |
| Default weights | `system_settings` | New jobs only |
| Max upload MB | `system_settings` + env cap | Immediate after reload |
| LLM enabled | env only | Restart required |
| Session timeouts | env only | Restart required |

## 7. `.env.example` (to be created in Phase 1)

The Phase 1 task includes creating `.env.example` at the repo root with every
variable above and placeholder values, without real secrets.
