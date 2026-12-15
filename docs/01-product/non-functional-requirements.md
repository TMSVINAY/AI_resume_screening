# Non-Functional Requirements

**Document ID:** NFR-001  
**Status:** Approved for planning

Each requirement has an ID and a verification method.

## 1. Performance (`NFR-PERF`)

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-PERF-01 | Read API response (list/detail) p95 | ≤ 300 ms at 20 concurrent users | Load test |
| NFR-PERF-02 | Upload acceptance (per file, after validation) p95 | ≤ 2 s | Test |
| NFR-PERF-03 | End-to-end processing per resume (text extract + extraction + match) p50 | ≤ 10 s for a 2-page digital PDF without LLM | Benchmark |
| NFR-PERF-04 | 50 resumes processed to ranked results | ≤ 2 minutes (p95) with 4 workers | Benchmark |
| NFR-PERF-05 | Page load (dashboard, first contentful paint) | ≤ 2 s on a 10 Mbps connection | Measure |
| NFR-PERF-06 | CSV export of 5,000 rows | ≤ 10 s | Test |
| NFR-PERF-07 | Database queries for candidate list | No N+1 queries; paginated ≤ 100 rows | Query review |

## 2. Scalability (`NFR-SCALE`)

| ID | Requirement | Target |
|---|---|---|
| NFR-SCALE-01 | Design volume | 5,000 resumes/month; 200,000 stored resumes |
| NFR-SCALE-02 | Peak upload batch | 100 files, 1 GB total |
| NFR-SCALE-03 | Workers scale horizontally | Add worker processes without code change |
| NFR-SCALE-04 | Storage | Object storage independent of app server disk |

## 3. Reliability (`NFR-REL`)

| ID | Requirement | Target |
|---|---|---|
| NFR-REL-01 | Availability target | 99.5% per month (single region) |
| NFR-REL-02 | Failed processing job retry | Automatic retry up to 2 times with backoff, then `failed` |
| NFR-REL-03 | Idempotent processing | Re-running the same file does not create duplicate candidate records |
| NFR-REL-04 | Database backups | Daily full + point-in-time recovery; see `docs/09-deployment/backup-and-recovery.md` |
| NFR-REL-05 | Graceful AI outage | Matcher falls back to deterministic mode; result still produced and flagged |

## 4. Security (`NFR-SEC`)

| ID | Requirement | Target |
|---|---|---|
| NFR-SEC-01 | Transport | HTTPS/TLS 1.2+ everywhere; HTTP redirects to HTTPS in production |
| NFR-SEC-02 | Authorisation | Server-side check on every endpoint and every record |
| NFR-SEC-03 | Input validation | All input validated by schema (Pydantic / Zod); reject unknown fields |
| NFR-SEC-04 | Password hashing | argon2id, memory ≥ 64 MB, iterations ≥ 3, parallelism 4 |
| NFR-SEC-05 | File upload | Magic-byte check, extension/MIME allowlist, size cap 10 MB, stored outside web root with random names |
| NFR-SEC-06 | Injection | Parameterised queries only; output encoding; no `eval` on input |
| NFR-SEC-07 | Secrets | Only in environment variables or a secret manager; never in git |
| NFR-SEC-08 | Security headers | CSP, X-Content-Type-Options, Frame-Options DENY, HSTS, Referrer-Policy |
| NFR-SEC-09 | Rate limits | Login 10/min per IP; upload 100 files/hour per user; API 300 req/min per user |
| NFR-SEC-10 | Vulnerabilities | No high/critical dependency findings at release; OWASP Top 10 checks in `docs/08-testing/security-testing.md` |
| NFR-SEC-11 | Audit | Login, user changes, job changes, resume access, review changes are logged |

## 5. Privacy (`NFR-PRIV`)

| ID | Requirement | Target |
|---|---|---|
| NFR-PRIV-01 | Data minimisation | Collect only fields needed for screening |
| NFR-PRIV-02 | Access to resumes | Authorised users only; signed URLs valid ≤ 5 minutes; every access logged |
| NFR-PRIV-03 | Logging | No resume text, email, phone or names in application logs |
| NFR-PRIV-04 | Retention | Configurable (default 180 days); hard delete job runs daily |
| NFR-PRIV-05 | Bias inputs | Scoring input model excludes protected attributes |
| NFR-PRIV-06 | AI providers | Resume text sent to an external LLM only when LLM mode is enabled; documented in settings |

## 6. Usability and Accessibility (`NFR-USE`)

| ID | Requirement | Target |
|---|---|---|
| NFR-USE-01 | Responsive | Works 360 px to 1920 px; primary flows optimised for ≥ 1024 px |
| NFR-USE-02 | Accessibility | WCAG 2.1 AA target: keyboard access, focus visible, labels, contrast ≥ 4.5:1 |
| NFR-USE-03 | Browser support | Latest 2 versions of Chrome, Edge, Firefox, Safari |
| NFR-USE-04 | Errors | Every error has a human message and a next action; includes a support-ready code |
| NFR-USE-05 | Language | English only in release 1 |

## 7. Maintainability (`NFR-MAINT`)

| ID | Requirement | Target |
|---|---|---|
| NFR-MAINT-01 | Architecture | Modular monolith with clear module boundaries |
| NFR-MAINT-02 | Typing | Python type hints on public functions; TypeScript strict mode |
| NFR-MAINT-03 | AI independence | Provider interface with at least one local/deterministic implementation |
| NFR-MAINT-04 | Versioned behaviour | Matcher version and scoring config version stored on every match |
| NFR-MAINT-05 | Tests | Unit tests for scoring; integration tests for APIs; AI evaluation set tests |
| NFR-MAINT-06 | Observability | Structured JSON logs with request ID; health endpoint; metrics endpoint |

## 8. Operability (`NFR-OPS`)

| ID | Requirement | Target |
|---|---|---|
| NFR-OPS-01 | Deployment | Container images; one-command deploy per environment |
| NFR-OPS-02 | Configuration | All config via environment variables; documented in `docs/09-deployment/configuration-management.md` |
| NFR-OPS-03 | Health | `/health` (liveness) and `/health/ready` (DB, Redis, storage) |
| NFR-OPS-04 | Migrations | Forward-only Alembic migrations, tested on a copy of production data |
| NFR-OPS-05 | Rollback | Previous image can be redeployed; migrations are backward compatible for one release |
