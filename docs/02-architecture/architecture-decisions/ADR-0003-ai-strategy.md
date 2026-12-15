# ADR-0003 — AI Strategy: Deterministic Baseline with Optional LLM

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

The system must extract structured data, normalize skills, match candidates,
explain scores and write summaries. Requirements say the product must not
depend on a paid AI API (BRQ-12). Accuracy must be measurable, scores must be
reproducible, and bias must be controlled.

## Options

| Option | Pros | Cons |
|---|---|---|
| A. LLM-first (send text to LLM for everything) | Good handling of messy text | Cost, latency, non-determinism, privacy risk, outage risk, hallucination |
| B. Rules only | Free, predictable, reproducible | Misses synonyms, weaker on free-form formatting |
| C. Hybrid: rules + taxonomy + local embeddings, LLM optional | Reproducible baseline, no paid dependency, good accuracy on common resumes, LLM improves when available | More components to build; must maintain taxonomy |

## Decision

Choose **Option C**.

- Deterministic extraction, taxonomy matching and local embeddings form the
  required baseline and run in all deployments.
- The LLM provider is optional (`AI_LLM_ENABLED=false` by default). It is used
  only to fill low-confidence fields and to write the candidate summary. Its
  output is schema-validated; failure falls back with `fallback_used = true`.
- Matching and scoring are deterministic. LLM never changes the numeric score.
- Resume text is treated as untrusted input to defend against prompt
  injection.

## Consequences

- We must build and maintain a skill taxonomy (seed set of ~500 skills and
  aliases for Phase 4/5; expanded by admin).
- Embedding model (~90 MB) must be packaged with workers.
- Scores are reproducible for a given `MATCHER_VERSION` and config version.
- LLM enhancements improve slowly over time without changing the core.
