# Screen 10 — Candidate–Job Comparison

**Route:** `/candidates/[id]/compare/[matchId]`  
**Phase:** 5  
**Access:** Admin, HR Manager, Recruiter (scope)

## Purpose

Explain a single match in full: job requirements vs candidate evidence, score
breakdown, confidence and summary.

## Layout

Header: candidate name + job title + "Back to results". Two columns:
left — requirement comparison; right — score panel (total, confidence,
breakdown, summary).

Banner under header: "Scores are decision support. Verify not-found items in
the resume before deciding."

## Score Panel

- Large score badge (for example `88.5`) with label "Match score (0–100)".
- Confidence label (High/Medium/Low) + "Review required" if low.
- Matcher version and config version in small text: "Matcher m1.0 · Config
  job-12-v3".
- Fallback notice if `fallback_used`: "AI provider unavailable. Deterministic
  method used."
- Breakdown rows (one per active factor): factor name, earned/max points, bar,
  weight used, confidence. Click expands matched / not-found / unverified lists
  with evidence snippets and source page links.
- Note under not-found items: "Not found in resume — verify manually."

## Comparison Sections

### Skills
Table: Job skill | Priority (Required/Preferred) | Status chip (Matched /
Partial / Not found in resume) | Evidence (snippet + page) | Confidence.

### Experience
Job range bar vs candidate marker: "Job needs 4–8 yrs. Candidate: 7.2 yrs
(verified)." Calculation text shown. Unverified state: "Unverified — dates
incomplete in resume."

### Education
"Job needs: Bachelor in Computer Science. Candidate: Master in Computer
Science. Match: meets level." Show candidate entries.

### Certifications
Matched list, not-found list, unverified list.

### Other criteria
If present: each criterion with matched/unverified and evidence.

## AI Summary

Card: "AI summary" with badge "AI generated" or "Template (no AI)" and
"Generated from resume data only. Verify facts." Actions: Copy, Report issue.

## Actions

| Action | Behaviour |
|---|---|
| Shortlist / Maybe / On hold / Reject | Review dialog with comment; updates status |
| View original resume | Opens resume viewer |
| Back to results | Returns to screening results preserving filters |
| Re-match this candidate | (HR/Admin/Rec) confirm dialog; only if session complete |

## States

| State | Display |
|---|---|
| Loading | Grid skeletons |
| No breakdown | "Score breakdown not available. Retry matching." |
| 404 | Not found page |
| Candidate deleted | "Candidate removed" notice + back link |
| Partial factor (not_assessed) | Factor row shows "Not assessed" with reason |

## Responsive

- ≥ 1200 px: 60/40 columns.
- 768–1199 px: score panel on top, comparison below.
- < 768 px: stacked; tables become card lists per skill.

## Accessibility

- Score bar has text value; status chips have text.
- Collapsible breakdown rows are real buttons with `aria-expanded`.
