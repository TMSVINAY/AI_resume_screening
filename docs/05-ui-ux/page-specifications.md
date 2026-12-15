# Page Specifications

**Document ID:** UX-PGS-001

Each page has a detailed screen spec in `screens/`. This file is the index and
the shared page-level rules.

## 1. Screen Index

| # | Screen | Route | Spec file | Phase |
|---|---|---|---|---|
| 1 | Login | `/login` | `screens/01-login.md` | 1 |
| 2 | Dashboard | `/dashboard` | `screens/02-dashboard.md` | 1 (shell), 6 (full) |
| 3 | Job listing | `/jobs` | `screens/03-job-listing.md` | 2 |
| 4 | Create/edit job | `/jobs/new`, `/jobs/[id]/edit` | `screens/04-job-form.md` | 2 |
| 5 | Job details | `/jobs/[id]` | `screens/05-job-details.md` | 2 |
| 6 | Bulk resume upload | `/jobs/[id]/sessions/[sessionId]/upload` | `screens/06-bulk-upload.md` | 3 |
| 7 | Processing status | `/jobs/[id]/sessions/[sessionId]/processing` | `screens/07-processing-status.md` | 3 |
| 8 | Candidate listing | `/candidates` | `screens/08-candidate-listing.md` | 4 |
| 9 | Candidate profile | `/candidates/[id]` | `screens/09-candidate-profile.md` | 4 |
| 10 | Candidate-job comparison | `/candidates/[id]/compare/[matchId]` | `screens/10-candidate-comparison.md` | 5 |
| 11 | Screening results | `/jobs/[id]/sessions/[sessionId]/results` | `screens/11-screening-results.md` | 5–6 |
| 12 | Reports and analytics | `/reports` | `screens/12-reports.md` | 6 |
| 13 | User management | `/admin/users` | `screens/13-user-management.md` | 1 |
| 14 | Settings | `/settings` | `screens/14-settings.md` | 1 (profile/password), 7 (system) |

Additional screens specified in `component-guidelines.md` as modals or panels:
change password, reset password, delete confirmation, note editor, resume
viewer, score breakdown panel.

## 2. Shared Page Structure

```text
┌ Top bar: breadcrumb | processing indicator | user menu ─────┐
│ Side nav │  Page header: title, subtitle, primary actions     │
│          │  Filter bar (optional)                             │
│          │  Content area (table / form / detail)              │
│          │  Pagination / footer actions                       │
└──────────────────────────────────────────────────────────────┘
```

## 3. Shared States for Every Screen

| State | Rule |
|---|---|
| Loading | Show skeleton matching the final layout. No layout shift. Buttons that submit show spinner + disabled. |
| Empty | Icon + one-sentence explanation + primary action (if the user can create data). Never show a blank table. |
| Error | Inline error card with message, request ID and Retry. Do not hide the page if only one section fails. |
| Partial error | Show data that loaded; error card for the section that failed. |
| Permission-limited | Show read-only view; hide actions the role cannot perform. On direct URL access → 403 page. |
| Success | Toast 3 s; state updates without full page reload. |

## 4. Form Rules (applies to every form)

- Validate on blur and on submit. Do not show errors before first interaction.
- Labels above inputs; required fields marked with `*` and `aria-required`.
- Show character counters only when a limit is close (last 20 chars) or always
  for descriptions.
- Disable Save while unchanged or invalid; show why on click.
- Unsaved-changes guard when leaving the page.
- Submit button text is a verb: "Save job", "Upload 12 files", "Add note".

## 5. Table Rules

- Columns: checkbox (if bulk), primary, secondary, status, score, date, actions.
- Max 8 visible columns on desktop. Secondary columns hide on smaller screens.
- Row click opens detail; action buttons stop propagation.
- Bulk selection shows an action bar with count and Clear.
- Column sort indicators; current sort in URL.
- Sticky header inside scrollable area.

## 6. Permission Visibility Summary

| Element | Hidden for |
|---|---|
| New job button | Recruiter, Viewer |
| Edit job / status change | Recruiter, Viewer |
| Upload button | Viewer |
| Review actions (shortlist etc.) | Viewer |
| Admin menu | non-admin |
| Export button | Viewer |
| Scoring weights editor | Recruiter, Viewer |

Hidden UI is a usability aid only. The API enforces the same rules.

## 7. Confirmation Dialogs

| Action | Dialog title | Confirm button | Extra |
|---|---|---|---|
| Delete job | Archive "Senior Backend Engineer"? | Archive job | Explains sessions are kept |
| Hard delete (admin) | Delete job permanently? | Delete permanently | Type job title to confirm |
| Delete resume | Delete resume? | Delete resume | States match is removed |
| Bulk reject | Reject 8 candidates? | Reject 8 candidates | Requires comment |
| Deactivate user | Deactivate Priya? | Deactivate user | States sessions are revoked |
