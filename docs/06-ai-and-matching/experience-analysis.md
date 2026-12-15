# Experience Analysis

**Document ID:** AI-003

## 1. Goal

Calculate total professional experience from extracted employment entries,
without guessing missing data.

## 2. Entry Model

Each `candidate_experience` row:

| Field | Source | Rules |
|---|---|---|
| company | extraction | optional |
| title | extraction | optional |
| start_date | extraction | `date` or null; year-only → Jan 1 with `approx` flag |
| end_date | extraction | `date` or null |
| is_current | text "Present"/"Current" | then end = processing date |
| duration_years | computed | (end − start) in years, 1 decimal |

Validation: if both dates exist and `end < start` → swap with flag
`date_order_fixed = true`, confidence penalty 0.2. Entries with no dates are
kept (shown to recruiter) but excluded from total.

## 3. Total Experience Calculation

```
1. For each entry with a valid start date:
     end = end_date or today (if is_current)
     interval = [start, end]
2. Merge overlapping intervals.
3. total = sum(merged interval lengths in days) / 365.25, rounded to 0.1
4. cap at 50 years
```

Rules:

- Overlaps merged (two jobs at the same time count once).
- Gaps are not counted.
- Internships: counted if the entry has dates; a tag `internship` is stored in
  the entry summary when the title contains intern/internship.
- If fewer than half of the entries with a title that look like employment have
  dates, or no entry has dates → `experience_status = "unverified"` and
  `total_experience_years` = computed value if any, else null.
- Entry with `start_date` only and no "current" marker: treat as 1 year
  duration with `approx` flag? No — do not guess. Mark that entry unverified
  and exclude from total; set status `unverified` if it affects total.

## 4. Education and Certification Signals

Education level ranking used by matching:

| Level | Rank |
|---|---|
| none | 0 |
| diploma | 1 |
| bachelor | 2 |
| master | 3 |
| phd | 4 |

Candidate highest level = max of extracted education levels. If no education
found → `not_found` (factor may be unverified, not failed).

Field comparison: exact or alias match of field names (e.g. "CS" ≈ "Computer
Science"); related fields map (`Computer Science` ↔ `Information Technology`,
`Software Engineering`) → `field_match = "related"`.

Certifications: compare normalised names (case, punctuation, common
abbreviations) and aliases; embedding similarity ≥ 0.85 → `matched` (0.8
confidence), 0.70–0.85 → `partial`.

## 5. Job Requirement Comparison

Experience factor rules:

| Condition | Value |
|---|---|
| Job has min = 0 and no max | Factor inactive (weight redistributed) |
| Candidate total verified and within [min, max] | 1.0 |
| Candidate total verified and below min | max(0, total / min) — e.g. 2 of 4 years → 0.5 |
| Candidate total verified and above max | 1.0, with note "Exceeds maximum by X years. Not penalised; recruiter to judge." |
| Candidate total unverified and value present | same formula, factor confidence `low`, note "Dates incomplete — verify" |
| Candidate total unverified and null | Factor `not_assessed`, weight redistributed, note "Experience could not be calculated" |

Education factor rules:

| Condition | Value |
|---|---|
| Job min level = none and no field | Factor inactive |
| Candidate meets or exceeds level | level = 1.0 |
| One level below | level = 0.5 |
| Two or more levels below | level = 0.0 |
| Field matched when required field set | field = 1.0 |
| Field related | field = 0.6 |
| Field not matched related | field = 0.3 |
| Field absent from resume | field = 0.0 but flagged "unverified" |
| No education found at all | Factor `not_assessed` (not zero) with note "Education not found in resume" |

Factor earned = max_points × (0.8 × level_value + 0.2 × field_value) when a
field is required, else max_points × level_value.

## 6. Output Persistence

- `candidates.total_experience_years`, `candidates.experience_status`.
- `candidate_experience.duration_years` per entry.
- Breakdown item in `experience` factor records calculation string and status.

## 7. Tests

- Overlap merge: two overlapping periods → union length.
- Current job extends to today.
- No dates → null, unverified.
- Year-only dates → approx flag, uses Jan/Dec but flagged.
- Education: below by one level = 0.5; missing education = not_assessed.
