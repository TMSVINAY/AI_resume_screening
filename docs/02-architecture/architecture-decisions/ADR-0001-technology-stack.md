# ADR-0001 — Technology Stack for Release 1

- **Status:** Accepted (subject to product-owner confirmation on the legacy
  Streamlit prototype; see Consequences)
- **Date:** 2026-12-15
- **Deciders:** Solution Architect, Product Owner

## Context

The repository's original README described a Streamlit single-user prototype
(Python + Streamlit + LLM API). The product requirements now need:

- Multiple users with four roles and record-level access control.
- Secure private resume storage and audit logging.
- Background processing for OCR, extraction and matching.
- Ranked screening workspace, reports, and a responsive enterprise UI.
- Optional LLM with a fully working offline fallback.

## Options

| Option | Pros | Cons |
|---|---|---|
| A. Keep Streamlit | Fast to build a demo | Single-process state, weak auth/RBAC, hard to build multi-page workflow and API, no clean background workers |
| B. Next.js + FastAPI + Postgres + Redis + Celery + S3 | Clear separation, strong API contract, background processing, mature ecosystem, Python for AI, TS for UI | Two languages, more deployment units |
| C. Django + HTMX | One language, built-in admin/auth | Less flexible UI for interactive ranking workspace; async workers still needed |
| D. Streamlit prototype + separate API | Reuses prototype idea | Adds complexity without solving the UI limits |

## Decision

Choose **Option B**. Use a modular monolith: FastAPI backend, Next.js
frontend, PostgreSQL 16, Redis + Celery, S3-compatible storage. See
`docs/02-architecture/technology-stack.md`.

## Consequences

- The legacy Streamlit README is archived at `docs/legacy/initial-readme.md`.
  It remains a useful description of the original intent but is not the build
  target.
- Two runtimes (Node and Python) must be present in the build environment.
- Operational cost increases slightly (more containers). Docker Compose keeps
  local development simple.
- **Open item:** the product owner must confirm that the Streamlit prototype is
  retired (tracked as OQ-02 in `open-questions.md`) or ask for it to be kept as
  a throwaway demo tool.
