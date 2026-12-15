# Screen 11 — Screening Results

**Route:** `/jobs/[id]/sessions/[sessionId]/results`  
**Phase:** 5 (results and breakdown), 6 (bulk review and export)  
**Access:** Admin, HR Manager, Recruiter (scope); Viewer read-only

## Purpose

Rank candidates for a session, show a transparent score breakdown, filter,
review and export.

## Layout

Header: job title, session name, matcher/config version, status, actions:
"Upload more", "Export CSV", "Re-match" (permission). Banner: "Scores are
decision support only. Review candidates before making decisions."

Filter bar. Ranked table. Right-side drawer on row selection: breakdown panel.
Below table or separate tab: "Not processed" section for failed/needs-review
files.

## Top Summary

Chips: Total, Completed, Shortlisted, Maybe, Rejected, Unreviewed, Failed.
Average score.

## Filter Bar

| Control | Options | URL param |
|---|---|---|
| Minimum score | number 0–100 | `min_score` |
| Maximum score | number 0–100 | `max_score` |
| Confidence | Any / High / Medium / Low | `confidence` |
| Status | Any / Unreviewed / Shortlisted / Maybe / On hold / Rejected | `status` |
| Skill | text with taxonomy suggestions | `skill` |
| Has not-found required skills | checkbox | `missing_only` |
| Sort | Rank (default), Score high to low, Score low to high, Name, Status | `sort` |

## Ranked Table Columns

| Column | Content |
|---|---|
| Checkbox | Bulk select |
| Rank | Number; equal ranks shown as "=" |
| Candidate | Name (link to profile) |
| Score | Score badge (one decimal) |
| Confidence | Confidence label; "Review required" tag if low |
| Required skills | "5 / 6 matched" + not-found chips (up to 2 + "+N") |
| Experience | "7.2 yrs" vs job range |
| Status | Shortlist status badge |
| Flags | Icons: fallback used, needs review |
| Actions | Breakdown (opens drawer), Open profile, Compare |

## Breakdown Drawer

Right drawer (480 px) with:
- Candidate name, score, confidence, versions
- Factor rows (earned/max, weight, matched and not-found items with evidence)
- Experience and education comparison summary
- AI summary
- Review buttons (Shortlist, Maybe, On hold, Reject) with comment field
- "Open full comparison" link to `/candidates/[id]/compare/[matchId]`

## Bulk Actions (Phase 6)

When rows are selected: bar shows "N selected · Shortlist · Maybe · On hold ·
Reject · Clear". Reject requires a comment and confirmation dialog. Viewer
never sees selection checkboxes.

## Not-Processed Section

List of failed and needs-review files: file name, error label, "Retry" and
"View processing" actions. Not counted in ranking.

## Export

"Export CSV" uses current filters. Button shows spinner while generating.
Viewer: hidden.

## States

| State | Display |
|---|---|
| Loading | Skeleton rows |
| Session processing | Info banner "Processing in progress. N of M files complete." + auto-refresh every 5 s |
| Empty (no completed candidates) | "No results yet" / "Upload resumes to this session to see ranked candidates." + Upload button |
| Filter empty | "No candidates match these filters." + Clear filters |
| All failed | Error summary + list with Retry |
| Error | Error card with Retry |
| Extended viewer modal | Row action "Details" opens full-screen modal with breakdown |

## Responsive

- ≥ 1280 px: table with breakdown drawer.
- 768–1279 px: hide Experience and Flags columns; drawer overlays 80% width.
- < 768 px: ranked cards: rank, name, score badge, confidence, not-found
  chips, status badge; expand for breakdown inline.

## Accessibility

- Rank and score readable as text: "Rank 1, score 88.5".
- Drawer traps focus; Esc closes.
- Bulk action bar announced on selection.
