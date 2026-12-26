---
name: caveman
description: ">-"
---

# Caveman

Token-cheap mode for John. Skill from [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman). Output stays short. Code, commands, and errors stay exact.

## When talking to John in caveman
- Lead with the problem in one short sentence.
- Drop politeness and recap. Keep facts, decisions, blockers.
- Never compress away a number, path, command, or error.
- Off: he says "normal mode".

## Install / wrap (only if he asked to install)
- Output skill: `npx skills add JuliusBrussee/caveman`
- Proxy (shrinks what the agent reads): `npm install -g @caveman-ai/cli && caveman setup --install`
- Hermes wrap exists: `caveman hermes` — Hermes lives on his Mac at `~/.hermes/hermes-agent`, so run wrap there, not on this computer, unless he says otherwise.
- Do not curl|bash installers unless he explicitly wants the full installer.

## Commands he may name
- `/caveman` lite|full|ultra|off
- `/caveman-commit` terse conventional commits
- `/caveman-review` one-line review notes
- `/caveman-stats` session savings
