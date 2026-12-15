# Phase 5 — AI Matching and Screening

**Phase ID:** P5  
**Depends on:** Phase 4  
**Governing docs:** FR-MATCH, BR-02/04/06/10..15, AI-004..009, API-005, screens 10/11, DB-003 (§23–24), evaluation-and-benchmarking, bias-and-fairness

## 1. Business Objective

Give recruiters a ranked, transparent and fair list of candidates for each
job, with evidence for every score and a neutral summary.

## 2. Functional Scope

- Matching engine implementing all factors: required skills, preferred skills,
  experience, education, certifications, other criteria.
- Weight normalisation for inactive factors; partial credit for related
  skills; total 0–100; one decimal.
- Confidence calculation; review_required flag for low confidence.
- Breakdown persistence with matched/not-found/unverified items, evidence,
  weights.
- Candidate summary: deterministic template + optional LLM provider with
  schema validation and fallback.
- Matching triggered by pipeline completion (`matching` stage now active) using
  the session's config snapshot.
- Re-match endpoint and action (preserves shortlist status).
- Screening results screen: ranking, filters, summary counts, breakdown drawer,
  not-processed section, fallback/needs-review flags.
- Comparison screen: requirement-by-requirement evidence, score panel, summary
  card.
- Matching history on candidate profile; AI summary shown on profile.
- Bias/invariance tests, prompt-injection tests, matching evaluation.

## 3. Technical Scope

- `app/scoring`: pure functions, `MATCHER_VERSION` constant, unit tests ≥ 95%.
- `app/ai_gateway`: provider interface, `LocalProvider` (template summary,
  local embeddings), `LLMProvider` (OpenAI-compatible/Ollama, env-gated),
  wrapper with timeout/retry/schema validation/fallback.
- Embedding model packaged with workers (`all-MiniLM-L6-v2`).
- Pipeline `matching` stage + summary stage; `candidate_job_matches`,
  `match_score_breakdowns` persistence.
- Frontend: screening results screen, breakdown drawer, comparison screen.

## 4. Dependencies

Phase 4 (candidate data, taxonomy, embeddings). OQ-12 weights confirmation and
OQ-15 re-match behaviour should be confirmed; documented defaults apply.

## 5. Backend Requirements

1. Implement `matching-algorithm.md` step-by-step; inputs limited to
   `ScoringCandidateInput` (schema test enforces fields).
2. Job snapshot loaded from the session's config row (immutable once used).
3. Skill matching matrix per `skill-extraction.md` §6 and scoring §3.1;
   certification and other-criteria rules per `scoring-methodology.md` §3.4/3.5.
4. Confidence per `scoring-methodology.md` §5; `review_required = true` when
   low.
5. Summary generator per `candidate-summaries.md` (template always available;
   LLM only if `AI_LLM_ENABLED=true`); PII masking before any external call;
   store `ai_summary`, `ai_summary_generated`, `fallback_used`,
   `summary_generated_at`.
6. Pipeline: after extraction, run match and summary; on matching failure set
   `needs_review`/`failed` with `matching_failed`; do not lose candidate data.
7. Endpoints: `screening-sessions` list/detail, `results`, `matches/{id}`,
   breakdown, reviews **GET only** (write comes in Phase 6), rematch,
   `candidates/{id}/matches`. Response fields per `screening-api.md`
   (`shortlist_status` always `unreviewed` in this phase).
8. Ranking rule: score desc, confidence high>medium>low, upload time asc; ties
   equal rank. Compute rank in query or at read.
9. Rematch: allowed for HR/Admin/Rec with scope; session must be complete;
   creates new match rows with new versions; keeps review status.
10. Audit: `match.created`, `match.rematched`; `ai.fallback` warning logs.
11. Evaluation script extended to matching metrics and golden tests.

## 6. Frontend Requirements

1. Screen 11 screening results: header with versions, banner, summary chips,
   filters, ranked table, breakdown drawer (factor rows, evidence, comparison
   summary, summary card, review buttons hidden until Phase 6), not-processed
   section, polling while session processing.
2. Screen 10 comparison: score panel, breakdown rows expandable, skills/
   experience/education/certifications/other-criteria comparisons, AI summary
   card with badge and "Report issue" action (logs `summary.reported`).
