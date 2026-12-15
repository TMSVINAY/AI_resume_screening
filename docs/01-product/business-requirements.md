# Business Requirements

**Document ID:** BRD-001  
**Status:** Approved

## 1. Business Context

The organisation screens candidates for technical and non-technical roles. The
screening stage is the bottleneck before interviews. The business wants faster,
more consistent, and explainable screening without removing human judgement.

## 2. Stakeholders

| Stakeholder | Interest | Success measure |
|---|---|---|
| Product owner | Working product across all phases | Phase acceptance criteria pass |
| HR management | Faster time-to-shortlist | BG-1, BG-2 met |
| Recruiters | Less manual work, clear evidence | Recruiter can review 50 resumes in ≤ 15 min |
| Candidates | Fair treatment, data protection | No use of protected attributes; retention policy |
| Compliance / IT security | Secure handling of personal data | Security checklist passed |

## 3. Business Requirements

| ID | Requirement | Priority | Traces to |
|---|---|---|---|
| BRQ-01 | The business must be able to define jobs with required and preferred skills, experience range, education and certifications. | Must | FR-JOB-01..09 |
| BRQ-02 | The business must be able to upload many resumes at once in PDF or DOCX. | Must | FR-RES-01..06 |
| BRQ-03 | The system must extract structured candidate information from resumes. | Must | FR-PARSE-01..12 |
| BRQ-04 | The system must compare candidates with jobs using a documented, configurable method. | Must | FR-MATCH-01..08 |
| BRQ-05 | The system must show why each candidate matched or did not match. | Must | FR-MATCH-06, FR-SCR-03 |
| BRQ-06 | The system must generate a concise candidate summary from resume content only. | Must | FR-MATCH-09 |
| BRQ-07 | Recruiters must be able to shortlist, reject, mark "maybe", and add notes. | Must | FR-CAND-07..09 |
| BRQ-08 | HR managers must be able to view job-wise screening reports and export them. | Should | FR-REP-01..05 |
| BRQ-09 | Administrators must manage users, roles and settings. | Must | FR-AUTH-03..06 |
| BRQ-10 | The business must control resume retention and deletion. | Must | FR-ADMIN-04, PRIV-04 |
| BRQ-11 | The business must be able to audit who accessed or changed what. | Must | FR-ADMIN-06 |
| BRQ-12 | The system must work without a paid AI service. | Must | A-05, NFR-MAINT-03 |

## 4. Business Rules (top level)

See `business-rules.md` for the full list with acceptance checks.

- Screening supports decisions. It does not make decisions.
- No candidate is rejected automatically.
- Scores must be explainable.
- Personal data is minimized and kept only as long as needed.

## 5. Business Process — Current vs Target

| Step | Current (manual) | Target (with system) |
|---|---|---|
| Define job | Document or email | Job record with structured criteria |
| Collect resumes | Email or shared folder | Bulk upload with validation |
| Read resumes | One by one | Automatic extraction, status tracking |
| Compare | Mental checklist | Match score with breakdown |
| Shortlist | Notes in spreadsheet | Shortlist status, notes, history |
| Report | Manual summary | View and export report |

## 6. Constraints

- Budget for AI: none required; optional paid provider is an add-on.
- Legal: resumes are personal data. Retention and access control are mandatory.
- The deployment must be simple enough for a small team to operate.

## 7. Acceptance of Business Requirements

Each business requirement is met when its traced functional requirements pass
their acceptance criteria in `docs/08-testing/acceptance-criteria.md` and the
phase acceptance criteria.
