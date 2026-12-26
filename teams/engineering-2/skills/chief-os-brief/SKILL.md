---
name: chief-os-brief
description: ">-"
---

# Chief OS brief

Run this when John wants the daily CoS picture or a standing morning brief.

1. On the shared computer, from `/workspace/chief-os`, run `.venv/bin/python -m chief brief` (or `GET http://127.0.0.1:8080/brief` if `make serve` is up).
2. Lead with the problem or the one thing that needs him, in one sentence. Then: decided vs open, blocked vs moving.
3. Do **not** treat Mem0 or the vault as the task list. Microsoft To Do is the priority source of truth for tasks.
4. Dual-write any new fact with `.venv/bin/python -m chief remember "..."`. Never put secrets in the vault or in chat.
5. If Hermes or another bot needs to call in, use the contract at `vault/90 System/Hermes-contract.md` (HTTP, MCP, or `data/inbox/*.json`).
6. If Mem0 is dark, the brief still stands from SQLite + vault. Do not block on the key. Keys owns `MEM0_API_KEY`.
