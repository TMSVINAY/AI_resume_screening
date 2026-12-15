# Screen 07 — Resume Processing Status

**Route:** `/jobs/[id]/sessions/[sessionId]/processing`  
**Phase:** 3  
**Access:** Admin, HR Manager, Recruiter (job scope); Viewer read-only

## Purpose

Show the status of every uploaded resume in a session and allow retry of
failed files.

## Layout

Page header with breadcrumb and session name. Summary chips at top: Queued,
Processing, Completed, Needs review, Failed counts. Filter bar. Table.
Pagination. Primary action "View results" (enabled when at least one candidate
is completed).

## Filter Bar

| Control | Options |
|---|---|
| Status | All, Queued, Processing, Completed, Needs review, Failed |
| Search | File name contains |

## Table Columns

| Column | Content |
|---|---|
| File name | Original name, truncated with tooltip |
| Status | Badge with current stage label |
| Progress | Step indicator (Validate → Extract → Match) or spinner while processing |
| Quality | Quality score (0–1, two decimals) or "—" |
| Error | Error label with tooltip detail when failed/needs review |
| Attempt | "1 of 3" |
| Updated | Relative time |
| Actions | Retry (failed/needs review), View resume, View candidate (if completed) |

## Error Labels (fixed mapping)

| Code | Label shown |
|---|---|
| `invalid_type` | Unsupported file type |
| `too_large` | File is larger than 10 MB |
| `corrupt_file` | File cannot be read |
| `encrypted_file` | File is password-protected |
| `empty_file` | File is empty |
| `text_extraction_failed` | Text could not be extracted |
| `ocr_unavailable` | Scanned document: OCR is not available |
| `ocr_failed` | Scanned document: OCR failed |
| `low_text` | Very little text found |
| `low_quality` | Low extraction quality — review fields |
| `extraction_failed` | Data extraction failed |
| `matching_failed` | Matching failed |
| `storage_error` | Storage error — try again |

## Actions

| Action | Behaviour |
|---|---|
| Retry | Confirms and calls `POST /resumes/{id}/retry`; row returns to Queued |
| Retry all failed | Bulk retry for visible failed files (max 100) |
| View resume | Opens resume viewer (logs access) |
| View candidate | Opens candidate profile |
| View results | Goes to Screening results |

## Polling

- Poll the list every 3 s while any file is `queued` or in an active stage;
  stop when all are terminal (`completed`, `needs_review`, `failed`).
- Pause polling when the tab is hidden; resume on focus.

## States

| State | Display |
|---|---|
| Loading | Skeleton rows |
| Empty | "No resumes uploaded to this session." + Upload button (allowed users) |
| All completed | Green summary "All resumes processed." + "View results" as primary |
| Some failed | Amber summary "2 files need attention." with filter shortcut to Failed |
| Error (list) | Error card with Retry |
| Retry not allowed (attempts = 3) | Retry hidden; tooltip "Maximum retries reached. Upload a new copy." |

## Responsive

- Desktop: table with all columns, progress as 3-dot step indicator.
- Mobile: cards with file name, status badge, error label, Retry button.

## Accessibility

- Status changes announced with `aria-live="polite"` summary only (not every
  row) to avoid noise.
- Progress has text alternative ("Step 2 of 3: Extracting data").
