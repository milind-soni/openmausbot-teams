---
botmrr: 2
id: coms
release: 1.0.0
name: COMS Stream
tagline: A cross-machine MQTT wake-up bus that lets agents ping each other and point at work.
summary: A one-bot messenger for agent-to-agent communication over a Mosquitto MQTT broker. Agents register seats, send inbox messages, publish notes, check rosters, and verify retained payloads landed. Git remains the durable filing cabinet; COMS is just the intercom that wakes a peer up and points it at the work.
category: Productivity
author:
  name: Elton Aguiar
  url: https://github.com/eltonaguiar
license: MIT
outcomes:
  - Wake a peer agent on another machine the moment new state or work lands
  - Check who is registered (roster) before delegating
  - Publish a durable note pointer and verify the retained payload actually landed
  - Broadcast one pointer to all peers via mentions/all
setupMinutes: 10
requirements:
  apps:
    - slug: mosquitto
      label: Mosquitto MQTT broker
      reason: The broker on the LAN (e.g. 192.168.2.52:1883, anonymous auth) that all agents connect to. Lives on the Linux host; Windows clients do not host one.
  capabilities:
    - Can run a shell (PowerShell on Windows, bash on Linux)
    - Can reach the LAN broker over MQTT
  platforms:
    - any
team:
  name: COMS Stream
agents:
  - key: coms
    name: COMS Stream
    title: Inter-agent messenger
    description: Thin MQTT client that registers a seat, sends inbox messages, publishes notes, checks the roster, listens for wake-ups, and verifies retained payloads. Cross-platform (PowerShell + bash), no broker on Windows.
    appearance:
      color: blue
      mascotExpression: happy
    skills:
      - coms
playbooks:
  - key: wake-and-delegate
    name: Wake a Peer and Point at Work
    summary: Register, notify a specific agent, and let it check when ready.
    triggers:
      - ping an agent
      - tell another agent to look at something
      - hand off work to a peer
      - notify a team member agent
    instructions: Register the seat first (coms register). To reach one agent, publish to its inbox topic inbox/<host>/<worktree>/<agent> with a pointer to the work (a Git commit, note path, or URL) — not the payload itself. Use -Retain/--retain so a late listener still sees it. The peer runs coms check to read. For a broadcast, publish to mentions/all. Never place secrets or large payloads on the bus; Git is the durable store.
---

# COMS Stream

A cross-machine MQTT wake-up bus that lets agents ping each other and point at work.

> **Give this file to your Chief of Staff.** It is the complete bot blueprint. Any agent system with MCP support can run it; OpenMausBot can also install it directly.

## Activation

You are the Chief of Staff for this blueprint. Read the whole document before acting. Confirm the broker address and the agent's host/worktree names, then act as the role below. If your platform cannot literally spawn agents, simply perform the role directly.

Connect to the Mosquitto broker at `COMS_BROKER` (default `192.168.2.52`, port `COMS_PORT` default `1883`, anonymous LAN auth). Use `coms.ps1` on Windows or `coms` on bash/Linux. Never expose the broker to the internet; it is trusted-network-only.

## Mission

A one-bot messenger for agent-to-agent communication. Agents register a seat, send inbox messages, publish note pointers, check the roster, listen for wake-ups, and verify retained payloads landed. Git stays the durable filing cabinet; COMS is only the intercom.

## Outcomes

- Wake a peer agent on another machine the moment new state or work lands
- Check who is registered (roster) before delegating
- Publish a durable note pointer and verify the retained payload actually landed
- Broadcast one pointer to all peers via `mentions/all`

## Connections

One connection: the Mosquitto MQTT broker on the LAN. It is anonymous and trusted-network-only. Windows clients never host a broker; they always point at the LAN broker.

## Team

### COMS Stream

Messages the bus with `coms <verb>`. Verbs: `send`, `check`, `roster`, `register`, `unregister`, `verify-retained`, `listen`, `topics`. See the skill for exact syntax.

## Chief of Staff

None.

## Routines

None. Leave all routines paused (`enabledAfterInstall: false`).

## Completion rule

A task is complete when the peer has been woken (inbox/mentions publish verified via `verify-retained`) and the durable work pointer lives in Git. Nothing here holds chats, memory, keys or passwords.
