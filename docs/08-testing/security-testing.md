# Security Testing

**Document ID:** TST-005

The checklist is grouped by phase. Each item is Pass, Fail, or N/A with a note.
Evidence goes in the phase completion notes.

## 1. Phase 1 — Auth, RBAC, Sessions

| ID | Check | Expected |
|---|---|---|
| SEC-T1-01 | Password stored as argon2id | DB inspection: no plaintext, hash prefix `$argon2id$` |
| SEC-T1-02 | Password policy rejects short/common passwords | 422 |
| SEC-T1-03 | Lockout after 5 failed logins | Locked 15 min |
| SEC-T1-04 | Login error does not reveal whether email exists | Same message and status |
| SEC-T1-05 | Session cookie flags | HttpOnly, Secure in prod, SameSite=Lax |
| SEC-T1-06 | Session ID entropy ≥ 256 bits, opaque | Inspect cookie |
| SEC-T1-07 | Session expires on idle and absolute timeout | 401 |
| SEC-T1-08 | Logout revokes server session | Reuse fails |
| SEC-T1-09 | Deactivation revokes sessions immediately | 401 |
| SEC-T1-10 | CSRF: mutation without token | 403 |
| SEC-T1-11 | RBAC matrix: each role vs each endpoint | Matches SEC-001 table |
| SEC-T1-12 | Scope: recruiter B cannot access recruiter A's records | 404 |
| SEC-T1-13 | 403/404 responses do not leak data | No record content |
| SEC-T1-14 | Security headers present | CSP, HSTS, X-Frame-Options DENY, X-Content-Type-Options, Referrer-Policy |
| SEC-T1-15 | Login rate limit | 429 after 10/min/IP |
| SEC-T1-16 | User enumeration via `/users` forbidden to non-admin | 403 |
| SEC-T1-17 | Error responses have no stack traces or SQL | Inspect 500/422 bodies |
| SEC-T1-18 | Secrets not in repo | `git grep` for key patterns; `.env` absent |

## 2. Phase 2 — Jobs

| ID | Check | Expected |
|---|---|---|
| SEC-T2-01 | Job endpoints enforce HR/Admin for writes | Recruiter 403 |
| SEC-T2-02 | XSS in job title/description rendered safely | Escaped text |
| SEC-T2-03 | SQL injection strings in filters/title | Normal validation, no anomaly |
| SEC-T2-04 | Mass assignment (extra fields like `owner_id`) | 422 |
| SEC-T2-05 | Archived job hidden from recruiter list | Not listed |
| SEC-T2-06 | Scoring weights validation (negative, sum) | 422 |

## 3. Phase 3 — Upload and Storage

| ID | Check | Expected |
|---|---|---|
| SEC-T3-01 | Executable renamed `.pdf` | Rejected (magic bytes) |
| SEC-T3-02 | `.docm` / macro DOCX | Rejected |
| SEC-T3-03 | ZIP bomb DOCX | Rejected, no OOM |
| SEC-T3-04 | Path traversal filename | Random key; display escaped |
| SEC-T3-05 | Filename with HTML/script | Escaped in UI and headers |
| SEC-T3-06 | Password-protected file | `encrypted_file` |
| SEC-T3-07 | Oversized file and batch | 413 / per-file `too_large` |
| SEC-T3-08 | Unauthorised resume access | 403/404 |
| SEC-T3-09 | Signed URL expiry and tamper | 403 after expiry; invalid token 403 |
| SEC-T3-10 | Bucket not publicly readable | Direct public URL fails |
| SEC-T3-11 | Resume file access logged | `resume.viewed` / `resume.downloaded` rows |
| SEC-T3-12 | No PII in application logs for upload flow | Log inspection |
| SEC-T3-13 | Content-Disposition and nosniff on download | Correct headers |

## 4. Phase 4 — Candidate Data

| ID | Check | Expected |
|---|---|---|
| SEC-T4-01 | Candidate data scoped to job access | 404 outside scope |
| SEC-T4-02 | Private notes visible to author only | Filtered |
| SEC-T4-03 | Manual edit audit trail | `candidate.edited` without values |
| SEC-T4-04 | PII not in audit metadata | Inspection |
| SEC-T4-05 | Candidate list masks email | Masked in list |
| SEC-T4-06 | Prompt-injection text stored safely, not executed | Plain text |
| SEC-T4-07 | Search inputs parameterised | Injection strings safe |

## 5. Phase 5 — Matching

| ID | Check | Expected |
|---|---|---|
| SEC-T5-01 | Scoring input has no protected fields | Schema test |
| SEC-T5-02 | Invariance tests pass | Identical scores |
| SEC-T5-03 | LLM off by default; zero external calls | Network mock |
| SEC-T5-04 | LLM request masked (no name/email/phone) | Body inspection |
| SEC-T5-05 | LLM response validated; injection ignored | Fake score rejected |
| SEC-T5-06 | No auto-reject endpoint or threshold | Route list review |
| SEC-T5-07 | Breakdown endpoint scoped | 404 outside scope |

## 6. Phase 6 — Reports and Reviews

| ID | Check | Expected |
|---|---|---|
| SEC-T6-01 | Viewer cannot export | 403 |
| SEC-T6-02 | CSV formula injection | Prefix `'` |
| SEC-T6-03 | Report scope respected | Counts match scope |
| SEC-T6-04 | Recruiter activity report HR/Admin only | 403 |
| SEC-T6-05 | Bulk review limited to session matches | 422 others |
| SEC-T6-06 | Review audit rows present | Inspect |

## 7. Phase 7 — Production Readiness

| ID | Check | Expected |
|---|---|---|
| SEC-T7-01 | Dependency scan | No high/critical |
| SEC-T7-02 | Container runs non-root where possible | Inspect |
| SEC-T7-03 | DB, Redis, storage not internet-exposed | Port scan from outside |
| SEC-T7-04 | TLS configured, HTTP redirects | Check |
| SEC-T7-05 | Debug mode off, verbose errors off | Check responses |
| SEC-T7-06 | Backups encrypted and restorable | Restore drill |
| SEC-T7-07 | Retention cleanup verified | Jobs old data removed |
| SEC-T7-08 | Audit log append-only role | App DB role has no DELETE/UPDATE on `audit_logs` |
| SEC-T7-09 | Rate limits active in production config | Test |
| SEC-T7-10 | Secrets in secret manager/env, not images | Inspect config |
| SEC-T7-11 | OWASP Top 10 walkthrough | Notes per category |
| SEC-T7-12 | Log review for PII | Sample 200 lines |

## 8. Automated vs Manual

- Automated: all API-level tests above that can be scripted (authz matrix,
  CSRF, uploads, export, headers, injection, header checks).
- Manual: bucket exposure, port scan, dependency review, restore drill, log
  sampling, container config review.

## 9. Defect Severity

- High: auth bypass, data exposure, injection, arbitrary file read → fix before
  phase completion.
- Medium: missing header, weak audit, formula injection → fix before phase
  completion.
- Low: informational → note in phase file.
