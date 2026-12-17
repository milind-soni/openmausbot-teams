---
name: publish-local-project-github-pages
description: 同步本地网页到 GitHub 并核验 Pages 上线。
---

# 本地项目发布 GitHub Pages

用于用户明确授权将本地网页项目公开、同步到 GitHub 并部署 Pages 的任务。仅保存或审阅本技能时，不执行发布命令；代码推送成功与 Pages 新版上线分别验收。

## When to Use

- “同步到我的 GitHub 库与 Page 页面”。
- “发布本地最新版”“更新已有 GitHub Pages”。
- “检查公开页面是否加载最新版本”。

## Procedure

1. 检查任务已有文件、提交、仓库与 Pages 状态，恢复中断任务时避免重复创建或推送。账号、源目录、仓库名以当前任务为准，参考中的 Jared11-cpu、D:\running 与 sigmaMan 仅属于原始案例。使用 `git -C D:/running status --short`、`git -C D:/running remote -v` 和 `gh auth status` 核对本地与认证；通过 `gh api repos/Jared11-cpu/sigmaMan/pages --jq '{status,source,html_url}'` 核对部署来源。
2. 优先检查已连接 GitHub；确认目标账号与公开范围。静态 Pages 不运行 Node.js/SQLite 后端，检查现有静态存储模式及 API 配置，并向用户说明实际数据同步能力；不要把上传后端源码描述为部署了后端。
3. 将源项目复制到隔离发布目录，保留源码和部署配置，排除 .env、node_modules、数据库、上传数据及历史备份。更新已有仓库时先克隆远端，使用 `git ls-files` 建立已有文件清单，逐项比较并复制获准发布的源文件；另外检查新增资源、测试文件和 package.json 引用，避免只复制已跟踪文件而遗漏新依赖。审阅暂存内容再公开。只修改发布副本，除非当前任务另有授权。
4. 检查站点在仓库子路径下的资源路径。静态模式下禁用不适用的 github.io 后端探测，并对 demo/embed 禁用不适用的健康检查与 SSE。为该纯静态工程保留或添加 .nojekyll。原始字符串替换只适用于当时版本，复用前必须检查实际代码与差异。同一仓库保留原首页、另加新版子目录时，检查两版的 localStorage 键、IndexedDB 名称、Service Worker 作用域及缓存命名空间；路径不同不会自动隔离同源存储。需要独立记录时，仅在发布副本中修改新版存储名称；本例将 `run-log-v1` 改为 `run-log-rd5-v1`、`run_log_ck_draft_media` 改为 `run_log_rd5_ck_draft_media`。审阅替换差异并重新运行语法检查，线上验收时分别检查原首页和新版入口，确认互不覆盖记录或清理对方缓存。
5. 运行适合项目的语法、测试与资源检查，逐项检查退出码。原项目使用 `npm --prefix D:/running test`，发布副本对 app.js、sw.js 及修改的测试脚本运行 `node --check`。检查入口引用的本地资源存在、发布副本与已测试源文件一致，并用 `git diff --cached --name-only` 和 `git diff --cached --stat` 审阅明确暂存的文件。建立或复用 git 仓库，提交并推送到明确目标；已有历史不要强推或覆盖。
6. 创建或核验 Pages 从 main 根目录部署。推送后记录完整提交 SHA，通过 `gh api repos/Jared11-cpu/sigmaMan/pages/builds/latest --jq '{status,commit}'` 核对构建状态及构建提交是否对应本次发布。building、旧提交或 404 均保持待验收；如需异步通知，只有成功创建的等待才算生效，失败不能当作已安排。不要在 shell 中循环等待部署。
7. 使用 `agent_browser_open` 打开公开链接，再用 `agent_browser_eval` 检查实际加载的脚本地址及本轮可识别的页面行为。已使用的脚本检查表达式为 `({rev:[...document.scripts].find(x=>x.src.includes('/app.js'))?.src,title:document.title})`。若脚本地址不能唯一标识提交，再核对实际资源内容或本轮新增行为。区分新访客与已有 Service Worker 的访问结果；页面可打开、URL 添加查询参数或仓库已更新，都不能单独证明新版资源已生效。
8. 实际页面可访问后，按用户要求简洁返回 Pages 分享链接。分别报告代码已推送、构建状态和线上加载版本；只在构建与浏览器证据对应本次提交时声明新版上线。若仍加载旧版，保留上线验收待办并继续现有跟进，不把分享链接当作发布闭环。

## Pitfalls

- 将推送、构建和浏览器版本分别验收，因为远端 main 已更新时 Pages 仍可能服务上一版。
- 检查新增文件及 package.json 引用，因为按 `git ls-files` 复制只能覆盖已有跟踪文件。
- 用 PowerShell 单引号 here-string 将复杂 JavaScript 传给 `node -`，因为多层内联引号和正则可能在执行检查前就被 shell 破坏；成功执行后再判断资源检查结果。
- 分别解释 Git 和搜索退出码，因为 `rg` 无匹配可返回 1，不能据此判断整组检查失败，也不能用末尾成功掩盖前面的失败。
- 先用 `git diff --ignore-cr-at-eol --stat` 区分换行噪声与内容差异，因为 LF/CRLF 提示不等于业务改动；确需处理时仅在发布副本内操作，并复查实际内容。
- 明确暂存文件并审阅暂存差异，因为排除规则和已有跟踪状态不能代替公开内容检查。
- 保留原始命令供复盘而非自动重放，因为历史路径、版本和部署配置可能已变化。

## Verification

确认发布副本的修改文件通过相应检查、暂存内容不含私密或运行数据、远端目标分支指向本次完整 SHA，并且 Pages 构建对应同一提交。最后用内置浏览器确认公开页面实际加载本轮资源和行为；未满足最后一项时，只报告已推送及真实构建状态，不声明新版已上线。

原始发布命令与失败记录保存在 [references/exact-commands.md](references/exact-commands.md)，仅供复盘，不是自动执行脚本。
