# Test Scenarios

**Document ID:** TST-002

Each scenario has ID, type, steps, expected result and requirement links.

## Authentication and Access

| ID | Scenario | Expected | Refs |
|---|---|---|---|
| TS-AUTH-01 | Login with valid credentials | 200, session cookie set, redirect to dashboard | FR-AUTH-01 |
| TS-AUTH-02 | Login with wrong password | 401, generic message | FR-AUTH-01 |
| TS-AUTH-03 | Login with unknown email | 401, same message as wrong password | FR-AUTH-01 |
| TS-AUTH-04 | 5 failed logins in 15 min | Account locked 15 min, message shown | FR-AUTH-05 |
| TS-AUTH-05 | Logout then reuse old cookie | 401 | FR-AUTH-02 |
| TS-AUTH-06 | Idle 8 h then request | 401, redirect to login | FR-AUTH-06 |
| TS-AUTH-07 | Deactivate user with active session | Next request 401 | FR-AUTH-08 |
| TS-AUTH-08 | Change password | Other sessions revoked; current works | FR-AUTH-12 |
| TS-AUTH-09 | Password "password1" or < 10 chars | 422 validation | FR-AUTH-04 |
| TS-AUTH-10 | Mutation without CSRF header | 403 CSRF_FAILED | SEC-001 |
| TS-AUTH-11 | Recruiter calls `POST /users` | 403 | FR-AUTH-09 |
| TS-AUTH-12 | Recruiter reads another recruiter's job | 404 | SEC-001 |
| TS-AUTH-13 | Viewer reads resume file | 403 | SEC-001 |

## Jobs

| ID | Scenario | Expected | Refs |
|---|---|---|---|
| TS-JOB-01 | Create job with valid fields | 201, status draft | FR-JOB-01..08 |
| TS-JOB-02 | Title 2 chars | 422 | FR-JOB-01 |
| TS-JOB-03 | Max experience < min | 422 | FR-JOB-04 |
| TS-JOB-04 | Weights sum 95 | 422 | FR-JOB-08 |
| TS-JOB-05 | Archive job with sessions | 200 archived, sessions kept | FR-JOB-10 |
| TS-JOB-06 | Hard delete job with sessions | 409 | BR-19 |
| TS-JOB-07 | Upload to draft job | 409 | BR-18 |
| TS-JOB-08 | Edit active job after session exists | New config version; old session keeps snapshot | FR-JOB-09 |
| TS-JOB-09 | Suggest skills from JD text | Returns suggestions, nothing saved | FR-JOB-14 |
| TS-JOB-10 | Duplicate skill in list | 422 | FR-JOB-02 |

## Upload and Processing

| ID | Scenario | Expected | Refs |
|---|---|---|---|
| TS-RES-01 | Upload 3 valid PDFs/DOCX | 202, all accepted, queued | FR-RES-01 |
| TS-RES-02 | Mixed batch with bad extension | Per-file results; others continue | FR-RES-02/03 |
| TS-RES-03 | Same file uploaded twice | Second is `duplicate`, linked to existing | FR-RES-04 |
| TS-RES-04 | 11 MB file | rejected `too_large` | FR-RES-01 |
| TS-RES-05 | Password PDF | `encrypted_file` | FR-RES-03 |
| TS-RES-06 | Processed digital PDF | status completed, fields extracted | FR-PARSE-01..09 |
| TS-RES-07 | Scanned PDF | OCR used, text extracted or `needs_review` | FR-PARSE-01 |
| TS-RES-08 | Unauthorised download | 403/404, no file bytes | NFR-SEC-05 |
| TS-RES-09 | Retry failed resume | New attempt, max 3 | FR-RES-08 |
| TS-RES-10 | Delete resume in session | Removed from results; file deleted | FR-RES-09 |

## Candidate and Matching

| ID | Scenario | Expected | Refs |
|---|---|---|---|
| TS-CAND-01 | Edit phone field | Saved, manually_edited, history entry | FR-PARSE-11 |
| TS-CAND-02 | Re-parse after manual edit | Manual value kept | ARC-001 §5 |
| TS-CAND-03 | Add private note | Visible to author only | FR-CAND-05 |
| TS-CAND-04 | Match with default weights, all factors active | Total = sum breakdown; sum max = 100 | FR-MATCH-03/04 |
| TS-CAND-05 | Job has no education requirement | Education inactive; weights normalised to 100 | BR-11 |
| TS-CAND-06 | Required skill not in resume | Status not_found, note text exact | BR-02, FR-MATCH-05 |
| TS-CAND-07 | Related skill (React Native for React) | partial, 0.5 credit | BR-12 |
| TS-CAND-08 | Overlapping jobs 2019–2021 and 2020–2022 | Total 3 years, not 4 | BR-13 |
| TS-CAND-09 | Missing dates | Experience unverified, not guessed | BR-13 |
| TS-CAND-10 | Same input re-run | Identical score and breakdown | FR-MATCH-07 |
| TS-CAND-11 | Name/gender changed in resume variant | Identical score | BR-03 |
| TS-CAND-12 | Review to shortlisted | review row + history, no auto change elsewhere | BR-17 |
| TS-CAND-13 | LLM provider timeout | Template summary, fallback_used, score unaffected | BR-06 |
| TS-CAND-14 | Ranking with tie scores | Equal rank shown | FR-SCR-04 |

## Reports and Dashboard

| ID | Scenario | Expected | Refs |
|---|---|---|---|
| TS-REP-01 | Job report totals match session counts | Exact counts | FR-REP-01 |
| TS-REP-02 | Score histogram sums to completed count | Sum equal | FR-REP-03 |
| TS-REP-03 | CSV export | Correct columns, UTF-8, formula chars escaped | FR-SCR-09 |
| TS-REP-04 | Viewer export | Hidden and API 403 | FR-SCR-09 |
| TS-REP-05 | Dashboard counts after 1 upload + 1 review | Counts update | FR-DASH-01..05 |
| TS-REP-06 | Recruiter activity report as Recruiter | 403 | FR-REP-05 |

## Retention and Admin

| ID | Scenario | Expected | Refs |
|---|---|---|---|
| TS-ADM-01 | Retention cleanup with 200-day-old resume, retention 180 | File and DB rows deleted, audit entry | BR-07 |
| TS-ADM-02 | Set retention 30 days via settings | Saved; cleanup uses new value | FR-ADMIN-04 |
| TS-ADM-03 | Add skill with alias already used | 409 | FR-ADMIN-01 |
| TS-ADM-04 | Audit log filter by actor | Correct rows | FR-ADMIN-05 |
| TS-ADM-05 | `/health/ready` with Redis down | 503 with component status | NFR-OPS-03 |

## E2E Main Journeys

| ID | Journey | Expected |
|---|---|---|
| TS-E2E-01 | J-01 full recruiter flow (upload → results → review → export) | Completes without error |
| TS-E2E-02 | J-02 HR creates job with custom weights | Job active, weights saved |
| TS-E2E-03 | J-04 Admin creates and deactivates a user | User can then cannot log in |
| TS-E2E-04 | J-05 report filter and export | Download works |
