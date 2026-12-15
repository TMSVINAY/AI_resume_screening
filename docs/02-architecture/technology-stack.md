# Technology Stack

**Document ID:** ARC-002  
**Status:** Recommended baseline (ADR-0001)

## 1. Recommendation

| Layer | Technology | Version | Why |
|---|---|---|---|
| Frontend | Next.js (App Router) + React + TypeScript | Next 14+, React 18+, TS 5+ | Server rendering for fast first load, one language for UI, strong typed API models |
| Styling | Tailwind CSS + Radix UI primitives | current at phase start | Consistent design system, accessible primitives |
| Charts | Recharts | current | Simple, adequate for dashboard charts |
| Backend API | Python 3.12, FastAPI, Uvicorn | latest stable | Team skill, async, OpenAPI generation, Pydantic validation |
| ORM / migrations | SQLAlchemy 2.0, Alembic | latest stable | Mature, typed models, forward migrations |
| Validation | Pydantic v2 | latest | One schema for API input/output and settings |
| Database | PostgreSQL 16 + `pgvector` | 16 | Relational integrity, JSONB for flexible breakdowns, vector search for skills, no extra DB to operate |
| Queue / cache | Redis 7 | 7 | Simple, reliable broker and cache |
| Workers | Celery | 5.x | Mature retry, scheduling (`beat`), task routing |
| File storage | S3-compatible (MinIO on-prem or any S3 provider) | current | Private buckets, signed URLs, independent scaling |
| PDF text | PyMuPDF (`fitz`) primary; `pdfplumber` fallback | current | Fast, accurate layout and text; fallback for edge cases |
| OCR | Tesseract 5 via `pytesseract` (language: eng) | 5 | Free, offline, predictable; enough for text-based screening |
| DOCX | `python-docx` | current | Standard and reliable |
| NLP embedding | `sentence-transformers` with an all-MiniLM model (local) | current | Offline embeddings, no API cost; optional OpenAI embeddings via provider interface |
| Skills extraction | spaCy `en_core_web_sm` optional; taxonomy dictionary matching as baseline | current | Deterministic baseline works without model downloads |
| LLM (optional) | Provider interface: OpenAI-compatible API or local Ollama; disabled by default | — | Enhancement only, with fallback |
| Auth | Custom session auth (server-side sessions in Redis) | — | Simpler than full identity provider for 4 internal roles; see ADR-0001 |
| Tests | pytest, httpx, Playwright, Vitest | current | Backend, API, E2E, UI unit |
| Containers | Docker, Docker Compose | current | Simple single-host deployment |

## 2. Explicit Non-Choices

| Option | Why not chosen now |
|---|---|
| Streamlit prototype UI (legacy README) | Single-user, weak RBAC and multi-page flows; kept as prototype reference only (ADR-0001) |
| Microservices | Too much operational cost for this scale; modular monolith is enough |
| MongoDB | Relational data with strong relations and constraints; Postgres JSONB covers flexible parts |
| Elasticsearch | Postgres text + trigram indexes cover search needs at this scale |
| Django | FastAPI gives explicit API contracts and lighter async workers |
| Paid AI API as requirement | Violates business constraint BRQ-12 / assumption A-05 |
| Hosted auth provider | Not required; adds an external dependency |

## 3. Version Pinning Rules

- Pin exact versions in `pyproject.toml` / lock files and `package.json` lock.
- Python dependencies managed with `uv` or `pip-tools` (choose in Phase 1 and
  document).
- Node dependencies with `pnpm` or `npm` (choose in Phase 1, keep one).

## 4. Environments

See `docs/09-deployment/environment-strategy.md`: local, dev, staging,
production. Same stack in all environments; only scale and config differ.

## 5. Upgrade Policy

- Security patches: within 7 days for high/critical.
- Major versions: review yearly; record an ADR if a component is replaced.

## 6. Cost Profile

All primary components are open source. Expected running cost is compute and
storage only. Optional LLM usage is metered by the chosen provider and disabled
by default.
