# Design Guidelines

**Document ID:** UX-GDL-001

## 1. Design Principles

1. **Clarity over decoration.** Recruiters read dense data. Use whitespace,
   clear hierarchy and one primary action per view.
2. **Trust through evidence.** Every score, skill and summary shows where it
   came from and how confident it is.
3. **Human control is visible.** Review actions are always explicit. Nothing
   is auto-applied.
4. **Honest labels.** Say "Not found in resume", not "Missing".
5. **Consistency.** One component library, one spacing scale, one pattern per
   task.

## 2. Visual Style

| Element | Guideline |
|---|---|
| Look | Enterprise, calm, professional |
| Colour | Neutral greys for surfaces; one primary blue; semantic colours below |
| Typography | System UI stack; base 14 px; headings 20/24/32 px; line-height 1.5 |
| Spacing | 4 px scale: 4, 8, 12, 16, 24, 32, 48 |
| Radius | 6 px for inputs/buttons, 8 px for cards |
| Density | Tables: compact row height 40 px; comfortable option 48 px |
| Icons | One outline icon set, 16/20 px; text label always present for actions |
| Motion | Minimal: 150 ms ease for hover/focus; no decorative animation |

### Semantic colours

| Meaning | Colour role | Usage |
|---|---|---|
| Primary | Blue | Primary buttons, links, active nav |
| Success / matched | Green | Matched skill chips, completed status |
| Warning / needs review | Amber | `needs_review`, low confidence, partial match |
| Danger / failed | Red | Errors, failed status, reject action |
| Neutral / not found | Grey | "Not found" chips (not red — not-found is not negative evidence) |
| Info | Slate blue | Informational banners |

Never use colour alone. Pair with text and/or icon.

## 3. Status Badge Conventions

| Domain | Values and labels |
|---|---|
| Processing | Queued, Validating, Extracting text, Extracting data, Matching, Completed, Needs review, Failed |
| Confidence | High, Medium, Low |
| Shortlist | Unreviewed, Shortlisted, Maybe, On hold, Rejected |
| Job | Draft, Active, Paused, Closed, Archived |
| Skill match | Matched, Partial, Not found in resume |

## 4. Data Display

- Scores: one decimal, shown as `82.5`. Also show the 0–100 scale context.
- Confidence: text label + icon, never only a dot.
- Dates: relative for recent (< 7 days) with absolute on hover; absolute UTC
  in exports.
- Counts: thousands separator.
- Long lists: pagination or virtualised table with sticky header.
- Tables: sortable columns show a small arrow; active sort is announced for
  screen readers.
- Chips: skill chips are truncated at 24 chars with tooltip.

## 5. Feedback and Errors

- Errors appear inline next to the field and in a top summary for forms.
- Every error message says what happened and what to do next.
- Loading: skeletons for content areas; spinner + label for buttons.
- Toasts: success 3 s, error persistent until dismissed.
- Destructive actions (delete, bulk reject) need a confirmation dialog with the
  item count and a clear verb on the confirm button ("Delete 3 resumes").

## 6. Accessibility

- WCAG 2.1 AA target.
- All interactive elements reachable by keyboard; visible focus ring
  (2 px primary outline).
- Modals trap focus and return focus on close.
- Form inputs have labels and `aria-describedby` for errors.
- Colour contrast ≥ 4.5:1 for text, ≥ 3:1 for UI components.
- Tables use proper `<th scope>`, row headers.
- Charts have a data-table alternative.

## 7. Responsive Breakpoints

| Breakpoint | Width | Layout |
|---|---|---|
| Mobile | < 640 px | Single column; side nav in drawer; tables become cards |
| Tablet | 640–1024 px | Collapsed side nav; two-column forms |
| Desktop | 1024–1440 px | Full side nav; 3-column layouts allowed |
| Wide | > 1440 px | Max content width 1440 px, centred |

Primary flows are optimised for desktop ≥ 1024 px. All pages must be usable
on 360 px without horizontal scrolling.

## 8. Content Tone

- Plain English. Short sentences.
- Use "candidate", "job", "screening session", "match score".
- Do not claim accuracy or fairness beyond measured results.
- Explain "not found" wording consistently: "Not found in resume — verify
  manually".

## 9. What Not to Do

- Do not use photos or avatars of candidates (no face display anywhere).
- Do not show colour-coded "red/green" candidate rankings alone.
- Do not hide the scoring breakdown behind an extra click in the results list;
  one click opens it.
- Do not generate screenshots or mockups in this documentation task. Use the
  registers in `design/` for future artifacts.
