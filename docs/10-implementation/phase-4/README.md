# Phase 4 — Candidate Management and Information Extraction

**Phase ID:** P4  
**Depends on:** Phase 3  
**Governing docs:** FR-PARSE, FR-CAND-01..04/08, FR-ADMIN-01, AI-001/002/003, API-004, screens 08/09, DB-003 (§8–10, 16–21, 26), evaluation-and-benchmarking

## 1. Business Objective

Turn resume text into trustworthy, evidence-linked candidate profiles that
recruiters can search, verify and correct.

## 2. Functional Scope

- Skill taxonomy seed (~300 common skills with aliases and relations) and admin
  endpoints/pages (list, add, edit aliases, deactivate).
- Structured extraction: name, email, phone, location, links, skills,
  experience entries, education, certifications, projects, summary text.
- Source references (page + snippet) and confidence for every extracted item.
- Total experience calculation with overlap merge and unverified handling.
- Extraction quality score (full formula).
- Manual edits of candidate fields and skills with audit/history and
  `manually_edited` flag; re-parse preserves manual edits.
- Candidate list with search and filters; candidate profile screen with tabs,
  evidence popovers, resume card; history tab (extraction events and edits).
- Candidate matching history endpoint (empty list until Phase 5; UI shows "Not
  matched yet").
- Extraction evaluation report on the synthetic set.

## 3. Technical Scope

- Pipeline stage `extracting_data` added to `process_resume` between text and
  completion; status `extracting_data` now used.
- Extraction module with deterministic extractors (rules, section detection),
  taxonomy matcher, optional local embedding support (may be enabled here for
  skill matching; required in Phase 5).
- LLM provider interface stub with `LocalProvider` only (summary/LLM
  enhancement completes in Phase 5; no external calls in Phase 4).
- Frontend: candidate list and profile screens, taxonomy admin page under
  `/admin/skills`.

## 4. Dependencies

Phase 3 (text extraction, storage, processing jobs). OQ-05 (language scope) and
OQ-13 (taxonomy seed) should be confirmed at start; defaults in the docs apply.

## 5. Backend Requirements

1. Taxonomy tables and seed data (versioned JSON in repo, idempotent seed);
   admin endpoints `GET/POST/PATCH /skills` per `reporting-api.md`.
2. Structured extraction per `resume-parsing.md` and `skill-extraction.md`:
   - deterministic rules first; every field has value/confidence/source_ref/
     status;
   - not-found stays null; validation failures become not_found with reason;
   - skills: exact/alias matching with the false-positive controls; taxonomy
     embedding matching (local model) ≥ 0.78 threshold;
   - experience entries with date parsing and flags; education degree levels;
     certifications; projects; header fields.
3. Experience total per `experience-analysis.md` §3; education highest level.
4. Quality score formula per `resume-processing-pipeline.md` §5; quality < 0.5
   → `needs_review` (`low_quality`).
5. Persist into `candidate_*` tables and update the candidate stub created in
   Phase 3; status `completed` after extraction (matching stage not present
   yet — `matching` remains reserved for Phase 5).
6. Manual edits: `PATCH /candidates/{id}`, skills add/edit/remove; store
   `manually_edited`, update `candidate_experience` etc. via endpoints in
   `candidate-api.md` (experience/education/certification/project edit
   endpoints: use the same PATCH pattern and document them in the OpenAPI
   snapshot as an addition to API-004; update `docs/04-api/candidate-api.md`
   only via a note in `open-questions.md` if a formal change is needed).
7. Re-parse behaviour: if a resume is retried or re-processed, preserve rows
   with `manually_edited = true`; replace others.
8. Candidate list/search/filter per `candidate-api.md` (latest_match fields
   return null until Phase 5).
9. Audit: `candidate.edited` (fields only), `skill.created`, `skill.updated`.
10. Extraction evaluation script `scripts/evaluate_extraction.py` and
    `examples/expected-screening-results/` data; metrics printed and stored in
    notes.

## 6. Frontend Requirements

1. Screen 08 candidate listing with all filters, masked email, states.
2. Screen 09 candidate profile: header, tabs Overview/Skills/Experience/
   Education & Certifications/Projects/Notes(placeholder)/History; right column
   resume card; evidence popovers with page/snippet; AI summary card shows "Not
   matched yet" until Phase 5; edit controls for fields; add/edit/remove skills.
3. Review buttons hidden in Phase 4 with hint "Review is done from a job's
   screening results." (enabled in Phase 6).
4. Taxonomy admin page `/admin/skills`: list with search, add/edit modal with
   aliases, deactivate.
5. Low-quality banner on profile; extraction quality display.

## 7. Database Requirements

- Migration 4: `skills`, `skill_aliases`, `skill_relations`, `candidate_skills`,
  `candidate_experience`, `candidate_education`, `candidate_certifications`,
  `candidate_projects` (+ `vector(384)` column via `CREATE EXTENSION IF NOT
  EXISTS vector`), indexes from DB-005.
- Update `resume_extractions.extraction_meta` usage for manual edit history
  (no schema change required) and ensure `candidates` columns used.
- Seed taxonomy file under `backend/app/taxonomy/seed/skills_seed_v1.json`
  (data only, no app logic).

## 8. API Requirements

`docs/04-api/candidate-api.md` (list, profile, edit, skills, matches, notes
read-only stub) and taxonomy endpoints. Unknown-field rejection. OpenAPI
snapshot updated.

## 9. Security Requirements

- Candidate scope: recruiter sees candidates of jobs in scope (via resumes →
  sessions → jobs).
- No PII in logs or audit metadata; extraction errors log resume_id only.
- Prompt-injection text stored as plain text and never interpreted.
- 1–2 char skill matching rules prevent false positives.
- Security tests SEC-T4-01..07 pass.
- LLM disabled; no external calls in this phase.

## 10. Testing Requirements

- Unit: email/phone/date/degree parsers, overlap merge, skill matching controls,
  taxonomy resolver, manual edit preservation, quality score.
- Integration: full pipeline on synthetic resumes (digital PDF, scanned PDF,
  DOCX with table, two-column, missing fields, overlapping jobs).
- Evaluation: run script; meet Phase 4 thresholds (email F1 ≥ 0.98, phone F1 ≥
  0.90, name ≥ 0.90, skill precision ≥ 0.85, recall ≥ 0.80, experience ≥ 0.80,
  education ≥ 0.90, source_ref on 100% of found fields, OCR success ≥ 80%).
- API: candidate endpoints, scope, validation, edits.
- Frontend: profile evidence popover, edit flows.
- E2E: upload → processed → open profile → verify fields → edit phone → history
  shows edit.

## 11. Deliverables

- Extraction modules, taxonomy seed + admin, migration 4.
- Candidate screens and taxonomy admin screen.
- Evaluation script + expected results data + evaluation report in notes.
- `phase-4/implementation-notes.md` with metrics table and gaps.

## 12. Out of Scope

- Matching scores and summaries (Phase 5).
- Candidate notes creation and review actions (Phase 6).
- Candidate merge (FR-CAND-09, not in release 1).
- LLM extraction enhancement and external calls (Phase 5).
- Reports (Phase 6).

## 13. Acceptance Criteria

- [ ] Taxonomy seed loads idempotently with ≥ 300 skills and aliases; admin
      can add/edit/deactivate; alias conflict returns 409.
- [ ] Every extracted field has confidence and source_ref (page + snippet) or
      is null with `not_found`.
- [ ] Email, phone, name, education, skills, experience extraction meet the
      Phase 4 evaluation thresholds on the synthetic set.
- [ ] Total experience merges overlapping jobs and marks incomplete dates
      unverified (never guessed).
- [ ] Quality < 0.5 sets `needs_review` with `low_quality`; recruiter can edit
      fields and retry.
- [ ] Manual edits are preserved across re-parse and recorded in history.
- [ ] Candidate list filters (search, skill, min score absent until 5, status
      absent until 6) work per phase-appropriate fields; scope enforced.
- [ ] Profile screen shows all tabs, evidence popovers, resume card, and edit
      controls; low-quality banner shown when applicable.
- [ ] No PII in logs; security tests SEC-T4 pass.
- [ ] Evaluation report recorded in notes; CI green.

## 14. Definition of Done

All section 13 items checked; evaluation thresholds met and reported honestly;
tests green; security items pass; notes written; no Phase 5+ features.

## 15. Completion Notes (fill on completion)

```text
Status: done | partial | blocked
Tests: <command> — N passed, M failed
Evaluation: <metrics table per ai-evaluation-testing.md §4>
Known gaps:
Decisions made:
```
