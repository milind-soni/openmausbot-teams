---
name: skill-manager
description: "Skill 管理器 - 统一管理 Skills 安装策略。Codex 专属放 .codex，通用放 .agents，各 agent 按规则读取。"
---

# Skill 管理器

## 架构总览

```
Codex
  = .codex/skills（Codex专属）
  + .agents/skills（通用）

其他 Agent（Trae / Claude Code / Hermes / CC-Switch / OpenClaw 等）
  = .agents/skills（通用）
```

## 中文描述规范

所有 skills（无论 Codex 专属还是通用）必须具备中文 description。

格式：
```
description: "{功能名称} - {一句话功能说明}。用于{使用场景}。"
```

注意：
- 不允许纯英文描述
- description 字段只能有一个（避免 YAML 解析冲突）
- 每次安装新 skill 时自动检查并补全

## 目录职责

| 目录 | 存放内容 | 谁读取 |
|------|---------|--------|
| `.codex/skills/` | Codex 系统 skills + 插件市场 skills | 仅 Codex |
| `.agents/skills/` | 全部通用 skills（Prompt/Workflow/MCP/Research等） | Codex + 所有 Agent |

## 安装规则

### 安装到 .codex/skills（Codex 专属）

当 skill 依赖 Codex 自带工具时：
- documents / spreadsheets / presentations
- chrome / OpenAI 专有插件
- Codex 插件市场安装的

```
Copy-Item -Path "{source}" -Destination "~\.codex\skills\{name}" -Recurse -Force
```

### 安装到 .agents/skills（通用）

当 skill 属于通用能力时：
- Prompt / Workflow / MCP
- Automation / Research / Writing
- Browser / Translator / Summarizer
- 任何不依赖特定工具平台的 skill

```
Copy-Item -Path "{source}" -Destination "~\.agents\skills\{name}" -Recurse -Force
```

### 安装到 DSH 全局 Skills

当用户明确指定 DSH 的全局技能目录，或技能仅供 DSH 使用时，安装到：

```
~\.dsh\skills\{name}
```

该目录由 DSH 的技能发现机制读取；不要为了遵循 Codex / 通用 Agent 目录约定而改写用户指定的 DSH 路径。

## 读取规则

| Agent | 读取目录 | 可见范围 |
|-------|---------|---------|
| Codex | `.codex/skills` + `.agents/skills` | 全部 skills |
| Claude Code | `.agents/skills` | 通用 skills |
| Trae | `.agents/skills` | 通用 skills |
| CC-Switch | `.agents/skills` | 通用 skills |
| Hermes | `.agents/skills` | 通用 skills |
| OpenClaw | `.agents/skills` | 通用 skills |

由于每个 skill 只存在于一个目录中，Codex 即使同时读取两个目录也不会产生重复。

## 禁止事项

1. 禁止将 Codex 专属 skill 复制到 `.agents/skills/`
2. 禁止为其他 agent 建立独立技能仓库（如 `.hermes/skills`、`.trae/skills` 等）
3. 所有 agent 统一读取 `.agents/skills/`

## 新增 Agent 接入

直接接入 `.agents/skills/`，无需创建新目录。

## 验证

检查两个目录是否有同名 skill（防止重复显示）：

```powershell
$c = Get-ChildItem "~\.codex\skills" -Dir | Where Name -ne ".system" | % Name
$a = Get-ChildItem "~\.agents\skills" -Dir | % Name
$cross = $c | Where { $_ -in $a }
if ($cross) { Write-Output "重复: $cross" } else { Write-Output "无重复" }
```


## 安装后补充规则

从现在起，每次安装新 skill 后，必须同步在本文件补充以下信息：

1. 中文 description
2. 安装目录归属（`.codex/skills` 或 `.agents/skills`）
3. 职责边界：这个 skill 负责什么，不负责什么
4. 路由入口：什么场景下应优先使用它

未补充上述四项，不视为安装完成。

## UI 设计路由规则

