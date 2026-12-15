# Phase 7 — Security, Performance and Production Readiness

**Phase ID:** P7  
**Depends on:** Phase 6  
**Governing docs:** NFR-SEC/PERF/PRIV/OPS, SEC-002..006, TST-005 §7, DEP-001..005, FR-ADMIN-03..06, acceptance-criteria

## 1. Business Objective

Make the system safe and operable in production: harden security, prove
performance targets, add retention cleanup and monitoring, support backup and
restore, and complete final acceptance.

## 2. Functional Scope

- Retention cleanup job (daily Celery Beat) with settings and Admin "Run
  cleanup now"; deletion of expired resumes/files and orphaned candidates.
- System settings tab (screen 14): retention days, default weights, max upload
  MB, cleanup action; Integrations display tab.
- Audit log viewer page (`/admin/audit`) with filters and CSV export.
- Rate limits enforced in production for login, upload, general API, exports.
- Candidate data export action for data-subject requests (Admin) — depends on
  OQ-14; if unresolved, skip and note.
- Startup requeue scan for stuck `queued` resumes older than 5 minutes.
- Hardening pass: security headers, cookie flags, error handling, dependency
  scan, container non-root, no debug mode, internal-only services.
- Performance tests and fixes to meet NFR targets.
- Monitoring: metrics endpoint, alert rules, dashboards, runbook.
- Backup and restore scripts + restore drill in staging.
- Deployment documentation and checklists finalized.

## 3. Technical Scope

- Celery Beat service; retention task; cleanup service shared with manual
  delete.
- Reports/audit CSV export reuse the CSV exporter from Phase 6.
- Metrics instrumentation (`prometheus_client`), alert rules file
  (`deploy/monitoring/alerts.yml`), dashboard config (documented).
- Backup scripts (`scripts/backup_db.sh`, `scripts/backup_storage.sh`,
  `scripts/restore_db.sh`) and compose overrides.
- `tests/perf/` load test script (k6 or locust) for key endpoints.
- Documentation updates in `docs/09-deployment/` only by fixing errors found
  during work (record in notes; design changes need an ADR).

## 4. Dependencies

Phases 1–6 complete. Resolve OQ-04 (retention), OQ-08 (malware scan decision),
OQ-09 (hosting), OQ-10 (backup), OQ-14 (candidate export) before or during
this phase as needed. These can be recorded as "operator choice" with a
default recommended in the docs.

## 5. Backend Requirements

1. Retention cleanup per `privacy-and-retention.md` §3; idempotent; batched;
   file-first then DB; audit `retention.cleanup_ran`; Admin manual trigger
   endpoint (`POST /settings/retention-cleanup` — add to `reporting-api.md`
   via doc PR/notes); settings endpoints `GET/PUT /settings`.
2. Audit log endpoint (`GET /audit-logs`) and CSV export; Admin only.
3. Rate limiting middleware (Redis counters) per `api-overview.md` §7 and
   NFR-SEC-09; returns 429 with `Retry-After`.
4. Security headers finalized; production cookie flags; error responses with
   no stack traces.
5. `/metrics` on internal port; instrumentation per
   `monitoring-and-logging.md` §3.
6. Startup requeue scan for stale `queued` processing jobs (> 5 min) — requeue
   up to once, log `processing.requeued`.
7. DB role permissions: app role has no DELETE/UPDATE on `audit_logs`.
8. Candidate data export (if OQ-14 approved): Admin-only `GET
   /candidates/{id}/export` CSV of profile fields; audit `candidate.exported`.
9. Performance fixes to meet: read p95 ≤ 300 ms, upload accept ≤ 2 s,
   50-resume session ≤ 2 min p95 with 4 workers, CSV 5,000 rows ≤ 10 s.

## 6. Frontend Requirements

1. Settings screen System and Integrations tabs (screen 14), cleanup button and
   confirm dialog.
