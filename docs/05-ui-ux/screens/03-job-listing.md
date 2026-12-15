# Screen 03 — Job Listing

**Route:** `/jobs`  
**Phase:** 2  
**Access:** All authenticated (scope; recruiters see their jobs)

## Purpose

Browse, search, filter and open jobs. Entry point to create a job.

## Layout

Page header with title "Jobs" and primary button "New job" (HR, Admin).
Filter bar. Table. Pagination.

## Filter Bar

| Control | Type | Options | URL param |
|---|---|---|---|
| Search | text input with icon | Title contains (trigram search) | `search` |
| Status | select | All, Draft, Active, Paused, Closed, Archived | `status` |
| Sort | select | Updated (newest), Updated (oldest), Title A–Z | `sort` |

Debounced search 300 ms. Filters reset to page 1.

## Table Columns

| Column | Content | Notes |
|---|---|---|
| Title | Job title (link to detail) | Bold primary |
| Status | Status badge | |
| Required skills | Up to 3 chips + "+N" | Tooltip lists all |
| Experience | "4–8 yrs" or "4+ yrs" or "Any" | |
| Sessions | Count | |
| Candidates | Count of matched candidates | |
| Updated | Relative date | Sortable |
| Actions | Menu: View, Edit (HR/Admin), Upload resumes (if active, HR/Admin/Rec), Change status (HR/Admin) | |

## Actions

- **New job** → `/jobs/new`.
- Row click → `/jobs/[id]`.
- "Upload resumes" → Job detail upload entry (goes to session creation if no
  open session).

## States

| State | Display |
|---|---|
| Loading | Skeleton table rows (8) |
| Empty (no jobs at all) | "No jobs yet" + "Create a job to start screening candidates." + New job button (HR/Admin) |
| Empty (no match for filters) | "No jobs match these filters." + Clear filters |
| Error | Error card with Retry and request ID |
| Recruiter, no jobs | "No jobs assigned to you yet." (no New job button) |

## Validation

- Status filter value must be a known status; unknown value shows "All".

## Responsive

- ≥ 1024 px: full table.
- 640–1023 px: hide Required skills, Candidates columns.
- < 640 px: card list: title, status badge, experience, updated; tap opens
  detail. New job button stays as a floating action button for HR/Admin.

## Accessibility

- Table caption "Jobs"; sort buttons are real buttons with `aria-sort`.
- Status badge text is readable.
