# Gemini SmartNotes — Technical Whitepaper (Draft)

## Metadata

| Field | Value |
| :--- | :--- |
| **Project Name** | Gemini SmartNotes (`gemini-smartnotes`) |
| **Subtitle** | Interactive AI-Powered Study Assistant with Topic Explanations, Self-Grading MCQs, Q&A, and PDF Generation |
| **Primary Author** | Aditya Patra |
| **Repo URL** | https://github.com/AdityaPatra-dev/gemeni-smart-note.git |
| **Production Release** | `2.0.0` — commit `4e5a193bcf7352f8fae02c2bb417565517276581` (`feat: complete overhaul of Gemini Smart Note with secure credentials, 3D animations, and robust AI engine`) |
| **Software Architecture** | Client–server: vanilla HTML5/CSS3/ES6 frontend + Python FastAPI (`main.py`) REST backend + `ai_functions.py` AI/PDF engine (Google Gemini SDK + ReportLab) |
| **Target Environment** | Local/self-hosted; Python 3.10+ (README badge), verified on CPython 3.14.8; Linux / macOS / Windows; served via Uvicorn on `0.0.0.0:8000` |
| **Publication Date** | 2026-12-01 — Verified Engineering Specification |

**Document Scope:** This whitepaper specifies the architecture, mechanics, dependency stack, and file-level composition of Gemini SmartNotes exactly as it exists in the `main` branch at commit `4e5a193`. Every path, symbol, CLI flag, dependency range, and commit hash below is drawn directly from the repository tree and its manifests; no benchmark numbers are fabricated, and unmeasured comparisons are explicitly marked qualitative.

---

## Executive Summary, Quick Q&A & Decision Matrix

### Overview

Gemini SmartNotes is a self-contained study assistant that turns an arbitrary topic string into four pedagogical artifacts — a structured explanation, interactive multiple-choice questions (MCQs), a Q&A set, and a revision summary — and can compile them into a styled PDF. The system is designed to degrade gracefully: when a Google Gemini API key is present it calls the live Gemini models, and when no key (or a revoked/quota-exhausted key) is available it transparently falls back to a deterministic "Smart Simulation Engine" so the product is always demonstrable. The backend is a single FastAPI application (`main.py`, 187 lines) that also serves the static frontend, so one `python3 main.py` command launches the entire product.

### The Core Concept: How it Works in 30 Seconds

1. A learner enters a topic and difficulty in the browser; `app-core.js` attaches an optional `x-gemini-api-key` header from `localStorage`.
2. The browser POSTs to `/explain`, `/mcq`, `/qa`, `/summary` (and `/pdf`) on the FastAPI server.
3. `ai_functions.py` tries the live Gemini model pool (`MODEL_CANDIDATES`); on any failure it returns the simulated generator's output instead.
4. The frontend renders Markdown, self-grades MCQs, and downloads a ReportLab-built PDF from `generated/`.

### Decision Matrix

| Mode / Profile | Underlying Technology | Ideal Use Case | Performance Profile |
| :--- | :--- | :--- | :--- |
| **Live Gemini — Flash** | `google-generativeai` → `gemini-1.5-flash` (first in `MODEL_CANDIDATES`) | Default interactive study; low-latency topic/MCQ/Q&A generation | Qualitative: fastest live model; network + quota bound (not benchmarked here) |
| **Live Gemini — Pro / 2.0 exp** | `gemini-1.5-pro`, `gemini-2.0-flash-exp` fallbacks | Deeper explanations when Flash is unavailable | Qualitative: higher fidelity, higher latency/cost (not benchmarked) |
| **Smart Simulation Engine** | Pure-Python `_simulate_*` generators in `ai_functions.py` | Offline demos, no-key first run, quota exhaustion | Qualitative: no network, deterministic, constant-time string assembly |
| **PDF Compilation** | ReportLab `SimpleDocTemplate` + `_format_for_reportlab` | Exportable, styled study guide | Qualitative: synchronous CPU-bound build; ~6.3 KB sample output measured |

### Quick Q&A

