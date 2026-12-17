---
name: offline-web-cache-validation
description: 修复并验证网页离线资源缓存与升级。
---

# 网页离线缓存与升级验收

检查入口页面与 Service Worker 缓存资源是否一致，修复带版本参数的资源遗漏，并验证安装失败不会替换可用版本。本流程不将模拟测试等同于浏览器离线验收，也不包含发布。

## When to Use

- “离线重开没有样式”“升级后脚本版本不一致”。
- “检查 Service Worker 缓存”“首次安装后断网打不开”。
- 页面引用带版本参数的资源，但预缓存清单只有无参数路径。

## Procedure

1. 读取入口 HTML、Service Worker 和注册位置。原项目检查命令为 `Get-Content D:/running/sw.js; rg -n 'serviceWorker' D:/running/app.js`；复用时替换项目路径。
2. 对比入口实际引用与 `SHELL_ASSETS`，检查查询参数和仓库子路径。保留完整资源 URL，使用 `new URL(path, self.registration.scope)` 解析相对路径。
3. 在安装阶段先获取入口：`fetch(indexUrl, { cache: 'reload' })`，检查 `index.ok`，再读取其副本中的 HTML。保留基础资源清单，并补入入口实际引用、属于应用壳资源的带参数 URL；不要把所有外部链接都加入预缓存。
4. 为本轮完整资源集使用新的 `CACHE_NAME`。通过 `cache.addAll` 缓存资源，使用 `new Request(url, { cache: 'reload' })`，随后用 `cache.put(indexUrl, index)` 保存已读取的入口。只有全部成功后才调用 `self.skipWaiting()`；将整个过程交给安装事件的 `event.waitUntil`。
5. 在激活阶段，仅删除匹配本应用 `CACHE_PREFIX` 且不是当前版本的缓存，再调用 `self.clients.claim()`。安装失败时保留旧 Worker 和旧缓存，不提前清理可用版本。
6. 运行语法检查；原项目命令为 `node --check D:/running/sw.js`。再用 `node:vm`、`node:assert/strict` 和模拟的 `self`、`fetch`、`caches` 执行安装监听器：成功分支断言带版本的 JS、CSS URL 被缓存且调用一次 `skipWaiting`；失败分支让 `addAll` 抛错，使用 `assert.rejects` 并确认 `skipWaiting` 次数未增加。
7. 最后在真实浏览器中验证首次安装完成后断网重开、升级成功及资源缺失时继续使用旧版。检查实际加载的 HTML、JS、CSS 版本，以及草稿和待同步记录；使用隔离数据，分别报告模拟结果和浏览器结果。

## Pitfalls

- 保留查询参数参与缓存匹配，因为 `app.js` 的缓存不自动证明 `app.js?v=...` 可离线命中。
- 在所有资源缓存完成后再接管，因为提前激活可能使页面使用不完整的新资源集。
- 仅清理当前应用命名空间中的旧缓存，因为同一源可能承载其他应用。
- 将模拟安装测试限定为安装逻辑证据，因为它不覆盖实际请求回退、浏览器生命周期或断网导航。
- 与其他执行者明确文件归属，因为并行修改 Service Worker 和入口资源版本可能使刚验证的资源集失效。

## Verification

语法检查通过，模拟测试证明带参数资源已缓存且安装失败不接管；随后真实浏览器断网重开可加载配套页面、样式和脚本。尚未完成浏览器检查时明确保留待验收状态。
