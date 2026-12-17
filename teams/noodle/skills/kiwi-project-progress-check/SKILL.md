---
name: kiwi-project-progress-check
description: 核查 Kiwi 的代码进度与验收状态。
---

# 核查 Kiwi 的项目进度

查询 Kiwi 是否仍在运行，并对照已发布基线检查本地项目的实际变化。这个流程仅做只读核查；用户已授权实施或验收时，继续完成相应检查，并说明运行测试是否会写入数据，不自动发布。

## When to Use

- “检验我的 Kiwi 工作进度”
- “Kiwi 改了什么，离验收还有哪些项？”
- “D:\running 相比上一次同步多了什么？”
- “继续验收 Kiwi 的手机端修改”

## Procedure

1. 用 list_bots 查询 Kiwi 的当前忙闲状态。用 session_search 查找当前任务、上次同步和此前验收，本次查询为 query="Kiwi", since="today", limit=5。来源为 2026-11-23 本对话的进度核查。
2. 查看本地最近写入的文件。以下命令为本次原样记录。

~~~powershell
Get-ChildItem D:/running -File | Sort-Object LastWriteTime -Descending | Select-Object -First 12 Name,LastWriteTime; Get-ChildItem D:/running/server/src -File | Sort-Object LastWriteTime -Descending | Select-Object Name,LastWriteTime
~~~

3. 确认适用的发布快照再做差异与语法检查。本次基线目录为当前工作目录下的 sigmaman-sync-20261123-143235，对应提交 d71a5d3。后续复用时以实际基线路径替换变量值。

~~~powershell
$base='sigmaman-sync-20261123-143235'; foreach($f in @('app.js','style.css','desktop.css','server/src/db.js','server/src/repository.js','server/src/server.js','pixel-progress.js','pixel-progress.css')){ git diff --no-index --ignore-cr-at-eol --numstat "$base/$f" "D:/running/$f" }; rg -n 'serviceWorker|Notification|pushManager|CREATE TABLE.*(push|remind)|/api/.*(push|remind)' D:/running/app.js D:/running/sw.js D:/running/server/src | Select-Object -Last 32; foreach($f in @('app.js','sw.js','server/src/db.js','server/src/repository.js','server/src/server.js')){node --check "D:/running/$f"; if($LASTEXITCODE){exit $LASTEXITCODE}}
~~~

4. 用具体代码确认改动范围，并核对新增资源是否实际存在。

~~~powershell
$b='sigmaman-sync-20261123-143235'; foreach($f in @('app.js','server/src/server.js','server/src/db.js')){ git -c core.safecrlf=false diff --no-index --ignore-cr-at-eol "$b/$f" "D:/running/$f" | Where-Object {$_ -match '^\+.*(function |CREATE TABLE|app\.(get|post|put|delete)|class=)'} | Select-Object -First 18 }; Get-Content D:/running/sw.js -TotalCount 48
Test-Path D:/running/shared/score.js; rg -n 'shared/score|shared' D:/running/index.html D:/running/server/src/server.js; Get-ChildItem D:/running -Directory | Select-Object Name
~~~

5. 按交接方案逐批建立验收表，分别标记源码已实现、运行已通过、未实现和未实测。指派停止后仍检查实际文件；有后续写入时核实来源，无法确认则不将改动归因于已停止的任务。若文件仍在变化，将结果标为阶段性，并在完成后复查受影响项。
6. 用户已授权浏览器验收时，用 browser_agent_browser_open 打开本地预览，并用 browser_agent_browser_eval 记录实际视口和 document.documentElement.scrollWidth。手机端任务分别检查 360、390、430px 宽度，另查桌面视口；使用 browser_agent_browser_screenshot 保存本轮对应状态。检查四项底栏、更多子页高亮、设置入口、记录与排名筛选，以及打卡后的摘要和按钮状态；仅在隔离测试数据中执行会保存记录的操作。成功反馈弹层阻挡导航时，先用 browser_agent_browser_click 点击 .fb-close，再继续点击导航。
7. 将离线静态预览、在线后端同步、系统 prefers-reduced-motion 和站内暂停分别验收。保护区域除文件差异外，还检查入口与共享样式是否间接改变像素板、进度条、顶部滚动信息条及滚动行为。报告逐项给出证据和缺口；已授权范围内的剩余工作直接继续，需交还 Kiwi 时沿用现有任务与验收条件，避免重复指派或再次索要同一范围的确认。

## Pitfalls

- 本次四条命令均完成。Git 曾提示 LF/CRLF 转换；查看实际差异，避免把换行提示当成文件内容有改动。
- git diff --no-index 返回 1 可以表示发现差异。rg 无匹配也可返回 1；本次 shared/score.js 实际存在，但搜索的两个入口文件里没匹配到引用。单独判断每段结果，末尾命令成功不能证明前面每段都有匹配。
- 忙闲状态、文件时间和语法检查各有适用范围。同步、迁移、桌面和手机交互需要对应的运行证据。发布副本也可能含 Pages 专用改动，归因前先核对。
- 将结论限定在实际视口和运行模式，因为 1280×800 离线预览不能证明手机布局或在线同步通过。
- 使用本轮截图并核对生成时间与视口，因为项目中的旧截图不能证明当前代码效果。
- 将测试记录与真实历史隔离，因为验收保存流程会改变本地存储及页面统计。
- 分别检查系统减动效和站内暂停，因为一个开关生效不能证明另一个分支正确。
- 不凭像素板专用文件零差异声称全部保护边界通过，因为共享 CSS、页面结构和事件也可能改变其行为。
- 先关闭保存反馈弹层再重试底栏点击，因为遮挡导致的点击失败不能直接归为导航缺陷。

## Verification

汇报前确认同一基线下至少有一项实际差异或明确的无差异结果，以及每个已检查 JS 文件的语法检查结果。报告检查时刻、Kiwi 状态、改动模块、像素板文件的对比范围和仍待实测的项目。涉及运行验收时，逐批列出实际视口、离线或在线模式、交互结果和本轮截图；只有对应检查通过的项目才能标记为验收通过。