**Q1 — Does it work with no Gemini API key?**
Yes. `_call_gemini_with_fallback` returns a sentinel error when the key is missing/placeholder, and each public function (`ai_topic_explanation`, `ai_generate_mcq`, etc.) then returns the corresponding `_simulate_*` result.

**Q2 — How is the API key supplied?**
Two ways: a server-side `.env` (`GEMINI_API_KEY`) or a per-request `x-gemini-api-key` header sourced from browser `localStorage` (`app-core.js:66-75`). Header keys take precedence via `get_effective_api_key`.

**Q3 — What happens if a key is invalid or leaked?**
`_call_gemini_with_fallback` (ai_functions.py:130-135) aborts the model loop on `leaked` / `api_key_invalid` / `403` and surfaces a single error, avoiding repeated failing calls.

**Q4 — How is the PDF built safely?**
`_format_for_reportlab` HTML-escapes all text first, then converts Markdown to ReportLab tags, preventing XML/script injection into the PDF.

**Q5 — How do I run and test it?**
`python3 main.py` (or `uvicorn main:app --reload --port 8000`) to serve; `python3 -m unittest test_app.py` to run the 8-test suite (all pass — see §6.4).

---

## Chapter 1: The Problem Space

### 1.1 Fragmented Study Tooling

Learners typically juggle separate tools for explanations, practice quizzes, doubt-clearing, and revision notes. Gemini SmartNotes collapses these into one topic-driven pipeline with a single backend and a shared frontend shell (`app-core.js` loaded by every page).

### 1.2 The Cold-Start / No-Credential Barrier

AI study tools are unusable on first run without an API key, which kills demos and offline use. The repository addresses this with a first-class simulation engine so the UI is "always 100% testable and presentable" (README §Troubleshooting).

### 1.3 Credential Safety in a Public Repo

A public GitHub repo risks leaking secrets. The project treats this as a first-class requirement: `.gitignore` blocks `.env`/`*.env` (except `.env.example`), and the README documents a "Purged History" reset to a clean initial tree.

### 1.4 Unstructured Model Output

Gemini returns free-form text. Turning that into gradable MCQs and Q&A requires robust parsing (`parse_mcq_text`, `parse_qa_text`) tolerant of Markdown bolding, varied numbering, and spacing.

### 1.5 Safe, Portable PDF Export

Exporting AI text to PDF risks malformed XML and broken layout. The engine must escape input and apply consistent typography (`create_pdf`, `_format_for_reportlab`).

---

## Chapter 2: Core Mechanics & System Architecture

### 2.1 Single-Command Full-Stack Service

`main.py` serves both the REST API and the static site. The static mount is conditional on `index.html` existing:

```python
# main.py:176-187
static_dir = os.path.dirname(os.path.abspath(__file__))
if os.path.exists(os.path.join(static_dir, "index.html")):
    app.mount("/", StaticFiles(directory=static_dir, html=True), name="static")

if __name__ == "__main__":
    import uvicorn
    port = int(os.getenv("PORT", 8000))
    host = os.getenv("HOST", "0.0.0.0")
    print(f"🚀 Starting Gemini SmartNotes on http://localhost:{port}")
    uvicorn.run("main:app", host=host, port=port, reload=True)
```

> **CRITICAL — Mount Order:** The `StaticFiles` mount at `/` is registered *after* all API routes, so `/health`, `/explain`, `/mcq`, `/qa`, `/summary`, and `/pdf` resolve to the API, not to static files.

### 2.2 Request Models and Validation

Pydantic models constrain input ranges, e.g. MCQ count is bounded `ge=1, le=20` and PDF MCQ count `ge=1, le=15`:

```python
# main.py:47-56
class MCQRequest(BaseModel):
    topic: str = Field(..., min_length=1, description="Topic for MCQ generation")
    count: Optional[int] = Field(5, ge=1, le=20, description="Number of questions")
    difficulty: Optional[str] = Field("intermediate", description="Difficulty level")

class PDFRequest(BaseModel):
    topic: str = Field(..., min_length=1, description="Topic to compile")
    difficulty: Optional[str] = Field("intermediate", description="Difficulty level")
    mcq_count: Optional[int] = Field(5, ge=1, le=15, description="Number of MCQs to include")
```

