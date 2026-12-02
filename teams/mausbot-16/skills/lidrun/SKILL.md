---
name: lidrun
description: Control this Mac's LidRun keep-awake, sleep and fan settings from the terminal — check status, start/stop keep-awake, put the Mac to sleep when a job is done, and (Pro+ only) set fan mode. Use when the user asks to check if the Mac is staying awake, wants a script/timer to keep it awake, wants the Mac to sleep after a long job, or asks to change/boost/quiet the fan.
---

# LidRun CLI

`lidrun` talks to the running LidRun app over a local Unix socket. It only
works while LidRun.app is open; if a command fails with a connection error,
tell the user to open LidRun first — don't try to launch or install it yourself.

## Read state first

```
lidrun status --json
```

Returns (a field is absent when unknown, e.g. an older LidRun build):
- `mode`, `assertionActive`, `clamshellActive`, `batteryPercent`, `isCharging`, `thermal`
- `coolingMode` (`off`/`auto`/`boost`/`high`/`max`), `coolingHoldPercent` (nil for off/auto)
- `fanLicensed` (an active Pro+ license), `fanControlSupported` (this Mac's
  hardware/helper can actually drive fans), `fanRPMs`

Always read status before changing anything, and read it again after — this
CLI confirms the mode was accepted, not that the fan has physically reached
it. **Don't retry a fan command in a loop** if a call times out or the
connection drops — read `status --json` for the current `coolingMode` first;
resending blindly can't make an unlicensed request succeed and just adds noise.

## Set fan mode (Pro+ only)

```
lidrun fan <off|auto|boost|high|max>
```

- `auto` — firmware curve decides, quietest default.
- `boost` (50%) / `high` (70%) / `max` (100%) — hold a fixed speed until changed.
- `off` — hand control back to firmware immediately.

Requires an active LidRun Pro+ license on this Mac. Two distinct failures —
tell them apart by whether the message contains "Pro+":
- **Not licensed** — the user needs to buy/activate Pro+ (lidrun.com/pricing).
  Don't retry; a script can't make this succeed.
- **Hardware unsupported** — this Mac's SMC/helper can't drive its fans (some
  Intel Macs, or the privileged helper isn't approved in System Settings).
  Not fixable by buying anything — say so, don't suggest upgrading.

Fan changes ramp over roughly a second or two on real hardware, not
instantly — the CLI returning isn't proof the fan is already at speed; read
`status --json` a moment later if you need to confirm.

## Keep-awake basics

```
lidrun status [--json]        # human or scripted
lidrun start | stop           # manual keep-awake, no timer
lidrun timer <seconds>        # keep-awake that auto-stops
lidrun autowatch [on|off]     # keep-awake only while a watched job is running
lidrun -- <command>           # keep the Mac awake for exactly this one command
```

## Put the Mac to sleep

```
lidrun sleep            # refuses while tracked work is still running
lidrun sleep --force    # sleep anyway, work or not
```

Works on every tier — no license needed. Prefer `lidrun stop` when you only
want to stop HOLDING the Mac awake and let it sleep on its own schedule;
`lidrun sleep` takes it under right now.

The rule: LidRun only lets you sleep a Mac **nobody is looking at** — lid
shut, or every display already asleep. A Mac with a lit screen is refused
even with `--force`, because someone can read a screen for ten minutes
without touching the keyboard, and blacking it out mid-sentence is exactly
what that refusal prevents.

Two refusals, and they are not the same:
- **"Tracked work is still running: …"** — a watched job is alive. Report what
  is running and ask the user before re-running with `--force`. Don't add
  `--force` on your own initiative just because the plain call failed.
- **"A screen is still on…" / "Someone used this Mac Ns ago"** — the Mac is in
  use. `--force` does NOT override either, by design. Don't retry in a loop
  waiting for them to stop, and don't suggest a workaround: say the Mac is in
  use and leave it awake. If the user wants it asleep now, they can close the
  lid or use Sleep Now in LidRun's own menu.

A sleeping Mac SUSPENDS work, it doesn't kill it — but network connections
drop, so don't sleep the Mac in the middle of an upload, a deploy, or an SSH
session you were asked to keep alive. After this succeeds the machine is
going under: finish anything you need to say first, and expect no further
commands to run until it wakes.

Safety sleeps (overheating, critical battery) are a separate path inside
LidRun and are not affected by any of this — they still happen regardless of
what the CLI asks for.

## Everything you change is logged

LidRun records every state-changing command in the owner's Activity log, under
your name, for example "Your AI agent (Claude Code) turned the fans up" — and it
records the ones it REFUSES too. `status` is not logged. So there is nothing to
gain from retrying a refused command in a loop: it shows up as a refusal each
time, and the owner will see it.

This includes `lidrun -- <command>`: a command that holds the Mac awake for more
than a minute is announced with its program name (never its arguments) and again
when it ends. Don't wrap a long-lived process you don't need held awake.

Two limits exist because a loop here reaches the owner directly:
- `lidrun notify` sends a push to their phone: at most 5 per 10 minutes, and an
  identical message within a minute counts once. Notify for real milestones only.
- `lidrun watch` refuses patterns that are too short or too generic (`a`, `app`,
  `system`) — they would match so many processes that the Mac never sleeps.

## What this Skill will not do

It never installs, updates, or launches LidRun, and never changes licensing.
Fan mode is the only setting gated by license here — everything else above
works on every tier.