# Screen 14 — Settings

**Route:** `/settings`  
**Phase:** 1 (profile/password), 7 (system settings)  
**Access:** Profile: all; System settings: view HR/Admin, edit Admin

## Purpose

Manage own profile and password, and (for HR/Admin) system settings.

## Layout

Tabs: Profile, Security, System (if HR/Admin), Integrations (display only).

## Profile Tab (all users)

- Full name (read-only unless allowed to edit — v1 shows read-only, edit by
  Admin)
- Email (read-only)
- Role badge
- App version, environment name (small text)

## Security Tab (all users)

Form: Current password, New password, Confirm new password. Rules: current
password required and correct; new password ≥ 10 chars, not in common-password
blocklist, not same as current; confirm must match. On success: toast "Password
updated. Other sessions were signed out."

## System Tab (HR/Admin view, Admin edit)

| Setting | Control | Validation | Default |
|---|---|---|---|
| Resume retention (days) | number | 1–3650 | 180 |
| Default scoring weights | 6 numeric inputs + total | Non-negative; total 100 | 45/20/10/10/10/5 |
| Max upload size (MB) | number | 1–25 | 10 |

"Run retention cleanup now" button (Admin; confirm dialog with explanation).
Info text: "Cleanup permanently deletes resumes older than the retention
period and logs the result."

## Integrations Tab (display only)

Read-only cards:
- AI provider: "Enabled — OpenAI-compatible endpoint (<model>)" or "Disabled
  (deterministic mode)". Note: "Set by deployment environment variables.
  Changing it requires a restart."
- Changing LLM setting shows description: "When enabled, redacted resume text
  and structured facts are sent to the configured provider."

## States

| State | Display |
|---|---|
| Loading | Skeleton form |
| Saved | Toast "Settings saved" |
| Validation error | Inline messages; Save disabled |
| Cleanup running | Button spinner; on finish toast "Cleanup completed: N resumes removed." |
| Error | Error card with Retry |

## Responsive

- Desktop: form max width 720 px, left-aligned.
- Mobile: single column, full width.

## Accessibility

- Password fields have show/hide buttons with accessible names.
- Weight inputs grouped in a fieldset with legend "Default scoring weights".
