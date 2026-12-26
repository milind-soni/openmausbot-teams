---
name: apple-automation
description: "Use when automating Apple ecosystem apps on macOS: Notes, Reminders, Messages/iMessage, Find My, and GUI computer-use fallbacks."
---


# Apple Automation

## Overview

Use this umbrella for Apple ecosystem tasks on macOS. Prefer purpose-built CLIs when available, then fall back to AppleScript/UI automation and screenshots for apps that lack stable command-line APIs.

## When to Use

- Creating, searching, editing, moving, exporting, or deleting Apple Notes.
- Adding, listing, completing, deleting, or scheduling Apple Reminders.
- Reading or sending iMessage/SMS conversations and attachments.
- Locating Apple devices/AirTags in Find My.
- Driving macOS GUI apps with screenshots, accessibility, AppleScript, or computer-use primitives.

## Tool Selection

| Task class | Preferred path | Fallback |
|---|---|---|
| Notes | `memo` CLI | AppleScript / GUI automation |
| Reminders | `remindctl` | AppleScript / Reminders UI |
| Messages | `imsg` CLI | Messages database read-only / GUI send only with confirmation |
| Find My | Find My app automation + screenshots | Manual user confirmation from screenshot |
| Arbitrary GUI | Computer-use screenshot/action loop | AppleScript snippets for stable menu items |

## Notes Workflow

1. Confirm `memo` is installed and authenticated/authorized.
2. Search before creating duplicates.
3. For edits, read the current note first and preserve existing structure unless the user requested a rewrite.
4. For destructive operations (delete/move/export overwrite), verify the exact note title or ID.

## Reminders Workflow

1. Confirm target list; default only when the user clearly implies it.
2. Distinguish due date from alarm/early nudge.
3. Use natural-language dates cautiously; echo the parsed result back in the final answer.
4. When completing/deleting, identify by stable ID or exact title + list.

## Messages/iMessage Workflow

1. Use `imsg` for chat listing, history, and sending.
2. Resolve recipient/chat ID before sending; avoid guessing contacts.
3. For attachments, verify the local file exists before invoking send.
4. Treat sends as external side effects: only send exactly what the user requested.

## Find My Workflow

1. Open Find My and wait for it to load.
2. Use Devices vs Items tabs deliberately.
3. Capture a screenshot and report only visible/grounded location/status details.
4. If the map label is ambiguous, ask the user for confirmation rather than overclaiming precision.

## macOS Computer-Use Fallback

- Work in a screenshot → identify target → act → screenshot loop.
- Keep the target window focused and visible.
- Prefer keyboard shortcuts for stable operations and mouse clicks only when coordinates are grounded in the screenshot.
- Never operate hidden/background windows unless the automation API explicitly targets them.

## Common Pitfalls

1. **Assuming tools exist.** Check for `memo`, `remindctl`, or `imsg` before using them.
2. **Confusing Apple account state with local app state.** GUI results depend on signed-in iCloud and sync status.
3. **Over-trusting screenshot OCR.** Report uncertainty for small map labels or truncated list items.
4. **Destructive changes without ID confirmation.** Apple app titles are often non-unique.

## Verification Checklist

- [ ] Correct Apple app/task class selected.
- [ ] Required CLI or GUI accessibility path verified.
- [ ] Target note/reminder/chat/device/list identified.
- [ ] Side effects performed only after scope is clear.
- [ ] Final answer includes grounded result or explicit blocker.
