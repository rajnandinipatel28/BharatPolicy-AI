# BharatPolicy AI - Project Interview Guide

## 1. One-minute explanation

BharatPolicy AI is a local-first citizen-assistance prototype for Indian budget questions and government-scheme discovery. Users can ask source-backed budget questions, create a profile, receive explainable scheme recommendations, compare schemes, run what-if scenarios, and export a citizen benefit report.

The application has two mostly independent paths:

1. **Budget Q&A:** PDF files -> cleaned page blocks -> provenance-linked chunks -> local embeddings -> FAISS or NumPy retrieval -> Ollama answer generation, with extractive fallback.
2. **Scheme discovery:** CSV scheme metadata -> normalized user profile -> transparent rule-based scoring and eligibility checks -> recommendations, comparison, and action checklist.

The backend is Flask and the UI is Streamlit. The default configuration avoids cloud APIs and uses deterministic hash embeddings; Ollama and sentence-transformers are optional runtime choices.

## 2. Repository map

| Path | Purpose |
|---|---|
| `backend/app.py` | Flask application factory, API routes, response envelopes, impact summary and report assembly |
| `backend/config.py` | Environment loading and typed `Settings` values |
| `backend/embeddings.py` | Deterministic hash embedding implementation |
| `backend/index_builder.py` | PDF extraction, chunking, IDs, embedding cache, FAISS/NumPy index creation |
| `backend/rag_service.py` | Index loading, query embedding, retrieval, confidence, Ollama generation, fallback, citations |
| `backend/recommender.py` | CSV loading, profile normalization, scoring, eligibility diagnostics, comparison |
| `frontend/streamlit_app.py` | Streamlit pages, session state, backend HTTP client, report download |
| `evaluation/baseline_runner.py` | Baseline question runner and API-level proxy metrics |
| `data/schemes_master.csv` | Scheme rules and metadata |
| `data/raw/` | Source budget PDFs |
| `data/index/` | Generated vectors and metadata used at runtime |
| `data/evaluation/baseline_questions.json` | Starter baseline question set |
| `tests/test_app.py` | API contract and validation tests |
| `tests/test_provenance.py` | Deterministic IDs, chunking, index provenance and citation tests |
| `tests/test_recommender.py` | Recommendation behavior test |
| `tests/test_baseline_eval.py` | Dataset and evaluation-report tests |
| `validate.py` | Lightweight dependency, artifact, service, and endpoint validation |
| `scripts/*.bat` | Windows wrappers for indexing, backend, and frontend |
| `README.md` | Quick start, API contract, capabilities, and limitations |
| `DEMO.md` | Windows setup and demo walkthrough |
| `ROADMAP.md` | Planned production features and known limitations |

Generated/runtime artifacts such as `data/index/vectors.npy`, `data/index/embedding_cache.npz`, and the pre-indexed metadata are tracked or documented for the prototype. Rebuild them when source PDFs or provenance logic changes.

## 3. Architecture and request flow

### Startup

`backend.app.create_app()` loads `Settings`, enables CORS, constructs one `RAGService` and one `SchemeRecommender`, then registers the routes. `RAGService.__init__()` immediately calls `refresh_index()`, which validates metadata and loads either `faiss.index` or `vectors.npy`.

### Budget Q&A

1. `POST /api/ask-budget` validates a non-empty question and language (`en` or `hi`).
2. `RAGService.answer()` trims the question and calls `_retrieve_chunks()`.
3. `_embed_query()` uses an LRU-cached query embedding. The configured backend is hash embedding by default, or sentence-transformers when selected.
4. Retrieval searches FAISS when available; otherwise it uses the NumPy vector artifact. Scores are converted from L2 distance and filtered by `RETRIEVAL_MIN_SCORE`.
5. `_answer_with_ollama()` sends only retrieved context to the local Ollama `/api/generate` endpoint.
6. If Ollama is unavailable or returns no answer, `_extractive_fallback()` returns excerpts from the retrieved chunks.
7. `_confidence_from_chunks()` calculates a weighted score from the top three retrieval scores. The result includes citations, structured citation data, chunks, confidence, and a low-confidence notice when appropriate.

### Index build

`backend.index_builder.build_index()` finds PDFs, calls `extract_pdf_document()`, and uses `chunk_page_units()` to preserve page boundaries and paragraph provenance. Document and chunk IDs are SHA-256-derived and deterministic. Embeddings use a SHA-1-keyed `.npz` cache. The builder writes:

- `chunks_meta.json`
- `documents_meta.json`
- `retrieval_config.json`
- `faiss.index`, if FAISS is installed; otherwise `vectors.npy`
- `embedding_cache.npz`

Default chunk size is 700 characters with 120-character overlap. The current implementation packs page units and does not allow chunks to cross pages.

### Scheme recommendations

