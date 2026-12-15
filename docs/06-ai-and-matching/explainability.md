# Explainability

**Document ID:** AI-007

## 1. Goal

Every recruiter must be able to answer: "Why did this candidate get this
score, and how sure is the system?"

## 2. What Must Be Shown for Every Match

| Question | Where | Data |
|---|---|---|
| What is the total score? | Score badge | `total_score`, confidence |
| How was it built? | Breakdown rows | factor, weight_used, max_points, earned_points |
| Which requirements matched? | Breakdown matched items | label, evidence snippet, source page, confidence |
| Which were not found? | Breakdown not_found items | label + "Not found in resume — verify manually" |
| Which are uncertain? | Breakdown unverified items | label + reason |
| Is the evidence real? | Source links | page + snippet from resume; clicking opens resume at page (PDF) |
| How reliable is the extraction? | Header + candidate profile | extraction_quality, confidence label |
| Which version produced the score? | Footer line | matcher_version, scoring_config_version |
| Was an AI provider unavailable? | Banner | fallback_used → "Deterministic method used" |
| Was manual data used? | Note | "Score uses manually edited fields: [list]" |

## 3. Label Rules

| Do not say | Say |
|---|---|
| Missing skill | Not found in resume — verify manually |
| Rejected by AI | Not applicable (does not exist) |
| Suitability 80% | Match score 80.0 (0–100) |
| AI recommends | AI summary (generated from resume). Check facts before use. |
| Candidate is unqualified | None — never show judgement labels |

## 4. Confidence Explanation

Tooltip on confidence label:

- **High:** "Most evidence comes from clear text in the resume, and the resume
  extracted well."
- **Medium:** "Some evidence is indirect (for example related skills), or the
  resume extracted with minor issues."
- **Low:** "The resume text or some fields were poor or incomplete. Review
  manually."

## 5. Weight Explanation

Each factor row has an info tooltip:
- Default: "Default weight (45% of the score). Require and preferred skills
  carry the most weight."
- Custom: "Custom job weight (50%)."
- Normalised: "Weight adjusted because the job has no requirement for <factor>."

## 6. Audit Trail

- Every match stores `matcher_version`, `scoring_config_version`,
  `fallback_used`, `created_at`.
- Every review stores reviewer and timestamp.
- Re-match adds an audit entry with old and new total score (summary only).

## 7. UI Acceptance Checks

1. From the screening results table, the score breakdown is reachable in one
   click (drawer).
2. Every not-found item shows the standard note.
3. Matched items with available source refs show a page reference.
4. Version line is visible in the breakdown and comparison pages.
5. Low-confidence matches show "Review required" in the results table.

See `docs/05-ui-ux/screens/10-candidate-comparison.md` and
`11-screening-results.md`.