### 总流程

任何 UI 任务默认先明确以下五项，未明确前不要直接生成 UI 代码：

1. Design Language
2. Color System
3. Typography
4. Component System
5. Layout Rules

默认执行顺序：

1. 项目分析 / 原型方向
2. 视觉语言 / 品牌风格
3. 布局 / UX / 组件系统
4. 视觉质检 / 反 AI 感审查
5. 工程实现

### 项目分析阶段

如果任务涉及：
- 新产品
- App 规划
- 用户流程
- 页面结构

优先使用外部工具：
- Claude Design
- Open Design

如果外部工具当前未接入，则回退到本地 skills：
- `design`：负责品牌、设计语言、设计 tokens、版式原则的总控
- `brainstorming`：负责发散方向、需求澄清、方案对比
- `ui-ux-pro-max`：负责把结构问题转成可执行的布局与 UX 建议

### 视觉设计阶段

如果任务涉及：
- 主题
- 品牌
- 高级审美
- 风格定义

优先使用 Taste 系技能组：
- `taste-skill`：默认前端审美与设计语言主技能
- `gpt-tasteskill`：当任务明确偏 Codex / GPT 工作流，且需要更强的布局变化、GSAP 指导和反 AI 感约束时优先
- `soft-skill`：当目标是高端、静奢、工作室级视觉品味时补充使用
- `brand` / `brand-guidelines`：当任务包含品牌口径、视觉识别、品牌资产时并用

如果任务涉及：
- Apple
- iOS
- macOS
- Liquid Glass
- 毛玻璃
- iOS 26
- visionOS

强制优先使用 Apple UI Designer：
- `apple-design`

补充规则：
- 需要苹果式流体动效、空间节奏、物理感过渡时，补充使用 `emil-design-eng`
- 需要动画词汇、节奏、机会点时，补充使用 `animation-vocabulary`、`find-animation-opportunities`、`review-animations`、`improve-animations`
- 如果当前会话可见 `build-ios-apps:swiftui-liquid-glass`，且任务已经进入 iOS 26+ 实现阶段，再追加参考该技能

### 所有 UI 生成任务

默认使用：
- `ui-ux-pro-max`

用于：
- 布局
- UX
- 色彩
- 组件建议
- 页面密度与结构约束

生成完成后，使用：
- `impeccable`

检查：
- AI 感
- 视觉层级
- 间距
- 色彩
- 交互与细节完成度

### 工程规范阶段

如果项目长期维护：

优先生成或完善：
- `design-system`

并建立：
- 颜色 tokens
- 字体体系
- 组件规格
- 状态与变体规则
- 布局基线

必要时补充：
- `brand`：品牌与视觉识别约束
- `ui-styling`：可访问、可维护的组件样式策略
- `composition-patterns`：React 组件抽象与组合模式

### Web React 项目

优先使用：
- `build-web-apps:shadcn`（如果当前会话可见）

如果该技能当前不可用，则回退到：
- `ui-styling`
- `design-system`
- `composition-patterns`
- `pick-ui-library`

### 设计稿阶段

优先外部工具：
- Figma
- Pencil MCP

如果目标是快速 AI 出稿或原型方向探索：
- Open Design

如果需要为 Google Stitch 或语义化设计系统生成结构化规则：
- `stitch-skill`

### 禁止

- 不要在设计语言未定义前直接生成 UI 代码
- 不要跳过 `impeccable` 直接把第一版 UI 当成终稿
- 不要在 Apple / iOS / macOS / Liquid Glass / 毛玻璃 / iOS 26 / visionOS 任务里绕过 `apple-design`

## 已安装 Skills 分类路由索引

仅索引当前已安装 skills。后续新增 skill 时，继续按本节格式补充。

### 一、治理、安装与技能管理

