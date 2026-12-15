# Matching Algorithm

**Document ID:** AI-004

## 1. Principle

Matching compares the structured **scoring input** (skills, experience,
education, certifications, project/summary text) with a snapshot of the job's
criteria. It is deterministic for a given `MATCHER_VERSION`, candidate data and
config version.

The scoring input never contains protected attributes (BR-03).

## 2. Inputs

```text
JobSnapshot:
  job_id, title
  required_skills[]   : {label, skill_id}
  preferred_skills[]  : {label, skill_id}
  certifications[]    : {label}
  other_criteria[]    : {label}
  min_experience_years, max_experience_years
  min_education_level, desired_education_field
  weights {required_skills, preferred_skills, experience, education, certifications, other_criteria}
  partial_credit (default 0.5)

ScoringCandidateInput:
  skills[] : {display_name, skill_id, confidence, match_source, source_ref}
  total_experience_years, experience_status
  education[] : {level, field_of_study, source_ref}
  certifications[] : {name, issuer, source_ref}
  text_for_similarity (summary + experience summaries + projects text, max 4,000 chars)
  extraction_quality
```

## 3. Steps

```text
1. Validate inputs. If a job factor has no requirements → mark factor inactive.
2. Normalise weights: redistribute inactive factor weights proportionally over active factors.
   If all factors inactive → score = 0 with all factors "not_assessed" (should not occur; job validation prevents empty jobs from being active).
3. For each active factor, compute factor score and items:
   a. required_skills / preferred_skills (see skill-extraction.md §6)
   b. experience (see experience-analysis.md §5)
   c. education (see experience-analysis.md §5)
   d. certifications (see experience-analysis.md §4 and scoring §3.4)
   e. other_criteria (see scoring-methodology.md §3.5)
4. Factor earned = max_points * factor_value, rounded to 1 decimal.
5. Total = sum(factor earned), rounded to 1 decimal, clamped 0–100.
6. Factor confidence → overall confidence (scoring-methodology.md §5).
7. Generate summary (candidate-summaries.md).
8. Persist match, breakdown rows, versions, fallback flags.
```

## 4. Skill Matching Detail

For each job skill:

1. Exact match on `skill_id`.
2. Case-insensitive exact match on label or alias.
3. Relation in `skill_relations` (either direction) → `partial`.
4. Embedding similarity between job skill and candidate free-text skills or
   text sentences: ≥ 0.80 → `partial`; 0.70–0.80 → `unverified` (not counted,
   listed as "possible related skill — verify").
5. Otherwise → `not_found`.

Within a skill factor, each skill has equal weight by default
(`weight_within_factor = 1`), or a job-defined weight 1–5 if supplied. Factor
value = Σ(weight_i × value_i) / Σ(weight_i).

`not_found` items: value 0, stored in `not_found_items` with the standard note.
They never reduce confidence by themselves beyond evidence absence.

## 5. Other Criteria Detail

For each criterion:

- Tokenise criterion label; keywords = content words.
- Check candidate text (skills, experience summaries, projects, summary) for
  keyword coverage ≥ 60% → `matched` (value 1.0, confidence 0.7).
- Otherwise embedding cosine between criterion and best-matching sentence:
  ≥ 0.78 → `matched`; 0.65–0.78 → `partial`; below → `not_found`.
- Keyword match is preferred; embeddings only as fallback. Record method in
  evidence.

## 6. Reproducibility

- No randomness. Embeddings generated with a fixed model version stored in
  config (`EMBEDDING_MODEL_VERSION`).
- `MATCHER_VERSION` constant in `app/scoring/version.py`. Increment when any
  rule, threshold or formula changes.
- Tests include golden cases from `examples/expected-screening-results/`.

## 7. Re-match

When job criteria or matcher version changes, a recruiter can re-match a
session. A re-match:

- Creates new match rows (or replaces active ones) with the new versions.
- Preserves `shortlist_status` and review history.
- Records an audit entry with old and new scores summary.
- Never runs automatically on job edit.

## 8. Non-Goals

- No ranking by name, age, gender, nationality, photo, university prestige, or
  company brand.
- No learning from recruiter decisions in release 1 (no training on review
  outcomes).
- No auto-rejection threshold.

## 9. Worked Example

Job: required skills [Python, PostgreSQL, REST API design, Docker]; min exp 4
yrs; education bachelor in CS; certifications [AWS Certified Developer]; no
preferred skills; weights default → preferred_skills inactive (10) and
redistributed: required 45/90×100=50.0, experience 20→22.2, education
10→11.1, certifications 10→11.1, other 5→5.6.

Candidate: Python, PostgreSQL, Docker matched; REST API design partial (0.5);
3 of 4 skills full, 1 partial → value = (1+1+1+0.5)/4 = 0.875 → earned
43.8/50.0. Experience 5 yrs verified → 22.2. Education bachelor CS → 11.1.
AWS cert not found → 0/11.1. Other criterion: partial → 2.8/5.6.
Total = 43.8+22.2+11.1+0+2.8 = 79.9 → confidence high (extraction quality
0.88, 3 of 4 factors high).
