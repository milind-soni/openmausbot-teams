---
botmrr: 2
id: mausbot
release: 1.0.0
name: MausBot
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
  name: MausBot
routines:
  - key: "25"
    name: 免费机保活（每 25 分钟）
    agent: mausbot
    prompt: |-
      目标是让 instabox 上那台免费机器（myinbox，4 核 8 GB）不要因为闲置 30 分钟被自动暂停。它被判闲置是平台从机器外部决定的，机器里自己跑定时任务没用，所以每次必须从这台 Windows 上连进去。

      每次按这个顺序做：
      1. 用 cmd 在后台运行 ~\instabox_keepalive.bat（不要弹窗、不要抢前台）。
      2. 等它跑完，读 ~\instabox_keepalive.out。
      3. 如果里面有 uptime 输出、EXITCODE=0，说明还连得上，只回一行：机器还在，含机器上的 UTC 时间和已运行时长。不要做别的检查、不要展开分析。
      4. 如果连不上（Connection refused、Connection timed out、名字解析失败），先判断是哪种：
         - 连接被拒或主机名解析失败 → 机器已被暂停或已销毁。明确说是哪一种，并告诉我去 dashboard 点 Start 恢复；如果是超过单次 2 小时上限被回收，就说需要重新建机器。
         - 超时 → 可能是机器正在恢复，说下一次检查会再试。
      5. 不要去点浏览器、不要改服务器上的任何东西、不要装软件。
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 25
      anchorAt: 1795773953029
      endsAt: 1795802400000
    durationMinutes: 30
    enabledAfterInstall: false
agents:
  - key: mausbot
    name: MausBot
    appearance:
      color: chrome
---

# MausBot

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

### MausBot

## Chief of Staff

None.

## Routines

- 免费机保活（每 25 分钟） (paused until you turn it on): 目标是让 instabox 上那台免费机器（myinbox，4 核 8 GB）不要因为闲置 30 分钟被自动暂停。它被判闲置是平台从机器外部决定的，机器里自己跑定时任务没用，所以每次必须从这台 Windows 上连进去。

## Completion rule

Nothing here holds chats, memory, keys or passwords. Routines arrive paused, and each app is connected with the person's own account.