- `skill-manager`（Codex）：技能总入口。负责安装策略、目录归属、路由规则、职责索引的统一维护；以后每次安装 skill，都要先回到这里补中文描述和职责。
- `skill-creator`（通用）：创建、修改、优化 skill 本体；当需要新增 skill、重写 `SKILL.md`、优化触发描述时优先使用。
- `writing-skills`（通用）：维护高质量 `SKILL.md` 与配套说明；当 skill 文档需要细化但不涉及完整新技能设计时使用。
- `find-skills`（通用）：搜索现有 skills；当不知道某个任务有没有现成 skill 时优先使用。
- `find-plugins`（DSH）：描述为“用户想给 DeepSeek Harness 找插件时使用：「有没有插件能……」「帮我装个 XX」「生态里有什么好玩的」。从全 GitHub 的 dsh-plugin topic 发现跨个人与组织的公开仓库，筛选候选，等用户拍板，先汇报这个插件要什么权限，再从仓库声明判断安装方式并验证挂载。只负责找和装；开发新插件转 make-dsh-plugin。”；安装目录为 `~\.dsh\skills\find-plugins`；负责发现、审核并安装 DSH 插件，不负责开发新插件或绕过用户确认；当用户寻找、比较或安装 DSH 插件时优先使用。
- `using-superpowers`（通用）：会话开始时做技能发现与使用方式判断；当任务范围还不清楚时作为轻量起点。
- `output-skill`（通用）：输出完整性约束；当任务容易被截断、需要完整交付长结果或明确要求不要省略时补充使用。

### 二、产品分析、规划与工作流

- `brainstorming`（通用）：创意发散、需求澄清、方案对比；适合新产品、功能方向、页面结构尚未定稿时使用。
- `design`（Codex）：设计总控技能；负责品牌、设计 tokens、布局原则、模式语言，适合需要完整设计语言定义的项目。
- `doc-coauthoring`（通用）：结构化协作写文档；适合 PRD、方案文档、设计说明、决策记录。
- `writing-plans`（通用）：把复杂任务拆成可执行计划；适合代码前、设计系统前、原型落地前的执行规划。
- `executing-plans`（通用）：按既有计划推进实现；适合已经有明确方案、需要执行而不是再发散时。
- `test-driven-development`（通用）：高风险实现优先测试驱动；适合 shared behavior、组件契约、回归风险较高的任务。
- `systematic-debugging`（通用）：按步骤定位问题根因；适合 bug、异常行为、生成产物不符合预期时。
- `verification-before-completion`（通用）：完成前做最终验证；适合交付前检查是否过早宣布完成。
- `finishing-a-development-branch`（通用）：分支收尾、验证、总结；适合功能落地后做最后整理。
- `requesting-code-review`（通用）：组织变更说明并请求审查；适合准备交付重要改动时。
- `receiving-code-review`（通用）：消化评审意见并安全修改；适合收到 review 后处理反馈。
- `dispatching-parallel-agents`（通用）：并行分派独立子任务；适合多路调查、实现或验证互不阻塞时。
- `subagent-driven-development`（通用）：按实现计划把部分工作交给独立子代理；适合任务可分离且 write scope 清晰时。
- `using-git-worktrees`（通用）：需要隔离修改时建立 worktree；适合并行分支实验、隔离高风险改动。

### 三、UI 总控、视觉设计与设计语言

