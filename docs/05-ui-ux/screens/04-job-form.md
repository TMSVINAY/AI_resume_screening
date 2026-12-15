# Screen 04 — Create / Edit Job

**Route:** `/jobs/new` and `/jobs/[id]/edit`  
**Phase:** 2  
**Access:** Admin, HR Manager

## Purpose

Create or update a job with its requirements and scoring configuration.

## Layout

Two-column form on desktop (main column: fields; right column: sticky summary
of scoring weights). Tabs inside the form: "Details", "Requirements",
"Scoring". Single page scroll on mobile.

## Details Tab

| Field | Type | Required | Validation |
|---|---|---|---|
| Job title | text | Yes | 3–120 chars |
| Description | textarea | Yes | 50–20,000 chars; counter shown |
| Department | text | No | ≤ 120 chars |
| Location | text | No | ≤ 120 chars |
| Status | select | Yes (edit only) | Draft/Active/Paused/Closed per transition rules; new jobs start Draft |

Description helper: "Paste the full job description. Use 'Suggest skills' to
extract candidate skills."

Button in description area: "Suggest skills" (calls `/jobs/suggest-skills`,
shows suggestions in the Requirements tab for confirmation).

## Requirements Tab

| Field | Control | Rules |
|---|---|---|
| Required skills | Multi-select with taxonomy search + free text | 0–50; no duplicates (case-insensitive); chips removable |
| Preferred skills | Same | 0–50 |
| Minimum experience | number (years) | 0–50, default 0 |
| Maximum experience | number (years) | Optional; ≥ min |
| Minimum education | select | None, Diploma, Bachelor, Master, PhD |
| Desired field of study | text | Optional, ≤ 120 |
| Required certifications | Tag input | 0–20 |
| Other screening criteria | Repeatable text rows | 0–20; each ≤ 300 chars |

Skill picker behaviour: typing searches taxonomy by name and aliases; matching
items show category; unmatched text offers "Add as custom skill". A custom
skill shows an info icon "Not in taxonomy — will be matched by text only."

## Scoring Tab

| Field | Control | Rules |
|---|---|---|
| Use default weights | toggle | Default on; shows system defaults read-only when on |
| Required skills | number % | 0–100 |
| Preferred skills | number % | 0–100 |
| Experience | number % | 0–100 |
| Education | number % | 0–100 |
| Certifications | number % | 0–100 |
| Other criteria | number % | 0–100 |
| Partial credit for related skills | number | 0.0–1.0, default 0.5 |
| Reason for custom weights | textarea | Optional, ≤ 300 chars; shown when custom weights are used |
| Total | computed | Must equal 100; Save disabled otherwise with message "Weights must total 100%. Current total: 95%." |
| Reset to defaults | button | Restores defaults |

Helper text lists defaults and links to
`docs/06-ai-and-matching/scoring-methodology.md` summary.

## Actions

- **Save job** (primary) → `POST /jobs` or `PATCH /jobs/{id}`.
- **Cancel** → back to previous page (with unsaved-changes guard).
- **Suggest skills** (in Details tab).

## Validation Messages

| Case | Message |
|---|---|
| Title short | "Title must be at least 3 characters." |
| Description short | "Description must be at least 50 characters." |
| Max < min experience | "Maximum experience must be greater than or equal to minimum." |
| Duplicate skill | "Python is already in the required skills." |
| Weights not 100 | "Weights must total 100%. Current total: 95%." |
| Duplicate job title | Warning after save attempt: "A job with this title already exists. Save anyway?" |

## States

| State | Display |
|---|---|
| Loading (edit) | Form skeletons |
| Saving | Save button spinner "Saving…"; form disabled |
| Saved | Toast "Job saved" + redirect to detail (create) or stay (edit) |
| Error | Inline field errors + alert for server errors |
| Not found / out of scope | 404 page |
| Recruiter or Viewer | 403 page |

## Responsive

- Desktop: two columns (form 2/3, scoring summary 1/3 sticky).
- Tablet: single column; summary collapsible at top.
- Mobile: single column; tabs become stacked sections; skill chips wrap.

## Accessibility

- Tabs follow ARIA tabs pattern.
- Numeric weight inputs have spin buttons disabled and explicit labels.
- Error summary at top links to the first invalid field.
