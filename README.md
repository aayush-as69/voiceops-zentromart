# VoiceOps — ZentroMart

**Grounded customer support through text and voice.**

VoiceOps is an academic capstone prototype: an AI customer-support assistant for the fictional ZentroMart store that answers from retrieved policy evidence, guards order lookups behind verification, creates support tickets with the supplied tools, and talks through Gnani.ai speech-to-text and text-to-speech. It is one FastAPI application with a browser UI and a batch audio runner.

[![Project quality checks](https://github.com/aayush-as69/voiceops-zentromart/actions/workflows/quality.yml/badge.svg)](https://github.com/aayush-as69/voiceops-zentromart/actions/workflows/quality.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![Python](https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/retrieval-TF--IDF%20(scikit--learn)-F7931E?logo=scikitlearn&logoColor=white)

> **ZentroMart, its customers, orders and support records are synthetic.** This project is for software evaluation and demonstration, not real customer support.

## Table of contents

- [Overview](#overview)
- [Reference results](#reference-results)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Running the app](#running-the-app)
- [Batch audio processing](#batch-audio-processing)
- [HTTP API](#http-api)
- [Testing and evaluation](#testing-and-evaluation)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [Documentation](#documentation)
- [Security and data handling](#security-and-data-handling)
- [Limitations](#limitations)
- [Submission checklist](#submission-checklist)
- [Project information](#project-information)

## Overview

Support teams answer the same questions again and again: where is my order, can I return this, when will my refund arrive, can I talk to a person. VoiceOps shows how one support agent can handle those questions through text or audio:

- it retrieves the relevant policy text from the course knowledge base and answers from that evidence,
- keeps multi-turn context within a session,
- requires verification before it reveals order details,
- creates and looks up synthetic support tickets using the tools supplied with the dataset, and
- accepts recordings from the browser or a folder of files, replying with Gnani TTS audio.

Evaluation scripts measure retrieval and answer quality separately, and provider failures are reported as failures rather than replaced with mock output.

## Reference results

Recorded for the final submission (practice set, dataset reference date 20 Oct 2026, LLM `openai/gpt-oss-120b` on Groq). The same figures are in [`report.pdf`](report.pdf); the audio batch and test run are saved in [`sample_outputs/`](sample_outputs).

| Measure | Result |
|---|---:|
| Step 1: LLM only, no documents (52 practice questions) | 11/52 · 21.1% |
| Step 2: RAG, same 52 questions | 52/52 · 100% |
| Retrieval Recall@5 | 90/90 gold evidence IDs |
| Practice conversations | 96/96 turns |
| Sample audio batch (Gnani STT → agent → Gnani TTS) | 5/5 clips ([`batch_summary.json`](sample_outputs/audio_batch/batch_summary.json)) |
| Automated tests (dataset configured) | 113 passed ([`test_results.json`](sample_outputs/test_results.json)) |

These are practice-set results, not a claim of general accuracy; the agent was tuned against these questions, so unseen questions may score lower. Re-run the evaluation after changing prompts, retrieval, tools, models or source documents.

## Features

**Conversation**
- Landing page with **Start voice support** and **Chat with support** paths, an evidence panel and a "New conversation" reset.
- Multi-turn context per session (held in memory).
- Policy-aware answers with source and section metadata for every retrieved chunk.

**Voice**
- Browser microphone recording (`MediaRecorder`) with preview, converted to mono 16-bit PCM WAV before upload, plus file upload.
- Gnani.ai STT and TTS through the official `gnani-vachana` SDK; speech is never routed to another provider.
- Batch processing of WAV, MP3, FLAC, M4A and OGG files (up to 10 MB each) with per-file result JSON.

**Tools and safety**
- Order lookup gated by the last four digits of the registered phone number or the six-digit delivery pincode.
- Support-ticket creation and read-only lookup through the dataset's own `tools/tools.py`.
- Upload checks on extension, MIME type, size and file signature.
- Explicit failure states (`503` / `502`) instead of fabricated provider results.

**Evaluation**
- Retrieval-only and baseline-vs-RAG question evaluation, multi-turn conversation replay, and a pytest suite run in CI.

## Tech stack

| Area | Technology |
|---|---|
| Language | Python 3.12 (CI), vanilla JavaScript UI |
| Web | FastAPI, Uvicorn, `python-multipart`, Jinja-free static HTML (`templates/index.html`) |
| Retrieval | scikit-learn TF-IDF + cosine similarity, persisted with `joblib`; `pandas` for dataset CSVs |
| LLM | `openai` SDK against any OpenAI-compatible endpoint (Groq, Gemini and OpenAI examples in `.env.example`) |
| Speech | Gnani.ai `gnani-vachana` SDK (STT and TTS) |
| Config | `python-dotenv` |
| Tests | pytest |
| Report | `reportlab` (only for `scripts/build_report.py`; not in `requirements.txt`) |

## Architecture

```mermaid
flowchart TD
    UI[Browser: chat, microphone, upload] -->|text| API[FastAPI app.py]
    UI -->|audio| API
    Batch[run.py batch runner] --> VP
    API -->|audio| VP[Voice pipeline]
    VP --> STT[Gnani STT]
    STT --> Agent
    API -->|text| Agent[Support agent + conversation manager]
    Agent --> Policy[Policy rules]
    Agent --> RAG[RAG pipeline: TF-IDF retriever]
    Agent --> Tools[Supplied order and ticket tools]
    RAG --> LLM[OpenAI-compatible LLM]
    Policy --> LLM
    Tools --> LLM
    LLM --> Reply[Reply text + sources + tool calls]
    Reply --> UI
    Reply --> TTS[Gnani TTS]
    TTS --> WAV[outputs/*_reply.wav]
```

- `src/agent.py` routes each turn (small talk, policy questions, order lookup, verification, tickets, handover) and calls `src/rag_pipeline.py` for grounded answers.
- `src/retriever.py` builds or loads a persisted TF-IDF index over the dataset's knowledge documents and product records (`src/document_loader.py`). This is lexical retrieval, not dense embeddings or a vector database.
- `src/tool_adapter.py` loads the dataset's own `tools/tools.py` rather than reimplementing the tools; `src/identity_verification.py` handles the order verification step.
- `src/voice_pipeline.py`, `src/gnani_stt.py` and `src/gnani_tts.py` run audio → transcript → agent → spoken reply.

## Getting started

### Prerequisites

- Python 3.12 recommended (CI uses 3.12) and a virtual environment
- The course-provided **VoiceOps 2026 dataset** (`Capstone_Project_Dataset_FTTT_2026.zip`), kept out of version control
- An API key for an OpenAI-compatible LLM (for live answers and LLM evaluation)
- A Gnani.ai API key (for live STT/TTS)
- Network access to those providers

### 1. Install

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
cp .env.example .env
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

### 2. Add the dataset

Extract the dataset ZIP and point `DATASET_DIR` at the extracted folder (not the ZIP). The folder must directly contain `kb/`, `data/`, `practice/` and `tools/tools.py`; the app checks this on startup.

```powershell
Expand-Archive .\Capstone_Project_Dataset_FTTT_2026.zip -DestinationPath .\dataset
```

The default `DATASET_DIR` is `./dataset/Capstone_Project_Dataset_FTTT_2026`, and `/dataset/` is git-ignored.

### 3. Configure `.env`

Fill in at least `LLM_API_KEY` and `GNANI_API_KEY`, and pick one LLM provider block (base URL + model) in `.env.example`. See [Configuration](#configuration).

### 4. Build the retrieval index (optional)

```bash
python scripts/build_index.py
```

The app also builds (or rebuilds) the index on startup when `VECTOR_STORE_PATH` is missing or older than `kb/*.md` or `data/products.csv`, so this step mainly pre-warms it; `build_index.py` accepts `--dataset-dir` and `--output` overrides.

## Configuration

All variables are read in `src/config.py`. Keep real values in `.env` only.

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `LLM_API_KEY` | For live answers | none | Key for the OpenAI-compatible LLM endpoint |
| `LLM_MODEL` | No | `gpt-4.1-mini` | Model name for your provider |
| `LLM_BASE_URL` | No | OpenAI API | Base URL of an OpenAI-compatible endpoint (e.g. Groq, Gemini) |
| `GNANI_API_KEY` | For voice | none | Gnani.ai credential for STT and TTS |
| `GNANI_STT_LANGUAGE` | No | `en-IN` | Speech recognition language |
| `GNANI_TTS_LANGUAGE` | No | `en-IN` | Speech synthesis language |
| `GNANI_TTS_MODEL` | No | `timbre-v2.5` | Gnani TTS model |
| `GNANI_TTS_VOICE` | No | `Kaveri` | Gnani TTS voice |
| `DATASET_DIR` | Yes | `./dataset/Capstone_Project_Dataset_FTTT_2026` | Extracted challenge dataset |
| `VECTOR_STORE_PATH` | No | `./storage/vector_index.joblib` | Persisted retrieval index |
| `LOG_LEVEL` | No | `INFO` | Logging level |
| `APP_HOST`, `APP_PORT` | No | `127.0.0.1`, `8000` | Read into settings; the server address itself is set by the `uvicorn` command |

## Running the app

```bash
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000. `GET /health` reports whether the dataset, LLM key and Gnani key are configured; it does not prove the providers are reachable. The browser voice flow needs microphone permission.

## Batch audio processing

```bash
python run.py --input-dir sample_audio --output-dir outputs
```

| Option | Default | Meaning |
|---|---|---|
| `--input-dir` | required | Folder of `.wav`, `.mp3`, `.flac`, `.m4a`, `.ogg` files (other files are ignored) |
| `--output-dir` | `outputs/` | Where reply WAVs, per-file `*_result.json` and `batch_summary.json` go |
| `--dataset-dir` | `DATASET_DIR` | Dataset override |
| `--session-id` | `voice-batch` | Conversation shared by all files, in sorted filename order |
| `--new-session-per-file` | off | Give each clip its own conversation |

If `GNANI_API_KEY`, `LLM_API_KEY` or the dataset is missing, the runner writes blocked result records and `batch_summary.json` without calling any provider. Exit codes: `0` all succeeded, `1` finished with failures, `2` no supported inputs or missing configuration.

The five bundled clips and their intended transcripts are described in [`sample_audio/README.md`](sample_audio/README.md). `scripts/make_sample_audio.py` can regenerate them with a Gnani voice.

## HTTP API

| Method | Path | Body | Returns |
|---|---|---|---|
| `GET` | `/` | | The web UI |
| `GET` | `/health` | | Configuration status and reference date |
| `POST` | `/api/chat` | JSON `{ "message", "session_id" }` | `response`, `decision`, `sources`, `tool_calls` |
| `POST` | `/api/voice` | multipart `audio` file + `session_id` | `transcription`, `response`, `decision`, `sources`, `tool_calls`, `audio_url` |
| `POST` | `/api/reset` | JSON `{ "session_id" }` | `{ "reset": true }` |

Generated reply audio is served from `/outputs/`. Chat returns `503` when the LLM, dataset or retrieval is not configured and `502` for provider failures; voice uploads are limited to 10 MB.

## Testing and evaluation

```bash
python -m pytest -q
```

Dataset-dependent tests are skipped unless `DATASET_DIR` is set in the shell environment. Other checks:

```bash
python -m compileall -q app.py run.py src scripts tests        # syntax check
node --check static/app.js                                      # UI syntax check
python scripts/evaluate_questions.py --retrieval-only           # retrieval Recall@5, no LLM key needed
python scripts/evaluate_questions.py                            # baseline vs RAG (needs LLM key)
python scripts/evaluate_conversations.py                        # practice conversations (needs LLM key)
```

The evaluators write `outputs/question_evaluation.json` and `outputs/conversation_evaluation.json`. `evaluate_questions.py` also accepts `--top-k`, `--llm-retries`, `--retry-delay` and `--request-delay`.

**CI:** [`.github/workflows/quality.yml`](.github/workflows/quality.yml) runs on pushes and pull requests to `main`: installs `requirements.txt` on Python 3.12, runs `pytest -q`, `node --check static/app.js` and `compileall`.

## Deployment

The repository has no hosting configuration (no Dockerfile, `render.yaml` or `vercel.json`); it is run locally with Uvicorn. If you host it yourself, the server needs the extracted dataset, the environment variables above and outbound access to the LLM and Gnani APIs. Conversation state lives in process memory, so run a single worker, and put it behind HTTPS before exposing the microphone flow.

## Project structure

```text
voiceops-zentromart/
├── app.py                  # FastAPI app: UI, /health, /api/chat, /api/voice, /api/reset
├── run.py                  # Batch audio runner
├── requirements.txt
├── .env.example            # Environment template (no secrets)
├── report.pdf              # Four-page capstone report
├── demo.mp4                # Demo video
├── src/
│   ├── agent.py            # Turn routing, verification, tickets, handover
│   ├── rag_pipeline.py     # Grounded answer generation
│   ├── retriever.py        # TF-IDF index with source/section metadata
│   ├── document_loader.py  # Section-aware loading of kb/ documents and product records
│   ├── policy_rules.py     # Deterministic policy routing helpers
│   ├── tool_adapter.py     # Loads the dataset's tools/tools.py
│   ├── identity_verification.py
│   ├── ticket_service.py
│   ├── conversation_manager.py
│   ├── llm_client.py       # OpenAI-compatible client with retries
│   ├── voice_pipeline.py   # STT -> agent -> TTS for one file
│   ├── gnani_stt.py, gnani_tts.py
│   └── config.py, logging_config.py
├── static/, templates/     # Browser UI
├── scripts/                # build_index, evaluate_questions, evaluate_conversations,
│                           # make_sample_audio, build_report, finalize_submission
├── tests/                  # pytest suite
├── sample_audio/           # Five synthetic WAV clips + transcripts.txt
├── sample_outputs/         # Saved audio batch results and test summary
├── docs/                   # Documentation index and demo recording guide
├── storage/                # Generated index (ignored)
└── outputs/                # Runtime output (ignored)
```

## Documentation

- [docs/README.md](docs/README.md): documentation index
- [docs/DEMO_RECORDING_GUIDE.md](docs/DEMO_RECORDING_GUIDE.md): how the demo video was recorded
- [sample_audio/README.md](sample_audio/README.md): the bundled test clips and how to replace them
- [report.pdf](report.pdf): capstone engineering report

## Security and data handling

- Never commit `.env` or provider keys; `.env`, the dataset, the index, runtime outputs and logs are git-ignored. Rotate any key that was ever exposed.
- Keep the challenge dataset outside version control.
- The sample recordings and saved reply WAVs are synthetic.
- Order verification is educational prototype logic, not production identity authentication.
- Session state is in memory; there is no account system.
- Provider failures are surfaced as failures, never as successful responses.

## Limitations

- TF-IDF retrieval is weaker than semantic retrieval for paraphrases.
- Practice-set scores can overstate performance on unseen questions.
- LLM output remains probabilistic even with grounded evidence.
- Live STT/TTS/LLM behaviour depends on provider credentials, network access and service availability.
- Ticket lookup reads the saved ticket log; there is no live human-agent assignment or resolution status.
- No production-grade authentication, compliance or customer-data handling is claimed.

## Submission checklist

1. Validate the course dataset.
2. Run the tests, both evaluations and the five sample clips (commands above).
3. `pip install reportlab`, then `python scripts/finalize_submission.py --tests-passed <N> --tests-skipped <M>` copies the latest `outputs/` into `sample_outputs/` and rebuilds `report.pdf`.
4. Confirm `report.pdf` is four pages and `demo.mp4` is within the submission limit.
5. Confirm `.env` and the dataset are not in the submission ZIP.

## Project information

- **Project:** VoiceOps — ZentroMart AI Customer Support Assistant
- **Team:** BitBenders
- **Category:** AI customer support / voice agent
- **Repository:** https://github.com/aayush-as69/voiceops-zentromart
- **License:** [MIT](LICENSE) © 2026 BitBenders. This covers the project code only; the course dataset and the Gnani.ai SDK keep their own terms.
