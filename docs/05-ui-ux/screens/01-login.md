# Screen 01 — Login

**Route:** `/login`  
**Phase:** 1  
**Access:** Public

## Purpose

Authenticate an existing user and start a session.

## Layout

Centred card (max width 400 px) on a neutral background. Product name and a
one-line description above the card. No side navigation.

## Components

- Logo / product name: "AI Resume Screening"
- Subtitle: "Recruiter workspace"
- Card with form fields, submit button, error alert

## Fields

| Field | Type | Label | Validation |
|---|---|---|---|
| email | email input | Work email | Required; valid email format |
| password | password input (show/hide toggle) | Password | Required |

## Actions

| Action | Behaviour |
|---|---|
| Log in | Calls `POST /auth/login`; on success redirect to `?next` or `/dashboard` |
| Show/hide password | Toggles password visibility |
| Forgot password | Shown only if SMTP is configured; otherwise hidden |

## Validation

- Inline: "Enter your email address" / "Enter a valid email address" /
  "Enter your password".
- Submit is enabled only when both fields are non-empty.

## States

| State | Display |
|---|---|
| Submitting | Button spinner "Logging in…", fields disabled |
| Invalid credentials | Alert above the form: "Invalid email or password." (same message for unknown email and wrong password) |
| Locked account | Alert: "Account locked after several failed attempts. Try again in 15 minutes." |
| Rate limited | Alert: "Too many attempts. Try again later." |
| Session expired (arrived from redirect) | Info banner: "Your session expired. Please log in again." |
| Inactive account | Alert: "This account is inactive. Contact your administrator." |

## Responsive

- < 640 px: card fills width with 16 px margins; no change to fields.

## Accessibility

- Autofocus on email.
- Labels linked to inputs; error alert has `role="alert"`.
- Enter submits the form.
