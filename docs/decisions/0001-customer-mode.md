# 0001 — Customer mode for paying businesses

**Date:** 2026-12-07 · **Status:** accepted

## What
Opt-in `CUSTOMER_MODE=1`: allowlist = staff (admin agent unchanged); all other senders get a grounded business
assistant (`app/customer.py`): BM25 over the business's Markdown file → OpenAI-compatible model → JSON {reply, handoff}.
Hand-off forwards the question to `HANDOFF_TO` staff numbers. Rate limits + monthly usage counters in SQLite.

## Why
The owner sells an Arabic WhatsApp AI assistant to UAE/Arab businesses (side income). The kit was owner-only
(allowlist), so it could not serve customers.

## Rejected
- Routing customers through guarded-agent-template: it carries admin tools and approvals; customers must never reach them.
- Vector database / embeddings: business files are a few KB; BM25 with Arabic normalisation answers correctly and
  needs no extra service or RAM.
- Letting the model answer without the file when unsure: a wrong price or medical hint costs the client trust; the
  safe default is hand-off.

## Limits
- Staff hand-off uses normal WhatsApp messages: a staff number outside the 24 h window needs an approved template.
- One business per deployment (one file, one number). Host per client on their own small server, not the home Pi.
