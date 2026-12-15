# Scoring Methodology

**Document ID:** AI-005  
**Status:** Defaults are configurable per job. Changes require a new
`job_scoring_configs` version.

## 1. Default Weights and Reasoning

| Factor | Default weight | Why this weight |
|---|---|---|
| Required skills | 45 | The main signal for role fit. Job-specific and explicit. Largest weight, but not a majority, so a strong skills match cannot hide missing core requirements or a huge experience gap. |
| Experience | 20 | Years in similar work is a strong secondary signal, but year counts alone are a weak predictor. Kept below required skills. |
| Education | 10 | Relevant for many roles but often replaced by experience. Low weight avoids penalising non-degree candidates heavily. |
| Certifications | 10 | Explicit, verifiable, but usually optional for most roles. |
| Preferred skills | 10 | Bonus signals; not required for the role. |
| Other criteria | 5 | Free-text criteria are hard to verify; keep their influence small. |
| **Total** | **100** | |

The weights are a documented starting point. A job can change them with a
justification comment in the job form. They are **not** arbitrary: each reflects
how strongly the factor predicts success for a typical technical role and how
reliably it can be verified from a resume.

## 2. Weight Normalisation

- A factor is **active** if the job defines at least one requirement for it:
  - required_skills: ≥ 1 skill
  - preferred_skills: ≥ 1 skill
  - experience: min > 0 or max set
  - education: min level ≠ none or field set
  - certifications: ≥ 1
  - other_criteria: ≥ 1
- Inactive factor weight is set to 0. The difference is redistributed across
  active factors in proportion to their weights.
- Example: weights 45/20/10/10/10/5, preferred inactive → factor weights become
  required 50.0, experience 22.2, education 11.1, certifications 11.1, other
  5.6 (sum 100).
- `max_points` for a factor = normalised weight. Total is always 0–100.
- Stored: `weight_used` (normalised), `max_points`, `earned_points` per factor.

## 3. Factor Formulas

### 3.1 Required skills / preferred skills
```
item value: matched = 1.0, partial = partial_credit (default 0.5), not_found = 0.0
factor value = Σ(item_weight × value) / Σ(item_weight)
earned = max_points × factor value
```
If a skill is "unverified" (possible related, cosine 0.70–0.80): value 0, listed
under unverified, confidence lowered.

### 3.2 Experience
See `experience-analysis.md` §5. Factor value as defined there. `unverified`
downgrades confidence, not score (when years are available).

### 3.3 Education
As in `experience-analysis.md` §5.

### 3.4 Certifications
```
For each required cert: matched = 1.0, partial = 0.5, not_found = 0.0
factor value = mean(value)
```
If no certifications are found at all in the resume → factor still scored 0
but marked confidence `low` and note "No certifications found in resume".

### 3.5 Other criteria
```
For each criterion: matched = 1.0, partial = 0.5, not_found = 0.0
factor value = mean(value)
```

## 4. Rounding and Display

- Factor earned rounded to 1 decimal; total = sum of rounded earned, rounded to
  1 decimal, clamped 0–100.
- Display `total_score` with one decimal. Never show a percentage sign.

## 5. Confidence

Per-factor confidence from evidence:

| Situation | Factor confidence |
|---|---|
| All items matched by exact/alias with high extraction confidence | high |
| Some items matched by embedding/other-criteria/partial or extraction confidence < 0.7 | medium |
| Factor not_assessed, or extraction quality < 0.5, or most items unverified | low |

Overall confidence:

```
overall = Σ(weight_used × factor_conf_factor) / 100
where factor_conf_factor: high=1.0, medium=0.7, low=0.3, not_assessed=0.0
overall level: ≥ 0.80 high; ≥ 0.55 medium; else low
Rule: if extraction_quality < 0.5, overall capped at medium; if < 0.3, capped at low.
Low overall confidence sets review_required = true.
```

## 6. Ranking

Sort by: `total_score` desc, confidence (high > medium > low), upload time asc.
Equal score and confidence share the same rank (for example 1, 2, 2, 4).

## 7. Saving and Changing Weights

- Defaults are stored in `system_settings.default_scoring_weights` (seed =
  table above).
- A job created without custom weights gets `is_default = true`.
- Custom weights: all six values required, non-negative, sum = 100; a
  `weight_reason` comment (≤ 300 chars) is recommended and stored.
- Editing config creates a new version. Existing sessions keep their snapshot.

## 8. Casting Scores in UI

| Range | Meaning in UI text |
|---|---|
| 75–100 | Strong match on stated requirements |
| 50–74 | Partial match |
| 0–49 | Weak match on stated requirements |
Label: "Match score" — never "suitability" or "hire probability".

## 9. Worked example

See `matching-algorithm.md` §9.

## 10. Unit Test Requirements

- Weight normalisation for every combination of inactive factors.
- Each factor formula for boundary values (0, partial, full).
- Rounding behaviour.
- Confidence mapping.
- Ranking ties.
- Same input → same output (golden tests).
