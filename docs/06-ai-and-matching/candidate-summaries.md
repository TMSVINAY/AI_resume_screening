# Candidate Summaries

**Document ID:** AI-006

## 1. Purpose

Give the recruiter a short, neutral summary of the candidate's fit for a job,
generated from resume data only. The summary supports reading; it never makes
a recommendation to hire or reject.

## 2. Two Modes

| Mode | When | Badge in UI |
|---|---|---|
| LLM summary | `AI_LLM_ENABLED=true` and provider available and output valid | "AI generated" |
| Template summary | Default; or LLM unavailable/invalid | "Template (no AI)" |

Both modes are stored in `candidate_job_matches.ai_summary` with
`ai_summary_generated` (true = LLM) and `fallback_used`.

## 3. Length and Structure

- 80–200 words (English).
- Structure: (1) experience and current role level, (2) strongest matched
  skills with evidence counts, (3) gaps: items "not found in resume", (4) one
  line: "Review the original resume before deciding."
- No bullet lists; 2–3 short paragraphs or 3–4 sentences.

## 4. Content Rules

Allowed:
- Facts from extracted data: years of experience, titles, companies, education
  level, matched skills and counts, not-found items.
- Neutral phrasing: "The resume shows…", "Not found in the resume: …".

Forbidden:
- Any protected trait or inference (age, gender, nationality, marital status,
  health, religion, caste).
- Personality or character claims ("hardworking", "great culture fit").
- Hiring recommendations ("strongly recommend", "reject").
- Facts not in the extracted data (no invention).
- Claims about ability beyond the evidence ("expert in Kubernetes" when not
  found).

## 5. Template Algorithm (deterministic)

```text
1. "Candidate has X years of experience" (verified) or "Experience could not
   be verified from the resume" (unverified/null). Include latest job title and
   company if found.
2. "Matched requirements: <n of m> required skills, including <up to 3>."
3. "Not found in the resume: <up to 5 not-found required skills/certs>.
   These items need manual review."
4. Education line: highest level and field, or "Education not found".
5. If review_required: "Low confidence: manual verification is recommended."
6. Closing: "Review the original resume before deciding."
```

If the candidate has zero matched skills, say "No required skills were matched
by text or taxonomy." Do not use negative judgement words.

## 6. LLM Prompt Contract

System prompt:
```
You write a neutral summary of a candidate's resume for a recruiter.
Use only the facts in the input JSON. Do not infer age, gender, nationality,
religion, marital status, health or personality. Do not recommend hiring or
rejecting. Write 80-200 words in English. Output JSON: {"summary": "..."}.
```

Input JSON: job title, required/preferred skill labels, matched items with
evidence counts, not-found items, experience years + status, education,
certifications, extraction quality, confidence. **No candidate name, contact
details, location or links are included.**

Validation:
- JSON parse, summary length 80–200 words.
- Reject if it contains banned words from a small blocklist (regex for
  he/him/she/her pronouns is not banned, but recommendation words
  `recommend hiring|reject|must hire` are).
- On failure → template summary, `fallback_used = true`.

## 7. Regeneration

- Summary is regenerated on re-match or when a recruiter clicks "Regenerate
  summary" (max 3 per hour per user).
- Manual field edits do not auto-regenerate the summary; the UI shows "Fields
  were edited after this summary was generated" when `summary_generated_at <
  last_manual_edit_at`. (Add `summary_generated_at` timestamp field.)

## 8. Tests

- Template output for: all matched, no matched, unverified experience, missing
  education, low confidence.
- Banned-content test for LLM outputs (mocked provider).
- No PII included in LLM input (inspect request body in test).
- Fallback on timeout, invalid JSON, too-short output.
