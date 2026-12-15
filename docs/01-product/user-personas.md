# User Personas

**Document ID:** UX-PER-001

## 1. Priya — Recruiter (primary)

| Attribute | Detail |
|---|---|
| Role | Technical recruiter, 3 years experience |
| Context | Handles 5–10 open roles at a time; receives 50–300 resumes per role |
| Goals | Find the best 5–10 candidates quickly; avoid missing good people |
| Pain points | Repetitive reading; unclear why a keyword search missed a strong resume |
| Skill level | Comfortable with web apps; not technical about AI |
| Success | Screens one role in under 15 minutes and trusts the ranking |
| Key screens | Jobs → Job detail → Upload → Screening results → Candidate profile |
| Needs from system | Clear "why matched" explanation; clear "not found" wording; fast filtering |

## 2. Arun — HR Manager (primary)

| Attribute | Detail |
|---|---|
| Role | Owns hiring for departments |
| Context | Creates job requirements and reviews outcomes |
| Goals | Consistent evaluation across recruiters; job-wise reports for leadership |
| Pain points | Different recruiters judge differently; no visibility of progress |
| Skill level | Intermediate; uses dashboards and exports |
| Key screens | Dashboard, Create/edit job, Screening results, Reports, Settings |
| Needs from system | Job-wise counts, shortlist rates, exportable CSV, scoring config per job |

## 3. Meera — Administrator (secondary)

| Attribute | Detail |
|---|---|
| Role | IT / operations administrator |
| Context | Sets up accounts, manages roles, monitors system |
| Goals | Control access; know who did what; manage retention |
| Pain points | Shared accounts; no audit trail |
| Key screens | User management, Settings, Audit log, Processing status |
| Needs from system | Role management, deactivation, audit log, retention settings |

## 4. Sam — Viewer (optional)

| Attribute | Detail |
|---|---|
| Role | Department head or stakeholder |
| Context | Wants to see progress and summary reports |
| Goals | Read-only access to dashboards and reports |
| Key screens | Dashboard, Reports |
| Needs from system | No access to resume files or candidate personal data unless granted |

## 5. Permissions Matrix (summary)

Full matrix: `docs/07-security-and-compliance/authentication-and-authorization.md`.

| Capability | Admin | HR Manager | Recruiter | Viewer |
|---|---|---|---|---|
| Manage users and roles | Yes | No | No | No |
| View audit log | Yes | No | No | No |
| Create/edit/delete jobs | Yes | Yes | No | No |
| Upload resumes | Yes | Yes | Yes | No |
| View candidate profiles and resume | Yes | Yes | Yes | No |
| Shortlist/reject/add notes | Yes | Yes | Yes | No |
| View reports | Yes | Yes | Own jobs | Yes |
| Export reports | Yes | Yes | Own jobs | No |
| Change scoring weights | Yes | Yes | No | No |

## 6. Accessibility Needs

- Keyboard-only navigation for all main flows.
- Colour is never the only signal (match/missing also use text and icons).
- Minimum text size 14 px; contrast ratio ≥ 4.5:1.
