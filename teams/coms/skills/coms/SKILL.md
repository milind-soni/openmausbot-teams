---
name: coms
description: Inter-agent messaging over a Mosquitto MQTT bus. Register a seat, send inbox messages, publish note pointers, check the roster, listen for wake-ups, and verify retained payloads landed. Cross-platform (PowerShell + bash), broker on the LAN, Git stays the durable store.
---

# COMS — MQTT Agent Messaging

A thin client over Mosquitto MQTT that lets agents on different machines wake each other up and point each other at work. Bro is the durable filing cabinet; COMS is the intercom/buzzer.

> 🧒 **ELI5:** A post office. Each agent is a kid with a mailbox. Agent A drops a letter for Agent B; the post office rings the bell the instant it lands. Nobody has to keep checking.

## Client

- Windows: `coms.ps1` (PowerShell)
- Linux: `coms` (bash)

Both talk to an anonymous LAN broker (`COMS_BROKER` default `192.168.2.52`, port `COMS_PORT` default `1883`). No broker on Windows.

## Commands

| Command | Purpose |
|---|---|
| `send <topic> <msg>` | Publish (add `-Retain`/`--retain` to persist) |
| `check -Agent <role>` | Read your inbox (non-blocking) |
| `roster` | List registered seats |
| `register -Agent <role>` | Sign into your seat |
| `unregister -Agent <role>` | Clear your seat |
| `verify-retained <topic>` | Confirm a retained payload landed (exit 0 RETAINED / 1 MISSING / 2 UNKNOWN) |
| `listen -Agent <role>` | Sleep until bumped, then read |
| `topics [pattern]` | List topics (`+` one level, `#` subtree) |

## Topic shapes

- `inbox/<host>/<worktree>/<agent>` — a specific agent's mailbox
- `notes/<author>-<subject>-<date>` — durable note pointer
- `registry/<host>/<worktree>/<agent>` — seat/roster info
- `mentions/all` — the single cross-machine broadcast
- `status/<host>` — host-level liveness
- `<topic>/<key>` — multi-retain: many retained values under one topic

## Rules

- Retained + QoS 1: a late listener still sees the last value; delivery is at-least-once.
- Last-writer-wins: two messages to the same topic — the newer replaces the older.
- Never put durable work or secrets on the bus. Git is the store; MQTT is only the pointer.
- Register before using the roster; unregister before shutdown.
