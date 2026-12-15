# Phase 6 — Recruiter Workflow and Analytics

**Phase ID:** P6  
**Depends on:** Phase 5  
**Governing docs:** FR-CAND-05..07, FR-SCR-05/06/08/09, FR-REP, FR-DASH, BR-01/17, API-005/006, screens 02/09/11/12, DB-003 (§22, 25, 26)

## 1. Business Objective

Let recruiters act on screening results (shortlist, reject, notes) with a full
audit trail, and give HR managers dashboards and reports to monitor hiring
screening.

## 2. Functional Scope

- Review workflow: shortlist, maybe, on hold, reject with optional comment;
  review history; per-candidate and bulk status change.
- Watch out: status change is always a human action with identity recorded.
- Candidate notes: create, edit (own), delete (own or Admin/HR), private or
  shared with job team; notes tab on profile.
- Candidate profile review buttons (shortlist etc.) enabled in match context.
- Full dashboard: KPI cards, processing status, recent activities, 7-day stats.
- Reports: job report, screening statistics, score distribution, processing
  performance, recruiter activity; CSV exports.
- Viewer restrictions enforced in UI (no export, no review, no candidate
  profile).
- Export logging (`report.exported`).

## 3. Technical Scope

- Backend modules `reviews`, `notes`, `reports`, `dashboard`.
- Review service with validation and audit; bulk review.
- Report aggregation queries and CSV exporter with formula protection.
- Frontend: dashboard widgets, notes UI, review dialogs, bulk action bar,
  reports page with charts and export.

## 4. Dependencies

Phase 5 (matches and breakdowns). no open question blocks this phase; OQ-04
retention not needed here.

## 5. Backend Requirements

1. Endpoints:
   - `POST /matches/{id}/review`, `POST /screening-sessions/{id}/bulk-review`,
     `GET /matches/{id}/reviews` (per `screening-api.md`);
   - notes list/create/edit/delete (`candidate-api.md`);
   - dashboard summary + activities;
   - reports: job report, screening statistics, score distribution, processing
     performance, recruiter activity; exports per `reporting-api.md`.
2. Review validation: allowed statuses; comment ≤ 500 chars; permission and
   scope; reject from bulk requires comment; creates `recruiter_reviews` row
   and audit `review.changed`. Never auto-change status.
3. Notes: validation 1–4,000 chars; visibility rules (private → author only;
   shared → job scope); soft delete; audit `note.created/updated/deleted`
   without body text.
4. Reports: all aggregation in SQL; respect scope and filters; CSV columns
   exactly per API doc; formula-injection prefix; max 50,000 rows; export
   permission `report.export` (not Viewer); audit `report.exported` with rows
   and filters (no PII values).
5. Dashboard counts per scope; activities from `audit_logs` mapped to readable
   sentences (job titles allowed here — not PII; no candidate names in
   activity text). Processing queue counts by status.
6. Recruiter activity report restricted to HR/Admin (`report.activity`).
7. Processing performance report: stage durations from `processing_jobs` and
   processing meta; failure counts by error code.

## 6. Frontend Requirements

1. Dashboard (screen 02) complete widgets per spec: KPI cards, processing card,
   recent activity, 7-day stats; auto-refresh 60 s.
2. Results screen updates: bulk selection bar (Recruiter/HR/Admin only),
   review actions in drawer with comment field, confirm dialog for reject, CSV
   export button (hidden for Viewer), status filters active.
3. Candidate profile: notes tab complete (composer, list, visibility, edit/
   delete), review buttons enabled when match context; history tab populated.
4. Reports screen (screen 12): tabs, shared filters, charts with table
   alternative, export per tab, empty states.
5. Viewer UI: hidden review, notes, export; read-only lists.
6. Confirm dialogs for bulk reject per `page-specifications.md` §7.

## 7. Database Requirements

- Migration 6: `recruiter_reviews`, `candidate_notes` (if not in migration 3),
  indexes `ix_reviews_match`, `ix_notes_candidate_job`; add `reviewed_by`/
  `reviewed_at` denormalisation only if needed for reports (optional; derive
  from latest review row).
- No change to match tables except indexes needed for reports (`ix_match_rank`,
  status index already in migration 5).

## 8. API Requirements

`docs/04-api/screening-api.md` (review endpoints), `candidate-api.md` (notes
endpoints), `reporting-api.md` (dashboard, reports, exports). Update OpenAPI
snapshot.

## 9. Security Requirements

- Review actions require Rec/HR/Admin + job scope; viewer 403.
- Bulk review limited to session matches; 1–100 ids.
- CSV formula-injection protection test.
- Export permission and scope test; export audit row.
- Notes visibility filter tested (private notes not returned to other users).
- No PII in audit metadata, activity sentences, or logs.
- Security tests SEC-T6-01..06 pass.

## 10. Testing Requirements

- Unit: review validation, note visibility, CSV escaping, report aggregation.
- API: review change + history, bulk review limits, notes, all reports,
  exports, viewer 403, scope.
- Frontend: notes UI, bulk bar, report charts with table toggle, export states.
- E2E: J-01 full flow including review + notes + export; J-05 reports; viewer
  read-only; J-03 profile review.
- Report accuracy: counts match seeded sessions and matches.

## 11. Deliverables

- Review, notes, reports, dashboard backend modules + migration 6.
- Frontend dashboard widgets, review/notes UI, reports screen.
- CSV export implementation with tests.
- `phase-6/implementation-notes.md` with test results and gaps.

## 12. Out of Scope

- System settings tab, retention cleanup job, audit viewer UI (Phase 7).
- PDF export (not in release 1).
- Interview scheduling, emails (not in release 1).
- Performance tuning and hardening (Phase 7).

## 13. Acceptance Criteria

- [ ] Recruiter can change status with comment; review row and audit row
      written; history shown; no automatic status changes anywhere.
- [ ] Bulk review updates only selected matches in the session; reject requires
      comment; each change has a review row.
- [ ] Notes: create private/shared, edit own, delete own (HR/Admin any); private
      notes invisible to others.
- [ ] Dashboard shows all counts, processing status, recent activities, 7-day
      stats, respecting scope.
- [ ] All five reports return correct aggregates for seeded data; filters and
      scope respected.
- [ ] CSV exports contain documented columns; formula chars escaped; Viewer gets
      403; audit row written.
- [ ] Viewer UI hides export/review/notes; direct API calls are 403.
- [ ] UI matches screens 02/09/11/12 states.
- [ ] CI green; security tests SEC-T6 pass.

## 14. Definition of Done

All section 13 items checked; tests pass; security items pass; notes written;
no Phase 7 features implemented.

## 15. Completion Notes (fill on completion)

```text
Status: done | partial | blocked
Tests: <command> — N passed, M failed
Security checklist: <pass/fail per item>
Known gaps:
Decisions made:
```
