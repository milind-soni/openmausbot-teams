---
name: codex-cli-windows-path
description: 排查 Windows PowerShell 找不到 Codex CLI 的问题。
---

# 排查 Windows 上的 Codex CLI

用命令解析和版本检查区分当前 PowerShell 找不到 Codex 与机器上未安装 Codex。仅排查时报出现有版本和实际路径。用户授权更新后才执行安装命令。

## When to Use

- “codex update 提示 The term 'codex' is not recognized”
- “OpenMausBot 里能用 Codex，外部 PowerShell 找不到”
- “怎么检查当前用的 Codex 版本和安装位置”

## Procedure

1. 需要核对官方 CLI 文档时，读取现有文档技能。来源为本次对话记录，官方文档地址为 https://developers.openai.com/codex/cli。

~~~powershell
Get-Content -LiteralPath '~/.codex/skills/.system/openai-docs/SKILL.md'
~~~

2. 在出错的 PowerShell 中检查命令解析和默认 npm 目录。若只能访问机器人自己的终端，明确两边的 PATH 可能不同。

~~~powershell
Get-Command codex,codex.exe,npm.cmd,node.exe -All -ErrorAction SilentlyContinue | Select-Object Name,Source; Test-Path -LiteralPath "$env:APPDATA/npm/codex.cmd"
~~~

3. 若目标是 OpenMausBot 自带的 npm 安装，使用完整路径验证并查看 npm 默认前缀。

~~~powershell
& "$env:USERPROFILE\.openmausbot\tools\npm\codex.cmd" --version; npm.cmd config get prefix
~~~

4. 仅在用户要求更新且确认目标是这份 npm 安装时，指定同一安装前缀。下列更新命令来自原对话的建议，当时未执行。

~~~powershell
npm.cmd install -g @openai/codex@latest --prefix "$env:USERPROFILE\.openmausbot\tools\npm"
& "$env:USERPROFILE\.openmausbot\tools\npm\codex.cmd" --version
~~~

## Pitfalls

- 原始失败命令为 `codex update`，当时位于 `~\AppData\Local\Programs\openmausbot`。`CommandNotFoundException` 发生在 PowerShell 查找命令时，CLI 并未运行。切换到程序目录不会把 CLI 加进 PATH。
- 原对话在机器人终端找到 `.openmausbot\tools\npm\codex.cmd`，默认 npm 前缀却是 `~\AppData\Roaming\npm`，且后者当时没有 `codex.cmd`。更新前应分清两个位置。
- 下列历史文档检索命令退出码为 0，但输出为空，不能作为官方文档内容已核实的证据。未来需要文档时直接读取官方页面。

~~~powershell
$page = curl.exe -Ls https://developers.openai.com/codex/cli; $page | Select-String -Pattern 'npm install|codex upgrade|install.ps1' | ForEach-Object { [regex]::Matches($_.Line, 'npm (?:install|i) -g @openai/codex(?:@latest)?|codex upgrade|https://[^"<> ]+install.ps1').Value } | Sort-Object -Unique
~~~

## Verification

在目标 PowerShell 用完整路径运行 `& "$env:USERPROFILE\.openmausbot\tools\npm\codex.cmd" --version`，确认退出成功并输出实际版本。原对话实测为 `codex-cli 0.167.0`。若做了更新，再对照同一路径的更新前后版本。