2. Audit log page `/admin/audit` with filters, pagination, CSV export.
3. Navigation: Audit log and Users/Skills items present per role.
4. Accessibility pass on main flows (keyboard, focus, labels); responsive check
   at 360 px and 1440 px.
5. Error/toast consistency pass; loading/empty states on all screens.

## 7. Database Requirements

- Migration 7: any remaining indexes from DB-005 (`ix_resumes_retention`,
  `ix_audit_created`, `ix_audit_actor`, `ix_audit_entity` if not created);
  DB role grants for append-only audit.
- Verify all check constraints and cascade behaviours with restore and delete
  tests.
- Migration dry-run on a restored copy of staging data.

## 8. API Requirements

Finalize OpenAPI; remove stale endpoints (if any); verify every documented
endpoint exists and every existing endpoint is documented. Snapshot updated.

## 9. Security Requirements

- SEC-T7-01..12 all pass and are recorded.
- Dependency scan: no high/critical findings (document accepted low/medium
  risks with reasons).
- Internal services not exposed; TLS; backups encrypted.
- OWASP Top 10 walkthrough notes.
- Final review of authz matrix and scope with tests.

## 10. Testing Requirements

- Full regression: all prior suite green; all E2E main journeys (J-01..J-06).
- Security checklist SEC-T7 with evidence.
- Performance tests: load 20 concurrent users for read endpoints; batch upload
  50 resumes; export 5,000 rows; record results.
- Restore drill in staging: measured RTO, discrepancies.
- Retention job integration test with time-travel fixtures.
- Accessibility checks (keyboard-only journey, contrast spot check).
- Responsive check at 360 px, 768 px, 1440 px.

## 11. Deliverables

- Cleanup job + settings + audit viewer + metrics + rate limits + backup
  scripts.
- Perf test script and results; restore drill report.
- Monitoring config and runbook; deployment checklist completed.
- `phase-7/implementation-notes.md` with final acceptance evidence; global
  acceptance criteria checklist filled in `docs/08-testing/acceptance-criteria.md`
  (or an attached acceptance report file in the phase folder).
- Release tag proposal.

## 12. Out of Scope

- New product features beyond FR-ADMIN-03..06 and fixes.
- Multi-tenancy, MFA, SSO, email notifications, PDF export, mobile apps.
- Changing scoring methodology (would need ADR and re-evaluation).

## 13. Acceptance Criteria

- [ ] Retention cleanup deletes expired resumes and files, respects settings,
      is idempotent, logs audit summary; manual trigger works for Admin.
- [ ] System settings tab saves retention/weights/max upload; validation
      enforced; cleanup button runs and reports result.
- [ ] Audit viewer lists/filters/paginates/exports; Admin only.
- [ ] Rate limits active for login, upload, API, export; 429 has Retry-After.
- [ ] Security checklist SEC-T7 fully recorded with evidence; no high/medium
      open items.
- [ ] Performance targets measured and met (record numbers); if any target is
      not met, the gap is documented with a plan and product-owner acceptance.
- [ ] Restore drill completed in staging and documented with times.
- [ ] Monitoring: `/metrics` works, alerts documented, runbook complete.
- [ ] All global acceptance criteria AC-01..AC-22 and AC-NF-01..10 pass and
      are checked.
- [ ] All E2E journeys pass; no PII in logs; no secrets in repo; no skipped
      tests without reason.
- [ ] Deployment checklist completed; release notes drafted in `CHANGELOG.md`.

## 14. Definition of Done

All section 13 items checked with evidence; final acceptance report written;
product-owner sign-off recorded; release tag proposed; CHANGELOG updated.

## 15. Completion Notes (fill on completion)

```text
Status: done | partial | blocked
Tests: <command> — N passed, M failed
Security SEC-T7: <pass/fail per item>
Performance: <measured numbers per NFR>
Restore drill: <date, RTO, discrepancies>
Open risks accepted by owner:
Known gaps:
Decisions made:
```
