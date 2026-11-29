# whatsapp-agent-kit — rules for every agent

## Goal
ARM64-ready WhatsApp AI agent template: Cloud API webhook verification (`X-Hub-Signature-256`), strict sender allowlist, voice-note intake and human-in-the-loop approval. Part of the 3-repo stack.

## Spirit
Public showcase and a real service. Only allowlisted senders; mutating actions need `YES XXXX` approval within 5 minutes. No secrets in git (`.env` only). MIT licensed.

## Architecture
`app/` (FastAPI), `n8n/` workflows, SQLite HITL store, delivery-receipt log (sent, delivered, read, failed). Calls guarded-agent-template.

## How to run, test, deploy
Demo: `cp .env.example .env && docker compose up -d --build`. CI on GitHub Actions. Do not push without the owner's OK.

## Memory
- Current state: `docs/STATE.md` (update at the end of every task).
- Decisions: `docs/decisions/` (one file per decision; copy 0000-template.md).
- Personal rules for all projects: `~/agent-brain/global/AGENTS.md`.
