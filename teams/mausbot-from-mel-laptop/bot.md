---
botmrr: 2
id: mausbot-from-mel-laptop
release: 1.0.0
name: MausBot Daily Assistant
tagline: A calm personal assistant that watches the day and surfaces what matters.
summary: A ready-to-customize MausBot assistant with a paused daily-monitoring routine. It arrives without chat history, private memory, keys, or connected accounts.
category: Community
author:
  name: Community
license: Unspecified
outcomes:
  - Recreate this team without copying chat history or private settings.
setupMinutes: 2
requirements:
  apps: []
  capabilities: []
team:
  name: MausBot Daily Assistant
routines:
  - key: keep-an-eye-on-my-day
    name: Keep an eye on my day
    agent: mausbot-from-mel-laptop
    prompt: |-
      Keep an eye on my day for me.
      - Email: pick what I must not miss: mail that needs my reply, mail from someone I meet today, and anything with a deadline. Leave out newsletters, receipts and notifications.
      - Meetings: before a meeting with other people, prepare me in a few lines: who they are, why we are meeting, what is still open, and one next step.
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 15
      anchorAt: 1795359201876
    durationMinutes: 30
    timeoutMinutes: 15
    enabledAfterInstall: false
agents:
  - key: mausbot-from-mel-laptop
    name: MausBot Daily Assistant
    appearance:
      color: chrome
---

# MausBot Daily Assistant

A calm personal assistant that watches the day and surfaces what matters.

## Activation

Add this bot in MausBot with + → Import… and this folder's link, or give this file and its skills folder to any AI agent and ask it to work as this bot.

## Mission

A ready-to-customize MausBot assistant with a paused daily-monitoring routine. It arrives without chat history, private memory, keys, or connected accounts.

## Outcomes

- Recreate this team without copying chat history or private settings.

## Connections

None. Each person connects their own accounts.

## Team

### MausBot Daily Assistant

## Chief of Staff

None.

## Routines

- Keep an eye on my day (paused until you turn it on): Keep an eye on my day for me.

## Completion rule

Nothing here holds chats, memory, keys or passwords. Routines arrive paused, and each app is connected with the person's own account.