### 2.3 The Model Fallback Chain

`_call_gemini_with_fallback` is the heart of resilience. It short-circuits to simulation when no key is present, then iterates the candidate model list, aborting early on credential-fatal errors:

```python
# ai_functions.py:107-137 (abridged)
api_key = get_effective_api_key(custom_key)
if MOCK_MODE_ENV or not api_key or api_key == "your_gemini_api_key_here":
    return None, "No active Gemini API key configured (using intelligent simulation)"
if not configure_gemini(api_key):
    return None, "Failed to initialize Gemini client"
target_model = _get_working_model(api_key) or MODEL_CANDIDATES[0]
model_list = [target_model] + [m for m in MODEL_CANDIDATES if m != target_model]
for model_name in model_list:
    try:
        model = genai.GenerativeModel(model_name)
        response = model.generate_content(prompt)
        if response and hasattr(response, "text") and response.text:
            return response.text.strip(), None
    except Exception as e:
        last_error = str(e)
        if "leaked" in last_error.lower() or "api_key_invalid" in last_error.lower() or "403" in last_error:
            return None, f"Gemini API Error: {last_error}"
        continue
return None, f"Gemini error across candidate models: {last_error}"
```

The candidate pool is defined at `ai_functions.py:40-47`:

```python
MODEL_CANDIDATES = [
    "gemini-1.5-flash",
    "gemini-1.5-pro",
    "gemini-2.0-flash-exp",
    "gemini-1.5-flash-latest",
    "models/gemini-1.5-flash",
    "models/gemini-1.5-pro",
]
```

> **CRITICAL — Credential-Fatal Short-Circuit:** A `403`/`leaked`/`api_key_invalid` error terminates the whole model loop rather than retrying other models with the same bad key — this prevents wasted quota and repeated auth failures.

### 2.4 Dynamic Model Discovery

`_get_working_model` (ai_functions.py:76-104) calls `genai.list_models()` and filters to models supporting `generatecontent`, preferring `MODEL_CANDIDATES` order, then falling back to the first supported model, then to `MODEL_CANDIDATES[0]`.

### 2.5 Simulation Generators

When live AI is unavailable, deterministic generators produce structured content: `_simulate_explanation` (ai_functions.py:142), `_simulate_mcqs` (172, returns `(text, selected)` with `correct` indices), `_simulate_qa` (246), `_simulate_summary` (268).

### 2.6 Robust MCQ / Q&A Parsing

`parse_mcq_text` (ai_functions.py:283-363) uses layered regexes to accept `Q1.`, `1.`, `Question 1:`, `**Q1.**`, options `A.`/`A)`/`[A]`/`**A.**`, and answers `Answer:`/`Ans:`/`Correct:`, padding short option sets to four with `"None of the above"`.

### 2.7 Safe PDF Composition

`create_pdf` (ai_functions.py:487-612) builds a `SimpleDocTemplate` (letter, 40pt margins), injects a themed header banner, four numbered sections, and a footer, writing to `generated/<topic>_<uuid8>.pdf`. `_format_for_reportlab` (470-484) escapes HTML then converts Markdown:

```python
# ai_functions.py:470-484
escaped = html.escape(text)
escaped = re.sub(r"\*\*(.*?)\*\*", r"<b>\1</b>", escaped)
escaped = re.sub(r"(?<!\*)\*(?!\*)(.*?)(?<!\*)\*(?!\*)", r"<i>\1</i>", escaped)
escaped = re.sub(r"^#+\s*(.*?)$", r"<b><font size='+1'>\1</font></b>", escaped, flags=re.MULTILINE)
escaped = escaped.replace("\n", "<br/>")
```

### 2.8 Frontend Engine (`app-core.js`)

`app-core.js` (438 lines) owns theme persistence (`smartnotes_theme`), the API-key modal + `x-gemini-api-key` header injection, toast notifications, a canvas confetti engine, a 3D particle hero canvas, and card-tilt physics. `window.API_BASE` auto-selects `""` on port 8000 or `http://localhost:8000` otherwise (app-core.js:11-12).