`SchemeRecommender` loads and fills missing values in `data/schemes_master.csv`. `_normalize_profile()` converts age, income, occupation, state, and tags into predictable types. `_score_scheme()` awards points for occupation, state, income, age, and tag matches. `recommend()` removes results below the default minimum score of 3, sorts by score, and limits `top_n`.

`_evaluate_eligibility()` separately produces `is_eligible`, passed checks, and blockers. This distinction matters: a scheme can be recommended as relevant while still requiring eligibility review. `_build_action_checklist()` adds documents, portal verification, and the official application link.

### Frontend flow

`frontend/streamlit_app.py` stores profile, chat history, recommendations, comparison, and impact summary in `st.session_state`. The four pages are:

- **Smart Budget Chat:** calls `/api/ask-budget`.
- **User Profile:** edits age, income, occupation, state, and tags; includes persona presets.
- **Scheme Recommendations:** calls `/api/recommend-schemes`, compares selected schemes, and runs a what-if profile.
- **Budget Explanation:** calls `/api/impact-summary` and exposes the generated text report for download.

The sidebar polls `/health` and can call `/api/reload-index`.

## 4. API contract and important behavior

All routes return `{ "ok": true, ... }` on success or `{ "ok": false, "error": { "code": ..., "message": ... } }` on validation errors.

| Method and route | Main behavior |
|---|---|
| `GET /health` | Reports RAG readiness, chunk count, scheme count, embedding configuration, and index paths |
| `GET /diagnostics` | Reports artifact existence, retrieval thresholds, provenance-related state, and baseline file presence |
| `POST /api/ask-budget` | Body: `question`, optional `language`; returns answer, chunks, citations, confidence, and notice |
| `POST /api/recommend-schemes` | Body: `profile`, optional `top_n` clamped to 1-10; accepts a top-level profile for compatibility |
| `POST /api/compare-schemes` | Body: `scheme_ids` (1-5) and optional profile |
| `POST /api/impact-summary` | Uses supplied recommendations or computes top matches; adds budget context and report payload |
| `POST /api/reload-index` | Reloads index artifacts without restarting the process |

Important validation examples:

- Missing question -> HTTP 400, `VALIDATION_ERROR`.
- Language other than `en` or `hi` -> HTTP 400.
- More than five comparison IDs -> HTTP 400.
- Non-array `recommendations` in impact summary -> HTTP 400.

## 5. Setup and execution commands

These are the verified commands documented by the repository. On Windows, use the batch wrappers or the `.venv` executables directly.

```powershell
py -3.11 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Optional local LLM setup:

```powershell
ollama serve
ollama pull mistral
```

Build or rebuild the retrieval index:

```powershell
python -m backend.index_builder --input-dir data\raw --index-dir data\index
```

Run the services in separate terminals:

```powershell
python -m backend.app
streamlit run frontend\streamlit_app.py
```

Equivalent wrappers:

```powershell
scripts\build_index.bat
scripts\run_backend.bat
scripts\run_frontend.bat
```

Useful validation and test commands:

```powershell
python validate.py
pytest -q
python -m evaluation.baseline_runner
```

The baseline runner intentionally reports API success, evidence, citations, fallback usage, and round-trip latency. It does **not** claim Recall@K, Precision@K, faithfulness, or stage-level latency because the current code does not expose those measurements.

## 6. Configuration to know

Configuration is loaded by `backend.config.get_settings()` from `.env` with defaults:

- `BACKEND_HOST=127.0.0.1`, `BACKEND_PORT=5000`
- `DATA_DIR=data`, `INDEX_DIR=data/index`
- `EMBEDDING_BACKEND=hash`, `HASH_EMBEDDING_DIM=384`
- `OLLAMA_BASE_URL=http://127.0.0.1:11434`, `OLLAMA_MODEL=mistral`
- `OLLAMA_TIMEOUT_SEC=75`, `LLM_MAX_TOKENS=128`
- `MAX_CONTEXT_CHUNKS=4`, `RETRIEVAL_K=6`, `RETRIEVAL_MIN_SCORE=0.32`
- confidence thresholds: high `0.78`, medium `0.55`

`sentence-transformers` is listed in `requirements.txt`, but the default hash backend does not require downloading a model. FAISS is optional even though the service automatically uses it when installed.

## 7. Design decisions and trade-offs

- **Local-first:** avoids external API keys, cloud latency, and sending policy questions to a third party.
- **Hash embeddings by default:** deterministic and lightweight, but less semantically powerful than a trained embedding model.
- **FAISS plus NumPy fallback:** improves portability; the system remains usable without FAISS.
- **Ollama plus extractive fallback:** gives natural-language answers when available while preserving a degraded offline mode.
- **Separate relevance and eligibility:** ranking explains matching signals, while eligibility reports hard blockers.
- **Provenance metadata:** deterministic document/chunk IDs, page numbers, sections, and content hashes make citations inspectable.
- **In-memory Streamlit session state:** simple for a prototype, but not multi-user persistence.
- **Prompt-guided Hindi:** `language="hi"` changes generation guidance; it is not a full translation/i18n system.

