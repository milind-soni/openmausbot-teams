---
botmrr: 2
id: hr-system-manager-grok-cli
release: 1.0.0
name: HR System Manager (grok cli)
tagline: A bot shared from MausBot.
summary: Shared from MausBot. The bot arrives as a new copy with its skills and routines; routines start paused and chat history never travels.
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
  name: HR System Manager (grok cli)
routines:
  - key: zeko-hr
    name: ZEKO HR 網站健康檢查
    agent: hr-system-manager-grok-cli
    prompt: 每次檢查 https://hr.zeko.hk 同 https://hr.zeko.hk/login。用一個簡單 HTTP 請求。預期狀態碼 200，內容唔可以只係個字 ok、唔可以空白，亦唔可以係 404 或 500 錯誤頁。可以順便睇下內容係咪似 ZEKO HR（有標題或登入表），而唔係一頁空殼。健康就完全唔出聲，唔好傳任何訊息。唔健康（唔係 200、逾時、內容只係 ok、404 或 500、或者打唔開）就喺呢個對話用一句廣東話即刻話狀態碼同見到乜，並話會查。
    runOn: maus
    schedule:
      type: cron
      expression: "*/15 * * * *"
      timeZone: Asia/Hong_Kong
    durationMinutes: 30
    enabledAfterInstall: false
  - key: keep-an-eye-on-my-day
    name: Keep an eye on my day
    agent: hr-system-manager-grok-cli
    prompt: |-
      Keep an eye on my day for me.
      - Email: pick what I must not miss: mail that needs my reply, mail from someone I meet today, and anything with a deadline. Leave out newsletters, receipts and notifications.
      - Meetings: before a meeting with other people, prepare me in a few lines: who they are, why we are meeting, what is still open, and one next step.
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 15
      anchorAt: 1796186352168
    durationMinutes: 30
    timeoutMinutes: 15
    enabledAfterInstall: false
agents:
  - key: hr-system-manager-grok-cli
    name: HR System Manager (grok cli)
    appearance:
      color: chrome
---

# HR System Manager (grok cli)

A bot shared from MausBot.

## Activation

Add this bot in MausBot with + → Import… and this folder's link, or give this file and its skills folder to any AI agent and ask it to work as this bot.

## Mission

Shared from MausBot. The bot arrives as a new copy with its skills and routines; routines start paused and chat history never travels.

## Outcomes

- Recreate this team without copying chat history or private settings.

## Connections

None. Each person connects their own accounts.

## Team

### HR System Manager (grok cli)

## Chief of Staff

None.

## Routines

- ZEKO HR 網站健康檢查 (paused until you turn it on): 每次檢查 https://hr.zeko.hk 同 https://hr.zeko.hk/login。用一個簡單 HTTP 請求。預期狀態碼 200，內容唔可以只係個字 ok、唔可以空白，亦唔可以係 404 或 500 錯誤頁。可以順便睇下內容係咪似 ZEKO HR（有標題或登入表），而唔係一頁空殼。健康就完全唔出聲，唔好傳任何訊息。唔健康（唔係 200、逾時、內容只係 ok、404 或 500、
- Keep an eye on my day (paused until you turn it on): Keep an eye on my day for me.

## Completion rule

Nothing here holds chats, memory, keys or passwords. Routines arrive paused, and each app is connected with the person's own account.