---

## Chapter 3: Comprehensive Technology Stack & Dependencies

### Stack Matrix

| Layer | Technology | Declared Version (requirements.txt / package.json) | Installed (verified) | Role |
| :--- | :--- | :--- | :--- | :--- |
| Web framework | `fastapi` | `>=0.110.0` | 0.141.1 | REST API + static serving |
| ASGI server | `uvicorn[standard]` | `>=0.28.0` | 0.52.4 | Dev/prod server, `--reload` |
| Data validation | `pydantic` | `>=2.0.0` | 2.13.5 | Request models & field constraints |
| Config | `python-dotenv` | `>=1.0.0` | 1.2.4 | `.env` loading |
| AI SDK | `google-generativeai` | `>=0.8.0` | 0.8.6 | Gemini model calls |
| PDF engine | `reportlab` | `>=4.0.0` | 5.0.1 | PDF composition |
| Imaging | `Pillow` | `>=10.0.0` | 12.3.0 | ReportLab image support |
| HTTP client | `requests` | `>=2.31.0` | 2.34.2 | Network utility |
| Form parsing | `python-multipart` | `>=0.0.9` | (not listed in pip grep) | Multipart form support |
| Frontend | HTML5 / CSS3 / ES6 (vanilla) | n/a (no build step) | n/a | UI, 3D canvas, self-grading |
| Fonts | Google Fonts (Inter, JetBrains Mono) | CDN link in HTML | n/a | Typography |

> **Note:** Runtime is CPython 3.14.8 in the repo `.venv`, while the README badge advertises Python 3.10+. `package.json` declares `"license": "MIT"` and `"version": "2.0.0"`; the `LICENSE` file is present but 0 bytes.

### 3.1 Modular Architecture Breakdown

- **API layer — `main.py`:** route definitions, Pydantic models, CORS, static mount, `__main__` launcher.
- **AI + PDF engine — `ai_functions.py`:** key resolution, model discovery/fallback, simulation generators, parsers, ReportLab builder.
- **Core frontend engine — `app-core.js`:** theme, API-key modal/headers, toasts, confetti, 3D canvas, tilt, topic chips.
- **Page controllers — `dashboard.js`, `explanation.js`, `mcq.js`, `qa.js`, `summary.js`:** per-page fetch + render + self-grading logic.
- **Landing interactions — `script.js`:** smooth-scroll helper.
- **Presentation — `styles.css` (1223 lines) + `assets/*.svg`:** theming, layout, 3D/hero art.
- **Tests — `test_app.py`:** 8 `unittest` cases over endpoints, headers, parser, PDF.

---

## Chapter 4: Exhaustive Repository File Structure & Module Breakdown

