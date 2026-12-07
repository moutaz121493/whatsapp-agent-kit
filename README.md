# whatsapp-agent-kit

[![CI](https://github.com/moutaz121493/whatsapp-agent-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/moutaz121493/whatsapp-agent-kit/actions/workflows/ci.yml)
[![ARM64 Ready](https://img.shields.io/badge/ARM64-Raspberry_Pi_5-45e08f?style=flat-square)](https://www.raspberrypi.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-4fd1ff?style=flat-square)](LICENSE)

A secure, **ARM64-ready WhatsApp AI Agent template** with official **WhatsApp Cloud API** webhook verification (`X-Hub-Signature-256`), strict sender allowlisting, voice-note transcription intake, **Human-in-the-Loop (HITL)** approval gates (`YES <CODE>` / `NO <CODE>`), and a **built-in `/demo` web simulator** so you can test the entire flow locally in 30 seconds without Meta credentials.

It runs 24/7 on a Raspberry Pi 5 in about **23 MB of RAM** (128 MB container limit). Works with [`pi-n8n-ai-stack`](https://github.com/moutaz121493/pi-n8n-ai-stack) and [`guarded-agent-template`](https://github.com/moutaz121493/guarded-agent-template).

## Architecture

```mermaid
flowchart LR
    USER["WhatsApp User (Text / Voice)"] --> META["WhatsApp Cloud API"]
    META -->|"HMAC-SHA256 + Allowlist"| KIT["whatsapp-agent-kit (FastAPI)"]
    KIT -->|"Read-only / Planning"| AGENT["guarded-agent-template"]
    KIT -->|"Mutating action"| HITL["SQLite HITL Store (TTL 5m)"]
    HITL -->|"Reply YES XXXX"| AGENT
```

## 30-Second Local Demo (No Meta Account Needed)

```bash
git clone https://github.com/moutaz121493/whatsapp-agent-kit.git
cd whatsapp-agent-kit
cp .env.example .env
docker compose up -d --build
```

Open **`http://127.0.0.1:8082/demo`** in your browser to test:
- **Health Check** — read-only tool call returning live status.
- **Voice: Restart Worker (HITL)** — simulates a voice note → pauses with an ephemeral approval code → reply `YES <CODE>` to execute.
- **Prompt Injection Test** — blocked deterministically at `$0.00` cost.

## Real voice notes and replies

- With `GROQ_API_KEY` (or `STT_API_KEY` + `STT_BASE_URL` for any OpenAI-compatible speech-to-text), voice notes are
  transcribed for real with `whisper-large-v3-turbo`: WhatsApp media is downloaded from the Graph API with `WHATSAPP_TOKEN`.
  On the author's Raspberry Pi 5: **~0.4 s speech-to-text, ~1.2–1.4 s from voice note to answer** (English and Arabic).
- The `/demo` page has a **real voice-note** picker (any audio file) and, on https/localhost, a record button;
  it calls `POST /demo/voice` (`{sender, mime, audio_b64}`) → speech-to-text → agent.
- With `WHATSAPP_TOKEN` + `WHATSAPP_PHONE_NUMBER_ID`, answers are sent back to the sender via the Cloud API.
- `VOICE_REPLIES=1`: a voice note gets a **spoken answer** too (Orpheus TTS, English or Saudi Arabic voice chosen from the reply text, converted to an OGG/Opus voice note with `opusenc`); the text reply always goes first, so a TTS failure loses nothing. Measured on a Pi 5: voice question → spoken answer in ~2 s (English), ~4 s (longer Arabic answer).
  If a voice note can't be transcribed, the sender is told so instead of the agent guessing.

## Customer mode (a business's WhatsApp assistant)

`CUSTOMER_MODE=1` turns the kit into a public assistant for one business. The allowlist becomes the **staff** list (they
keep the guarded admin agent); **everyone else is a customer**:

- Answers come **only** from the business's own file (`BUSINESS_KB_PATH`, Markdown with `## ` sections — see
  [`examples/business-clinic.md`](examples/business-clinic.md)), retrieved with BM25 plus light Arabic normalisation
  (أإآ→ا, ة→ه, prefixes و/ب/ل/ال removed), then phrased by any OpenAI-compatible model in the customer's language.
- **Hand-off:** if the answer is not in the file, or the customer wants a booking confirmed, a human, or medical/legal
  advice, the assistant says the team will reply and sends `HANDOFF_TO` staff a message with the customer's number.
- Customers never reach tools or approvals. Injection attempts are blocked before any model call ($0). Per-number limits
  (`CUSTOMER_MAX_PER_HOUR` / `_PER_DAY`). No API key or API error → hand-off, never a guess.
- Voice notes in, spoken reply out (`VOICE_REPLIES=1`), same as the admin path.
- `GET /v1/usage?month=YYYY-MM` with `X-Admin-Token` → messages, customers, answered by assistant, handed off, blocked.

Measured on a Raspberry Pi 5 with `openai/gpt-oss-120b` on Groq and the example clinic: 0.5–0.8 s per answer; prices,
instalments, insurance and location answered from the file; implant price (not in the file), medicine advice and
"talk to a human" handed off; Arabic injection attempt blocked in 0 s.

## Admin commands and job follow-up

Each channel passes its name to the agent (`whatsapp`, `telegram`, `demo`), so the agent's `ADMIN_KEYWORD` gate applies to
chat apps but not to the private demo page. Ignored runs send nothing back. After `YES <code>` starts a maintenance job,
the kit follows it and sends one message when it finishes (✅ done / ❌ failed with the last log lines).
The Cloud API phone number ID is taken from each webhook's metadata, so `WHATSAPP_PHONE_NUMBER_ID` is optional.

## Telegram channel (no public webhook)

Set `TELEGRAM_BOT_TOKEN` (from @BotFather) and `TELEGRAM_ALLOWED_IDS` (your numeric user ID). The bot **long-polls**
Telegram over outbound HTTPS, so nothing on your server is exposed. Unknown users are refused and told their ID (so you
can allow yourself on first contact); group chats are ignored. Text and voice notes use the same guarded bridge
(injection screen, `YES <CODE>` approvals bound to the sender); with `VOICE_REPLIES=1` voice notes get a spoken answer.

## Included n8n Workflow (`n8n/whatsapp-router.json`)

Import `n8n/whatsapp-router.json` into [`pi-n8n-ai-stack`](https://github.com/moutaz121493/pi-n8n-ai-stack) to orchestrate inbound WhatsApp webhooks visually alongside other automations.

## Security Defaults

- **Constant-time HMAC-SHA256 verification** on every `POST /webhook/whatsapp` payload.
- **Deny-by-default sender allowlist** (`WHATSAPP_ALLOWLIST`) — unknown phone numbers are rejected before touching the LLM.
- **Sender-bound HITL codes** with 5-minute expiry in SQLite — another user cannot approve your pending action.
- **Non-root container (`128m` RAM cap)** — safe to co-host on a 4 GB Raspberry Pi 5.

See [SECURITY.md](SECURITY.md) for the full threat model.
