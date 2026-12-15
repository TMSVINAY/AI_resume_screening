# Screen 13 — User Management

**Route:** `/admin/users`  
**Phase:** 1  
**Access:** Admin only

## Purpose

Create, edit, deactivate and reactivate user accounts and assign roles.

## Layout

Header "Users" + primary button "Add user". Filter bar (search, role, status).
Table. Pagination. Modals: Add user, Edit user, Reset password, Deactivate
confirm.

## Filter Bar

| Control | Options |
|---|---|
| Search | Name or email |
| Role | All, Admin, HR Manager, Recruiter, Viewer |
| Status | All, Active, Inactive |

## Table Columns

| Column | Content |
|---|---|
| Name | Full name |
| Email | Email address |
| Role | Role badge |
| Status | Active / Inactive badge |
| Last login | Relative or "Never" |
| Created | Date |
| Actions | Edit, Reset password, Deactivate / Reactivate |

## Add User Modal

| Field | Type | Validation |
|---|---|---|
| Full name | text | 1–120 chars, required |
| Email | email | Valid, not already used |
| Role | select | Admin, HR Manager, Recruiter, Viewer; required |

On save: `POST /users` → success panel shows the one-time invite token and a
copy button, with warning: "Show this token once. The user sets their password
through the reset link." (No password is set by the admin.)

## Edit User Modal

Fields: full name, role, status. Rules:
- Cannot change own role from Admin (409 message: "You cannot remove your own
  admin role.").
- Cannot deactivate the last active admin.
- Deactivation confirmation: "Deactivate <name>? Active sessions end
  immediately."

## Reset Password Modal

Shows confirmation, then the one-time reset token and expiry (30 min) with a
copy button. Revokes the user's sessions.

## States

| State | Display |
|---|---|
| Loading | Skeleton rows |
| Empty | "No users found" (with filters) |
| Saved | Toast "User created" / "User updated" |
| Conflict | Inline error / toast with server message |
| Error | Section error card with Retry |

## Responsive

- Desktop: full table.
- < 768 px: cards with name, email, role, status, actions menu.

## Accessibility

- Modals labelled, focus trapped; token shown in a selectable text input.
- Status change announced with toast.