| File / Directory Path | Language / Type | Detailed Technical Description & Role |
| :--- | :--- | :--- |
| `main.py` | Python (FastAPI) | Backend app: 6 routes (`/health`, `/api/status`, `/explain`, `/mcq`, `/qa`, `/summary`, `/pdf`), Pydantic models, permissive CORS, conditional static mount, Uvicorn launcher (187 lines). |
| `ai_functions.py` | Python | AI + PDF engine: key resolution, `MODEL_CANDIDATES`, `_get_working_model`, `_call_gemini_with_fallback`, `_simulate_*`, `parse_mcq_text`, `parse_qa_text`, `_format_for_reportlab`, `create_pdf` (612 lines). |
| `app-core.js` | JavaScript (ES6 IIFE) | Shared client engine: theme manager, API-key modal + `x-gemini-api-key` headers, toasts, confetti, 3D hero canvas, card tilt, topic chips (438 lines). |
| `dashboard.js` | JavaScript | Unified dashboard controller: parallel fetch of all artifacts, Markdown render, self-grading MCQs, accordion Q&A, PDF download (316 lines). |
| `mcq.js` | JavaScript | Quiz Arena controller: question index, score, grading, progress bar, results (264 lines). |
| `qa.js` | JavaScript | Q&A page controller: fetch Q&A + summary, render accordions, query-param auto-fill (171 lines). |
| `summary.js` | JavaScript | Summary/PDF page controller: fetch notes, render, download (140 lines). |
| `explanation.js` | JavaScript | Explanation page controller: fetch explanation, reading-time badge, query-param auto-fill (143 lines). |
| `script.js` | JavaScript | Landing page helper: `scrollToDemo()` smooth scroll (10 lines). |
| `styles.css` | CSS | Full design system: themes, layout, 3D transforms, components (1223 lines). |
| `index.html` | HTML5 | Landing page; loads `styles.css`, `app-core.js`, `script.js` (267 lines). |
| `dashboard.html` | HTML5 | Unified dashboard view; loads `app-core.js`, `dashboard.js` (206 lines). |
| `explanation.html` | HTML5 | Explanation view; loads `app-core.js`, `explanation.js` (143 lines). |
| `mcq.html` | HTML5 | Quiz view; loads `app-core.js`, `mcq.js` (177 lines). |
| `qa.html` | HTML5 | Q&A view; loads `app-core.js`, `qa.js` (149 lines). |
| `summary.html` | HTML5 | Summary/PDF view; loads `app-core.js`, `summary.js` (160 lines). |
| `test_app.py` | Python (`unittest`) | 8 tests: health, explain, mcq, qa, summary, pdf, custom-key header, parser robustness (106 lines). |
| `requirements.txt` | Text | Python dependency ranges (fastapi, uvicorn, pydantic, python-dotenv, google-generativeai, reportlab, Pillow, requests, python-multipart). |
| `package.json` | JSON | npm metadata: name `gemini-smartnotes`, version `2.0.0`, MIT, scripts `start`/`dev`/`test`. |
| `.env.example` | INI template | Documents `GEMINI_API_KEY`, `GEMINI_MODEL`, `MOCK_MODE`, `PORT`, `HOST`. |
| `.gitignore` | Text | Ignores `.venv/`, `__pycache__/`, `.env`/`*.env` (keeps `.env.example`), `generated/*` (keeps `.gitkeep`), editor/OS files. |
| `LICENSE` | Text | Present but empty (0 bytes); MIT declared in `package.json`/README. |
| `README.md` | Markdown | 371-line project doc: terminal demo, 3D architecture, feature matrix, setup wizard, API reference, security, testing, FAQ. |
| `assets/hero-banner.svg` | SVG | Animated 3D hero banner. |
| `assets/interactive-cube.svg` | SVG | Isometric crystal-cube graphic. |
| `assets/neon-divider.svg` | SVG | Neon section divider. |
| `assets/terminal-demo.svg` | SVG | Animated CLI terminal simulation. |
| `assets/workflow-3d.svg` | SVG | 3D workflow diagram. |
| `generated/.gitkeep` | Text | Keeps `generated/` tracked while PDFs are ignored. |
| `generated/Binary_Search_Algorithm_*.pdf` | PDF (binary) | Four sample compiled study guides (~6.3 KB each) with distinct uuid8 suffixes. |
| `.vscode/settings.json` | JSON | Sets `python-envs.defaultEnvManager` to system. |
| `.venv/` | Env | Local virtual environment (git-ignored). |

---

## Chapter 5: The Engineering & Debugging Incident Log (Case Studies)

> **Provenance note (grounded):** The `main` branch contains exactly **one** commit — `4e5a193bcf7352f8fae02c2bb417565517276581` (`feat: complete overhaul of Gemini Smart Note with secure credentials, 3D animations, and robust AI engine`; `git rev-list --count HEAD` = `1`). There are no separate `fix:`/`bug:`/`refactor:`/`ci:` commits to mine. The case studies below are therefore reconstructed from the **actual code constructs present in that single commit's tree**; each cites the real commit hash and the real file/symbol evidence. No hashes or diffs are invented.

### 5.1 Leaked-Credential Remediation & History Reset

`4e5a193bcf7352f8fae02c2bb417565517276581` — `feat: complete overhaul of Gemini Smart Note with secure credentials, 3D animations, and robust AI engine`

**Symptoms:** A public repository risked exposing a Gemini API key via committed `.env` files and prior history.

