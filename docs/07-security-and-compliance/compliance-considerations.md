# Compliance Considerations

**Document ID:** SEC-006

> **Important:** This project has not been audited or certified. Nothing in
> this document is a claim of compliance with any law or standard. It lists
> considerations for the operating organisation and its advisers.

## 1. Applicable Areas to Consider

| Area | Consideration | Design response |
|---|---|---|
| Personal data protection (for example GDPR-style or India DPDP-style rules, depending on the operator's jurisdiction) | Lawful basis, notice, purpose limitation, data subject rights, retention, security | Purpose limited to screening; retention job; access control; audit trail; deletion support; minimisation. Legal basis and notices are the operator's responsibility. |
| Automated decision-making | Rules on decisions made without human involvement and rights around profiling | BR-01: no automated decisions. Human review required for every outcome. Documented scoring is transparent. |
| Employment / anti-discrimination law | Protected characteristics must not influence screening | BR-03, scoring input contract, invariance tests |
| Data localisation / transfer | External LLM may transfer data outside the region | LLM off by default; local embeddings; admin notice; optional local LLM endpoint |
| Records retention | Keep recruiting records for a defined period | Configurable retention |
| Security standards | Operator may need OWASP ASVS / ISO-aligned controls | Controls mapped in `security-architecture.md`; independent assessment required |

## 2. Operator Responsibilities

The organisation that deploys the system must:

1. Define and publish a candidate privacy notice.
2. Define its legal basis for processing resumes.
3. Set a retention period suitable for its jurisdiction (default 180 days is a
   placeholder).
4. Decide whether external AI processing is allowed, and if so, update notices
   and contracts.
5. Answer data subject requests using the manual processes in
   `privacy-and-retention.md`.
6. Run periodic access reviews of admin accounts.

## 3. Built-In Support

| Need | Support |
|---|---|
| Access control | RBAC + scope, verified by tests |
| Auditability | `audit_logs` for security-relevant actions |
| Retention | Configurable days, daily cleanup, manual delete |
| Minimisation | Defined extracted field list; no photos |
| Transparency to candidates | Explainability docs; operator notice |
| Human oversight | BR-01, review workflow |
| Non-discrimination | BR-03, invariance tests, bias register |
| Data portability | CSV export of reports; candidate data export in Phase 7 |

## 4. Gaps (Honest List)

| Gap | Impact | Plan |
|---|---|---|
| No certification or external audit | Cannot claim compliance | Operator decides if needed |
| No automated data subject request workflow | Manual admin effort | Phase 7 adds candidate data export; deletion exists |
| No virus scanning of uploads | Malware risk if files are opened by users | Files never executed; optional ClamAV in Phase 7 (OQ-08) |
| No MFA | Account takeover risk | Future |
| No field-level encryption in DB | Relies on disk encryption | Acceptable for baseline; revisit if required |
| Accessibility: WCAG 2.1 AA is a target, not audited | May have gaps | Audit before formal claim |
| Retention defaults are placeholders | May not match jurisdiction | Confirm OQ-04/OQ-07 |

## 5. Vendor and Third-Party Notes

- Core stack is open source; licence obligations (MIT/BSD/Apache) are compatible
  with commercial use. Check licences during dependency review.
- Optional LLM provider: data processing terms of that provider apply only if
  enabled.
- Tesseract, sentence-transformers model licence and PyMuPDF licences must be
  reviewed in Phase 3 (PyMuPDF is AGPL/commercial — if AGPL is not acceptable,
  use `pdfplumber` + `pypdf` instead; tracked as OQ-03).

## 6. Review Triggers

Re-run this assessment when: LLM is enabled, a new region is deployed, a new
data field is extracted, multi-tenancy is added, or a new regulation applies.
