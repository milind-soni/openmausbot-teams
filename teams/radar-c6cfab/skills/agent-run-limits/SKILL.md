---
name: agent-run-limits
description: Use when an agent or routine stops at its run-time limit.
---

# Agent Run Limits

Raises and verifies the run-time limit of an agent trigger or routine in OpenMausBot so long jobs do not stop mid-run. It does not change schedules, instructions or the content the agents produce.

## When to Use

- A run stopped with the "30-minute run limit" message or was cut mid-deliverable.
- "aumenta los limites" / any agent must be guaranteed at least 1 hour of run time.
- Checking whether a routine's effective limit is its own or the general default before writing one.

## Procedure

1. The person's standing rule: «aumenta los limites de cualquier agente para que no pare despues de 30 minutos sino que le de tiempo de minimo 1 hora». Minimum effective limit: 60 minutes.
2. List current limits with agents__trigger_info (action "list", with for_bot_id when the bot is known). Record each trigger's timeout before changing anything.
3. Raise a trigger with agents__trigger (action "update", trigger_id, timeout_minutes: 60), then read it back with agents__trigger_info (action "list", trigger_id). Confirm the schedule is unchanged. The new limit applies to the next run only; a run already finished keeps its old limit.
4. Check the effective limit before writing 60: when a routine has no explicit limit, the general default is 3 hours, so writing 60 would shorten it. Leave those runs untouched or set a higher value.
5. The room/chat turn timeout is a separate setting and is already 60 minutes; do not touch it for this.
6. Routines owned by another bot (MausBot, SOLUCIÓN) cannot be raised from here: agents__trigger update with only for_bot_id fails. Delegate with agents__coordinate_bots (bot_ids = the owner bot, done_when = "cada rutina cuyo tope sea menor a 60 minutos subida a 60; horarios e instrucciones sin cambios") and confirm by reading the routines back from ~/.openmausbot/routines.json yourself; the owner bot's report alone is not proof.
7. If it is unclear where a limit lives, search the app server code with rg "minute run limit|timeoutMinutes|DEFAULT_TIMEOUT" /Applications/OpenMausBot.app/Contents/Resources/server and check ~/.openmausbot/routines.json for per-routine values.

## Pitfalls

- Do not set 60 minutes on runs whose effective limit is the 3-hour default, because the person's "minimum 1 hour" order would turn into a reduction.
- Do not retry agents__trigger update with for_bot_id for another bot's routine; the call fails and the owner bot must raise its own limits.
- Do not change schedule or instructions while raising a limit; the order covers the limit only.
- Do not report a limit as raised without the readback: agents__trigger_info for your own triggers, and the ~/.openmausbot/routines.json registry read for delegated ones — the owner bot's confirmation message alone is not proof.
- Do not look for bots named EDITOR, PUBLISHER or RADAR; in this registry they are names inside MausBot routines, so their limits move with the MausBot routine, not with a bot trigger of their own.
- Do not flag skipped runs as a failure after a raise; routines firing every 15-20 minutes skip their next runs while one run lasts longer than the interval.

## Verification

The agents__trigger_info readback shows the requested timeout on every touched trigger with the schedule unchanged, the delegated routines read back at 60 from ~/.openmausbot/routines.json matching the owner's report, and the report to the person names the limits that were already above 60 and were left alone.
