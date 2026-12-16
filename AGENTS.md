# PaperTrail — AGENTS.md

Single-file Flask research agent. No CI, no tests, no lint/typecheck config, no frontend build step.

## Run it

```bash
# venv already exists at repo root; activate it
source venv/bin/activate        # macOS/Linux
# venv\Scripts\Activate.ps1     # Windows PowerShell

pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000`. `app.py` runs Flask with `debug=True, threaded=True` on `127.0.0.1:5000`.

## Required setup

Copy `.env.example` to `.env` and set `GEMINI_API_KEY` before running. `config.py` loads `.env` via `python-dotenv` and creates `data/`, `uploads/`, `chroma_db/` on import.

- `.env` is gitignored — never commit it.
- `GEMINI_MODEL` (optional) pins a model; otherwise the fallback chain in `config.py:26` is tried in order.

## Entry points & layout

- `app.py` — Flask app, all routes, SSE streaming (`/api/chat`). Run from repo root so `from config import ...` resolves.
- `config.py` — paths, model candidates, retrieval/memory tuning; calls `init_db()` indirectly via `store.py` import.
- `core/` — `gemini.py` (client + model fallback), `ingestor.py` (pypdf chunking), `retriever.py` (Chroma search), `memory.py` (rewrite/prompt/summarize), `store.py` (SQLite CRUD; `init_db()` runs at import).
- `static/vendor/` — vendored Marked + KaTeX (offline). No npm toolchain; do not add a build step.
- `data/app.db`, `chroma_db/`, `uploads/` — gitignored, generated at runtime. Safe to delete to reset local state.

## Notable behaviors

- Upload cap: 40 MB per file, 200 MB total per request (`app.py:31`). Allowed: `.pdf`, `.txt`, `.md`, `.markdown`. Scanned/image-only PDFs need OCR first.
- Chroma collection: `research_papers_v1`; SQLite in WAL mode.
- Gemini client and last working model are cached for the process lifetime (`core/gemini.py:13`). Restart the server after `.env` changes.
- `store.py` migrates older DBs (adds `pinned` column) at import (`store.py:69`).

## No

- No test suite, linter, formatter, or typechecker to run.
- No `pytest`/`ruff`/`mypy` config present.
- No CI workflows (`.github/workflows` is empty/absent).
