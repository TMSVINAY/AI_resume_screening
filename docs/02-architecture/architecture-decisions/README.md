# Architecture Decision Records (ADRs)

| ADR | Title | Status | Date |
|---|---|---|---|
| [ADR-0001](ADR-0001-technology-stack.md) | Technology stack for release 1 (replaces Streamlit prototype) | Accepted (pending product owner confirmation of prototype retirement) | 2026-12-15 |
| [ADR-0002](ADR-0002-database-and-vector-search.md) | PostgreSQL 16 with pgvector | Accepted | 2026-12-15 |
| [ADR-0003](ADR-0003-ai-strategy.md) | Hybrid deterministic + embeddings, optional LLM | Accepted | 2026-12-15 |
| [ADR-0004](ADR-0004-file-storage.md) | Private S3-compatible object storage | Accepted | 2026-12-15 |
| [ADR-0005](ADR-0005-async-processing.md) | Redis + Celery for async work | Accepted | 2026-12-15 |

## Creating a new ADR

1. Copy `templates/architecture-decision-template.md`.
2. Name it `ADR-NNNN-short-title.md` with the next number.
3. Add it to the table above.

## Status values

`Proposed`, `Accepted`, `Superseded by ADR-NNNN`, `Rejected`.