- `ui-ux-pro-max`（Codex）：所有 UI 生成任务的默认基线技能；负责布局、UX、色彩、组件建议、信息密度控制。
- `taste-skill`（通用）：默认前端审美技能；适合 landing page、portfolio、营销页、品牌页面的设计语言定义。
- `taste-skill-v1`（通用）：保留旧版 taste 行为；仅在项目明确依赖旧 taste 风格时使用。
- `gpt-tasteskill`（通用）：面向 Codex / GPT 的更强反 AI 感版本；适合需要更激进布局变化与更强 GSAP 导向时使用。
- `soft-skill`（通用）：高端、工作室级审美；适合追求高级感、静奢感、材质感和更少模板味的界面。
- `frontend-design`（通用）：高质量前端视觉与页面设计；适合网页、React 页面、组件、应用界面整体设计。
- `redesign-skill`（通用）：现有项目重设计；适合已有网站/应用升级审美和结构时使用。
- `minimalist-skill`（通用）：简洁、编辑感、留白导向；适合极简界面、内容驱动页面。
- `brutalist-skill`（通用）：工业、粗野、机械感风格；适合实验性或强个性产品。
- `brand`（Codex）：品牌语气、视觉识别、信息表达框架；适合项目需要统一品牌系统时。
- `brand-guidelines`（通用）：品牌规范落地；适合把既有品牌色、字体、排版规则注入界面。
- `theme-factory`（通用）：基于主题批量换肤；适合演示稿、文档、网页产物需要快速切换主题时。
- `design-system`（Codex）：长期维护的组件系统与 tokens 中心；适合中大型项目和持续迭代产品。
- `ui-styling`（Codex）：可访问、可维护、组件级的样式策略；适合工程实现前后的样式落地。
- `composition-patterns`（通用）：React 组件 API 与组合模式；适合组件体系演化、抽象和复用。
- `pick-ui-library`（通用）：挑选 UI 库与依赖；适合实现前决定 shadcn、Radix、图表库、动画库等。
- `impeccable`（通用）：UI 质检与 polish 总审查；所有高要求 UI 在提交前都应过一遍它。

### 四、Apple / 动效 / 高完成度设计

- `apple-design`（通用）：Apple UI Designer；凡是 Apple、iOS、macOS、Liquid Glass、毛玻璃、iOS 26、visionOS 相关任务都优先用它。
- `emil-design-eng`（通用）：偏 Emil Kowalski 风格的精致前端与动效哲学；适合苹果式流体节奏、精密交互动效和高完成度界面。
- `animation-vocabulary`（通用）：动画词汇表；适合把模糊的“想更顺一点”变成可执行动画语言。
- `find-animation-opportunities`（通用）：找出真正值得动画化的位置；适合避免到处乱动造成花哨。
- `improve-animations`（通用）：系统审计并改进现有动效；适合项目已有动画但品质不统一时。
- `review-animations`（通用）：严格审查动画质量；适合交付前做 motion QA。

### 五、图像原型、视觉参考与设计转代码

- `imagegen-frontend-web`（通用）：网页视觉参考图生成；适合先出高保真方向图，再交给 Codex 实现。
- `imagegen-frontend-mobile`（通用）：移动端视觉参考图生成；适合 App、多屏 flow、手机原型方向探索。
- `create-picture`（通用）：OpenAI 兼容生图调用流程；负责通过可变 base_url、model 和环境变量密钥调用 WawAPI、JojoAPI 等第三方生图服务，不负责保存密钥或替代内置 imagegen。
- `brandkit`（通用）：品牌版式、物料、视觉资产方向图；适合品牌初期探索与视觉包定义。
- `image-to-code-skill`（通用）：从高质量参考图转页面实现；适合已有视觉方向、需要转成真实页面时。
- `stitch-skill`（通用）：Google Stitch 语义化设计系统规则；适合把设计语言抽成结构化规则、供原型/生成系统使用。
- `canvas-design`（通用）：静态视觉设计、海报、封面、PNG/PDF 作品；适合不是网页代码而是单张视觉产物时。
- `banner-design`（Codex）：横幅、社媒图、广告位视觉；适合运营与推广素材。
- `algorithmic-art`（通用）：算法艺术、p5.js 艺术生成；适合创意视觉、背景、装饰性动态画面。

### 六、网页、原型与展示产物

