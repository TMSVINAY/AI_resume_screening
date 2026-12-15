# Monitoring and Logging

**Document ID:** DEP-005

## 1. Logging Standard

- Structured JSON logs to stdout: `timestamp`, `level`, `service`, `event`,
  `request_id`, `user_id` (ID only), `route`, `status`, `duration_ms`,
  `error_code`.
- No PII: never log names, emails, phones, filenames (log `resume_id`),
  resume text, snippets, or tokens.
- Request ID: accepted from a trusted proxy header (`X-Request-ID`) or
  generated; returned in response header and error envelope.
- Log levels: `INFO` for requests and lifecycle, `WARNING` for handled failures
  (validation, retries), `ERROR` for unexpected errors (no traceback to client;
  trace in server logs without request body).

## 2. Key Events

| Event | Level | Fields |
|---|---|---|
| `http.request` | INFO | route, method, status, duration_ms |
| `auth.login` | INFO/WARN | result, user_id (failure no email) |
| `resume.upload` | INFO | batch_id, accepted, rejected, duplicate |
| `processing.stage` | INFO | resume_id, stage, duration_ms, status |
| `processing.failed` | ERROR | resume_id, stage, error_code |
| `ai.fallback` | WARN | task, reason (timeout/invalid/disabled) |
| `retention.run` | INFO | resumes_deleted, candidates_deleted, files_failed |
| `health.ready` | WARN on failure | component |

## 3. Metrics (Prometheus format `/metrics` on internal port)

| Metric | Type | Labels |
|---|---|---|
| `http_requests_total` | counter | method, route, status |
| `http_request_duration_seconds` | histogram | route |
| `processing_jobs_total` | counter | stage, result |
| `processing_duration_seconds` | histogram | stage |
| `queue_length` | gauge | queue |
| `llm_calls_total` | counter | result (success/timeout/disabled) |
| `llm_fallback_total` | counter | reason |
| `db_pool_in_use` | gauge | |
| `storage_errors_total` | counter | operation |

The metrics endpoint is internal only (not exposed publicly).

## 4. Health Endpoints

| Endpoint | Checks | Response |
|---|---|---|
| `/health` | Process alive | 200 `{status:"ok"}` |
| `/health/ready` | DB `SELECT 1`, Redis ping, storage head-bucket | 200 or 503 with component statuses (no secrets) |
| `/metrics` | Internal only | Prometheus text |

## 5. Alerts (minimum set)

| Alert | Condition | Severity |
|---|---|---|
| API down | `/health` fails 3 times in 1 min | Critical |
| DB unreachable | readiness fails DB | Critical |
| Redis unreachable | readiness fails Redis | Critical |
| Processing failure rate | > 20% of jobs failed in 15 min | Warning |
| Queue backlog | `queue_length > 200` for 10 min | Warning |
| Processing latency | p95 `processing_duration_seconds` > 60 s for 15 min | Warning |
| Disk usage | > 80% | Warning |
| Backup failed | no successful backup in 26 h | Critical |
| Cert expiry | TLS cert < 14 days | Warning |
| Elevate rate/limits | 429 count spike > 100/min | Info |
| Error rate | 5xx > 1% of requests in 5 min | Warning |

## 6. Dashboards (minimum)

1. API: requests, error rate, p95 latency.
2. Processing: queue length, stage durations, outcomes, error codes.
3. AI: LLM enabled status, call results, fallback counts.
4. System: DB pool, Redis, storage errors, disk.

## 7. Log Retention and Access

- Central log store retention 30 days (or as operator policy).
- Access limited to operators. Logs contain no PII so sharing is low risk, but
  still restrict.

## 8. Runbook Pointers

- High failure rate: check `processing.failed` error codes; check OCR/storage
  health; retry failed files from UI.
- Queue stuck: check worker logs, Redis connectivity, restart worker.
- LLM timeouts: fallback is automatic; confirm `fallback_used` counts; disable
  LLM if needed.
- DB slow: check pg_stat_statements, long locks, retention job timing.

## 9. Phase 7 Deliverables

- Metrics endpoint and instrumented handlers.
- Prometheus/Grafana config or equivalent documented.
- Alert rules file.
- Monitoring runbook added to deployment notes.
