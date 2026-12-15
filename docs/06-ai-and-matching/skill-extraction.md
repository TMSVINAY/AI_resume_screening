# Skill Extraction

**Document ID:** AI-002

## 1. Goal

Find the skills a candidate shows evidence for, normalise them to a taxonomy,
and record confidence and evidence. Never treat "not found" as "does not have".

## 2. Skill Taxonomy

Seeded in Phase 4 (`skills`, `skill_aliases`, `skill_relations` tables):

| Field | Rule |
|---|---|
| name | Canonical name, e.g. `PostgreSQL` |
| category | `language`, `framework`, `database`, `cloud`, `devops`, `data`, `tool`, `soft_skill`, `domain` |
| aliases | Common names: `Postgres`, `psql` → PostgreSQL |
| relations | `related`, `parent`, `child` for partial matching (e.g. `React` ↔ `React Native` = related; `Machine Learning` parent of `Deep Learning`) |
| embedding | 384-dim vector of `name + " " + first 3 aliases + category` |

Seed size for Phase 4: at least 300 skills across common software and data
roles, each with at least one alias where common, seeded via a versioned data
file in the repository. Admin can add or edit skills.

## 3. Extraction Methods (in order)

1. **Exact and alias match.** Case-insensitive whole-token match of skill names
   and aliases in the cleaned text. Word boundaries required (avoid "R" matching
   inside "React"; require case-sensitive match for 1–2 char skills like `C`,
   `R`, `Go`, `C++`, `C#`).
   - Confidence: 0.95 for exact in skills section; 0.85 in experience/projects
     text; 0.70 in other sections.
   - Evidence: snippet around the match.
2. **Pattern match.** Regex patterns for common forms: `X years? (of )?experience with Y`,
   `proficient in Y`, `Y, Z` lists under skills heading.
3. **Embedding similarity.** Chunk candidate text sentences (from skills,
   summary, experience, projects); embed with local model; compare to skill
   embeddings. If cosine ≥ 0.78 and exact match did not exist → add as
   `match_source = embedding`, confidence 0.65, with evidence sentence.
   Threshold chosen from evaluation; tune only with evaluation data.
4. **LLM (optional).** Only when enabled: ask for skills from the text with
   evidence snippet per skill. Accept only if snippet found in text; confidence
   0.70, `match_source = llm`.
5. **Manual.** Recruiter adds or edits; confidence 1.0, `match_source = manual`,
   `manually_edited = true`.

Deduplication: one row per `(candidate, lower(display_name))`. If several
methods find the same skill, keep the highest confidence and most specific
evidence.

## 4. False-Positive Controls

- Do not match a skill that appears only in a prompt-injection phrase.
- Do not match skills from "languages spoken" (English, Hindi) unless the
  taxonomy lists them as skills — spoken languages are excluded by default.
- Ignore text in "References available on request", headers, footers.
- A skill mentioned in "Interest: chess" for chess is not applicable; only
  taxonomy matches count.
- For 1–2 character names, require case-sensitive exact token and context
  (e.g. `R` only if surrounded by skill-list separators or near "programming").

## 5. Output

```json
{
  "display_name": "PostgreSQL",
  "skill_id": "uuid-of-PostgreSQL",
  "skill_type": "technical",
  "confidence": 0.9,
  "match_source": "alias",
  "source_ref": { "page": 1, "snippet": "Skills: Python, Postgres, Docker" }
}
```

Free-text skills with no taxonomy match: stored with `skill_id = null`,
`match_source = "manual"` or `"embedding"`, display name as written.

## 6. Match Status Against a Job Skill

For each job requirement skill (with `skill_id`):

| Condition | Status | Credit |
|---|---|---|
| Candidate skill has same `skill_id` | `matched` | 1.0 |
| Candidate skill display name equals job label (case-insensitive) | `matched` | 1.0 |
| Candidate skill is related to job skill in `skill_relations` | `partial` | `partial_credit` (default 0.5) |
| Embedding cosine ≥ 0.80 between job skill and candidate free-text skill or candidate sentence | `partial` | `partial_credit` |
| No evidence found | `not_found` | 0.0 + flag for manual check |

If the job skill is a custom text skill (`skill_id = null`), use alias/exact
match against candidate skills and text, then embeddings.

## 7. Evaluation

Synthetic resumes in `examples/synthetic-resumes/` have expected skill lists.
Metrics: precision and recall per skill category, F1. Backend targets in
`evaluation-and-benchmarking.md`.

## 8. Admin Maintenance

- Adding a skill updates its embedding lazily (on save).
- Deactivating a skill hides it from suggestions but keeps existing matches.
- Alias conflict returns 409.
