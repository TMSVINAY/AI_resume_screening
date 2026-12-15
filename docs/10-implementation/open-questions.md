# Open Questions and Decisions Log

**Document ID:** IMP-003

Agents: do not guess. If a requirement is unclear, add a row here (next ID)
and continue with items that are not blocked. Blocked items stop.

## Open Questions

| ID | Question | Options | Recommended | Why | Risks | Must resolve before | Status |
|---|---|---|---|---|---|---|---|
| OQ-01 | Licence for the repository | MIT, Apache 2.0, proprietary | MIT (already placed in `LICENSE` as proposed) | Simple, permissive, matches open tools | Licence may not fit commercial plans | Public release | Open |
| OQ-02 | Retire the legacy Streamlit prototype idea? | Retire and build the web app (ADR-0001); or keep Streamlit as separate demo | Retire | RBAC, storage, and workflow need the web stack | Owner may expect a quick Streamlit demo | Phase 1 start | Open |
| OQ-03 | PDF text library licence | PyMuPDF (AGPL / commercial) vs `pdfplumber` + `pypdf` (MIT/BSD) | `pdfplumber` + `pypdf` unless AGPL is acceptable | Avoids AGPL obligations in a closed product; slightly slower | Extraction quality differences; benchmark needed | Phase 3 start | Open |
| OQ-04 | Default retention period and audit retention | 180 days / 365 days, or operator-defined | Confirm with operator's legal adviser | Placeholder values | Wrong retention may break policy | Phase 7 | Open |
| OQ-05 | Resume language scope | English only, or detect and flag other languages | English only in release 1; flag non-English as needs_review | Evaluation data is English | Non-English resumes extract poorly | Phase 4 | Open |
| OQ-06 | Multi-tenancy | Single organisation per deployment (assumed), or multi-org | Single organisation for release 1 | Simpler security model | A second organisation needs a new deployment | Phase 7 review | Open |
| OQ-07 | Per-job retention override | Global setting only, or per-job days | Global only in release 1 | Simpler; no job-level data policy screens | Some roles may need shorter retention | Phase 7 | Open |
| OQ-08 | Virus scanner (ClamAV) on upload | Add scan step or document gap | Document gap; files never executed; add later if operator requires | Extra container + signature updates | Malware in stored file if a user downloads and opens it | Phase 7 | Open |
| OQ-09 | Hosting target | Single VM with Docker Compose; managed cloud services; Kubernetes | Single VM or small cluster with Docker Compose | Scale is small (5k resumes/month) | Re-architecture for cloud | Phase 7 deployment | Open |
| OQ-10 | Backup destination and key ownership | Same provider encrypted storage; off-site; cross-region | Encrypted off-site bucket; keys held by operator | Restore safety | Data loss if backup is lost | Phase 7 | Open |
| OQ-11 | Email (SMTP) for invites and reset | Configure SMTP for invite/reset emails, or admin sends token manually | Admin sends token manually in release 1; optional SMTP later | Avoids mail infrastructure | Manual step for admins | Phase 1 | Open |
| OQ-12 | Scoring weight defaults confirmation | Approve 45/20/10/10/10/5 with 0.5 partial credit | Approve as documented | Reasoned defaults; configurable per job | Owner may want different weights | Phase 2 (config stored) / Phase 5 (enforced) | Open |
| OQ-13 | Skill taxonomy seed size and ownership | Build ~300 skill seed in Phase 4; who maintains it later | Seed ~300 common software/data skills; admin maintains | Needed for extraction and matching | Coverage gaps | Phase 4 start | Open |
| OQ-14 | Candidate data export for data subject requests | Manual Admin export now, or automated | Add "Export candidate data" CSV action in Phase 7 | Supports privacy requests | Manual effort | Phase 7 | Open |
| OQ-15 | Re-match behaviour on existing review status | Keep review status and history (documented), or reset reviews | Keep status, store new match version as separate row history | No lost human work | Old score disappears from active row; history in audit | Phase 5 | Open |

## Decision Log (resolved)

| ID | Date | Resolution | Decided by |
|---|---|---|---|
| D-01 | 2026-12-15 | Default stack: Next.js + FastAPI + PostgreSQL 16 + pgvector + Redis/Celery + S3-compatible storage (ADR-0001..0005) | Solution Architect (to be confirmed by product owner, see OQ-02) |
| D-02 | 2026-12-15 | Deterministic matching engine; LLM optional with fallback (ADR-0003) | Solution Architect |
| D-03 | 2026-12-15 | Scoring input excludes protected attributes; enforced by schema and tests | Solution Architect |

## How to Use This File (agents)

1. Check this file before a phase starts. Resolved questions become updates to
   the relevant doc and get a Decision Log row.
2. If you find a new gap, add a row with: question, options, recommendation,
   reasoning, risk, when it must be resolved.
3. Continue with work not blocked by the question.
4. Do not edit docs to answer an open question without product owner approval.
