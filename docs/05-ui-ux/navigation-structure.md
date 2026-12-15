# Navigation Structure

**Document ID:** UX-NAV-001

## 1. Information Architecture

```text
Login (/login)
└── App shell (authenticated)
    ├── Dashboard (/dashboard)
    ├── Jobs (/jobs)
    │   ├── Job detail (/jobs/[id])
    │   ├── Job form (/jobs/new, /jobs/[id]/edit)
    │   └── Screening session (/jobs/[id]/sessions/[sessionId])
    │       ├── Upload (/jobs/[id]/sessions/[sessionId]/upload)
    │       ├── Processing (/jobs/[id]/sessions/[sessionId]/processing)
    │       └── Results (/jobs/[id]/sessions/[sessionId]/results)
    ├── Candidates (/candidates)
    │   ├── Candidate profile (/candidates/[id])
    │   └── Candidate-job comparison (/candidates/[id]/compare/[matchId])
    ├── Screening results (latest per job shortcut) (/results)
    ├── Reports (/reports)
    ├── Admin (admin only)
    │   ├── Users (/admin/users)
    │   ├── Skills (/admin/skills)
    │   └── Audit log (/admin/audit)
    └── Settings (/settings)
```

## 2. Side Navigation

| Item | Icon | Visible to | Active when |
|---|---|---|---|
| Dashboard | home | All | `/dashboard` |
| Jobs | briefcase | All (viewer read-only) | `/jobs*` |
| Candidates | users | Admin, HR, Recruiter | `/candidates*` |
| Results | list-checks | Admin, HR, Recruiter | `/results*` and `/jobs/*/sessions/*/results` |
| Reports | chart | All | `/reports*` |
| Users | user-cog | Admin | `/admin/users` |
| Skills | tags | Admin | `/admin/skills` |
| Audit log | scroll | Admin | `/admin/audit` |
| Settings | gear | Admin, HR (view) | `/settings` |

Order on mobile: Dashboard, Jobs, Results, Candidates, Reports, then Admin
group collapsed.

## 3. Top Bar

- Left: mobile menu button, breadcrumb on inner pages.
- Right: processing indicator (spinner + count of active jobs; click → Results
  or Processing page), user menu (name, role, Profile, Change password,
  Logout).

## 4. Breadcrumbs

Pattern: `Jobs / Senior Backend Engineer / December batch / Results`.

## 5. Route Guards

| Route group | Allowed roles | On failure |
|---|---|---|
| `/dashboard`, all | any authenticated | redirect `/login` |
| `/jobs/new`, `/jobs/[id]/edit` | admin, hr_manager | 403 page |
| `/jobs/[id]/sessions/*/upload` | admin, hr_manager, recruiter (scope) | 403 page |
| `/candidates*` | admin, hr_manager, recruiter (scope) | 403 page |
| `/reports` | all (viewer read-only; export hidden for viewer) | 403 page |
| `/admin/*` | admin | 403 page |
| `/settings` | view: admin, hr_manager; edit: admin | 403 page |

On session expiry (401): show toast "Session expired. Please log in again." and
redirect to `/login?next=<path>`.

## 6. URL State Rules

- Filters, sort, page are in the query string so links are shareable.
- Examples: `/results?job=…&min_score=70&status=unreviewed&page=2`.
- Default values are omitted from the URL.

## 7. Keyboard Shortcuts (release 1)

| Shortcut | Action |
|---|---|
| `/` (not in input) | Focus global search on list pages |
| `g d` | Go to Dashboard |
| `g j` | Go to Jobs |
| `g c` | Go to Candidates |
| `?` | Show shortcut help |

## 8. Error Pages

| Code | Page | Content |
|---|---|---|
| 403 | Forbidden | "You do not have access to this page." + link to Dashboard |
| 404 | Not found | "This page does not exist or you do not have access." |
| 500 | Server error | "Something went wrong. Reference: <request_id>" + Retry |
| Offline | Network | Banner "Connection lost. Retrying…" |
