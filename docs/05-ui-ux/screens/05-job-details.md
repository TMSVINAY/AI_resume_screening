# Screen 05 — Job Details

**Route:** `/jobs/[id]`  
**Phase:** 2 (sessions list, upload entry in 3)  
**Access:** All authenticated with scope (read-only for Viewer and Recruiter)

## Purpose

Show a job's criteria, screening sessions, and let allowed users start an
upload or manage the job.

## Layout

Header: job title, status badge, department/location, created by. Right-side
actions: "Edit job", "Change status" (HR/Admin); "Upload resumes" (HR/Admin/Rec
if active).

Tabs: Overview, Screening sessions (default when sessions exist), Scoring.

## Overview Tab

| Section | Content |
|---|---|
| Description | Full text, line breaks preserved, collapsed after 12 lines with "Show more" |
| Requirements | Required skills (chips), preferred skills, certifications, other criteria |
| Experience | Minimum / maximum years |
| Education | Minimum level, desired field |
| Metadata | Owner, created, updated |

Empty values show "Not set" in grey.

## Screening Sessions Tab

Table: Session name, Created by, Created at, Resumes, Completed, Failed, Avg
score, Status, Actions (Open results, Upload more, Processing status).

Primary button: "New screening session" (creates a session and opens upload).
If an `open` session exists, the button becomes "Continue upload".

Session name defaults to "Batch <date> <time>"; editable when created.

## Scoring Tab

Shows current weights (read-only for Recruiter/Viewer), versions history list
(version, created, used by N sessions). "Edit scoring" button opens the scoring
section of the job form (HR/Admin).

## Actions

| Action | Availability | Behaviour |
|---|---|---|
| Edit job | HR/Admin | Opens `/jobs/[id]/edit` |
| Change status | HR/Admin | Menu of allowed transitions; confirmation |
| New screening session | HR/Admin/Rec, job `active` | Creates session → navigates to upload |
| Continue upload | Same, if open session exists | Navigates to upload for that session |
| Archive job | HR/Admin | Confirmation; sets archived |
| Delete permanently | Admin, zero sessions | Confirm by typing title; hard delete |

## States

| State | Display |
|---|---|
| Loading | Header and tab skeletons |
| Not found / out of scope | 404 page |
| Job not active | Upload actions disabled with tooltip "Activate the job to upload resumes." |
| No sessions | Empty state in sessions tab: "No screening sessions yet." + "Start a screening session" (allowed users) |
| Error | Section error card with Retry |

## Responsive

- ≥ 1024 px: header actions inline; tab table full width.
- < 640 px: actions in an overflow menu; sessions table becomes cards with
  session name, status badge, counts, "Open results" button.

## Permissions Visibility

| Element | Viewer | Recruiter | HR/Admin |
|---|---|---|---|
| Edit job | hidden | hidden | shown |
| Change status | hidden | hidden | shown |
| Upload / new session | hidden | shown | shown |
| Scoring edit | hidden | hidden | shown |