## 8. Likely interview questions and concise answers

### Product and architecture

1. **What problem does this solve?**  
   It reduces the effort required for citizens to understand budget documents and identify potentially relevant government schemes.

2. **Why use RAG instead of sending the whole PDF to an LLM?**  
   Retrieval limits context, improves source attribution, reduces token usage, and makes the answer traceable to pages and chunks.

3. **What happens when the LLM is down?**  
   The service logs the failure and returns an extractive answer from retrieved chunks; if retrieval is empty, it returns an explicit no-context response with low confidence.

4. **How do you prevent unsupported claims?**  
   The Ollama prompt instructs the model to use only retrieved context, citations are returned, and confidence notices tell users to verify low-confidence answers. This is a prototype safeguard, not a formal factuality guarantee.

5. **How would you make it production-ready?**  
   Add authentication, rate limiting, persistent user data, document versioning, observability, stronger evaluation, full multilingual support, deployment packaging, and security testing. These gaps are also listed in `ROADMAP.md`.

### Retrieval and indexing

6. **How are chunks created?**  
   PyMuPDF extracts sorted page blocks; headings matching `Priority N: ...` become section metadata; paragraph/block units are packed up to 700 characters without crossing page boundaries.

7. **Why are IDs deterministic?**  
   Content-derived IDs make rebuilds reproducible and allow provenance and cache entries to remain stable when content is unchanged.

8. **How is the retrieval score calculated?**  
   FAISS returns L2 distances, which are mapped to `1 / (1 + distance)` and filtered by the configured minimum score. The NumPy fallback uses the same vector artifacts and metadata path.

9. **Why cache embeddings?**  
   Rebuilding an index should not re-embed unchanged chunks. The cache key includes backend, model, dimension, and text.

10. **What would you improve in retrieval?**  
    Add stronger semantic embeddings by default where deployment permits, hybrid lexical retrieval, reranking, document/version filters, and retrieval-grounded evaluation with labeled answers.

### Recommendations

11. **How does a scheme get recommended?**  
    It must meet the minimum match score. Points come from occupation, state, income, age, and profile tags; results are sorted by score and truncated to `top_n`.

12. **Does a recommendation mean the citizen is eligible?**  
    No. Recommendation is relevance ranking. Eligibility is calculated separately and includes blockers such as an income cap, age range, occupation, or state mismatch.

13. **How would you handle policy changes?**  
    Version source documents and scheme records, rebuild indexes through a controlled ingestion process, retain effective dates, and expose source version/date in the API.

### Testing and operations

14. **What is tested today?**  
    API envelopes and validation, deterministic IDs, page-safe chunking, provenance integrity, recommendation behavior, and baseline report generation.

15. **What is not measured by the baseline evaluator?**  
    It does not measure retrieval recall, precision, faithfulness, or separate retrieval/LLM latency. Those metrics require additional instrumentation and labeled evaluation data.

16. **How do you diagnose a failed demo?**  
    Run `python validate.py`, call `GET /health` and `GET /diagnostics`, check that `data/index` contains metadata and vectors, and use `/api/reload-index` after rebuilding.

17. **What are the main security limitations?**  
    The README explicitly notes no authentication or rate limiting. CORS is enabled broadly, input validation is basic, and report/session data is not persisted per user.

## 9. Suggested live walkthrough

1. Run `python validate.py` and show `/health`.
2. Ask a budget question and point to citations and confidence.
3. Load the “Farmer - Maharashtra” or “Student - Uttar Pradesh” preset.
4. Show recommendations, blockers, required documents, and official links.
5. Compare two schemes and run one income what-if.
6. Generate the impact summary and download the citizen report.
7. Explain the offline fallback and the roadmap gaps.

## 10. Inspection boundary

Inspected in detail: `README.md`, `requirements.txt`, `.env.example`, `backend/app.py`, `backend/config.py`, `backend/embeddings.py`, `backend/index_builder.py`, `backend/rag_service.py`, `backend/recommender.py`, `frontend/streamlit_app.py`, `evaluation/baseline_runner.py`, all four test files, `validate.py`, the three batch scripts, the data README files, `DEMO.md`, `ROADMAP.md`, `SUBMISSION_FINAL.md`, and the scheme CSV header/sample rows.

Not inspected line-by-line: `SUBMISSION.md`, the full `data/evaluation/baseline_questions.json`, the full scheme CSV, binary artifacts under `data/index/`, and the PDF contents. Claims about the exact full dataset contents, PDF wording, or uninspected submission text are therefore based only on the filenames, sampled metadata, or the inspected project documentation.
