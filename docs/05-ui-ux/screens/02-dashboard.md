# Screen 02 — Dashboard

**Route:** `/dashboard`  
**Phase:** Shell in 1, data widgets in 6  
**Access:** All authenticated (data scope applies)

## Purpose

Give a quick view of recruiting activity and processing health.

## Layout

1. Page header: "Dashboard", subtitle with current date.
2. Row of 5 KPI cards.
3. Two-column area: left "Processing status" card (queue counts + link);
   right "Recent activity" list (10 items).
4. Screening statistics card (last 7 days) — full width.

## KPI Cards

| Card | Value source | Click behaviour |
|---|---|---|
| Total jobs | `total_jobs` | Opens `/jobs` |
| Active jobs | `active_jobs` | Opens `/jobs?status=active` |
| Total resumes | `total_resumes` | Opens `/candidates` |
| Candidates screened | `candidates_screened` | Opens `/results` |
| Candidates shortlisted | `candidates_shortlisted` | Opens `/results?status=shortlisted` |

Each card: label (14 px grey), value (28 px semibold), small icon.

## Processing Status Card

Shows queued / processing / failed counts with status badges, and a "View
processing" link. When all zero: "No resumes processing." Failed > 0 gets an
amber badge and a "Retry failed" shortcut to the processing page.

## Recent Activity

List of 10 items: action icon, sentence (for example "Priya uploaded 5 resumes
to Senior Backend Engineer"), relative time. Empty state: "No activity yet."

## Screening Statistics (last 7 days)

- Average processing time (seconds)
- Success rate (%)
- Failed files count

## States

| State | Display |
|---|---|
| Loading | KPI skeletons, list skeleton |
| Error (summary) | Error card with Retry; other cards still render |
| Empty (new install) | KPI cards show 0; activity shows "No activity yet."; call-to-action card "Create your first job" (HR/Admin only) |
| Viewer | Same read-only view; links to jobs open read-only lists |

## Refresh

Auto-refresh every 60 s while tab is visible; manual refresh button in header.

## Responsive

- ≥ 1024 px: 5 KPI cards in one row; two-column middle.
- 640–1023 px: KPI cards 2–3 per row; middle stacked.
- < 640 px: KPI cards stacked or 2 per row; activity full width.

## Phase Note

Phase 1 renders the shell, page title and empty widget placeholders driven by
`/dashboard/summary` returning zeros. Phase 6 completes all widgets and the
activity feed.
