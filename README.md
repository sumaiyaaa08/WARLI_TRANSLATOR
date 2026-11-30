# Warli Speech Translator

A web app that translates **English, Hindi, or Marathi** (typed or spoken) into **Warli**
(Varli, written in Devanagari, Palghar dialect), with optional spoken output.

Warli is a language of Maharashtra's Palghar region with very little digital documentation.
This is a solo project that combines a small field-collected and source-derived lexicon with
a rule-based translation engine. It is a research prototype, not a finished product.

> **Status:** working prototype. A research paper describing this work is in preparation.

---

## What is real and what is approximate

Please read this section before using the app or its data.

| Component | What it actually is |
|---|---|
| Speech input | **Pretrained Whisper** (supports en/hi/mr). No Warli speech recognition exists in this project. |
| Translation | A **dictionary lookup + hand-written grammar rules + spelling correction** engine. It is **not** a trained neural model. |
| Warli speech output | An **approximation**: a **Marathi** gTTS voice reading Devanagari Warli text, optionally adjusted by a pronunciation-respelling lexicon. There is **no true Warli TTS**. |

This is flagged in the code, in API responses, and in the UI. Every fuzzy match is reported in
the response warnings and is never silent.

---

## Data provenance

The lexicon has about **2,203 single-word entries**. Not all of them have the same
reliability, and the data is **not yet fully validated by native speakers**.

| Source | What it contributed | Validation status |
|---|---|---|
| Field visit to Palghar ([MONTH YEAR]) | **[N] words** verified with [WHO / HOW MANY SPEAKERS]; **[N] audio recordings** | Verified with native speakers |
| Published Warli grammars and word lists | [DESCRIBE what was taken, e.g. headwords, grammar rules] (see `data/research_papers/SOURCES.md`) | Not field-validated |
| Entries added after the visit | [DESCRIBE exactly how they were created, e.g. derived from published sources, inferred from Marathi cognates, etc.] | **Unvalidated** |

Pronunciation respellings in `data/pronunciation_audio/lexicon.json` are partly
pattern-derived and marked `"needs field validation"`.

**Treat any entry as unverified unless it is listed as verified from the Palghar visit.**
Translation outputs should not be used as authoritative Warli.

### Consent and ethics

[DESCRIBE the consent obtained for the Palghar recordings (verbal/written, what participants
agreed to, who holds the recordings). If consent documentation is incomplete, say so here.]

Recordings are not published in this repository unless the contributor consented to public
release. Any source used must be listed in `data/pronunciation_audio/sources.md`.

---

## Pipeline

```
User speaks / types (English / Hindi / Marathi)
        |  ASR (Whisper, pretrained)                              [speech input only]
        v
Source-language text
        |  Translation engine (dictionary lookup + grammar rules + spelling correction)
        v
Warli text (Devanagari)
        |  (optional) pronunciation respelling -> Marathi gTTS voice   [APPROXIMATION]
        v
Warli speech audio
```

**Marathi input.** Warli is a Marathi-family language, so each Warli headword is also
indexed as a Marathi key. A spoken Marathi word that matches shared core vocabulary resolves
directly, Marathi auxiliaries are dropped, and Marathi postpositions map to Warli equivalents.
Unmatched inflected forms pass through as readable Devanagari.

The engine sits behind a `TranslationEngine` interface, so it can later be replaced by a
trained sequence-to-sequence model without changing the API routes or the frontend.

---

## Quick start

Requirements: **Python 3.11-3.13** (3.12 recommended) and **Node 20+**. On very new Python
versions, some native wheels (`pydantic-core`, `faster-whisper`) may be missing; use 3.12.

### Option A: single server

```powershell
# 1. Build the frontend once
cd frontend ; npm install ; npm run build ; cd ..

# 2. Run the backend; it serves the built UI at / and the API at /api
cd backend
python -m venv .venv ; .\.venv\Scripts\Activate.ps1   # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
# open http://127.0.0.1:8000   (API docs at /docs)
```

### Option B: development with hot reload

```powershell
# terminal 1: backend
cd backend ; uvicorn app.main:app --reload            # http://127.0.0.1:8000/api

# terminal 2: frontend (Vite proxies /api to the backend)
cd frontend ; npm install ; npm run dev                # http://localhost:5173
```

### Option C: Docker

```powershell
docker build -t warli .
docker run --rm -p 8000:8000 warli                     # http://localhost:8000
```

### Quick checks

```powershell
curl http://127.0.0.1:8000/api/health   # status + data counts
cd backend ; python smoke_test.py        # end-to-end checks (ASR/TTS need internet)
```

Run text-only with no ML or network dependencies:

```powershell
$env:WARLI_ASR_ENABLED="false"; $env:WARLI_TTS_ENABLED="false"; uvicorn app.main:app --reload
```

---

## Project structure

