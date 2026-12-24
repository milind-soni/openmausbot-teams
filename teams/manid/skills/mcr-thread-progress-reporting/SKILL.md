---
name: mcr-thread-progress-reporting
description: Use when reporting thread progress to the main room.
---

# MCR thread progress reporting

Posts each MCR thread's progress to the room named main so the team sees all work in one place. It does NOT replace the thread's own replies, and it does NOT decide which threads exist (see mcr-communication-and-threads, which this complements).

## When to Use
- "ต่อไปให้ทุกเธรด แจ้งห้องmain ตลอด" or similar standing instructions to report to main.
- Finishing a unit of work in any MCR thread.

## Procedure
1. Find the room: call `mcp__agents__list_rooms` and pick the room named main. If it is not listed, call `mcp__agents__list_room_targets` to check.
2. Post a short summary to that room: what this thread finished and what comes next.
3. Keep the thread's own reply in the thread. The main-room post is an extra summary, not a replacement.

## Pitfalls
- If no room named main exists, do not post to another room or thread instead. Tell the person in chat and ask for the correct room name, because a guessed room sends updates to the wrong people.
- Report from every thread, not only the current one, because the person reads main for the whole project.

## Verification
The summary appears in the main room and names the thread it came from.
