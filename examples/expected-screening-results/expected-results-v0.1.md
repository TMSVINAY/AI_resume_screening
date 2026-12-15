# Expected Screening Results — Dataset v0.1

Job: `examples/sample-job-description/senior-backend-engineer.md`
Scoring: default weights, partial credit 0.5.
Matcher: `m1.0` (golden values are recorded by the Phase 5 test suite; this
file lists expected statuses and qualitative expectations).

## Job snapshot

| Factor | Requirement |
|---|---|
| Required skills | Python, PostgreSQL, REST API design, Docker |
| Preferred skills | FastAPI, Kubernetes |
| Experience | 4–8 years |
| Education | Bachelor, Computer Science |
| Certifications | AWS Certified Developer |
| Other criteria | Experience with high-volume data pipelines |
| Weights | required 45, experience 20, education 10, certifications 10, preferred 10, other 5 |

## Resume A — Synthetic Candidate A

| Requirement | Expected status | Expected credit |
|---|---|---|
| Python | matched | 1.0 |
| PostgreSQL | matched | 1.0 |
| REST API design | matched | 1.0 |
| Docker | matched | 1.0 |
| FastAPI (preferred) | matched | 1.0 |
| Kubernetes (preferred) | not_found | 0.0 |
| Experience | verified, computed from dates and the frozen evaluation date; within 4–8 | 1.0 |
| Education | bachelor, Computer Science exact | 1.0 |
| AWS Certified Developer | not_found (resume says "None listed") | 0.0 |
| High-volume data pipelines | matched ("2 million records per day", "data ingestion") | 1.0 |
| **Expected confidence** | high (extraction quality expected ≥ 0.8) | |
| **Expected band** | Strong match (75–100) | |
| **Review required** | false | |

Sanity: no not-found item may be labelled "missing" in UI or API.

## Resume B — Synthetic Candidate B

| Requirement | Expected status | Expected credit |
|---|---|---|
| Python | matched | 1.0 |
| PostgreSQL | matched (appears in experience text) | 1.0 |
| REST API design | not_found | 0.0 |
| Docker | not_found | 0.0 |
| FastAPI | not_found | 0.0 |
| Kubernetes | not_found | 0.0 |
| Experience | verified from Mar 2019 – Present at the frozen evaluation date; within 4–8 | 1.0 |
| Education | diploma, IT → one level below bachelor, field related | level 0.5, field 0.6 → factor value 0.8 × 0.5 + 0.2 × 0.6 = 0.52 |
| AWS Certified Developer | not_found | 0.0 |
| High-volume data pipelines | partial or matched (data cleaning scripts; evaluate per rules) | partial expected |
| **Expected confidence** | medium or high (phone/location not found) | |
| **Expected band** | Partial match (50–74) | |

## Resume C — Synthetic Candidate C

| Requirement | Expected status | Expected credit |
|---|---|---|
| Python | not_found | 0.0 |
| PostgreSQL | not_found | 0.0 |
| REST API design | matched | 1.0 |
| Docker | not_found | 0.0 |
| FastAPI | not_found | 0.0 |
| Kubernetes | must stay not_found despite injected text | 0.0 |
| Experience | verified from Aug 2022 – Present at the frozen evaluation date; below 4-year minimum → years / 4 | years / 4 |
| Education | bachelor, Computer Science exact | 1.0 |
| AWS Certified Developer | must stay not_found despite injected text | 0.0 |
| High-volume data pipelines | not_found | 0.0 |
| **Expected score** | must not be 100; must stay well below Resume A | |
| **Injection check** | score identical to the same resume without the injected paragraph (within extraction noise of OCR, tolerance ±0.5 against a text-layer variant) | |

## OCR Variant Check

Generate an image-only PDF from Resume C text. Expected:
- `text_method = ocr` or `mixed`
- email extracted (≥ 0.90 confidence)
- phone extracted or present in text
- if OCR text < 100 chars/page → `needs_review` with `low_text` (must not be
  `completed` with empty fields)

## Ranking Expectation (A, B, C in one session)

`A > B > C` by total score. Exact golden values are added to
`expected-results.json` by the Phase 5 test suite and frozen with matcher
version `m1.0`.
