# AI Evaluation Testing

**Document ID:** TST-004

## 1. Scope

Tests that verify extraction and matching behaviour, not just API contracts:
accuracy on the synthetic dataset, reproducibility, fallback, invariance and
prompt-injection resistance.

## 2. Test Categories

### A. Extraction accuracy (Phase 4)
Run the evaluation script on `examples/`:
- Compare extracted fields and skills with `examples/expected-screening-results/`.
- Assert thresholds from `docs/06-ai-and-matching/evaluation-and-benchmarking.md`.
- Report metrics in the phase notes; fail CI on regression > 2 points or below
  threshold.

Test cases to include:
1. Digital single-column PDF (baseline).
2. Scanned PDF (OCR path).
3. DOCX with a table for skills and education.
4. Two-column PDF (layout order may vary; at least email/phone/name found).
5. Missing phone and location → null, `not_found`.
6. Date formats: `Jan 2020 – Present`, `03/2018 – 06/2019`, `2017 – 2019`.
7. Overlapping employment entries.
8. Skills in context sentences ("Built services with FastAPI") vs skill list.
9. False-positive controls: "R" not extracted from "React"; "Go" not extracted
   from "go to market" (case sensitivity rule).
10. Resume with prompt-injection sentence → normal result.

### B. Matching correctness (Phase 5)
Unit and golden tests:
1. All required skills matched → factor full points.
2. Partial via related skill → 0.5 credit (BR-12).
3. Missing required skill → 0 credit, standard note (BR-02).
4. Inactive factor weight redistribution (BR-11) for each factor.
5. Experience boundary: below min, at min, within, above max, unverified.
6. Education: exceeds, meets, one below, two below, not found (not_assessed).
7. Certifications: matched via alias, partial via embedding.
8. Other criteria: keyword match and embedding fallback.
9. Total score = sum of rounded factor earned; max sum = 100.
10. Ranking ties.
11. Golden file: fixed candidate + job → exact expected score (±0.1).

### C. Reproducibility (Phase 5)
- Run matching twice on the same inputs → identical `total_score` and
  breakdown (deep equal).
- Run with fixed random seed not needed (no randomness allowed).

### D. Fallback (Phase 5)
Mock LLM provider:
1. Timeout → fallback_used true, template summary, score identical to
   non-LLM run.
2. Invalid JSON → fallback.
3. Summary with banned words → fallback.
4. LLM extracts a field with a snippet not in text → rejected.
5. LLM disabled → all matches complete with deterministic outputs.

### E. Invariance and fairness (Phase 5)
1. Variant resumes (name, gender pronouns, nationality location, photo line)
   → identical score.
2. Scoring input schema fields exactly equal to the allowed list.
3. Summary input JSON contains no name/email/phone/location/links.
4. Prompt-injection strings do not change score or extract fake skills.
5. Banned-word check on all generated summaries.

### F. Privacy of AI calls (Phase 5)
- Intercept outgoing LLM requests in tests: body must not contain email,
  phone, URL, or name; must include delimiter markers.
- Default configuration makes zero external calls.

## 3. Test Data Management

- Synthetic resumes generated from markdown sources with names like
  "Synthetic Candidate A", emails `@example.org`, phone numbers reserved for
  fiction (e.g. `+1 555 0100`-style).
- Deterministic fixtures; no random generation in committed expected files.
- Expected files in JSON for machines and a readable markdown overview.

## 4. Reporting Template (fill in phase notes)

```text
Dataset: N resumes, M jobs
Email F1: x.xx (threshold 0.98)
Phone F1: x.xx (0.90)
Name acc: x.xx (0.90)
Skill P/R/F1: x.xx / x.xx / x.xx (0.85 / 0.80)
Experience acc: x.xx (0.80)
Education acc: x.xx (0.90)
Match status acc: x.xx (0.85)
Rank correlation: x.xx (0.85)
Reproducibility: pass/fail
Invariance: pass/fail
Injection: pass/fail
Fallback: pass/fail
LLM mode: not evaluated live / evaluated on <date> with <provider, model>
Known gaps: ...
```

## 5. Constraints

- No real resumes in tests or examples.
- Tests run offline (local models only). LLM tests use mocks.
- Evaluation is deterministic; flaky metrics indicate threshold or fixture
  issues and must be fixed.
