# User Journeys

**Document ID:** UX-JRN-001

Each journey lists steps, the screen, the system action and the success signal.

## J-01 Recruiter: Screen candidates for a job (main journey)

| # | User action | Screen | System action | Success signal |
|---|---|---|---|---|
| 1 | Logs in | Login | Creates session, redirects to Dashboard | Dashboard loads in < 1 s |
| 2 | Opens Jobs and selects a job | Job listing → Job detail | Shows job criteria and screening sessions | Job details visible |
| 3 | Starts a new screening session | Job detail → Bulk upload | Opens upload dialog | Upload area shown |
| 4 | Selects 20–100 PDF/DOCX files | Bulk upload | Validates type, size, duplicates; returns accepted/rejected list | Per-file result shown |
| 5 | Waits for processing | Processing status | Queues files, extracts text, extracts candidate data, matches | Status moves Queued → Processing → Completed |
| 6 | Opens Screening results | Screening results | Shows ranked candidates with score, matched/missing skills, summary | Ranking visible; failed files listed separately |
| 7 | Filters: score ≥ 70, has "Python" | Screening results | Filters list | List narrows correctly |
| 8 | Opens a candidate | Candidate profile | Shows resume viewer, extracted fields with source page, score breakdown, AI summary | Each field has confidence and source reference |
| 9 | Reviews and clicks Shortlist, adds note | Candidate profile | Saves status, note, review record | Status changes; activity logged |
| 10 | Exports results | Screening results | Creates CSV of ranking | Download starts; file contains expected columns |

**Failure paths**

- File type not allowed → file marked rejected with reason; others continue.
- Scanned PDF → OCR fallback runs; if text still too low, status = `needs_review` with reason `low_text`.
- AI provider down → matching uses deterministic fallback; result flagged with lower confidence.

## J-02 HR Manager: Create a job and set criteria

| # | Action | Screen | System action | Success signal |
|---|---|---|---|---|
| 1 | Clicks New job | Job form | Shows empty form | Form loads |
| 2 | Enters title, description, required skills, preferred skills, experience range, education, certifications | Job form | Validates fields live | Errors shown inline |
| 3 | Adjusts optional scoring weights | Job form → Scoring | Checks weights sum to 100% | Save disabled if not 100% |
| 4 | Saves | Job form | Creates job, sets status Draft | Redirect to Job detail |
| 5 | Publishes job | Job detail | Sets status Active | Job appears in active jobs count |

## J-03 Recruiter: Review a single candidate profile

| # | Action | Screen | System action | Success signal |
|---|---|---|---|---|
| 1 | Opens candidate from list | Candidate profile | Loads profile, resume metadata, matching history | Profile loads |
| 2 | Opens original resume | Candidate profile → Resume viewer | Streams file through authorized endpoint | PDF/DOCX preview or download |
| 3 | Checks extracted skill with low confidence | Candidate profile | Highlights field and source page | User can verify against original |
| 4 | Marks status "Maybe" and adds note | Candidate profile | Saves review and note | Saved with timestamp and reviewer name |

## J-04 Admin: Add a recruiter and deactivate an old account

| # | Action | Screen | System action | Success signal |
|---|---|---|---|---|
| 1 | Opens User management | User management | Lists users with role and status | List visible |
| 2 | Invites or creates user with role Recruiter | User management → Add user | Creates user with temporary password / invite | User can log in |
| 3 | Deactivates a user | User management | Sets status Inactive; revokes sessions | Old sessions end immediately |

## J-05 HR Manager: View job-wise report

| # | Action | Screen | System action | Success signal |
|---|---|---|---|---|
| 1 | Opens Reports | Reports | Shows filters (job, date range) | Report loads |
| 2 | Selects a job and date range | Reports | Aggregates counts, score distribution, shortlist rate | Charts and table shown |
| 3 | Exports CSV | Reports | Generates file | Download contains filtered data |

## J-06 Recruiter: Handling errors

| Error | Where shown | Recovery |
|---|---|---|
| Password file (corrupt, password-protected) | Processing status | File marked Failed, reason `encrypted_file`; recruiter can upload an unlocked copy |
| Duplicate resume | Upload result | Marked Duplicate, link to existing candidate; no new storage copy |
| Extraction partially failed | Candidate profile | Missing fields show "Not found"; recruiter can edit fields manually |
| Matching not run | Screening results | Shows "Not matched yet" and a Retry action |
