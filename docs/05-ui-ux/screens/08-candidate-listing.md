# Screen 08 — Candidate Listing

**Route:** `/candidates`  
**Phase:** 4  
**Access:** Admin, HR Manager, Recruiter (scope)

## Purpose

Search and filter all candidates across jobs. Entry to candidate profiles.

## Layout

Header "Candidates" with count subtitle. Filter bar. Table. Pagination.

## Filter Bar

| Control | Type | URL param |
|---|---|---|
| Search | text (name or email) | `search` |
| Skill | text with taxonomy suggestions | `skill` |
| Job | select (jobs in scope) | `job_id` |
| Minimum score | number 0–100 (step 5) | `min_score` |
| Status | select: Any, Unreviewed, Shortlisted, Maybe, On hold, Rejected | `status` |
| Confidence | select: Any, High, Medium, Low | `confidence` |
| Sort | Score high to low, Newest, Name A–Z | `sort` |

"Clear filters" link appears when any filter is active.

## Table Columns

| Column | Content |
|---|---|
| Name | Full name (link); "Name not found" in grey if null |
| Skills | Up to 3 skill chips + "+N" |
| Experience | "5.5 yrs" or "Unverified" badge |
| Latest match | Score badge + job title + confidence |
| Status | Shortlist status badge (of latest match) |
| Quality | Extraction quality (0–1) tooltip "Resume extraction quality" |
| Updated | Relative date |
| Actions | View profile, View latest match |

## Behaviour

- Row click → `/candidates/[id]`.
- Candidate with multiple matches: "Latest match" shows the most recent; profile
  shows full history.
- If `email` exists, column tooltip shows email; the table never shows full
  email in plain text (shows masked `j***@example.com` in profile header only
  when the user lacks candidate-detail permission; users with scope see full
  email on profile).

## Actions

- View profile
- View latest match (if exists)
- Open job results for latest match

## States

| State | Display |
|---|---|
| Loading | Skeleton rows |
| Empty (no candidates at all) | "No candidates yet" / "Upload resumes to a job to create candidate profiles." |
| Empty (filters) | "No candidates match these filters." + Clear filters |
| Error | Error card with Retry |
| No latest match | "Not matched" grey text in Latest match column |

## Responsive

- ≥ 1024 px: full table.
- 640–1023 px: hide Quality and Updated.
- < 640 px: card list: name, score badge + job, status badge, top 2 skills.
  Filters collapse into a "Filters" button opening a drawer.

## Accessibility

- Filter controls labelled; result count announced on filter change.
- Score badge has text alternative "Score 82.5 out of 100, confidence high".
