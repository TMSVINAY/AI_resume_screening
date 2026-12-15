# Screen 09 — Candidate Profile

**Route:** `/candidates/[id]`  
**Phase:** 4 (profile, extraction), 5 (match info), 6 (review actions, notes)  
**Access:** Admin, HR Manager, Recruiter (scope); Viewer: no access

## Purpose

Show all extracted candidate information with evidence, the original resume,
matching history, and recruiter actions.

## Layout

Header: name (or "Name not found"), headline info (experience years, location,
extraction quality badge), actions: "Open resume", "Shortlist/Reject" (when
viewed from a job context or via latest match), "Add note".

Left column (60%): tabs — Overview, Skills, Experience, Education &
Certifications, Projects, Notes, History.  
Right column (40%, sticky): Resume card (file name, type, size, uploaded date,
View / Download buttons) and, when a match is selected, Match summary card
(score badge, confidence, job title, matched/not-found counts, "View full
comparison" link).

## Overview Tab

| Field | Display | If not found |
|---|---|---|
| Full name | Text + edit (pencil) | "Not found" + Add |
| Email | Text + edit | "Not found" |
| Phone | Text + edit | "Not found" |
| Location | Text + edit | "Not found" |
| Links | LinkedIn, GitHub, portfolio links | "None found" |
| Total experience | "5.5 years" + status badge Verified/Unverified | "Unverified" |
| Extraction quality | "0.86" with tooltip | — |
| AI summary | Card with header "AI summary (generated from resume). Check facts before use." + template or LLM badge | "Summary not available" |

## Skills Tab

Chips grouped by type (Technical, Soft, Domain), each showing confidence on
hover and state:
- extraction confidence: High/Medium/Low
- manual edits marked "Edited"

Skill row actions: Edit, Remove. Top button: "Add skill". Each skill chip click
shows source snippet with page reference: "Found on page 1: 'Python, Django,
PostgreSQL'".

## Experience Tab

Timeline list: title, company, dates, duration, summary, source page link.
Overlap note if periods overlap ("Periods merged for total experience").
"Edit" and "Remove" per entry.

## Education & Certifications Tab

Education list: institution, degree level, field, years, grade. Certifications
list: name, issuer, year. Each with source reference and edit/remove.

## Projects Tab

Project cards: name, description, technologies. Empty: "No projects found."

## Notes Tab

- Note composer: textarea (max 4,000 chars), visibility toggle (Private /
  Shared with job team), optional job select, "Add note" button.
- Notes list: author, time, visibility badge, body, edit (own) / delete (own
  or Admin).
- Private notes show a lock icon.

## History Tab

Reverse-chronological list: extraction events, manual field edits, match
results, status changes with reviewer, notes added. Each entry: icon, sentence,
actor, time.

## Review Actions

Status buttons: Shortlist (green), Maybe (amber), On hold (grey), Reject (red).
Clicking opens a small dialog with optional comment (≤ 500 chars) and confirm.
Requires a match context (job/session); if the candidate has no match, the
buttons are hidden with hint "Review is done from a job's screening results."

## States

| State | Display |
|---|---|
| Loading | Header + tab skeletons |
| Not found / out of scope | 404 |
| Low quality extraction | Amber banner: "This resume had low text quality. Some fields may be missing. Review manually." |
| Manual edit saved | Toast "Field updated" + History entry |
| Note saved | Toast "Note added" |
| Error | Section error card with Retry |

## Responsive

- ≥ 1024 px: two columns with sticky right column.
- < 1024 px: single column; resume card first, then tabs; match summary below
  header.
- < 640 px: status buttons in a bottom action sheet.

## Accessibility

- Tabs via ARIA tabs pattern.
- Source reference popovers reachable by keyboard.
- Edit dialogs labelled with the field name.