- `web-artifacts-builder`（通用）：复杂 Web 产物、状态化前端、路由化原型；适合多组件、多状态、较重交互的网页原型。
- `slides`（Codex）：战略型 HTML 演示文稿；适合 pitch、周报、策略 deck。
- `ppt-master`（通用）：把复杂信息转成适合演示的内容；适合需要更强表达结构的 slides。
- `pptx`（通用）：PowerPoint 文件创建与编辑；适合必须交付 `.pptx` 文件时。
- `theme-factory`（通用）：对已有网页、文档、演示做主题切换；适合一套内容多风格输出。
- `slack-gif-creator`（通用）：Slack 优化 GIF；适合团队沟通、小型演示、动效说明。

### 七、浏览器、桌面与界面自动化

- `agent-browser`（通用）：浏览器自动化、抓取、点击、填表、截图；适合测试网站、抓视觉证据、自动执行页面操作。
- `anysearch`（通用）：实时网页与垂直搜索；适合需要事实核查、外部资料检索、网页内容提取时优先使用。
- `electron`（通用）：Electron 桌面应用自动化；适合 VS Code、Figma、Slack、Notion 等桌面端流程。
- `playwright`（通用）：浏览器自动化测试与截图；适合 UI 验证、E2E、回归和视觉检查。
- `webapp-testing`（通用）：本地 Web 应用交互与测试；适合开发中页面的真实浏览器验证。

### 八、工程与实现支持

- `python-expert`（通用）：Python 代码设计、优化、类型、调试；适合 Python 项目和脚本能力建设。
- `claude-api`（通用）：Anthropic / Claude API 开发；适合 Claude SDK、缓存、工具调用与模型迁移。
- `mcp-builder`（通用）：构建 MCP server；适合把外部系统接成 agent 工具。
- `docx`（通用）：Word 文档处理；适合 `.docx` 读写和报告生成。
- `pdf`（通用）：PDF 读取、生成、OCR、拆分合并；适合文档交付与提取。
- `xlsx`（通用）：电子表格处理；适合 CSV/XLSX 数据读写与清洗。

### 九、恢复、维护与特殊能力

- `codex-history-recovery`（Codex）：恢复、迁移、审计 Codex 历史；适合换 provider、换认证、会话消失时。
- `hatch-pet`（Codex）：Codex 宠物制作与修复；适合桌面宠物资源开发。
- `internal-comms`（通用）：内部沟通写作；适合周报、事故说明、项目更新。

<!-- SKILLS-ROUTER:BEGIN -->
## Skills Router MCP 托管区块（自动生成）

> 本区块由 skills-router MCP 维护，只允许机器同步更新。

### 已晋升 Skills
| Skill | 根目录 | 分类 | 路由关键词 | 备注 |
|---|---|---|---|---|
| - | - | - | - | - |