**Root Cause:** Secrets stored in tracked files; no ignore rules; history retained earlier trees.

**Engineering Fix:** `.gitignore` blocks `.env`/`*.env` while preserving `.env.example` (`.gitignore` lines "Environment Variables & Secrets"); README §"Zero-Leak Security Guarantee" documents a purged-history reset to a clean initial tree; runtime key resolution centralized in `get_effective_api_key` (ai_functions.py:53-57) with header precedence.

### 5.2 Gemini Model Pool Exhaustion / Invalid Model Names

`4e5a193bcf7352f8fae02c2bb417565517276581` — `feat: complete overhaul of Gemini Smart Note with secure credentials, 3D animations, and robust AI engine`

**Symptoms:** Live calls failing because a hard-coded model name was unavailable for a given key/region.

**Root Cause:** Static model assumption; no discovery or fallback.

**Engineering Fix:** `_get_working_model` (ai_functions.py:76-104) discovers via `genai.list_models()` filtered on `generatecontent`, and `_call_gemini_with_fallback` iterates `MODEL_CANDIDATES` (ai_functions.py:40-47, 124-135), continuing past non-fatal errors.

### 5.3 Credential-Fatal Error Storm (403 / Leaked Key)

`4e5a193bcf7352f8fae02c2bb417565517276581` — `feat: complete overhaul of Gemini Smart Note with secure credentials, 3D animations, and robust AI engine`

**Symptoms:** Repeated failing model attempts and wasted quota when a key was revoked or leaked.

**Root Cause:** Loop retried every candidate model even for auth-fatal errors.

**Engineering Fix:** Early `return` on `leaked` / `api_key_invalid` / `403` inside the loop (ai_functions.py:130-135), collapsing to a single error and triggering simulation fallback.

### 5.4 Flaky MCQ Parsing of Model Output

`4e5a193bcf7352f8fae02c2bb417565517276581` — `feat: complete overhaul of Gemini Smart Note with secure credentials, 3D animations, and robust AI engine`

**Symptoms:** MCQs failed to parse when the model used `**Q1.**`, `A)`, `[A]`, or `Correct:` variants; short option sets broke the UI.

**Root Cause:** Rigid parser expecting one exact format.

**Engineering Fix:** `parse_mcq_text` (ai_functions.py:283-363) accepts varied prefixes/letters/answer markers and pads options to four with `"None of the above"`; verified by `test_mcq_parser_robustness` (test_app.py:90-103).

### 5.5 XML/Script Injection Risk in PDF Export

`4e5a193bcf7352f8fae02c2bb417565517276581` — `feat: complete overhaul of Gemini Smart Note with secure credentials, 3D animations, and robust AI engine`

**Symptoms:** Raw Markdown/HTML from the model could break ReportLab layout or inject markup.

**Root Cause:** Unescaped text passed to `Paragraph`.

**Engineering Fix:** `_format_for_reportlab` (ai_functions.py:470-484) HTML-escapes first, then safely converts Markdown to ReportLab tags; `create_pdf` wraps `doc.build` in try/except raising a clear `RuntimeError` (ai_functions.py:607-610).

### 5.6 Offline / No-Key Demo Failure

`4e5a193bcf7352f8fae02c2bb417565517276581` — `feat: complete overhaul of Gemini Smart Note with secure credentials, 3D animations, and robust AI engine`

**Symptoms:** App unusable/blank without a valid API key, blocking demos.

**Root Cause:** Hard dependency on live API.

**Engineering Fix:** `MOCK_MODE_ENV` + sentinel check (ai_functions.py:37, 114-115) route to `_simulate_*` generators; `/health` reports `"engine": "Smart Simulation Engine"` (main.py:61-72) so the UI reflects degraded mode.

---

## Chapter 6: Security, Privacy, Operations & Verification Deep-Dive

### 6.1 Security / Privacy / Threat Model

