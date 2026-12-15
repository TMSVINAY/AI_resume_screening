# AI Architecture

**Document ID:** ARC-005

This file defines the AI pipeline at architecture level. Detailed behaviour is
in `docs/06-ai-and-matching/`.

## 1. Design Principles

1. **Deterministic first.** Every required capability works with rules, the
   skill taxonomy and local embeddings. No paid API is required.
2. **LLM is an optional enhancement** behind a provider interface.
3. **Evidence for every claim.** Each extracted field and matched skill keeps
   source reference and confidence.
4. **Name-blind scoring.** The scoring input excludes names and protected
   attributes.
5. **No silent failure.** Fallback is explicit (`fallback_used`, lower
   confidence, or `not assessed`).

## 2. AI / NLP Approach Evaluation

| Approach | Use in this system | Accuracy expectation | Cost | Limitations | Fallback if unavailable |
|---|---|---|---|---|---|
| Deterministic rules (regex, section headings, dictionaries) | Email, phone, dates, section split, exact skills, education levels, certifications | High for structured patterns (email ~98%, phone ~90% on clean text); lower for free-form skills (~75%) | Free, fast | Misses synonyms and unusual formats | Never unavailable; it is the baseline |
| Skill taxonomy + alias matching | Skill normalisation and exact/related skill match | High with a maintained taxonomy; depends on coverage | Free, maintenance cost | Needs curation; new skills need updates | Manual add by admin |
| NLP NER (spaCy) | Name, organisation, location, dates in unstructured text | Medium (names ~70–85%, orgs ~60–75% on resumes) | Free, local model | Model must be installed; weaker on unusual layouts | Regex/pattern fallback; mark field `not_found` |
| Embeddings (sentence-transformers) | Semantic similarity for skills, experience text, job-description extraction; re-ranking | Medium–high for related skill/semantic match; not exact | Free local model; CPU cost | Can over-match unrelated text; needs threshold tuning | Taxonomy-only matching |
| LLM extraction (structured JSON) | Optional: improve structured extraction and summary from messy text | Higher on free-form text; risk of hallucination | Per-call cost or self-hosted compute; latency | Prompt injection from resume text; inconsistent output; privacy impact | Deterministic extractor + template summary |
| LLM semantic matching | Optional: adjust `partial` relations or evidence explanation | Modest gain; risk of inconsistency | Cost, latency | Non-reproducible unless temperature 0 and cached | Embedding + taxonomy matcher |

**Recommendation:** hybrid pipeline.

- Text extraction: deterministic (PyMuPDF, python-docx, Tesseract OCR).
- Contact details, dates, education levels: deterministic rules.
- Skills: taxonomy alias matcher + embeddings for near matches.
- Experience: deterministic date parsing + overlap merging.
- Matching and score: deterministic factor engine using taxonomy and
  embeddings. Reproducible. Always available.
- Optional LLM: improves extraction of messy sections and writes the candidate
  summary; its output is validated against a strict schema and stored with
  `source = "llm"`. If validation fails, discard and fall back.
- Job requirement suggestion (FR-JOB-14): deterministic dictionary + optional
  LLM; user always confirms before saving.

## 3. AI Gateway

```python
class AIProvider(Protocol):
    name: str
    def is_available(self) -> bool: ...
    def extract_resume(self, text: str, pages: list[PageText]) -> ExtractionOutput: ...
    def summarize_candidate(self, facts: CandidateFacts) -> SummaryOutput: ...
    def embed(self, texts: list[str]) -> list[list[float]]: ...
```

Implementations:
- `LocalProvider` — deterministic rules + local embeddings + template summary.
  Always available. Default.
- `LLMProvider` — OpenAI-compatible endpoint or local Ollama. Enabled by env
  `AI_LLM_ENABLED=true` plus `AI_LLM_BASE_URL` and `AI_LLM_MODEL`. API key is
  optional for local endpoints.
- Wrapper applies: timeout (10 s extract, 10 s summary), 1 retry on 5xx,
  max token limits, JSON schema validation, prompt-injection defences.

**Prompt-injection defence:** resume text is treated as untrusted data. It is
placed inside delimiters and the system prompt states that instructions inside
resume text must be ignored. Output must match the JSON schema. Output is never
executed. See `docs/06-ai-and-matching/resume-parsing.md`.

## 4. Scoring Input Contract

`ScoringCandidateInput` (the only data the scoring engine may see):

```json
{
  "skills": [{"name": "Python", "taxonomy_id": "...", "confidence": 0.95, "source": "exact|alias|embedding"}],
  "total_experience_years": 5.5,
  "experience_status": "verified|unverified",
  "education": [{"level": "bachelor", "field": "Computer Science"}],
  "certifications": ["AWS Certified Solutions Architect"],
  "projects": ["..."],
  "extraction_quality": 0.86
}
```

Not included: full name, email, phone, location, photo, age, gender,
nationality, resume file name.

## 5. Versioning and Evaluation

- `MATCHER_VERSION` (for example `m1.0`) is a constant. Change it when scoring
  logic changes. Stored on every match.
- `SCORING_CONFIG_VERSION` increments when weights/relations change.
- Evaluation dataset: `examples/` synthetic resumes with expected outputs.
  Thresholds in `docs/06-ai-and-matching/evaluation-and-benchmarking.md`.

## 6. Privacy in the AI Pipeline

- Default mode: all AI runs locally inside the deployment.
- LLM mode: admin must explicitly enable it. Settings page shows what data is
  sent (structured facts and redacted text). Candidate names, emails and phone
  numbers are masked before any external call.
- No resume text in logs or error traces.
