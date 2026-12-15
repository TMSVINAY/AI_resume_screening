# Evaluation and Benchmarking

**Document ID:** AI-008

## 1. Purpose

Measure extraction and matching quality with a fixed, synthetic dataset so
changes can be compared fairly. Results must be reported honestly; no accuracy
claim without a measured result on the dataset.

## 2. Evaluation Dataset

Location: `examples/`. All data is synthetic (invented people, example.org
emails).

| Item | Target |
|---|---|
| Job descriptions | 3 (backend, data analyst, frontend) |
| Synthetic resumes | ≥ 12 covering: digital PDF, scanned image PDF, DOCX with tables, two-column PDF, resume with missing fields, resume with overlapping jobs, resume with prompt-injection text, non-IT resume |
| Expected outputs | `examples/expected-screening-results/` with per-resume expected fields and expected skill statuses |

Dataset files are added in Phase 3 (base files) and expanded in Phase 5. The
current repo provides the starting set.

## 3. Metrics and Thresholds

### Extraction (Phase 4 release gate)

| Metric | Definition | Threshold |
|---|---|---|
| Email F1 | Exact match after normalisation | ≥ 0.98 |
| Phone F1 | 8+ digit match after cleaning | ≥ 0.90 |
| Name accuracy | Exact or last-name match | ≥ 0.90 |
| Skill precision | found skills that are in expected list | ≥ 0.85 |
| Skill recall | expected skills found | ≥ 0.80 |
| Experience total accuracy | within ±0.5 year of expected | ≥ 0.80 |
| Education level accuracy | exact level | ≥ 0.90 |
| Field source presence | found fields with a source_ref | 100% |
| OCR success | scanned PDFs producing ≥ 100 chars/page | ≥ 80% of scanned samples |

### Matching (Phase 5 release gate)

| Metric | Definition | Threshold |
|---|---|---|
| Match status accuracy | matched/partial/not_found vs expected per job skill | ≥ 0.85 |
| Rank correlation | Spearman correlation between computed score and expected score | ≥ 0.85 |
| Breakdown completeness | matches with all active factors and evidence | 100% |
| Reproducibility | same input twice → identical score | 100% |
| Not-found wording | no "missing skill" label in UI or API | 100% |
| Fallback behaviour | LLM timeout → valid deterministic result | 100% |
| Protected-attribute invariance | score unchanged when name/gender/photo removed or changed | 100% |

### Performance

| Metric | Threshold |
|---|---|
| Text extraction (2-page digital PDF) | ≤ 1 s p50 |
| Full pipeline without LLM (2-page PDF) | ≤ 5 s p50, ≤ 10 s p95 |
| Full pipeline with OCR | ≤ 30 s p95 |
| 50 resumes in batch | ≤ 2 min p95 with 4 workers |

## 4. How to Run (Phase 4+)

- Evaluation script (implemented in Phase 4): `scripts/evaluate_extraction.py`
  reads `examples/`, runs extraction/matching in deterministic mode, compares
  with expected JSON, writes `evaluation-report.json` and prints summary. The
  report file is git-ignored.
- CI runs the evaluation on the synthetic set for Phase 4+ and fails if a
  threshold regresses by more than 2 points or falls under the table value.
- LLM mode is evaluated separately with a mocked provider for contract tests;
  live provider accuracy claims require a dated report in the phase output.

## 5. Baseline and Regression Rules

- Record results in the phase completion notes (`docs/10-implementation/phase-N/README.md`
  has a Results section to fill in).
- Any matcher change that lowers a metric below threshold must either be fixed
  or documented with a justification in the phase notes and an ADR.
- Thresholds may be lowered only by product owner approval, recorded in
  `open-questions.md` decision log.

## 6. What Is NOT Claimed

- No accuracy claim on real-world resumes until measured on a representative
  dataset.
- No fairness guarantee. Bias tests check specific invariants (section 3 and
  `bias-and-fairness.md`); they do not prove absence of bias.
