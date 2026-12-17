# TikTok Autonomous Content & Publishing Agent

An event-driven, multimodal AI Agent pipeline that automates post-production and publishing for creator-recorded short-form videos. Designed with strict separation between **AI Models** (semantic understanding, speech-to-text, copywriting) and **Deterministic Workflows** (FFmpeg rendering, state management, OAuth2 API publishing), incorporating a **Human-in-the-Loop (HITL)** approval gate to ensure brand safety and platform compliance.

---

## Architecture Overview

The system processes raw vertical/horizontal footage through a 4-stage asynchronous state machine:

```text
[Raw Video Input] (Telegram Bot / Google Drive)
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│ STAGE 1: Deterministic Pre-processing (Workflow)         │
│ • Normalize to 1080x1920 (9:16), Constant Frame Rate     │
│ • Extract 16kHz mono WAV audio track                     │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│ STAGE 2: Semantic Analysis & Copywriting (AI Models)     │
│ • Whisper: Word-level timestamp transcription            │
│ • LLM: Stumble/retake deduplication & silence boundaries │
│ • LLM: Hook, SEO caption, and hashtag generation         │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│ STAGE 3: Video Assembly & Safe-Zone Subtitles (Workflow) │
│ • FFmpeg single-pass trim/concat (prevents A/V desync)   │
│ • Burn styled .ASS captions within TikTok UI safe zones  │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│ STAGE 4: HITL Approval & TikTok Publishing (Workflow)    │
│ • Telegram inline-button review (Approve / Draft / Edit) │
│ • TikTok Content Posting API v2 (Inbox Draft / Direct)   │
└──────────────────────────────────────────────────────────┘
```

---

## Core Design Principles

* **Hybrid Intelligence (Model vs. Workflow):** LLMs handle strictly non-deterministic reasoning (identifying repeated takes, generating hooks), while FFmpeg and Python state machines handle frame-accurate cutting, file I/O, and API retries.
* **Zero Audio-Video Desync:** Raw footage is normalized to Constant Frame Rate (CFR) before applying unified `trim` + `atrim` + `concat` filtergraphs.
* **Platform Safety First:** Defaults to pushing videos to the creator's **TikTok Inbox (Drafts)** via official OAuth 2.0 Content Posting API, allowing manual selection of trending native sounds before going live.
* **Cost & Resource Control:** Asynchronous queue processing (`Redis` + `Celery`) with automated 24-hour TTL cleanup for temporary media artifacts.

---

## Tech Stack

* **Backend & Orchestration:** Python 3.11+, FastAPI, Celery, Redis
* **Media Processing:** FFmpeg, `faster-whisper` (or OpenAI Whisper API)
* **AI & Structured Output:** Google Gemini API / Anthropic Claude API (JSON Schema enforcement)
* **Database & State:** PostgreSQL (job state tracking, encrypted OAuth tokens)
* **Integrations:** TikTok Content Posting API v2, Telegram Bot API (`python-telegram-bot`)
* **Deployment:** Docker, Docker Compose

---

## Project Structure

```text
tiktok-autonomous-publisher/
├── app/
│   ├── api/                 # FastAPI webhooks (Telegram, TikTok OAuth callback)
│   ├── core/                # Config, security, token encryption
│   ├── models/              # SQLAlchemy state machine models
│   ├── services/
│   │   ├── transcriber.py   # Whisper word-level alignment
│   │   ├── editor_agent.py  # LLM stumble removal & SEO copywriting
│   │   ├── ffmpeg_engine.py # Deterministic cutting & .ASS subtitle burning
│   │   └── tiktok_client.py # TikTok Content Posting API v2 wrapper
│   └── workers/             # Celery async tasks & cleanup cronjobs
├── templates/
│   └── captions.ass         # TikTok safe-zone subtitle style template
├── docs/
│   ├── tiktok_agent_blueprint.md
│   └── tiktok_api_integration.md
├── docker-compose.yml
├── Dockerfile
├── .env.example
└── requirements.txt
```

---

## Quick Start

### 1. Prerequisites
* Docker & Docker Compose
* FFmpeg installed (if running locally without Docker)
* A registered app on [TikTok for Developers](https://developers.tiktok.com/) with `video.upload` and `video.publish` scopes
* A Telegram Bot Token from `@BotFather`

### 2. Environment Setup
```bash
git clone https://github.com/your-username/tiktok-autonomous-publisher.git
cd tiktok-autonomous-publisher
cp .env.example .env
```

Configure the required variables in `.env`:
```env
# AI Providers
LLM_API_KEY=your_gemini_or_claude_api_key
WHISPER_MODEL_SIZE=medium

# TikTok Developer Credentials
TIKTOK_CLIENT_KEY=your_client_key
TIKTOK_CLIENT_SECRET=your_client_secret
TIKTOK_REDIRECT_URI=https://your-domain.com/auth/tiktok/callback

# Telegram HITL Interface
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
ALLOWED_TELEGRAM_USER_IDS=123456789

# Infrastructure
DATABASE_URL=postgresql://user:password@db:5432/tiktok_agent
REDIS_URL=redis://redis:6379/0
MEDIA_RETENTION_HOURS=24
```

### 3. Run with Docker Compose
```bash
docker compose up -d --build
```

---

## Usage Workflow

1. **Authenticate TikTok:** Send `/connect` to your Telegram bot and complete the OAuth 2.0 authorization flow.
2. **Upload Raw Footage:** Send a raw talking-head video directly to the Telegram bot (or drop it into the configured watch folder).
3. **Review Draft:** Within ~1–3 minutes, the bot replies with the edited `9:16` video (silences trimmed, retakes removed, dynamic captions burned) along with generated hooks and hashtags.
4. **One-Tap Publish:**
   * Tap **`Save to TikTok Drafts`** (Recommended): Uploads directly to your TikTok app inbox so you can attach trending audio and publish manually.
   * Tap **`Publish Now`**: Posts directly to your profile via `DIRECT_POST`.
   * Tap **`Regenerate Caption`**: Requests a new hook/SEO variation from the LLM.

---

## Documentation

* [System & AI Architecture Blueprint](docs/tiktok_agent_blueprint.md)
* [TikTok Content Posting API Integration Guide](docs/tiktok_api_integration.md)

---

## License

MIT License. See `LICENSE` for details.