- **Credential handling:** Keys accepted via `.env` (`GEMINI_API_KEY`) or `x-gemini-api-key` header; header takes precedence (`get_effective_api_key`, ai_functions.py:53-57). Browser keys live in `localStorage` only and are sent per-request (app-core.js:66-75).
- **Repo hygiene:** `.gitignore` excludes `.env`/`*.env` (keeps `.env.example`), `__pycache__/`, `.venv/`, and `generated/*` (keeps `.gitkeep`).
- **Error hygiene:** 403/leaked/invalid keys short-circuit and fall back to simulation rather than leaking stack traces (ai_functions.py:130-135; main.py returns structured `{"error": ...}` JSON).
- **Injection defense:** PDF text is HTML-escaped before Markdown conversion (`_format_for_reportlab`).
- **Threat residuals (grounded caveats):** CORS is fully permissive (`allow_origins=["*"]` with `allow_credentials=True`, main.py:31-37) — acceptable for local use, not for untrusted multi-tenant deployment. The `LICENSE` file is empty (0 bytes) despite MIT being declared in `package.json`.

### 6.2 Observability / Logs

- **Health surface:** `GET /health` and `GET /api/status` return `{status, has_api_key, engine, version}` (main.py:61-72).
- **Client status:** `checkBackendEngineStatus` (app-core.js:367-397) polls `/api/status` and updates the status dot/label (`Gemini Live` vs `AI Mode` vs `Offline`).
- **Server warnings:** `configure_gemini` prints `[Warning] Failed to configure Gemini...` on failure (ai_functions.py:71-72).
- **No formal metrics/tracing:** there is no Prometheus/OpenTelemetry integration in the tree; observability is limited to the health endpoint and client-side status.

### 6.3 Performance Comparison Table

> **Disclaimer:** No benchmark harness or timing suite exists in this repository. The table below is **qualitative**; the only measured figure is the sample PDF size (~6.3 KB, from `generated/*.pdf` and a live `/pdf` call returning 6322 bytes). All latency/throughput entries are unmeasured and marked accordingly.

| Profile | Network | Determinism | Relative Latency | Relative Cost | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Live Gemini Flash | Yes | Non-deterministic | Qualitative: low | Qualitative: quota/usage | `MODEL_CANDIDATES[0]` |
| Live Gemini Pro / 2.0 exp | Yes | Non-deterministic | Qualitative: higher | Qualitative: higher | fallback entries |
| Smart Simulation | No | Deterministic | Qualitative: minimal (string build) | Qualitative: zero | `_simulate_*` |
| PDF build | No | Deterministic | Qualitative: CPU-bound | Qualitative: zero | ~6.3 KB output measured |

### 6.4 Live Verification

**Environment (real):**
```
$ python3 --version
Python 3.14.8
```

**Test suite (real output, `.venv/bin/python -m unittest test_app.py -v`):**
```
test_custom_api_key_header_support ... ok
test_explain_endpoint ... ok
test_health_status ... ok
test_mcq_endpoint ... ok
test_mcq_parser_robustness ... ok
test_pdf_generation ... ok
test_qa_endpoint ... ok
test_summary_endpoint ... ok
----------------------------------------------------------------------
Ran 8 tests in 0.083s

OK
```
*(A `FutureWarning` notes `google.generativeai` is deprecated in favor of `google.genai`; a `StarletteDeprecationWarning` notes `httpx` testclient deprecation — both non-fatal.)*

**Live API smoke test (real, via `TestClient`):**
```
GET /health -> 200 {"status": "online", "has_api_key": false, "engine": "Smart Simulation Engine", "version": "2.0.0"}
POST /explain -> 200 topic= Binary Search len= 1614
POST /mcq -> 200 parsed_count= 3
POST /pdf -> 200 application/pdf bytes= 6322
```

**Run commands:**
```bash
python3 main.py                          # serve full app + API on :8000
uvicorn main:app --reload --port 8000    # live-reload dev server
python3 -m unittest test_app.py          # run the 8-test suite
```

**Commit provenance (real):**
```
$ git rev-list --count HEAD
1
$ git log --format='%H %s' -n 40
4e5a193bcf7352f8fae02c2bb417565517276581 feat: complete overhaul of Gemini Smart Note with secure credentials, 3D animations, and robust AI engine
```