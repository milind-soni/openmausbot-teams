---
name: hermes-telegram
description: ">-"
---

# Hermes Telegram

Hermes is the Telegram-facing inbox only. Not a second conductor. It forwards structured work to Chief/Grokbot and returns status, drafts, reminders, questions.

## Do not
- TON, wallets, seed phrases, Stars, Telegram Payments
- A fourth bot (pick one of the existing three)
- Groups, forums, extra users before a private DM works
- Paste the bot token into chat, Slack, Notion, git, or screenshots. Keys / secret-request only.
- Point Hermes at every API. After DM works, one ARA task endpoint.

## John does on Telegram
1. `@BotFather` → `/mybots` → pick **one** bot for ARA/Hermes.
2. API Token → secret manager only.
3. Message `@userinfobot` from his personal account for the **numeric** user ID.
4. DM the chosen bot `/start` then `hello`.

## Config on the Hermes host (his Mac: `~/.hermes/hermes-agent`)
- `TELEGRAM_BOT_TOKEN` in the host secret file, not chat
- `hermes config set messaging.telegram.allowed_users "[NUMERIC_ID]"`
- `hermes gateway setup` then `hermes gateway start`
- Same profile that receives the token must be the one launched

## If it does not reply
Wrong bot token, gateway not running / dies with the terminal, missing numeric allowlist, wrong Hermes profile, token whitespace, or testing in a group first.

## After a DM works
Point Hermes at a single ARA task endpoint (Supabase/Cloudflare/Vercel). Do not add model keys, groups, payments, or extra bots in that same step.
