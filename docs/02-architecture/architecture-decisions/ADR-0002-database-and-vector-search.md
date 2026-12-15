# ADR-0002 — Database: PostgreSQL 16 with pgvector

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

Data is strongly relational (users → jobs → sessions → resumes → candidates →
matches → reviews). Matching also needs semantic similarity between skills and
text, which normally uses vectors. Volume: up to 200,000 resumes stored, 20
concurrent users.

## Options

| Option | Pros | Cons |
|---|---|---|
| A. PostgreSQL + pgvector | One database, ACID, JSONB, full-text search, vector index (HNSW/IVFFlat), mature backups | Vector search slower than a dedicated engine at very large scale (>10M vectors); not a problem here |
| B. PostgreSQL + separate vector DB (Qdrant/pinecone) | High vector performance | Two data stores to back up, secure and keep in sync |
| C. MongoDB | Flexible schema | Weak relational integrity for the core model |
| D. MySQL | Relational | No native vector support at this maturity; less JSONB ergonomics |

## Decision

Use **PostgreSQL 16** with the **pgvector** extension. Use `vector(384)` for
embeddings from the local all-MiniLM model.

## Consequences

- One backup and recovery process.
- Vector column and HNSW index live on the skill/taxonomy and job requirement
  embedding tables.
- If the deployment cannot install pgvector, the system falls back to
  taxonomy-only matching (degraded but functional). Document this in the
  deployment troubleshooting.
- Migration to a dedicated vector DB is possible later without changing the
  domain model.
