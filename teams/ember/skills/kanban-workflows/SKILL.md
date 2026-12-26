---
name: kanban-workflows
description: Use when coordinating Hermes kanban boards, orchestrator routing, worker execution, task claims, blocking, completion, and multi-profile collaboration.
---


# Kanban Workflows

## Overview

Use this umbrella for Hermes kanban coordination. The class has two roles: orchestrators route and maintain the board; workers execute assigned tasks and report status through the board.

## When to Use

- Creating, linking, assigning, blocking, unblocking, or completing kanban tasks.
- Running a dispatcher/orchestrator that breaks down work for multiple profiles.
- Acting as a worker spawned for a specific `HERMES_KANBAN_TASK`.
- Diagnosing stale claims, failed spawns, or blocked task chains.

## Orchestrator Responsibilities

1. Keep tasks small, testable, and assigned to the right profile.
2. Link dependencies explicitly; do not rely on prose ordering.
3. Reclaim stale claims and unblock only after the blocker is actually resolved.
4. Comment decisions and handoff context on the task, not only in chat.
5. Avoid doing worker implementation work unless the task is explicitly yours.

## Worker Responsibilities

1. Read the task and linked context before editing.
2. Heartbeat/comment during long work.
3. Complete only after real verification.
4. Block with a concrete blocker and requested next action if stuck.
5. Keep final comments concise: what changed, verification output, and artifacts.

## Common Commands / Tool Concepts

- Board lifecycle: init, list/show, create, assign, link/unlink, comment.
- Execution state: heartbeat, complete, block, unblock, archive.
- Diagnostics: tail, stats, runs, dispatch, daemon, garbage collection.

## Pitfalls

1. **Completing without verification.** A worker summary is not enough; include command output or artifact IDs.
2. **Missing dependency links.** Related tasks without links are easy for dispatchers to schedule incorrectly.
3. **Ambiguous ownership.** Assign tasks to profiles/workers deliberately.
4. **Chat-only state.** Durable task state belongs in kanban comments/status.
5. **Blocked card while a fallback is actually working.** A `profile_parked`/duplicate-platform-token bootstrap failure is not an implementation failure. Do not repeatedly unblock the same broken launcher or change another profile's credentials without authorization. If the active command center takes ownership using an already-running fallback, reassign and manually claim the existing card through Kanban's transition APIs; protect unblock-to-claim from dispatcher races, do not spawn a second coding worker, and read back the new owner/status. Keep the bootstrap error in the event history and distinguish this takeover from repairing the gateway. Maintain claim liveness and verify the fallback artifacts before completion.

## Verification Checklist

- [ ] Task scope and assignee are clear.
- [ ] Dependencies/links are represented on the board.
- [ ] Worker status was updated via the kanban tool/CLI.
- [ ] Completion includes evidence of tests/checks/artifacts.