### 待确认 Skills
| Skill | 根目录 | 建议分类 | 建议关键词 |
|---|---|---|---|
| `agent-browser` | agents | automation | agent-browser |
| `algorithmic-art` | agents | image_prototype | algorithmic-art |
| `animation-vocabulary` | agents | planning | animation, animation-vocabulary, asks, bouncy, building |
| `anysearch` | agents | automation | access, anonymous, anysearch, available, higher |
| `apple-design` | agents | planning | animations, apple, apple-design, apple-style, approach |
| `brainstorming` | agents | planning | brainstorming |
| `brand-guidelines` | agents | ui_core | anthropic, brand-guidelines |
| `brandkit` | agents | governance | art-directed, boards, brand, brand-guidelines, brand-kit |
| `brutalist-skill` | agents | governance | aesthetics, analog, blueprints, brutalist-skill, color |
| `canvas-design` | agents | planning | canvas-design |
| `claude-api` | agents | governance | anthropic, anthropic-ai, claude, claude-api, haiku |
| `composition-patterns` | agents | ui_core | composition-patterns, react, vercel-composition-patterns |
| `dispatching-parallel-agents` | agents | engineering | dispatching-parallel-agents |
| `doc-coauthoring` | agents | planning | doc-coauthoring |
| `docx` | agents | artifacts_docs | docx |
| `electron` | agents | automation | agent-browser, chrome, code, devtools, discord |
| `emil-design-eng` | agents | governance | animation, component, decisions, design, details |
| `executing-plans` | agents | planning | executing-plans |
| `find-animation-opportunities` | agents | ui_core | alive, animate, animated, animations, asks |
| `find-skills` | agents | governance | find-skills |
| `finishing-a-development-branch` | agents | engineering | finishing-a-development-branch |
| `frontend-design` | agents | planning | frontend-design, html, react |
| `gpt-tasteskill` | agents | governance | advanced, aida, bans, bento, editorial |
| `image-to-code-skill` | agents | governance | analyze, avoid, boards, cards-inside-cards-inside-cards, clean |
| `imagegen-frontend-mobile` | agents | governance | android, app-native, clean, code, color |
| `imagegen-frontend-web` | agents | governance | accurately, across, always, background-image, coding |
| `impeccable` | agents | planning | accessibility, adapt, alignment, also, ambitious |
| `improve-animations` | agents | planning | advisor, agents, animation, animations, apply |
| `internal-comms` | agents | artifacts_docs | internal-comms |
| `mcp-builder` | agents | ui_core | fastmcp, mcp-builder, node, python, typescript |
| `minimalist-skill` | agents | governance | bento, clean, contrast, editorial-style, flat |
| `output-skill` | agents | governance | apply, bans, behavior, cleanly, code |
| `pdf` | agents | governance | - |
| `pick-ui-library` | agents | ui_core | charts, command, curated, does, drag |
| `playwright` | agents | ui_core | playwright |
| `ppt-master` | agents | artifacts_docs | ppt-master |
| `pptx` | agents | artifacts_docs | pptx |
| `python-expert` | agents | engineering | python, python-expert |
| `receiving-code-review` | agents | engineering | receiving-code-review |
| `redesign-skill` | agents | governance | applies, apps, audits, breaking, current |
| `requesting-code-review` | agents | engineering | requesting-code-review |
| `review-animations` | agents | planning | against, animation, approval, code, craft |
| `skill-creator` | agents | governance | skill-creator |
| `slack-gif-creator` | agents | artifacts_docs | slack, slack-gif-creator |
| `soft-skill` | agents | governance | agency, animations, blocks, card, cheap |
| `stitch-skill` | agents | governance | agent-friendly, anti-generic, asymmetric, calibrated, color |
| `subagent-driven-development` | agents | engineering | subagent-driven-development |
| `systematic-debugging` | agents | engineering | systematic-debugging |
| `taste-skill` | agents | governance | agent, anti-slop, applicable, audit-first, brief |
| `taste-skill-v1` | agents | governance | backward, behavior, compatibility, current, default |
| `test-driven-development` | agents | automation | test-driven-development |
| `theme-factory` | agents | ui_core | html, theme-factory |
| `using-git-worktrees` | agents | engineering | using-git-worktrees, worktree |
| `using-superpowers` | agents | governance | superpowers, using-superpowers |
| `verification-before-completion` | agents | engineering | verification-before-completion |
| `web-artifacts-builder` | agents | ui_core | claude, html, react, shadcn, tailwind |
| `webapp-testing` | agents | ui_core | playwright, webapp-testing |
| `writing-plans` | agents | planning | writing-plans |
| `writing-skills` | agents | governance | writing-skills |
| `xlsx` | agents | artifacts_docs | excel, xlsm, xlsx |
| `banner-design` | codex | governance | actions, ai-artist, ai-generated, ai-multimodal, assets |
| `brand` | codex | ui_core | activate, asset, assets, brand, branded |
| `codex-history-recovery` | codex | engineering | codex, codex-history-recovery, codex_home |
| `design` | codex | governance | actions, banner, brand, build, chart |
| `design-system` | codex | planning | architecture, brand-compliant, component, creation, design |
| `hatch-pet` | codex | engineering | codex, hatch-pet |
| `skill-manager` | codex | governance | agent, agents, codex, skill-manager |
| `ui-styling` | codex | planning | accessible, across, adding, applications, beautiful |
| `ui-ux-pro-max` | codex | planning | database, design, intelligence, searchable, ui-ux-pro-max |

