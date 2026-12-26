---
name: agent-reach
description: Use when reading public web via Agent Reach safely.
---


# Agent Reach for Hermes

Hermes-specific safety adapter for genuine upstream **Agent Reach 1.6.0**, release `v1.6.0`, commit `beabda7486e9a666360b18cdb5c0e759c2c4d20f`. Not an exact copy of the upstream skill: automatic account-session reuse and broad multi-agent setup are deliberately excluded. Source: `https://github.com/Panniantong/Agent-Reach/releases/download/v1.6.0/agent-reach.zip`.

## When to use

Use for public webpage extraction, platform research, video metadata/transcript requests, or Agent Reach diagnostics. Prefer Hermes web/browser tools when sufficient; Reach fills gaps such as a search-only backend that cannot extract page bodies. A platform mention does not authorize installing dependencies or accessing an account. Skill availability does not mean every channel is operational.

## Installation and scope

The real CLI runs in a separate user-level uv tool environment, not Hermes. On this Windows host:
- Executable: `~/.local/bin/agent-reach.exe`.
- Environment: `D:/Tools/uv/tools/agent-reach`.
- `agent-reach` is on user PATH. Use the quoted absolute executable when an older process has stale PATH; do not reinstall.

Read [integration notes](references/hermes-integration.md) for provenance, profile rollout and pitfalls. Keep credentials out of reports.

## Procedure

1. For three or more meaningful steps, create/update visible `todo_list`; communicate progress in Indonesian to Pak CEO.
2. Check actual installation/readiness as needed:
   ```bash
   agent-reach version
   agent-reach doctor
   agent-reach channels
   ```
   Inspect JSON `ok`, `result`, `error`, and exit codes. `doctor` is offline; `unverified` is not proof of success or failure.
3. For **public HTTP(S) page text**, explicitly select the web channel and Jina, preventing automatic site/browser routing:
   ```bash
   agent-reach web read 'https://hermes-agent.nousresearch.com/docs' --backend jina --timeout 45
   ```
   Only public URLs may go to this external reader. Never submit localhost/intranet, signed/private links, secrets, cookies, tokens, or private files to Jina/Exa. Use local tools for private material.
4. For metadata, comments, search or subtitles, inspect `channels` for supported arguments and `doctor` for readiness. Check backend authentication/session behavior first. Do not infer transcript completeness from track metadata or image/video meaning from page text. Do not assume Threads, TikTok, or Shopee has a dedicated channel.
5. `web/read` through `jina` is verified; search and site backends need their own checks. If a capability requires login, dependency installation, account-session reuse or a key, explain the prerequisite and obtain scoped approval first. Never ask for secrets in chat; use secure vault/UI.
6. Preserve source URLs and evidence distinctions. For multi-item work save data, deduplicate/count in code and verify coverage before completing TODO.

## Pitfalls and safety

- Never run `agent-reach setup` automatically: it installs default dependencies and links skills into other AI applications, exceeding Hermes-only scope.
- Never run browser setup, add, login, browser profiles/use, update or configure automatically. Browser channels can copy an existing site's login session on first use. Approval and inspection are required; public-page reads must not trigger this.
- In 1.6.0 generic `web`, advertised `--backend public-web` returned `BAD_INPUT: no backend named 'public-web'`. Use verified `web read <url> --backend jina`; do not invent flags.
- `agent-reach web read --help` reports a missing target. Use `agent-reach help` or `agent-reach channels`.
- On `NEED_LOGIN`, `PLATFORM_BLOCKED`, `RATE_LIMITED` or `BUSY`, stop that attempt, preserve public evidence and explain the limitation. Do not switch accounts/backends to evade restrictions. Ordinary network errors do not prove login is needed.
- No publishing, liking, commenting, outreach, purchasing, paid generation, password entry or automatic session copying. Do not weaken safety settings or start gateways.
- The PyPI package named `agent-reach` is unrelated. Use the official GitHub release and verify its digest. Updates require approval and re-verification.

## Verification

Check genuine `version`, `ok: true`, and actual requested content rather than a login shell/snippet. One public read does not prove all channels work. Verify new-process CLI execution and Hermes skill discovery separately. Report verified outcomes, limitations and TODO status.
