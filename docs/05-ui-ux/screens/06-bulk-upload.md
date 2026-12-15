# Screen 06 — Bulk Resume Upload

**Route:** `/jobs/[id]/sessions/[sessionId]/upload`  
**Phase:** 3  
**Access:** Admin, HR Manager, Recruiter (job scope)

## Purpose

Select and upload many resumes into a screening session, with immediate
per-file validation feedback.

## Layout

Page header: breadcrumb `Jobs / <job> / <session> / Upload`, title "Upload
resumes". Dropzone card. Accepted/rejected results table after submission.
Sticky footer with "Upload N files" and "Cancel".

## Upload Area

- Drag-and-drop zone with click-to-browse.
- Copy: "Drop PDF or DOCX resumes here, or click to browse. Up to 100 files,
  10 MB each."
- While files are selected, show a list with file name, size, remove button,
  and a client-side pre-check badge (type/size). Client pre-check is a
  convenience only; the server validates again.

## Client-Side Pre-Checks

| Check | Message |
|---|---|
| Extension not .pdf/.docx | "Not a PDF or DOCX file" (excluded from upload, shown in list) |
| Size > 10 MB | "File is larger than 10 MB" |
| Duplicate in current selection (same name+size) | "Same file selected twice" (second excluded) |
| More than 100 files | "Maximum 100 files per upload. Extra files are not included." |

## Actions

| Action | Behaviour |
|---|---|
| Upload N files | Sends multipart `POST .../resumes`; button shows progress |
| Remove file | Removes from selection before upload |
| Clear all | Clears selection |
| View processing status | Available after upload; goes to Processing status |
| View results | Available after upload; goes to Screening results |

## Server Results Table (after upload)

Columns: File name, Result (Accepted / Rejected / Duplicate), Reason, Action.

| Result | Display |
|---|---|
| accepted | Green badge "Accepted" |
| rejected | Red badge "Rejected" + reason label (for example "Unsupported file type", "File is larger than 10 MB", "File is password-protected") |
| duplicate | Amber badge "Duplicate" + "Already uploaded" link to existing resume |

Summary line: "18 accepted, 2 rejected, 1 duplicate." Buttons: "Go to
processing status", "Upload more".

## States

| State | Display |
|---|---|
| Empty | Dropzone only; Upload button disabled |
| Uploading | Progress bar (files sent), button spinner; dropzone disabled |
| Success (all accepted) | Toast "18 resumes uploaded. Processing started." + results table |
| Partial | Results table with mixed results + summary |
| Request error (413, 415, 429, 503) | Alert above dropzone with message and Retry |
| Job not active | Full-page notice "This job is not active. Uploads are disabled." with link back |
| Session not found | 404 page |

## Validation

- At least 1 valid file to enable Upload.
- Server errors map to labels: `invalid_type` "Unsupported file type",
  `too_large` "File is larger than 10 MB", `encrypted_file`
  "File is password-protected", `corrupt_file` "File cannot be read",
  `empty_file` "File is empty".

## Responsive

- Desktop: dropzone max width 800 px, centered; results table full width.
- Mobile: dropzone stacked; results table becomes cards.

## Accessibility

- Dropzone is a button reachable by keyboard; announces file count changes.
- Results table announces summary via `aria-live="polite"`.
