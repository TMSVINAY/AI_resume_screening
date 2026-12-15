# Component Guidelines

**Document ID:** UX-CMP-001

## 1. Component Library Scope

Build on Tailwind CSS + Radix UI primitives. Wrap them as shared components in
`components/ui/`. No page-specific one-off styles for common patterns.

## 2. Core Components

### Button
| Variant | Use |
|---|---|
| primary | One per view (Save, Upload) |
| secondary | Supporting actions (Cancel, Export) |
| ghost | Table row actions, icon buttons |
| danger | Delete, Reject |
| link | Inline navigation |

Sizes: sm (32 px), md (36 px), lg (40 px). States: default, hover, focus,
active, disabled, loading (spinner + same label width).

### Input / Select / Textarea
- Label above, helper text below, error replaces helper text.
- 36 px height; full width in forms.
- Multi-select with chips for skills; free text allowed with "Add custom skill"
  when no taxonomy match.

### Skill Chip
Props: `label`, `state` (`matched` | `partial` | `not_found` | `neutral`),
`confidence?`, `source?`.  
Rendering:
- matched: green background + check icon
- partial: amber background + half icon
- not_found: grey outline + info icon, tooltip "Not found in resume — verify
  manually"
- Click opens source evidence popover (page + snippet) when `source` exists.

### Score Badge
Shows `82.5` with one decimal, colour band: ≥ 75 green-tone, 50–74 amber-tone,
< 50 neutral. Always accompanied by confidence label. Tooltip: "Calculated with
matcher m1.0, config job-12-v3".

### Confidence Label
Text + icon: High (filled), Medium (half), Low (outline warning). Low shows
"Review required".

### Status Badge
Maps domain values to labels from `design-guidelines.md`.

### Data Table
Features: column definitions, sort, selection, sticky header, pagination,
empty state slot, loading skeleton rows, row density toggle. No horizontal
scroll on desktop; mobile renders card list.

### Tabs
Used on candidate profile (Overview, Skills, Experience & Projects,
Certifications, Notes, History) and job detail (Overview, Sessions, Scoring).

### Modal / Drawer
Radix Dialog. Focus trap, Esc closes, click outside does not close for forms.
Widths: sm 400 px, md 560 px, lg 800 px.

### Toast
Bottom-right; success auto-dismiss 3 s; error persistent with close; max 3.

### Pagination
"Showing 1–20 of 134", page size selector (20/50/100), prev/next.

### Progress Bar
Used in upload dialog and processing page. Determinate when counts known,
otherwise indeterminate with "Processing…".

### Score Breakdown Panel
Props: `breakdown[]`, `comparisons`. Renders per-factor rows:
- factor name, earned/max points, normalised weight, confidence
- matched items list with evidence and source page
- not-found items with the standard note
- unverified items with reason
- info tooltip on weight: "Default weight. Change it in the job scoring
  config." or "Custom job weight."

### Resume Viewer
- PDF: embedded viewer via signed URL in sandboxed iframe; toolbar with
  download; page jump. If embedding is blocked, show Download button.
- DOCX: no inline preview; show file card with Download.
- Banner: "Confidential candidate document. Do not share."
- Log access on open (`resume.viewed`).

### Empty State
Props: icon, title, description, action. Standard copy:
- Jobs: "No jobs yet" / "Create a job to start screening candidates." → New job
- Resumes: "No resumes uploaded" / "Upload PDF or DOCX files to this session." → Upload
- Candidates: "No candidates found" / "Adjust filters or upload resumes."
- Results: "No results yet" / "Upload resumes to this session to see ranked candidates."
- Reports: "No data for these filters" / "Change the job or date range."

## 3. Screen Reader and Keyboard Rules

- Status badge and skill chip state must be in text, not only colour.
- Modal initial focus goes to the title; Esc closes.
- Table row action menus open with Enter/Space.
- Charts include "View as table" toggle.

## 4. Content Examples

| Context | Good | Avoid |
|---|---|---|
| Not found skill | "Not found in resume — verify manually" | "Missing skill", "Failed" |
| AI summary header | "AI summary (generated from resume). Check facts before use." | "AI verdict" |
| Score heading | "Match score (0–100)" | "Suitability %" |
| Empty results | "No candidates match these filters." | "Nothing here" |

## 5. Do Not Build

- No dark mode in release 1.
- No drag-and-drop customisation of dashboard.
- No candidate avatars or profile photos.
- No automatic ranking colour that implies a reject decision.
