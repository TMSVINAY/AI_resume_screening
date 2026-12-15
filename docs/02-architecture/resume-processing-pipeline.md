# Resume Processing Pipeline

**Document ID:** ARC-006

## 1. Stages

| # | Stage | Input | Output | Failure code |
|---|---|---|---|---|
| 1 | Validate | uploaded file | accepted or rejected | `invalid_type`, `too_large`, `corrupt_file`, `encrypted_file`, `empty_file` |
| 2 | Store | accepted file | object key, SHA-256 | `storage_error` |
| 3 | Deduplicate | SHA-256 | existing resume link or new record | — |
| 4 | Detect type | file | `pdf` / `docx` | `invalid_type` |
| 5 | Extract text | file | text + page map + method | `text_extraction_failed` |
| 6 | OCR (conditional) | rendered pages | OCR text | `ocr_unavailable`, `ocr_failed` |
| 7 | Quality check | text | quality score 0–1 | `low_text` (→ `needs_review`) |
| 8 | Normalise | text | clean text, sections | — |
| 9 | Structured extraction | clean text | candidate fields with source spans and confidence | `extraction_failed` (→ `needs_review`) |
| 10 | Persist | extracted data | candidate tables | — |
| 11 | Match | candidate + job snapshot | match + breakdown | `matching_failed` |
| 12 | Summarise | facts | summary or fallback | uses template if LLM fails |
| 13 | Finish | — | status `completed` / `needs_review` | — |

## 2. Text Extraction Rules

- **PDF:** try embedded text with PyMuPDF. Count characters per page.
  - If average printable characters per page ≥ 100 and at least one page has
    text, use embedded text.
  - Otherwise render pages at 200 DPI and run Tesseract.
  - If OCR text is still < 100 characters per page, set `needs_review`,
    reason `low_text`.
- **DOCX:** read paragraphs and tables in document order. Reject DOCX with
  macros (`.docm` is not an accepted type).
- **Page map:** array of `{page, start_offset, end_offset}` so any extracted
  span can be mapped back to a page.

## 3. Normalisation

- Collapse repeated whitespace; keep newlines.
- Normalise unicode (NFKC), dashes, bullet characters.
- Do not lowercase the original; matching uses case-insensitive comparison.
- Section detection by heading patterns: Summary, Skills, Experience, Education,
  Certifications, Projects. Unknown headings keep text in "Other".

## 4. Structured Extraction

Details: `docs/06-ai-and-matching/resume-parsing.md` and
`skill-extraction.md`.

Requirements:
- Each field has `value`, `confidence` (0–1), `source` (page + snippet) and
  `status` (`found`, `not_found`, `manual`, `low_confidence`).
- Deterministic extractor runs first. The LLM provider (if enabled) may fill
  only fields that are `not_found` or `low_confidence`.
- Fields are validated (email format, phone length, dates plausible). Invalid
  values are set to `not_found` with a note, not stored as facts.

## 5. Quality Score

```
quality = 0.4 * text_coverage + 0.4 * field_coverage + 0.2 * mean_confidence
```
- `text_coverage` = min(1, chars / 1500)
- `field_coverage` = found fields / 8 (name, email, phone, skills, experience,
  education, certifications, projects)
- `mean_confidence` = mean confidence of found fields

If `quality < 0.5`, set status `needs_review`, reason `low_quality`, but still
persist what was found.

## 6. Idempotency and Retry

- Each processing job has `attempt` (1..3) and `idempotency_key = resume_id`.
- Re-running replaces derived rows only if `manually_edited = false`.
- After 3 failed attempts, status = `failed`; recruiter may retry manually.

## 7. Status Update Contract

| Current | Allowed next |
|---|---|
| queued | validating, failed |
| validating | extracting_text, failed, needs_review |
| extracting_text | extracting_data, needs_review, failed |
| extracting_data | matching, needs_review, failed |
| matching | completed, needs_review, failed |
| completed | (re-run only via re-match) |
| needs_review | completed (after manual fix/retry) |
| failed | queued (retry) |

## 8. Timing Targets

| Stage | Target p50 (2-page digital PDF) |
|---|---|
| validate + store | < 0.5 s |
| text extraction | < 1 s |
| structured extraction (deterministic) | < 2 s |
| matching | < 1 s |
| summary (template) | < 0.1 s |
| total | < 5 s; with OCR up to 30 s |

## 9. Logging

Log stage name, resume ID (UUID), duration, status, error code. Never log text,
email, phone, or name.
