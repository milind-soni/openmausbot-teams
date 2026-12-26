---
name: autonomous-coding-agents
description: Use when delegating software work to external autonomous coding CLIs such as Claude Code, Codex, or OpenCode, including one-shot, background, and interactive orchestration.
---


# Autonomous Coding Agents

## Overview

Use this umbrella when a task is best delegated to a separate coding agent process rather than handled directly in the current Hermes loop. The shared pattern is: choose the agent, give it a self-contained mission, monitor real output, verify artifacts yourself, and clean up the process.

## When to Use

- Independent implementation, refactor, bug-fix, or PR-review work that can run in a separate context.
- Long-running coding work where a dedicated CLI agent can iterate while Hermes coordinates.
- Parallel exploration across multiple agents or worktrees.

Do **not** use for small edits, simple searches, or tasks requiring continuous user clarification.

## Agent Selection

| Agent | Best for | Notes |
|---|---|---|
| Claude Code | Larger codebase edits, feature work, PR implementation | Prefer print/non-interactive mode when possible; use tmux for multi-turn. |
| Codex CLI | Focused implementation/review using OpenAI Codex tooling | Good for one-shot tasks and PR review style prompts. |
| OpenCode CLI | Coding and PR review with OpenCode ecosystem | Resolve binary path first; use background process for interactive sessions. |
| Pi CLI | User-preferred coding executor for some Pak CEO/Hermes-orchestrated workflows | Use self-contained one-shot prompts; for Iqbal's Pi coding tasks prefer `--model openai/gpt-5.5 --thinking xhigh` unless overridden. |
| Hermes subprocess | Full Hermes tool access and long autonomous missions | See `hermes-agent` for spawning Hermes itself. |

## Standard Orchestration Loop

1. **Prepare context.** Include repo path, branch, constraints, tests to run, and exact deliverable.
2. **Choose isolation.** Use git worktrees or separate working dirs for parallel edits.
3. **Start the agent.** Prefer one-shot/print mode for bounded tasks; use PTY/tmux/background for interactive sessions.
4. **Monitor.** Poll logs/output; answer only essential prompts.
5. **Verify independently.** Inspect diff, run tests, and read changed files before claiming success.
6. **Clean up.** Stop tmux/background sessions when the job is complete.

If a worker completion/failure notification arrives after handoff, use `references/late-worker-completion-reconciliation.md`: treat its log as historical evidence, reconcile it against the live Git worktree and OS process tree, rerun verification, and recompute artifact hashes after any repackaging.

## Claude Code Notes

- Use non-interactive print mode for most bounded tasks.
- Use tmux/PTY for multi-turn sessions that need follow-up.
- Capture the pane or process log rather than trusting a silent exit.
- When installing Claude Code plugins/skills for a user project, keep the install project-local: `cd` into the project first, verify `claude plugin list` both inside and outside the project, and inspect `<project>/.claude/settings.json` plus `<project>/.claude/skills` before reporting success.
- If a Claude plugin marketplace has an invalid manifest but contains useful skills, remove the broken marketplace entry and copy/install only the usable skill directories into the project's `.claude/skills` instead of treating the whole request as blocked.
- Reference: `references/claude-code-project-local-skills.md` captures the project-local install/verification pattern and Windows Git Bash path pitfalls.

## Codex CLI Notes

- Use one-shot mode for direct implementation or review prompts.
- For long tasks, start in background with PTY and poll.
- If Codex asks a question, provide only the missing decision/context.

## OpenCode Notes

- Resolve the binary location before launching.
- Use one-shot mode for bounded tasks; use background interactive mode for follow-ups.
- Exit cleanly with Ctrl+C or kill the tracked process when done.

## Pi CLI Notes

- Use Pi as the coding executor while Hermes remains the orchestrator/reviewer: write the prompt, run Pi, inspect outputs, then independently verify.
- For Iqbal/Pak CEO Pi coding tasks, default to `pi -p --model openai/gpt-5.5 --thinking xhigh --name "<project>: <task>" "<prompt>"` unless the user overrides the model or reasoning level.
- Keep Pi prompts self-contained and avoid exposing secrets/API keys in broad agent context.
- In non-interactive `pi -p` mode, do not rely on slash-command lines such as `/caveman full` inside the prompt; they can be interpreted as commands and produce empty output. Load Pi skills explicitly with `--skill <skill-dir>` or phrase the requested mode in natural language.
- When a requested provider/model is unavailable, run a tiny Pi smoke test with the default/alternate route, use the working route if appropriate, and report the fallback rather than silently skipping Pi.
- Reference: `references/pi-cli-hermes-orchestration.md` captures the Pi invocation pattern, skill-loading pattern, Windows launcher variables, verification checks, and pitfalls.

## Windows Visible-Terminal Notes

- To show a coding agent to the user on Windows, launch a separate PowerShell window with `Start-Process powershell.exe -ArgumentList ...` rather than relying on the current non-interactive terminal.
- If generating `.ps1` launcher scripts for Windows PowerShell 5.1, keep the script ASCII-only or write UTF-8 with BOM. UTF-8 without BOM plus characters like em dashes can produce misleading parse errors such as “The string is missing the terminator”.
- Add `Start-Transcript` to visible launcher scripts and verify the transcript file appears and reaches the agent exit code before reporting success.
- For user-visible Pi sessions, set a clear window title, print the exact `pi -p --model ... --thinking ...` command, show the Pi executable/version, and leave the window open with `Read-Host` so the user can inspect it. Read back the transcript and quote key lines in chat so the user has both a visible terminal and a durable chat summary.
- Set a useful window title from inside the script with `$Host.UI.RawUI.WindowTitle` because process-title detection from a non-interactive runner can be unreliable.
- For delegated frontend work, follow the independent completion ladder in `references/pi-cli-hermes-orchestration.md`: source-data parity, tests/lint/typecheck/build/audit, live HTTP probe, desktop/mobile browser QA, console checks, state persistence, and generated-artifact hygiene.

## Verification Checklist

- [ ] Agent received a self-contained prompt.
- [ ] Working directory/branch isolation was explicit.
- [ ] Output was monitored to completion or a clear blocker.
- [ ] Diff/artifacts were independently inspected by Hermes.
- [ ] Relevant tests/builds/checks were actually run.