3. Candidate profile: match summary card and AI summary now populated; "Open
   full comparison" links.
4. Job results navigation from session; "Re-match" action with confirm dialog.
5. Report issue dialog (reason select + note ≤ 300 chars).

## 7. Database Requirements

- Migration 5: `candidate_job_matches`, `match_score_breakdowns`, indexes
  `ux_match_session_candidate`, `ix_match_rank`, `ix_match_status`,
  `ux_breakdown_match_factor`.
- Add `summary_generated_at` column (and `review_required`, `fallback_used`,
  `rank` if not in migration 3/4).
- No destructive changes.

## 8. API Requirements

All in `docs/04-api/screening-api.md` except review POST/bulk review (Phase 6)
and `reviews` GET return empty list in this phase. OpenAPI snapshot updated.

## 9. Security Requirements

- Scoring input has no protected fields (schema test).
- LLM off by default; when enabled, masked inputs only; output validated;
  timeouts; fallback.
- Scope checks on all match/session endpoints.
- SEC-T5-01..07 pass.
- Prompt-injection tests pass.

## 10. Testing Requirements

- Unit: every factor formula, weight normalisation for each inactive
  combination, rounding, confidence, ranking ties, skill matrix, experience
  boundaries, education levels, not-found note text.
- Golden tests: fixed candidate + job → expected scores (Examples expected
  results).
- Reproducibility: run twice → identical output.
- Invariance: name/gender/location/photo variants → identical score.
- Summary: template cases and banned-word tests with mocked LLM.
- Fallback: timeout, invalid JSON, snippet-not-found, disabled.
- Privacy: mock external call body has no PII and has delimiters.
- Integration: upload → extract → match persisted with all factors.
- API: results ranking, filters, match detail, rematch, scope.
- Evaluation: matching thresholds (status accuracy ≥ 0.85, Spearman ≥ 0.85,
  breakdown completeness 100%, reproducibility 100%).
- Frontend: breakdown drawer, comparison screen states.
- E2E: J-01 through viewing results and breakdown.

## 11. Deliverables

- Scoring engine, AI gateway, summary generator, pipeline match stage,
  migration 5.
- Results and comparison screens with breakdown drawer.
- Extended evaluation script and report with matching metrics.
- `phase-5/implementation-notes.md` with eval table, invariance results, gaps.

## 12. Out of Scope

- Review writes, bulk actions, notes (Phase 6).
- Reports and dashboard widgets (Phase 6).
- CSV export (Phase 6).
- Learning from recruiter feedback (not in release 1).
- LLM changing numeric scores (never).

## 13. Acceptance Criteria

- [ ] Matching runs after extraction for every completed candidate using the
      session config version; versions stored on the match.
- [ ] Total score = sum of rounded factor earned; sum of max points = 100;
      inactive factor weights redistributed (tested for all factors).
- [ ] Every active factor has a breakdown row with weight, earned, max,
      confidence and item lists.
- [ ] Not-found items show the exact wording "Not found in resume — verify
      manually" in API/UI; no "lacks" wording.
- [ ] Ranking follows score, confidence, upload time; ties share rank.
- [ ] Low confidence sets review_required and shows tag in results.
- [ ] Summary is 80–200 words, badged AI or Template; falls back on provider
      failure; summary input has no PII.
- [ ] Re-match works for allowed roles; keeps shortlist status; audit entry.
- [ ] Invariance and prompt-injection tests pass; schema has no protected
      fields.
- [ ] Evaluation thresholds met and reported; golden tests pass; golden tests
      reproducible.
- [ ] CI green; security checklist SEC-T5 passed.

## 14. Definition of Done

All section 13 items checked; evaluation metrics reported honestly; tests
green; security items pass; notes written; no Phase 6+ features.

## 15. Completion Notes (fill on completion)

```text
Status: done | partial | blocked
Tests: <command> — N passed, M failed
Evaluation: <extraction + matching metrics table>
Invariance: pass/fail details
Injection: pass/fail details
Fallback: pass/fail details
LLM mode: disabled (default) | evaluated <date> <provider/model>
Known gaps:
Decisions made:
```