```
warli/
├── Dockerfile            # one image: builds the frontend, runs the backend (API + UI)
├── render.yaml           # Render blueprint (single Docker service)
├── backend/              # FastAPI service
│   ├── requirements.txt
│   ├── smoke_test.py
│   └── app/
│       ├── main.py       # mounts /api routes and serves frontend/dist at /
│       ├── config.py     # settings, feature flags, paths (WARLI_* env vars)
│       ├── api/          # routes.py, errors.py
│       ├── models/       # schemas.py (Pydantic request/response models)
│       └── services/     # asr.py, translation.py, tts.py, pronunciation.py, fuzzy.py
├── frontend/             # React + Vite single-page app
│   └── src/              # main.jsx, index.css, api/client.js, pages/, components/
└── data/                 # runtime data, read from disk at startup
    ├── warli_dictionary/     # warli_dictionary.json, grammar_rules.json
    ├── voice_recording/      # corrections.json (spelling corrections)
    ├── pronunciation_audio/  # lexicon.json, transcriptions.csv, sources.md, clips/
    └── research_papers/      # README.md, SOURCES.md
```

### Key files

- **`services/translation.py`**: the core. `Dictionary` (greedy longest-phrase lookup plus
  postpositions; English, Hindi, and Marathi indexes), `GrammarRules` (SOV reordering and
  coarse inflection), and `SpellingCorrector`, combined in `RuleBasedTranslator`.
- **`services/asr.py`**: lazy-loaded Whisper wrapper; the selected source language is passed to Whisper.
- **`services/tts.py`**: Marathi gTTS voice reading Devanagari Warli; output is flagged as an approximation.
- **`services/pronunciation.py`**: optional respelling layer driven by `lexicon.json`.
- **`services/fuzzy.py`**: near-match fallback for words not found exactly; hits are surfaced as warnings.
- **`data/warli_dictionary/warli_dictionary.json`**: entries with `warli`, `roman`, `en`, `hi`, `mr`, `pos`, optional `example`/`tags`.
- **`data/warli_dictionary/grammar_rules.json`**: word order (SOV), postposition map, function words, and inflection cues.

Data files can be edited without code changes. Call `POST /api/admin/reload` on a running
instance, or commit and push to redeploy.

---

## API

The UI is served at `GET /`; all JSON endpoints live under `/api`.

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/translate/text` | `{text, source_lang, output_mode}` returns Warli text (+ base64 audio if `speech`) |
| `POST` | `/api/translate/speech` | multipart `audio` + `source_lang` + `output_mode` returns Warli text (+ audio) |
| `GET` | `/api/dictionary` | debug lookup; `?q=`, `?source_lang=`, `?limit=` |
| `GET` | `/api/health` | status and data counts |
| `POST` | `/api/admin/reload` | re-read all data files from disk |

`source_lang` accepts `en`, `hi`, `mr`, or `auto`. Errors return `{ "error": "<code>", "detail": "<message>" }`
with an appropriate status (`415` unsupported audio format, `413` too large, `422` validation, `400` no speech detected).

---

## Configuration

All settings are optional; defaults live in `backend/app/config.py`. Set them in `backend/.env`
(copy from `.env.example`) or in your host's dashboard.

| Variable | Default | Purpose |
|---|---|---|
| `WARLI_ASR_ENABLED` | `true` | Turn Whisper off (text mode still works) |
| `WARLI_ASR_BACKEND` | `faster-whisper` | or `openai-whisper` |
| `WARLI_ASR_MODEL` | `small` | Whisper model size; the Docker/Render build uses `tiny` |
| `WARLI_TRANSLATION_ENGINE` | `rule` | translation engine selector |
| `WARLI_TTS_ENABLED` | `true` | Turn speech output off (gTTS needs internet) |
| `WARLI_TTS_LANG` | `mr` | Voice for the approximation: `mr` (default) or `hi` |
| `WARLI_PRONUNCIATION_ENABLED` | `true` | Enable the respelling layer |
| `WARLI_DATA_DIR` | `<repo>/data` | Where data files are read from |
| `WARLI_API_PREFIX` | `/api` | Prefix for JSON routes |
| `WARLI_FRONTEND_DIST` | `<repo>/frontend/dist` | Where the built UI is served from |
| `WARLI_CORS_ORIGINS` | localhost dev URLs | Allowed browser origins (not needed same-origin) |

---

## Deployment

The app ships as one Docker image that serves both the API and the UI. `render.yaml` configures
it for Render. Push to GitHub, create a Render Blueprint from the repo, and open the service URL;
`/api/health` should return `status: ok`. The Whisper `tiny` model is baked into the image to
reduce cold-start time. Free-tier instances spin down when idle, so the first request after idle is slow.

---

## Known limitations

- Warli speech output is an approximation (a Marathi voice), not a real Warli voice.
- Translation quality is limited by dictionary coverage and the coarse grammar rules. Heavily
  inflected Marathi or English forms may pass through unchanged.
- Only part of the lexicon is validated with native speakers (see **Data provenance**).
- [No systematic quantitative evaluation has been done yet. Update this line if you have one.]
- Whisper is less reliable on Marathi, and no Warli-specific ASR exists, so spoken input errors
  can propagate into translation.
- gTTS requires internet access.

## Roadmap

- Add a `validated` flag to every dictionary entry so verified and unverified data are separable.
- Validate more entries and pronunciations with native speakers.
- Build a small evaluation set and report results.
- If enough consented audio is collected, explore fine-tuning a small ASR/TTS model behind the existing interfaces.

---
