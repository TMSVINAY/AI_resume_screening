# Phase 2 — Job Management

**Phase ID:** P2  
**Depends on:** Phase 1  
**Governing docs:** FR-JOB, BR-18/19, DB-003 (§5–7), DB-004, API-002, screens 03/04/05, scoring-methodology §1/§2/§7

## 1. Business Objective

Let HR managers define jobs with structured criteria and a documented scoring
configuration, so screening can compare candidates consistently.

## 2. Functional Scope

- Create, edit, view, list, search, filter jobs (status, title).
- Job fields: title, description, department, location, requirements: required
  skills, preferred skills, certifications, other criteria, experience range,
  education level and desired field.
- Scoring configuration: default weights or custom weights (sum 100), partial
  credit value; versioned config.
- Job status lifecycle: draft → active → paused → closed → archived, with
  allowed transitions; archived can be restored by Admin to draft.
- Soft delete / archive rules; hard delete only Admin with zero sessions.
- Job detail page with Overview / Sessions (empty placeholder until Phase 3) /
  Scoring tabs.
- Basic "suggest skills" endpoint: keyword/taxonomy-free list extraction from
  description text (exact dictionary version comes in Phase 4).

## 3. Technical Scope

- Backend modules `jobs` (service, router, validation, scoring config service).
- Frontend: job listing, job form (tabs Details/Requirements/Scoring with
  weight total validation), job detail, status change menu, confirm dialogs.
- Skill inputs stored as `job_requirements` labels with `skill_id = null` in
  this phase; taxonomy resolution is added in Phase 4 when the taxonomy exists
  (the API shape already includes `skill_id` and `matched_taxonomy`).

## 4. Dependencies

Phase 1 (auth, RBAC, DB, shell, audit). OQ-12 (default weights) is a product
confirmation, not a blocker; defaults from `scoring-methodology.md` are used.

## 5. Backend Requirements

1. Implement `job-management-api.md` endpoints: list, create, get, patch,
   delete, status, get/put scoring config, suggest-skills.
2. Validation exact as the API doc: title 3–120, description 50–20,000, list
   limits (50/50/20/20), duplicates, experience range, weights sum 100,
   partial_credit 0–1.
3. Status transition table enforced (409 on invalid); upload-blocking statuses
   not applicable yet but status stored correctly.
4. Scoring config versioning: first save version 1; if a config row is
   referenced by a screening session (table exists from Phase 3 but empty now),
   editing creates a new version; otherwise update in place. Implement the
   version check now against `screening_sessions` (relation can be added in
   migration but unused until Phase 3).
5. Scope: recruiter sees jobs where `owner_id = user.id` (no sessions yet).
   Recruiter cannot create/update. Viewer read-only.
6. Audit events: `job.created`, `job.updated`, `job.status_changed`,
   `job.archived`, `job.deleted`, `job.scoring_updated`.
7. Duplicate title warning: response `meta.warning` when another non-deleted
   job has the same title (case-insensitive).
8. suggest-skills: extract candidate skill phrases from description (simple
   keyword list against a built-in common tech list in this phase; returns
   `source: "taxonomy"` placeholder or `"rules"`). Suggestions not saved.

## 6. Frontend Requirements

1. Screen 03 job listing with filters, sort, pagination, empty/error states,
   role-specific actions.
2. Screen 04 job form with tabs, validation messages, scoring editor with
   live total, reset to defaults, suggest-skills flow (show suggestions with
   checkboxes to add to required or preferred lists; user confirms).
3. Screen 05 job detail with tabs; sessions tab shows empty state "No
   screening sessions yet." and disabled upload note (until Phase 3).
4. Status change menu with allowed transitions and confirmations.
5. Role visibility: New/Edit/Status only for HR/Admin; Viewer read-only.

## 7. Database Requirements

- Migration 2: `jobs`, `job_requirements`, `job_scoring_configs`,
  `screening_sessions` (table created now per DB-003; used in Phase 3),
  plus indexes for jobs and requirements.
- Check constraints: status, requirement_type, education level, weights as JSONB
  (validated in app and unit-tested), experience range.
- No taxonomy tables yet.

## 8. API Requirements

All endpoints and schemas in `docs/04-api/job-management-api.md`.
OpenAPI snapshot updated deliberately with documentation reference.

## 9. Security Requirements

- Write endpoints restricted to HR/Admin (server-side).
- Recruiter scope check for reads/listing.
- XSS-safe rendering of title/description (React text rendering; no HTML
  rendering of description).
- Mass-assignment protection: only documented fields accepted; `owner_id`
  cannot be set by client.
- Validation of all inputs; SQL via ORM.
- Audit events as above.
- Security tests SEC-T2-01..06 pass.

## 10. Testing Requirements

- Unit: status transition matrix, weights validation, requirement limits,
  scoring config version creator.
- API: all job endpoints, role/scope, validation errors, 409 transitions,
  archive vs delete rules, suggest-skills.
- Frontend unit: job form validation, weight total disabling save.
- E2E: J-02 create job with custom weights; publish; view details; edit;
  archive.
- Audit log entries verified.

## 11. Deliverables

- Backend jobs module with tests and migration 2.
- Frontend job screens and components.
- Updated API schema snapshot.
- `phase-2/implementation-notes.md` with test results and gaps.

## 12. Out of Scope

- Resume upload, sessions creation and processing (Phase 3).
- Skill taxonomy seeding and resolution (Phase 4).
- Candidate/matching data (Phases 4–5).
- Reports (Phase 6).
- Hard delete of jobs with sessions (Phase 3+ data; rule already enforced).

## 13. Acceptance Criteria

- [ ] HR/Admin can create a draft job with all fields; recruiter/viewer cannot
      (403 and hidden buttons).
- [ ] Validation errors match the messages in screen 04 and return 422 with
      field details.
- [ ] Custom weights must total 100; save disabled otherwise; API returns 422.
- [ ] Job with no preferred skills stores default weights; normalisation is
      applied only at match time (documented; no scoring yet).
- [ ] Allowed status transitions enforced; invalid → 409.
- [ ] Archiving keeps sessions (none yet) and hides job from default list;
      recruiter cannot see another recruiter's job (404).
- [ ] Delete with zero sessions soft-deletes; hard delete Admin-only.
- [ ] Job list supports search, status filter, sort, pagination with meta.
- [ ] Job detail shows criteria and scoring config version.
- [ ] Suggest skills returns suggestions; nothing saved without user action.
- [ ] Audit rows written for create/update/status/scoring changes.
- [ ] CI passes; security tests SEC-T2 pass.

## 14. Definition of Done

All section 13 items checked; tests green; security items pass; API schema
snapshot updated; notes written; no Phase 3+ features implemented.

## 15. Completion Notes (fill on completion)

```text
Status: done | partial | blocked
Tests: <command> — N passed, M failed
Security checklist: <pass/fail per item>
Known gaps:
Decisions made:
```