### 分类索引摘要
| 分类 | Skills |
|---|---|
| artifacts_docs | docx, internal-comms, ppt-master, pptx, slack-gif-creator, xlsx |
| automation | agent-browser, anysearch, electron, test-driven-development |
| engineering | codex-history-recovery, dispatching-parallel-agents, finishing-a-development-branch, hatch-pet, python-expert, receiving-code-review, requesting-code-review, subagent-driven-development, systematic-debugging, using-git-worktrees, verification-before-completion |
| governance | banner-design, brandkit, brutalist-skill, claude-api, design, emil-design-eng, find-skills, gpt-tasteskill, image-to-code-skill, imagegen-frontend-mobile, imagegen-frontend-web, minimalist-skill, output-skill, pdf, redesign-skill, skill-creator, skill-manager, soft-skill, stitch-skill, taste-skill, taste-skill-v1, using-superpowers, writing-skills |
| image_prototype | algorithmic-art |
| planning | animation-vocabulary, apple-design, brainstorming, canvas-design, design-system, doc-coauthoring, executing-plans, frontend-design, impeccable, improve-animations, review-animations, ui-styling, ui-ux-pro-max, writing-plans |
| ui_core | brand, brand-guidelines, composition-patterns, find-animation-opportunities, mcp-builder, pick-ui-library, playwright, theme-factory, web-artifacts-builder, webapp-testing |

### 机器建议
- `agent-browser`：建议分类为 `automation`，建议关键词 `agent-browser`
- `algorithmic-art`：建议分类为 `image_prototype`，建议关键词 `algorithmic-art`
- `animation-vocabulary`：建议分类为 `planning`，建议关键词 `animation, animation-vocabulary, asks, bouncy, building, called`
- `anysearch`：建议分类为 `automation`，建议关键词 `access, anonymous, anysearch, available, higher, limits`
- `apple-design`：建议分类为 `planning`，建议关键词 `animations, apple, apple-design, apple-style, approach, behind`
- `brainstorming`：建议分类为 `planning`，建议关键词 `brainstorming`
- `brand-guidelines`：建议分类为 `ui_core`，建议关键词 `anthropic, brand-guidelines`
- `brandkit`：建议分类为 `governance`，建议关键词 `art-directed, boards, brand, brand-guidelines, brand-kit, brandkit`
- `brutalist-skill`：建议分类为 `governance`，建议关键词 `aesthetics, analog, blueprints, brutalist-skill, color, contrast`
- `canvas-design`：建议分类为 `planning`，建议关键词 `canvas-design`
- `claude-api`：建议分类为 `governance`，建议关键词 `anthropic, anthropic-ai, claude, claude-api, haiku, opus`
- `composition-patterns`：建议分类为 `ui_core`，建议关键词 `composition-patterns, react, vercel-composition-patterns`
- `dispatching-parallel-agents`：建议分类为 `engineering`，建议关键词 `dispatching-parallel-agents`
- `doc-coauthoring`：建议分类为 `planning`，建议关键词 `doc-coauthoring`
- `docx`：建议分类为 `artifacts_docs`，建议关键词 `docx`
- `electron`：建议分类为 `automation`，建议关键词 `agent-browser, chrome, code, devtools, discord, electron`
- `emil-design-eng`：建议分类为 `governance`，建议关键词 `animation, component, decisions, design, details, emil`
- `executing-plans`：建议分类为 `planning`，建议关键词 `executing-plans`
- `find-animation-opportunities`：建议分类为 `ui_core`，建议关键词 `alive, animate, animated, animations, asks, codebase`
- `find-skills`：建议分类为 `governance`，建议关键词 `find-skills`
<!-- SKILLS-ROUTER:END -->

---
版本: 4.1.0
更新: 2026-07-25
架构: AI Agent Skills 统一方案
