# Screen 12 — Reports and Analytics

**Route:** `/reports`  
**Phase:** 6  
**Access:** All authenticated; scope applies; Viewer cannot export

## Purpose

Job-wise reporting: candidate results, screening statistics, score
distribution, processing performance, recruiter activity.

## Layout

Header "Reports". Filter bar. Tabs: Job report, Screening statistics, Score
distribution, Processing performance, Recruiter activity. Each tab: chart or
summary cards + table + Export CSV button.

## Filter Bar (shared)

| Control | Options | Applies to |
|---|---|---|
| Job | select (jobs in scope) | all |
| Date range | presets (Last 7 days, Last 30 days, This month, Custom) | all |
| Status filter | optional | Job report |

## Tabs

### Job report
Summary cards: resumes, completed, failed, shortlisted, rejected, average
score. Table: candidate, score, confidence, status, reviewed by, reviewed at.
Paginated 50.

### Screening statistics
Per job (or selected job): total resumes, completed, failed, needs review,
average processing time, average score, median score, shortlist rate (%). Bar
chart of shortlist rate by job (when no job selected).

### Score distribution
Histogram with 10-point bins 0–9 … 90–100. Toggle "View as table". Filter by
job or session.

### Processing performance
Cards: average and p95 time per stage. Table: error code, count, share.
Line chart of average processing time per day (last 30 days).

### Recruiter activity
Table per user: uploads, reviews, status changes, notes. Only HR/Admin see
this tab.

## Export

"Export CSV" per tab uses current filters. Response is a file download named
`<report>-<job>-<date>.csv`. Disabled with tooltip for Viewer.

## States

| State | Display |
|---|---|
| Loading | Chart and card skeletons |
| No data | "No data for these filters." + Reset filters |
| Error | Card error with Retry |
| Viewer | Export hidden; all data visible |

## Responsive

- Desktop: cards + chart side by side; table full width.
- Mobile: stacked; charts full width with "View as table"; table cards.

## Accessibility

- Charts use patterns + labels; each has a "View as table" alternative.
- Export button announces completion via toast.
