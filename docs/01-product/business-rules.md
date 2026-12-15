# Business Rules

**Document ID:** BRS-001  
**Status:** Approved

Each rule has an ID, statement, rationale, and a check. When a rule conflicts
with another document, this file wins for business behaviour. Report conflicts
in `docs/10-implementation/open-questions.md`.

---

## Human Oversight

### BR-01 — AI assists, humans decide
The system must never automatically reject, hire, or make an offer. Every
candidate has status `unreviewed` until a human with a role that allows review
changes it.  
**Check:** No API endpoint or job changes `shortlist_status` without an
authenticated reviewer identity.

### BR-02 — "Not found" is not "absent"
A skill, education item or certification that the system did not find is
recorded as `not_found` and labelled "Not found in resume — verify manually".
The UI must not say "candidate lacks X".  
**Check:** UI text and API labels use "not found", never "missing" alone,
except in the allowed column title "Missing / not found skills".

### BR-03 — No protected attributes in scoring
Name, photo, age, date of birth, gender, nationality, religion, caste, marital
status, disability, address (beyond region/country for reporting only) and any
proxy must not be inputs to the scoring engine.  
**Check:** Scoring input schema (`ScoringCandidateInput`) has no such fields.

### BR-04 — Every score is explainable
Each match result must include a score breakdown, matched/not-found items,
unverified items, evidence snippets, confidence value, matcher version and
scoring config version.  
**Check:** API response for a match contains all fields; UI renders the
breakdown.

### BR-06 — No silent AI failure
If the optional LLM provider is unavailable or returns invalid output, the
system falls back to deterministic methods and marks the affected output with
`fallback_used = true`. The user sees the reduced confidence.  
**Check:** Fallback tests in `docs/08-testing/ai-evaluation-testing.md`.

---

## Data and Privacy

### BR-05 — Resumes are private
Resume files are accessible only to authenticated users whose role permits it
and who belong to the job's team (or Admin/HR). Every access is logged.  
**Check:** Unauthorised user gets 403/404; audit log has `resume.viewed`.

### BR-07 — Resume retention
Resume files and candidate personal data are kept for the configured period
(default 180 days after last activity) and then hard-deleted by a scheduled
job. Admins can delete earlier on request.  
**Check:** Cleanup job logs counts; retention is configurable.

### BR-08 — Duplicate resumes
A resume with the same SHA-256 hash as an existing stored file for the same
organisation is a duplicate. The system links to the existing candidate and
does not store a second file copy.  
**Check:** Uploading the same file twice creates one resume record.

### BR-09 — Manual edits are visible
If a recruiter edits an extracted field, the original extracted value is kept,
the new value is stored with reviewer identity and time, and the field is
flagged `manually_edited`. Scores must state when they used edited data.  
**Check:** Review history shows old and new value.

---

## Matching and Scoring

### BR-10 — One config per screening session
All candidates in one screening session are scored with the same job scoring
config version and matcher version. If the job changes, the recruiter starts a
new session or a re-match.  
**Check:** Session stores `scoring_config_version` and results store
`matcher_version`.

### BR-11 — Weight normalisation
If a job has no requirement for a factor (for example no education
requirement), that factor is excluded and its weight is redistributed
proportionally across active factors so the total is always 100.  
**Check:** Sum of factor max points = 100 on the result.

### BR-12 — Related skill is partial, not full
A job skill is `matched` on exact name or taxonomy alias match. A related skill
(parent/child in taxonomy, or explicitly mapped related skill) is `partial` and
earns 0.5 of the point value unless the job config sets another value.  
**Check:** Unit tests for the matching matrix.

### BR-13 — Experience is calculated, not guessed
Total experience is the sum of employment periods with overlapping periods
merged, rounded to 0.1 year. If dates are incomplete, experience is marked
`unverified` and the experience factor confidence is `low`. Missing dates must
not be filled with guesses.  
**Check:** Unit tests for overlap merging and missing dates.

### BR-14 — Score limits
Total score is 0–100, one decimal place. Confidence is `high`, `medium` or
`low` as defined in the scoring methodology.  
**Check:** Schema validation.

### BR-15 — AI summary uses resume facts only
The AI summary must not infer sensitive traits, must not invent experience, and
must use only extracted data. If summary generation fails, the UI shows a
deterministic template summary marked as such.  
**Check:** Summary tests and prompt guard checks.

---

## Access Control

### BR-16 — Role permissions
Permissions are as in the matrix in `docs/07-security-and-compliance/authentication-and-authorization.md`.
Recruiters see only jobs they own or are assigned to.  
**Check:** Authorisation tests per role.

### BR-17 — Review changes need a reviewer
Shortlist, reject, maybe, on-hold changes require role `admin`, `hr_manager`
or `recruiter`, and create a `recruiter_reviews` record with old and new
status, reviewer and timestamp.  
**Check:** Review history entry exists for each status change.

---

## Job Status

### BR-18 — Job status rules
- `Draft`: editable, cannot start a new screening session.
- `Active`: editable (new sessions only), can upload resumes.
- `Paused`: not accepting new uploads; results remain visible.
- `Closed`: no new uploads; existing data readable.
- `Archived`: soft-deleted; hidden from default lists; only Admin can restore.
  
**Check:** Upload to a `Draft`, `Paused`, `Closed` or `Archived` job returns 409.

### BR-19 — Hard delete restriction
A job with existing screening sessions cannot be hard-deleted; it is archived.
Only Admin can delete a job with zero sessions.  
**Check:** API returns 409 with a clear message.
