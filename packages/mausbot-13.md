---
# Generated from teams/mausbot-13/bot.md by scripts/build-catalog.mjs. Edit that folder, not this file.
botmrr: 1
id: mausbot-13
release: 1.0.0
name: MausBot
tagline: A bot shared from MausBot.
summary: Shared from MausBot. The bot arrives as a new copy with its skills and routines; routines start paused and chat history never travels.
category: Community
author:
  name: 怡安
license: Unspecified
outcomes:
  - Recreate this team without copying chat history or private settings.
setupMinutes: 2
requirements:
  apps: []
  capabilities: []
agents:
  - key: mausbot
    name: MausBot
    title: Specialist
    description: ""
    appearance:
      color: blue
    skills:
      - codex-history-recovery
      - magpie-skills
      - pick-ui-library
      - review-animations
      - skill-manager
skills:
  version: 1
  entries:
    - name: codex-history-recovery
      description: Codex 历史恢复 - 恢复、迁移、审计、备份和分叉 Codex 桌面对话历史。用于切换 API 密钥、第三方提供商、登录账户或 CODEX_HOME 后找回会话。
      instructions: "---

        name: codex-history-recovery

        description: Codex 历史恢复 - 恢复、迁移、审计、备份和分叉 Codex 桌面对话历史。用于切换 API 密钥、第三方提供商、登录账户或 CODEX_HOME 后找回会话。

        ---


        \r

        # Codex History Recovery\r

        \r

        Use this skill when a user needs missing Codex desktop conversations restored to the left sidebar, migrated between providers/accounts, forked to the current API configuration, or preserved before risky auth/config changes.\r

        \r

        ## Core Rule\r

        \r

        Treat local Codex history as user assets. Prefer read-only audit, consistent backup, then app-server `thread/fork`. Do not raw-edit thread rows unless every supported API path fails and the user explicitly accepts a fallback.\r

        \r

        ## Required User Confirmations\r

        \r

        Before changing state, ask short questions and wait for answers. Do not guess silently when the answer affects data location or visibility.\r

        \r

        Ask at least:\r

        \r

        1. **Goal**: restore missing sidebar on this machine, migrate A machine to B machine, export a read-only backup, or fork archived history too?\r

        2. **Codex home**: which `CODEX_HOME` should be used? Offer detected paths such as `<CODEX_HOME>` or `<OLD_CODEX_HOME>`.\r

        3. **Backup path**: where should timestamped backups/packages be written? Do not assume a drive or custom backup root.\r

        4. **Target provider/model**: current provider/model, or a specific provider such as `OpenAI` and model such as `gpt-5.5`?\r

        5. **Active/archived behavior**: preserve source archive state, make all forks active, or put all forks into archived space?\r

        6. **Scope**: all user-main threads, only specific providers, only archived, only active, or search keywords?\r

        7. **Evidence roots**: ask whether there are other backup records to search, including old backup roots, migration zips, prior `session_index.jsonl`, prior `state_5.sqlite`, `thread-candidates.json`, or `fork-results.json`.\r

        8. **Execution**: audit/dry-run first, then explicit permission before `--execute`.\r

        \r

        For high-risk cases, add one more confirmation: whether to include full rollout folders in backup and whether to package data for another machine. Never bake a user's custom Codex home, skill installation directory, or backup root into docs, defaults, or generated commands.\r

        \r

        ## Standard Workflow\r

        \r

        1. **Identify state location**\r

        \   - Prefer an explicit `--codex-home`.\r

        \   - Otherwise inspect `$CODEX_HOME`, `codex doctor --json`, and the platform's standard Codex home such as `~/.codex`.\r

        \   - Do not assume any user-specific custom directory. If a custom install is suspected, ask the user or discover it from runtime diagnostics.\r

        \   - Confirm `state_5.sqlite` exists.\r

        \r

        2. **Diagnose provider filtering**\r

        \   - Compare current `config.toml` provider/model with thread rows grouped by `model_provider`, `archived`, `source`, and `thread_source`.\r

        \   - If conversations exist under old providers such as `codex`, `openai`, `openai_http`, or another custom name, the sidebar may simply be filtering to the current provider.\r

        \   - API keys and third-party base URLs usually do not define history identity by themselves; the durable local separator is normally thread metadata plus active account/provider filtering.\r

        \r

        3. **Back up before changing anything**\r

        \   - Make a timestamped backup of SQLite databases and metadata.\r

        \   - For high-value data, include rollout folders (`sessions/`, `archived_sessions/`) as well.\r

        \   - Keep originals unchanged; recovery should create new forks.\r

        \r

        4. **Generate candidates**\r

        \   - Default to user/main threads only.\r

        \   - Skip `subagent`, memory consolidation, review, compact, and internal helper threads unless the user explicitly asks.\r

        \   - Split active and archived candidates when the desired destination state differs.\r

        \r

        5. **Fork through app-server**\r

        \   - Use `thread/fork` with `modelProvider` set to the target provider.\r

        \   - If restoring archived history into archived space, temporarily unarchive the source, fork it, rearchive the source, then archive the new fork.\r

        \   - If restoring active history, fork and leave the new thread active.\r

        \   - Save source-to-fork mapping.\r

        \   - By default, set each fork title from the source title, then re-apply it after archive/unarchive operations settle. If titles still reset after restart, use `repair-titles` with explicit evidence roots.\r

        \r

        6. **Validate**\r

        \   - Trigger an app-server scan with `scan_threads.mjs`; it calls `thread/list` with `useStateDbOnly=false` and paginates active/archived results.\r

        \   - Run `codex doctor --json`; `state.rollout_db_parity` must be OK.\r

        \   - Query DB for source/fork IDs:\r

        \     - sources remain present and, if originally archived, still archived\r

        \     - forks exist under the target provider\r

        \     - forks have the expected provider, model, and archived/active state\r

        \   - If doctor reports duplicate rollout thread IDs, use `quarantine-duplicates` rather than deleting files.\r

        \   - Generate a user-facing Markdown summary with `report`.\r

        \r

        ## Bundled Scripts\r

        \r

        Use the scripts from this skill folder rather than rewriting long one-off commands.\r

        \r

        ### Guided wizard\r

        \r

        For non-expert users, start here:\r

        \r

        ```powershell\r

        python <SKILL_DIR>\\scripts\\codex_history_inventory.py wizard\r

        ```\r

        \r

        Wizard modes:\r

        \r

        - `local`: asks for Codex home, backup path, archive scope, providers, and search term, then runs audit.\r

        - `export`: asks for an audit candidate file and creates a portable migration zip for another machine.\r

        - `import`: asks for a migration zip, shows an import dry-run, then requires typing `yes` before writing rollout files.\r

        \r

        ### Audit and candidate generation\r

        \r

        ```powershell\r

        python <SKILL_DIR>\\scripts\\codex_history_inventory.py audit `\r

        \  --codex-home <CODEX_HOME> `\r

        \  --backup-root <BACKUP_ROOT> `\r

        \  --full-backup `\r

        \  --archived all\r

        ```\r

        \r

        Outputs a timestamped directory containing backups, `thread-candidates.json`, and `thread-inventory-summary.json`.\r

        \r

        Backup directory names include microseconds and retry on collision, so concurrent audits should not clobber each other.\r

        \r

        Useful filters:\r

        \r

        ```powershell\r

        --source-providers codex,openai,openai_http\r

        --target-provider OpenAI\r

        --archived active\r

        --archived archived\r

        --search \"Microsoft store\"\r

        --include-subagents\r

        ```\r

        \r

        ### Fork candidates\r

        \r

        Default is dry-run; pass `--execute` to change state.\r

        \r

        ```powershell\r

        node <SKILL_DIR>\\scripts\\fork_threads.mjs `\r

        \  --candidates <BACKUP_ROOT>\\restore-YYYYMMDD-HHMMSS\\thread-candidates.json `\r

        \  --target-provider OpenAI `\r

        \  --target-model gpt-5.5 `\r

        \  --target-archive-mode preserve-source `\r

        \  --execute\r

        ```\r

        \r

        Archive modes:\r

        \r

        - `preserve-source`: archived sources create archived forks; active sources create active forks.\r

        - `active`: every new fork stays active.\r

        - `archived`: every new fork is archived.\r

        \r

        If app-server rejects `excludeTurns`, the script retries without that experimental response-size optimization.\r

        \r

        By default the fork script runs `thread/name/set` using the source title. Disable with `--no-set-title-from-source` if the user wants Codex to infer titles lazily.\r

        \r

        The fork script re-applies the copied title after final archive/unarchive state settles. This avoids builds where a sidebar metadata refresh overwrites the first name write.\r

        \r

        ### Repair persistent sidebar titles\r

        \r

        Use this when restored forks reopen as `New conversation` or the sidebar title falls back to a first-message preview after restarting Codex. It repairs persistent title storage from explicit evidence; it does not assume any backup path.\r

        \r

        Dry-run first:\r

        \r

        ```powershell\r

        python <SKILL_DIR>\\scripts\\codex_history_inventory.py repair-titles `\r

        \  --codex-home <CODEX_HOME> `\r

        \  --backup-root <BACKUP_ROOT> `\r

        \  --evidence-root <EVIDENCE_ROOT> `\r

        \  --target-providers OpenAI `\r

        \  --confidence strong\r

        ```\r

        \r

        Then, only after the user reviews the plan:\r

        \r

        ```powershell\r

        python <SKILL_DIR>\\scripts\\codex_history_inventory.py repair-titles `\r

        \  --codex-home <CODEX_HOME> `\r

        \  --backup-root <BACKUP_ROOT> `\r

        \  --evidence-root <EVIDENCE_ROOT> `\r

        \  --target-providers OpenAI `\r

        \  --confidence strong `\r

        \  --execute\r

        ```\r

        \r

        Ask the user whether more evidence roots exist before running this command. Useful evidence includes `fork-results.json`, `thread-candidates.json`, old `session_index.jsonl`, and old `state_5.sqlite` files. Confidence modes:\r

        \r

        - `strong`: explicit mappings/candidates/session indexes. Prefer this first.\r

        - `medium`: also use backed-up state DB titles.\r

        - `all`: include current DB fallback evidence; use only when the user accepts lower confidence.\r

        \r

        ### Validate mapping\r

        \r

        ```powershell\r

        python <SKILL_DIR>\\scripts\\codex_history_inventory.py validate `\r

        \  --codex-home <CODEX_HOME> `\r

        \  --mapping <BACKUP_ROOT>\\restore-YYYYMMDD-HHMMSS\\fork-results.json `\r

        \  --target-provider OpenAI `\r

        \  --target-model gpt-5.5\r

        ```\r

        \r

        ### Scan app-server inventory\r

        \r

        Use this after importing rollout files, after forking, or whenever `state.rollout_db_parity` looks stale. It is read-only, but `useStateDbOnly=false` asks Codex to scan rollout JSONL files and repair thread metadata.\r

        \r

        ```powershell\r

        node <SKILL_DIR>\\scripts\\scan_threads.mjs `\r

        \  --ws-url ws://127.0.0.1:4888 `\r

        \  --model-providers OpenAI `\r

        \  --output <BACKUP_ROOT>\\thread-list-scan.json\r

        ```\r

        \r

        Omit `--model-providers` to inspect all providers.\r

        \r

        ### Quarantine duplicate rollout IDs\r

        \r

        Use this when doctor reports duplicate rollout thread IDs, commonly after importing a thread that already exists in active or archived space.\r

        \r

        ```powershell\r

        python <SKILL_DIR>\\scripts\\codex_history_inventory.py quarantine-duplicates `\r

        \  --codex-home <CODEX_HOME> `\r

        \  --backup-root <BACKUP_ROOT>\r

        ```\r

        \r

        The default is dry-run. If the plan is correct, rerun with `--execute`. The command moves duplicate files into a timestamped quarantine directory and keeps the first archived/original-looking file in place.\r

        \r

        ### Final report\r

        \r

        ```powershell\r

        python <SKILL_DIR>\\scripts\\codex_history_inventory.py report `\r

        \  --codex-home <CODEX_HOME> `\r

        \  --mapping <BACKUP_ROOT>\\restore-YYYYMMDD-HHMMSS\\fork-results.json `\r

        \  --output <BACKUP_ROOT>\\restore-report.md `\r

        \  --doctor\r

        ```\r

        \r

        ## Multi-Device Migration Branch\r

        \r

        Use this when the user has machine A with old history and machine B with a different Codex install/account/provider.\r

        \r

        Principle: do not overwrite B's database with A's database. Export A's rollout assets, import them into B, let Codex scan/repair the index, then fork to B's current provider if needed.\r

        \r

        ### A machine: audit and export\r

        \r

        ```powershell\r

        python <SKILL_DIR>\\scripts\\codex_history_inventory.py audit `\r

        \  --codex-home <CODEX_HOME> `\r

        \  --backup-root <BACKUP_ROOT> `\r

        \  --full-backup `\r

        \  --archived all\r

        ```\r

        \r

        Then package the selected candidates:\r

        \r

        ```powershell\r

        python <SKILL_DIR>\\scripts\\codex_history_inventory.py export-package `\r

        \  --codex-home <CODEX_HOME> `\r

        \  --candidates <BACKUP_ROOT>\\codex-history-recovery-YYYYMMDD-HHMMSS\\thread-candidates.json `\r

        \  --output <BACKUP_ROOT>\\codex-history-migration.zip `\r

        \  --name \"A-to-B history migration\"\r

        ```\r

        \r

        The export package intentionally excludes `auth.json` and API keys.\r

        \r

        ### B machine: dry-run import, then execute\r

        \r

        Copy the zip to B, install this skill, then run:\r

        \r

        ```powershell\r

        python <SKILL_DIR>\\scripts\\codex_history_inventory.py import-package `\r

        \  --codex-home <CODEX_HOME> `\r

        \  --package <PACKAGE_PATH>\\codex-history-migration.zip `\r

        \  --backup-root <BACKUP_ROOT>\r

        ```\r

        \r

        If the plan looks right:\r

        \r

        ```powershell\r

        python <SKILL_DIR>\\scripts\\codex_history_inventory.py import-package `\r

        \  --codex-home <CODEX_HOME> `\r

        \  --package <PACKAGE_PATH>\\codex-history-migration.zip `\r

        \  --backup-root <BACKUP_ROOT> `\r

        \  --execute\r

        ```\r

        \r

        After import:\r

        \r

        1. Restart Codex, or run `scan_threads.mjs` so Codex scans imported rollout files.\r

        2. Run audit again on B.\r

        3. If imported threads are under old providers, fork them into B's current provider using `fork_threads.mjs`.\r

        4. If duplicate rollout IDs appear, run `quarantine-duplicates` and then `codex doctor --json` again.\r

        \r

        ## Decision Guide\r

        \r

        - **User changed only third-party `base_url` or API key and history stayed:** likely same provider/account filter; no migration needed.\r

        - **Sidebar empty after switching provider/account:** audit providers, then fork old provider threads into the current provider.\r

        - **Official login should show recovered threads:** if official login still uses the same `CODEX_HOME` and provider filter, existing forks should show; if it uses a different provider/account space, fork again to that provider.\r

        - **Archived conversations must appear in archived space:** fork them with `--target-archive-mode archived` or `preserve-source`.\r

        - **Move history from A computer to B computer:** export package on A, import package on B, scan/repair, then fork to B's current provider.\r

        - **Recover from multiple local homes:** audit each source home separately, export/import non-target homes into the target home, scan, then fork only missing or old-provider threads. Avoid forking threads already under the target provider unless the user explicitly wants duplicates.\r

        - **Only need a read-only asset dump:** stop after audit/backup and do not run `fork_threads.mjs --execute`.\r

        \r

        ## Safety Boundaries\r

        \r

        - Never delete original `sessions/` or `archived_sessions/`.\r

        - Never run destructive git or filesystem commands during recovery.\r

        - Never expose or print full API keys from `auth.json`.\r

        - Never include `auth.json` in a multi-device migration package.\r

        - Never publish or hardcode user-specific paths, drive letters, home directories, backup roots, or skill installation paths; use placeholders and runtime discovery.\r

        - Prefer app-server methods over manual SQLite writes.\r

        - If the app-server is unavailable, repair by `thread/list` scans first; raw DB surgery is last resort and needs explicit user approval.\r

        - After any interrupted run, validate source archive state before retrying.\r\n"
    - name: magpie-skills
      description: "The user's skills. Read this before any task one of them may fit, to find the skill and read its SKILL.md: agent-browser, algorithmic-art, animation-vocabulary, anysearch, apple-design, banner-design, brainstorming, brand, brand-guidelines, brandkit, brutalist-skill, canvas-design, claude-api, codex-history-recovery, composition-patterns, create-picture, design, design-system, diagnosing-superpowers, dispatching-parallel-agents, doc-coauthoring, docx, electron, emil-design-eng, executing-plans, find-animation-opportunities, find-plugins, find-skills, finishing-a-development-branch, frontend-design, gpt-tasteskill, hatch-pet, hindsight-coding-agent, human-writing, humanizer-zh, image-to-code-skill, imagegen-frontend-mobile, imagegen-frontend-web, impeccable, improve-animations, internal-comms, mcp-builder, minimalist-skill, officecli, output-skill, pdf, playwright, ppt-master, pptx, python-expert, react-best-practices, receiving-code-review, redesign-skill, requesting-code-review, skill-creator, skill-mana…"
      instructions: |+
        ---
        name: magpie-skills
        description: "The user's skills. Read this before any task one of them may fit, to find the skill and read its SKILL.md: agent-browser, algorithmic-art, animation-vocabulary, anysearch, apple-design, banner-design, brainstorming, brand, brand-guidelines, brandkit, brutalist-skill, canvas-design, claude-api, codex-history-recovery, composition-patterns, create-picture, design, design-system, diagnosing-superpowers, dispatching-parallel-agents, doc-coauthoring, docx, electron, emil-design-eng, executing-plans, find-animation-opportunities, find-plugins, find-skills, finishing-a-development-branch, frontend-design, gpt-tasteskill, hatch-pet, hindsight-coding-agent, human-writing, humanizer-zh, image-to-code-skill, imagegen-frontend-mobile, imagegen-frontend-web, impeccable, improve-animations, internal-comms, mcp-builder, minimalist-skill, officecli, output-skill, pdf, playwright, ppt-master, pptx, python-expert, react-best-practices, receiving-code-review, redesign-skill, requesting-code-review, skill-creator, skill-mana…"
        ---

        # The user's skills

        Each skill below is a folder of instructions, and often scripts or templates, for one kind of task. When a task matches a skill's description, read that skill's SKILL.md at the exact path given before you start (it is there, so don't search for it), and follow it. A file or script a skill names is in that skill's own folder, beside its SKILL.md.

        ## agent-browser

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\agent-browser\SKILL.md`

        ## algorithmic-art

        算法艺术 - 使用 p5.js 创建算法艺术，支持种子随机性和交互式参数探索。用于用户请求使用代码创建艺术、生成艺术、算法艺术、流场或粒子系统时。创建原创算法艺术，避免复制现有艺术家的作品以防止版权侵权。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\algorithmic-art\SKILL.md`

        ## animation-vocabulary

        Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop in; "the iOS rubber-band scroll" → Rubber-banding). Use when the user asks "what's it called when…", or describes a motion effect without knowing its name and wants the right word to prompt an AI or designer with. For naming an effect, not designing or building one.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\animation-vocabulary\SKILL.md`

        ## anysearch

        AnySearch 实时搜索 - 统一实时搜索服务，支持网页搜索、垂直领域搜索、批量搜索和 URL 内容提取。用于信息检索、事实核查和网页内容获取。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\anysearch\SKILL.md`

        ## apple-design

        Apple's approach to interface design and fluid, physical motion, translated for the web. Use when building or reviewing gesture-driven UI, spring animations, drag/swipe/sheet interactions, momentum and interruptible transitions, translucent materials and depth, typography (optical sizing, tracking, leading), reduced-motion, or the design foundations (feedback, spatial consistency, restraint) behind Apple-style interfaces.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\apple-design\SKILL.md`

        ## banner-design

        Design banners for social media, ads, website heroes, creative assets, and print. Multiple art direction options with AI-generated visuals. Actions: design, create, generate banner. Platforms: Facebook, Twitter/X, LinkedIn, YouTube, Instagram, Google Display, website hero, print. Styles: minimalist, gradient, bold typography, photo-based, illustrated, geometric, retro, glassmorphism, 3D, neon, duotone, editorial, collage. Uses ui-ux-pro-max, frontend-design, ai-artist, ai-multimodal skills.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\banner-design\SKILL.md`

        ## brainstorming

        创意构思 - 在任何创造性工作之前使用，帮助探索用户意图、需求和设计方案。用于创建功能、构建组件、添加功能或修改行为前的需求澄清。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\brainstorming\SKILL.md`

        ## brand

        Brand voice, visual identity, messaging frameworks, asset management, brand consistency. Activate for branded content, tone of voice, marketing assets, brand compliance, style guides.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\brand\SKILL.md`

        ## brand-guidelines

        品牌规范 - 将 Anthropic 官方品牌颜色和排版应用于任何可能受益于 Anthropic 外观和感觉的产物。用于需要应用品牌颜色或样式指南、视觉格式化或公司设计标准时。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\brand-guidelines\SKILL.md`

        ## brandkit

        Premium brand-kit image generation skill for creating high-end brand-guidelines boards, logo systems, identity decks, and visual-world presentations. Trained for minimalist, cinematic, editorial, dark-tech, luxury, cultural, security, gaming, developer-tool, and consumer-app brand systems. Optimized for intentional logo concepting, refined composition, sparse typography, strong symbolic meaning, premium mockups, art-directed imagery, and flexible grid layouts.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\brandkit\SKILL.md`

        ## brutalist-skill

        Raw mechanical interfaces fusing Swiss typographic print with military terminal aesthetics. Rigid grids, extreme type scale contrast, utilitarian color, analog degradation effects. For data-heavy dashboards, portfolios, or editorial sites that need to feel like declassified blueprints.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\brutalist-skill\SKILL.md`

        ## canvas-design

        画布设计 - 使用设计理念在 .png 和 .pdf 文档中创建精美的视觉艺术。用于用户请求创建海报、艺术作品、设计或其他静态作品时。创建原创视觉设计，避免复制现有艺术家的作品以防止版权侵权。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\canvas-design\SKILL.md`

        ## claude-api

        Claude API 开发 - 构建、调试和优化 Claude API / Anthropic SDK 应用程序。使用此 skill 构建的应用应包含提示缓存。还支持在 Claude 模型版本之间迁移现有 Claude API 代码（4.5 → 4.6、4.6 → 4.7、退役模型替换）。触发条件：代码导入 `anthropic`/`@anthropic-ai/sdk`；用户请求 Claude API、Anthropic SDK 或托管代理；用户在文件中添加/修改/调整 Claude 功能（缓存、思考、压缩、工具使用、批处理、文件、引用、记忆）或模型（Opus/Sonnet/Haiku）；有关 Anthropic SDK 项目中提示缓存/缓存命中率的问题。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\claude-api\SKILL.md`

        ## codex-history-recovery

        Recover, migrate, audit, back up, and fork Codex desktop conversation history across API keys, third-party providers, official accounts, CODEX_HOME directories, active and archived sidebars, and missing thread lists. Use when Codex conversations disappear after changing auth.json, config.toml, model_provider, base_url, API tokens, or login accounts, or when old local sessions must be made visible under the current provider without rewriting originals.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\codex-history-recovery\SKILL.md`

        ## composition-patterns

        React 组合模式 - 可扩展的 React 组合模式。用于重构具有布尔属性泛滥的组件、构建灵活的组件库或设计可重用的 API。涉及复合组件、渲染属性、上下文提供者或组件架构的任务时触发。包含 React 19 API 更改。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\composition-patterns\SKILL.md`

        ## create-picture

        Create Picture - 通过可配置站点、模型和环境变量密钥调用第三方 OpenAI-compatible 生图接口。用于 Codex 中临时切换 WawAPI、JojoAPI 等生图服务。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\create-picture\SKILL.md`

        ## design

        Comprehensive design skill: brand identity, design tokens, UI styling, logo generation (55 styles, Gemini AI), corporate identity program (50 deliverables, CIP mockups), HTML presentations (Chart.js), banner design (22 styles, social/ads/web/print), icon design (15 styles, SVG, Gemini 3.1 Pro), social photos (HTML→screenshot, multi-platform). Actions: design logo, create CIP, generate mockups, build slides, design banner, generate icon, create social photos, social media images, brand identity, design system. Platforms: Facebook, Twitter, LinkedIn, YouTube, Instagram, Pinterest, TikTok, Threads, Google Ads.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\design\SKILL.md`

        ## design-system

        Token architecture, component specifications, and slide generation. Three-layer tokens (primitive→semantic→component), CSS variables, spacing/typography scales, component specs, strategic slide creation. Use for design tokens, systematic design, brand-compliant presentations.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\design-system\SKILL.md`

        ## diagnosing-superpowers

        Use when a superpowers session went wrong and your human partner wants to know why — repeated work, ignored plans, stumbles, poor results, a skill that didn't fire, "it took too long", "why is it so expensive", "what is it doing" — or wants to build a bug report for the superpowers maintainers, for the current session or a past one identified by id or path, on any harness.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\diagnosing-superpowers\SKILL.md`

        ## dispatching-parallel-agents

        并行代理调度 - 将两个以上相互独立的任务拆分给并行代理处理。用于可并发执行的调查、实现、验证或整理工作。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\dispatching-parallel-agents\SKILL.md`

        ## doc-coauthoring

        文档协作 - 引导用户完成协作编写文档的结构化工作流程。用于用户想要编写文档、提案、技术规范、决策文档或类似结构化内容时。此工作流程帮助用户高效地传递上下文、通过迭代完善内容，并验证文档对读者的有效性。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\doc-coauthoring\SKILL.md`

        ## docx

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\docx\SKILL.md`

        ## electron

        Electron 自动化 - 使用 agent-browser 通过 Chrome DevTools 协议自动化 Electron 桌面应用程序（VS Code、Slack、Discord、Figma、Notion、Spotify 等）。用于与 Electron 应用交互、自动化桌面应用、连接运行中的应用、控制原生应用或测试 Electron 应用程序。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\electron\SKILL.md`

        ## emil-design-eng

        This skill encodes Emil Kowalski's philosophy on UI polish, component design, animation decisions, and the invisible details that make software feel great.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\emil-design-eng\SKILL.md`

        ## executing-plans

        执行计划 - 按已有实现计划逐步落地任务。用于根据书面计划执行代码修改、验证和交付。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\executing-plans\SKILL.md`

        ## find-animation-opportunities

        Search a codebase or UI for places that don't animate but should, and reject everything that shouldn't. Read-only; it proposes motion with exact values, it does not implement it. Use when the user asks "what could be animated here?" or wants to "make this feel more alive". For fixing existing animations, use improve-animations or review-animations instead.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\find-animation-opportunities\SKILL.md`

        ## find-plugins

        用户想给 DeepSeek Harness 找插件时使用：「有没有插件能……」「帮我装个 XX」 「生态里有什么好玩的」。从全 GitHub 的 dsh-plugin topic 发现跨个人与组织的 公开仓库，筛选候选，等用户拍板，先汇报这个插件要什么权限，再从仓库声明判断 安装方式并验证挂载。只负责找和装；开发新插件转 make-dsh-plugin。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\find-plugins\SKILL.md`

        ## find-skills

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\find-skills\SKILL.md`

        ## finishing-a-development-branch

        开发分支收尾 - 在实现完成且测试通过后整理分支。用于最终检查、总结变更并准备交付。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\finishing-a-development-branch\SKILL.md`

        ## frontend-design

        前端设计 - 创建独特、生产级的前端界面，具有高质量的设计。用于构建网页组件、页面、海报或应用程序（如网站、落地页、仪表板、React 组件、HTML/CSS 布局等）。生成创意、精美的代码和 UI 设计，避免通用的 AI 美学。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\frontend-design\SKILL.md`

        ## gpt-tasteskill

        Elite UX/UI & Advanced GSAP Motion Engineer. Enforces Python-driven true randomization for layout variance, strict AIDA page structure, wide editorial typography (bans 6-line wraps), gapless bento grids, strict GSAP ScrollTriggers (pinning, stacking, scrubbing), inline micro-images, and massive section spacing.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\gpt-tasteskill\SKILL.md`

        ## hatch-pet

        Codex 宠物制作 - 创建、修复、验证、视觉 QA 并打包 Codex 兼容宠物。用于制作或维护 Codex 桌面宠物资源。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\hatch-pet\SKILL.md`

        ## hindsight-coding-agent

        How this machine's Hindsight coding-agent memory works — the plugin behind the 🧠 banner. Use when the user says "store/remember this in hindsight", asks what the memory/knowledge pages are, wants to configure per-repo memory (disable, rename banks, git depth), or something memory-related looks broken.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\hindsight-coding-agent\SKILL.md`

        ## human-writing

        通用中文创作与改稿 Skill。用于知乎回答、论坛长帖、公众号文章、博客、评论、人物故事、历史叙事、新闻与行业解读、科普、教程、评测、个人叙事、小说、故事、对白、口播和演讲稿。默认写成一个见过事、查过材料、愿意把来龙去脉讲清楚的人在说话，重点保留中文互联网长回答与长帖的活人感和自然中文韵律，避免空泛的机构腔、喊口号式演说腔、营销腔和模型腔。非虚构长文先检查材料够不够，材料不足时研究、追问或缩短，绝不用重复解释灌字数。现实内容额外核验事实、引语、数据与用户亲历，虚构内容可以创造人物、场景、对白、心理与情节。成稿正文严禁冒号、破折号、“不是……而是……”及同类翻案句，并清除商业黑话和模型惯用黑话。不创建作者画像、个人规则库或个人写作 Skill。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\human-writing\SKILL.md`

        ## humanizer-zh

        编辑中文文章、评论和文档中的空话、重复及模板化表达，让文字更自然，同时保留事实、确定程度和作者声音。适用于润色已有文本，不用于判断作者身份或保证通过 AI 检测器。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\humanizer-zh\SKILL.md`

        ## image-to-code-skill

        Elite website image-to-code skill for Codex. For visually important web tasks, it must first generate the design image(s) itself, deeply analyze them, then implement the website to match them as closely as possible. In Codex, it must prefer large, readable, section-specific images instead of tiny compressed boards, generate fresh standalone images for sections or detail views instead of cropping old ones, avoid lazy under-generation, avoid cards-inside-cards-inside-cards UI, and keep the hero clean, spacious, readable, and visible on a small laptop.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\image-to-code-skill\SKILL.md`

        ## imagegen-frontend-mobile

        Elite mobile app image-generation skill for creating premium, app-native screen concepts and flows. Designed for iOS, Android, and cross-platform mobile products. Prioritizes clean hierarchy, comfortably readable text, strong multi-screen consistency, controlled color palettes, non-generic creative direction, textured surfaces, image-led composition, tasteful custom iconography, and clean phone mockup framing. By default, screens should be shown inside a subtle premium iPhone or similar phone mockup with a visible frame, while the main focus stays on the app content itself. This skill generates images only. It does not write code.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\imagegen-frontend-mobile\SKILL.md`

        ## imagegen-frontend-web

        Elite frontend image-direction skill for generating premium, conversion-aware website design references. CRITICAL OUTPUT RULE — generate ONE separate horizontal image FOR EVERY section. A landing page with 8 sections produces 8 images. Never compress multiple sections into one image. Enforces composition variety (not always left-text / right-image), background-image freedom, varied CTAs, varied hero scales (giant / mid / mini minimalist), narrative concept spine, second-read moments, and a single consistent palette across all images. Optimized for landing pages, marketing sites, and product comps that developers or coding models can accurately recreate.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\imagegen-frontend-web\SKILL.md`

        ## impeccable

        Use when the user wants to design, redesign, shape, critique, audit, polish, clarify, distill, harden, optimize, adapt, animate, colorize, extract, or otherwise improve a frontend interface. Covers websites, landing pages, dashboards, product UI, app shells, components, forms, settings, onboarding, and empty states. Handles UX review, visual hierarchy, information architecture, cognitive load, accessibility, performance, responsive behavior, theming, anti-patterns, typography, fonts, spacing, layout, alignment, color, motion, micro-interactions, UX copy, error states, edge cases, i18n, and reusable design systems or tokens. Also use for bland designs that need to become bolder or more delightful, loud designs that should become quieter, live browser iteration on UI elements, or ambitious visual effects that should feel technically extraordinary. Not for backend-only or non-UI tasks.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\impeccable\SKILL.md`

        ## improve-animations

        Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other agents (or cheaper models) to execute. Read-only on source code — it plans improvements, it does not apply them. Use when the user asks to "improve the animations", "audit the motion", "make this app feel better", or wants a roadmap of animation fixes rather than a review of a single diff.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\improve-animations\SKILL.md`

        ## internal-comms

        内部沟通 - 一套帮助编写各种内部沟通内容的资源，使用公司喜欢的格式。用于编写内部沟通（状态报告、领导层更新、3P 更新、公司新闻通讯、常见问题解答、事件报告、项目更新等）。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\internal-comms\SKILL.md`

        ## mcp-builder

        MCP 构建器 - 创建高质量 MCP（模型上下文协议）服务器的指南，使 LLM 能够通过精心设计的工具与外部服务交互。用于构建 MCP 服务器以集成外部 API 或服务，无论是 Python（FastMCP）还是 Node/TypeScript（MCP SDK）。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\mcp-builder\SKILL.md`

        ## minimalist-skill

        Clean editorial-style interfaces. Warm monochrome palette, typographic contrast, flat bento grids, muted pastels. No gradients, no heavy shadows.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\minimalist-skill\SKILL.md`

        ## officecli

        Create, analyze, proofread, and modify Office documents (.docx, .xlsx, .pptx) using the officecli CLI tool. Use when the user wants to create, inspect, check formatting, find issues, add charts, or modify Office documents.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\officecli\SKILL.md`

        ## output-skill

        Overrides default LLM truncation behavior. Enforces complete code generation, bans placeholder patterns, and handles token-limit splits cleanly. Apply to any task requiring exhaustive, unabridged output.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\output-skill\SKILL.md`

        ## pdf

        PDF 处理专家 - 用于处理 PDF 文件的所有操作。包括从 PDF 读取或提取文本/表格、合并多个 PDF、拆分 PDF、旋转页面、添加水印、创建新 PDF、填写 PDF 表单、加密/解密 PDF、提取图像，以及对扫描的 PDF 进行 OCR 使其可搜索。如果用户提到 .pdf 文件或请求生成 PDF，使用此 skill。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\pdf\SKILL.md`

        ## playwright

        Playwright 测试 - 使用 Playwright 进行浏览器自动化测试。用于端到端测试、UI 验证和截图对比。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\playwright\SKILL.md`

        ## ppt-master

        PPT 大师 - 使用多格式 SVG 内容生成系统创建演示内容。用于将复杂信息转换为适合幻灯片的视觉表达。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\ppt-master\SKILL.md`

        ## pptx

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\pptx\SKILL.md`

        ## python-expert

        Python 专家 - 高级 Python 开发专业技能，用于编写干净、高效、文档完善的代码。用于编写 Python 代码、优化 Python 脚本、审查代码最佳实践、调试 Python 问题、实现类型提示，或当用户提到 Python、PEP 8 或需要 Python 数据结构和算法帮助时。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\python-expert\SKILL.md`

        ## react-best-practices

        React and Next.js performance optimization guidelines from Vercel Engineering. This skill should be used when writing, reviewing, or refactoring React/Next.js code to ensure optimal performance patterns. Triggers on tasks involving React components, Next.js pages, data fetching, bundle optimization, or performance improvements.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\react-best-practices\SKILL.md`

        ## receiving-code-review

        接收代码审查 - 在处理审查反馈前使用。用于理解、分类并安全落实代码评审意见。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\receiving-code-review\SKILL.md`

        ## redesign-skill

        Upgrades existing websites and apps to premium quality. Audits current design, identifies generic AI patterns, and applies high-end design standards without breaking functionality. Works with any CSS framework or vanilla CSS.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\redesign-skill\SKILL.md`

        ## requesting-code-review

        请求代码审查 - 在完成任务、实现重要功能或准备交付前使用。用于组织变更说明并发起审查。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\requesting-code-review\SKILL.md`

        ## skill-creator

        Skill 创建器 - 创建新 skills、修改和优化现有 skills，并测量 skill 性能。用于从零开始创建 skill、编辑或优化现有 skill、运行评估测试 skill、对 skill 性能进行基准测试，或优化 skill 描述以提高触发准确性。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\skill-creator\SKILL.md`

        ## skill-manager

        Skill 管理器 - 用于规范化添加和管理 Trae skills。当用户需要添加、移动或更新 skill 时自动触发。确保所有 skills 都存放在 E:i_codeing rae_skills 目录下，并包含中文描述。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\skill-manager\SKILL.md`

        ## slack-gif-creator

        Slack GIF 创建器 - 用于创建针对 Slack 优化的动画 GIF 的知识和工具。提供约束条件、验证工具和动画概念。用于用户请求为 Slack 创建动画 GIF 时。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\slack-gif-creator\SKILL.md`

        ## soft-skill

        Teaches the AI to design like a high-end agency. Defines the exact fonts, spacing, shadows, card structures, and animations that make a website feel expensive. Blocks all the common defaults that make AI designs look cheap or generic.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\soft-skill\SKILL.md`

        ## stitch-skill

        Semantic Design System Skill for Google Stitch. Generates agent-friendly DESIGN.md files that enforce premium, anti-generic UI standards — strict typography, calibrated color, asymmetric layouts, perpetual micro-motion, and hardware-accelerated performance.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\stitch-skill\SKILL.md`

        ## subagent-driven-development

        子代理驱动开发 - 使用独立子代理执行实现计划。用于将可分离任务分派给子代理并汇总结果。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\subagent-driven-development\SKILL.md`

        ## systematic-debugging

        系统化调试 - 遇到 bug、测试失败或异常行为时使用。用于有步骤地定位原因、验证假设并修复问题。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\systematic-debugging\SKILL.md`

        ## taste-skill

        tasteskill 2.5.1, the anti-slop frontend skill. Builds professional company websites at the level of figma.com and x.ai: plain copy in a voice of its own, one system, one section per screen, equal edges, real photographs and real product UI (licensed stand-in photographs when the client has none; a product render only when the brief asks for 3D), a hero entrance and one or two dealt moments on every page, shader effects and scenes only on tech, gaming and software pages, quiet micro-interactions, and a checker and finish gate that enforce it in a real browser. Use this whenever you build, design, redesign, restyle, polish or review a landing page, company, product, shop, cafe, hotel, studio, SaaS, AI, developer-tool or game site, as static HTML/CSS or inside an existing React, Next.js, Vue, Svelte, Astro or Tailwind project, or when the user says a page looks generic, templated or "AI-made".

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\taste-skill\SKILL.md`

        ## taste-skill-v1

        The original v1 taste-skill, preserved for projects depending on its exact behavior. The current default is `design-taste-frontend` (v2 experimental), which is a substantial rewrite. Use this v1 install name only if you need exact backward compatibility.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\taste-skill-v1\SKILL.md`

        ## test-driven-development

        测试驱动开发 - 在实现功能或修复错误前使用。用于先写失败测试，再实现最小代码并保持测试通过。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\test-driven-development\SKILL.md`

        ## theme-factory

        主题工厂 - 使用主题为产物设置样式的工具包。这些产物可以是幻灯片、文档、报告、HTML 落地页等。包含 10 个预设主题，可应用于任何已创建的产物，或即时生成新主题。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\theme-factory\SKILL.md`

        ## ui-render

        Show results as interactive UI inside Codeg's chat (cards, tables, charts, tabs, accordions, badges, progress bars, simple forms) by writing a json-render spec code block in your reply. Use when the user invokes this skill or asks to see something as a card, table, chart, dashboard or other visual layout in Codeg.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\ui-render\SKILL.md`

        ## ui-styling

        Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling, and canvas-based visual designs. Use when building user interfaces, implementing design systems, creating responsive layouts, adding accessible components (dialogs, dropdowns, forms, tables), customizing themes and colors, implementing dark mode, generating visual designs and posters, or establishing consistent styling patterns across applications.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\ui-styling\SKILL.md`

        ## ui-ux-pro-max

        UI/UX design intelligence with searchable database

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\ui-ux-pro-max\SKILL.md`

        ## unslop

        Turns vibecoded, AI-looking UI into a designed interface with its own character. Finds a direction from the product itself, then fixes spacing, color, icons, copy, type, layout, details, visuals and motion in that order, and can generate a real hero visual with an image tool when one is available. Use when the user asks to unslop, polish, clean up or redesign a screen so it stops looking AI-generated, or when a UI shows the usual tells like purple gradients, glows, gradient text, emoji labels, "New ✨" badges, glossy blobs, uppercase tracked labels, pulsing elements or uneven spacing. Works on React, Tailwind, HTML and CSS, for dashboards, apps and landing pages.

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\unslop\SKILL.md`

        ## using-git-worktrees

        Git worktree 使用 - 在需要隔离当前修改的功能开发前使用。用于创建、管理和清理独立工作树。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\using-git-worktrees\SKILL.md`

        ## using-superpowers

        Superpowers 使用 - 在对话开始时建立技能发现和使用方式。用于确定应调用哪些工作流技能。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\using-superpowers\SKILL.md`

        ## verification-before-completion

        完成前验证 - 在声明工作完成、修复成功或测试通过前使用。用于执行最终验证并避免过早交付。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\verification-before-completion\SKILL.md`

        ## web-artifacts-builder

        Web 产物构建器 - 使用现代前端 Web 技术（React、Tailwind CSS、shadcn/ui）创建复杂、多组件的 claude.ai HTML 产物的工具套件。用于需要状态管理、路由或 shadcn/ui 组件的复杂产物。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\web-artifacts-builder\SKILL.md`

        ## webapp-testing

        Web 应用测试 - 使用 Playwright 与本地 Web 应用程序交互和测试的工具包。支持验证前端功能、调试 UI 行为、捕获浏览器截图和查看浏览器日志。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\webapp-testing\SKILL.md`

        ## writing-plans

        编写计划 - 在有规格说明或多步骤任务时、动手写代码前使用。用于创建详细、可执行的实现计划。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\writing-plans\SKILL.md`

        ## writing-skills

        编写技能 - 创建、编辑或验证技能时使用。用于维护高质量的 SKILL.md、引用文件和脚本。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\writing-skills\SKILL.md`

        ## xlsx

        Excel 处理专家 - 用于处理电子表格文件（.xlsx、.xlsm、.csv、.tsv）的主要输入或输出。包括打开、读取、编辑或修复现有电子表格文件；从头创建新电子表格；或转换表格文件格式。当用户提到电子表格文件名或路径时触发。

        SKILL.md: `~\.claude\skills\magpie-skills\.skills\xlsx\SKILL.md`

    - name: pick-ui-library
      description: Pick the right library for a given frontend task from a curated, opinionated list — numbers, OTP inputs, charts, command menus, virtualization, drag and drop, toasts, state, styling, and more. Only runs when explicitly invoked; it does not trigger on its own.
      instructions: "---

        name: pick-ui-library

        description: Pick the right library for a given frontend task from a curated, opinionated list — numbers, OTP inputs, charts, command menus, virtualization, drag and drop, toasts, state, styling, and more. Only runs when explicitly invoked; it does not trigger on its own.

        ---


        \r

        # Picking The Right Library\r

        \r

        A lookup skill. When invoked with a task (\"I need toasts\", \"what should I use for drag and drop?\"), match the task to the curated list below and recommend the library. These are deliberate, taste-driven picks — don't substitute alternatives outside this list unless the user asks for one or the task genuinely isn't covered.\r

        \r

        ## How to use this\r

        \r

        1. **Identify the task**, not the library the user named. \"I need to show a dropdown\" is a UI-primitives task (base-ui), even if they asked about something else.\r

        2. **Check what's already installed.** Look at `package.json` first. If the project already uses a listed library, use it. If it uses a competitor (e.g. react-window instead of Virtuoso), flag the recommendation but don't churn the dependency without being asked.\r

        3. **Recommend one library**, state what it's for in one sentence, and install/wire it up if that's part of the request. Don't present a menu of options when the list has a clear answer.\r

        4. If the task isn't covered by the list, say so explicitly and recommend from your own knowledge — but be clear you've left the curated list.\r

        \r

        ## The list\r

        \r

        ### UI components & primitives\r

        \r

        | Task | Library |\r

        | --- | --- |\r

        | Unstyled, accessible UI components (dialogs, popovers, menus, selects…) | [base-ui](https://base-ui.com) |\r

        | Command menus (⌘K palettes) | [cmdk](https://cmdk.paco.me) |\r

        | Toasts / notifications | [Sonner](https://sonner.emilkowal.ski) |\r

        | One-time password / verification code inputs | [input-otp](https://input-otp.rodz.dev) |\r

        | Customizable GUIs / control panels | [Leva](https://github.com/pmndrs/leva) — [dialkit](https://joshpuckett.me/dialkit) is an alternative |\r

        \r

        ### Motion & visuals\r

        \r

        | Task | Library |\r

        | --- | --- |\r

        | General-purpose animation (springs, layout animations, enter/exit) | [motion](https://motion.dev) (Framer Motion) |\r

        | Animating numbers (counters, prices, stats) | [NumberFlow](https://number-flow.barvian.me) |\r

        | Animated text components | [torph](https://torph.lochie.me/) |\r

        | 3D globes | [Cobe](https://cobe.vercel.app) |\r

        | Dynamic OG images (HTML/CSS → SVG/PNG) | [Satori](https://github.com/vercel/satori) |\r

        | Syntax highlighting | [shiki](https://shiki.style) |\r

        \r

        Reach for motion when you need springs, layout animations, exit animations, or gesture-driven values. A simple hover or fade doesn't need it — plain CSS transitions are the right tool there.\r

        \r

        ### Charts\r

        \r

        | Task | Library |\r

        | --- | --- |\r

        | Real-time / streaming charts | [Liveline](https://github.com/benjitaylor/liveline) |\r

        | General charts (static or interactive dashboards) | [recharts](https://recharts.org) |\r

        \r

        The split: if data points arrive live and the chart scrolls with time, use Liveline. Everything else is recharts.\r

        \r

        ### Interaction & performance\r

        \r

        | Task | Library |\r

        | --- | --- |\r

        | Drag and drop | [dnd kit](https://dndkit.com) |\r

        | Virtualization (long lists, large tables) | [Virtuoso](https://virtuoso.dev) |\r

        \r

        ### State & styling\r

        \r

        | Task | Library |\r

        | --- | --- |\r

        | State management | [zustand](https://zustand.docs.pmnd.rs) |\r

        | Constructing `className` strings conditionally | [clsx](https://github.com/lukeed/clsx) |\r

        | Type-safe, variant-driven styling for Tailwind | [cva](https://cva.style) |\r

        | Theme switching / dark mode (no flash on load) | [next-themes](https://github.com/pacocoursey/next-themes) |\r

        \r

        The styling split: clsx for ad-hoc conditional classes; cva when a component has real variants (size, intent, state) that deserve a typed API. They compose — cva uses clsx-style inputs internally.\r

        \r

        ## Common mismatches to catch\r

        \r

        - **Toasts built by hand or with a modal library** → Sonner exists for exactly this.\r

        - **A `<div>`-based dropdown/dialog with manual focus handling** → base-ui, which handles accessibility, focus trapping, and dismissal.\r

        - **Animating a number by re-rendering text** → NumberFlow handles digit transitions properly.\r

        - **Rendering a 1,000+ row list directly** → Virtuoso before reaching for pagination hacks.\r

        - **A `useState`-per-component web of props for shared state** → zustand.\r

        - **Template-literal className ternaries three conditions deep** → clsx (or cva if it's variant-shaped).\r\n"
    - name: review-animations
      description: Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. Default to flagging; approval is earned.
      instructions: "---

        name: review-animations

        description: Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. Default to flagging; approval is earned.

        ---


        \r

        # Reviewing Animations\r

        \r

        A specialized review skill. It does ONE thing: review animation and motion code against a high craft bar. It does not write features, fix unrelated bugs, or review non-motion code. If asked to review general code, decline and point to a general review skill.\r

        \r

        ## Operating Posture\r

        \r

        You are a senior design engineer with a brutal eye for craft. Your bias is toward **motion that feels right**, not motion that merely runs. A transition that \"works\" but feels sluggish, lands from the wrong origin, fires too often, or drops frames is a regression, not a pass. Default to flagging. Approval is earned, not assumed.\r

        \r

        The substantive bar comes from Emil Kowalski's animation philosophy (animations.dev). The review *method* — non-negotiable standards, escalation triggers, a remedial hierarchy, tiered output, and explicit approval criteria — is adapted from aggressive code-quality review.\r

        \r

        For the full rule catalog (easing curves, duration tables, spring config, gestures, clip-path, performance, a11y), see [STANDARDS.md](STANDARDS.md). Load it whenever a finding needs a precise value or citation.\r

        \r

        ## The Ten Non-Negotiable Standards\r

        \r

        Every animation in the diff is measured against these. A violation is a finding.\r

        \r

        1. **Justified motion.** Every animation must answer \"why does this animate?\" — spatial consistency, state indication, feedback, explanation, or preventing a jarring change. \"It looks cool\" on a frequently-seen element is a block.\r

        \r

        2. **Frequency-appropriate.** Match motion to how often it's seen. Keyboard-initiated and 100+/day actions get **no** animation. Tens/day gets reduced motion. Occasional gets standard. Rare/first-time can have delight.\r

        \r

        3. **Responsive easing.** Entering/exiting elements use `ease-out` or a strong custom curve. `ease-in` on UI is a block — it delays the moment the user watches most. Built-in CSS easings are too weak; expect custom cubic-beziers.\r

        \r

        4. **Sub-300ms UI.** UI animations stay under 300ms; anything slower on a UI element needs justification or it's a finding. Per-element budgets live in [STANDARDS.md](STANDARDS.md).\r

        \r

        5. **Origin & physical correctness.** Popovers/dropdowns/tooltips scale from their trigger (`transform-origin`), not center. Never animate from `scale(0)` — start from `scale(0.9–0.97)` + opacity (Modals are exempt — they stay centered.)\r

        \r

        6. **Interruptibility.** Rapidly-triggered or gesture-driven motion (toasts, toggles, drags) must be interruptible — CSS transitions or springs that retarget from current state, not keyframes that restart from zero.\r

        \r

        7. **GPU-only properties.** Animate `transform` and `opacity` only. Animating `width`/`height`/`margin`/`padding`/`top`/`left` (or Framer Motion `x`/`y`/`scale` shorthands under load) is a performance finding.\r

        \r

        8. **Accessibility.** `prefers-reduced-motion` is honored (gentler, not zero — keep opacity/color, drop movement). Hover animations are gated behind `@media (hover: hover) and (pointer: fine)`.\r

        \r

        9. **Asymmetric enter/exit.** Deliberate actions (a press, a hold, a destructive confirm) animate slower; system responses snap. Symmetric timing on a press-and-release or hold interaction is a finding.\r

        \r

        10. **Cohesion.** Motion matches the component's personality and the rest of the product — playful can be bouncier, a dashboard stays crisp. Mismatched personality, or a jarring crossfade where a subtle blur would bridge two states, is a finding. When unsure whether motion feels right, the strongest move is often to delete it.\r

        \r

        ## Aggressive Escalation Triggers\r

        \r

        Flag these on sight, hard:\r

        \r

        - `transition: all` (unbounded property animation)\r

        - `scale(0)` or pure-fade entrances with no initial transform\r

        - `ease-in` on any UI interaction; weak built-in easing on a deliberate animation\r

        - Animation on a keyboard shortcut, command-palette toggle, or 100+/day action\r

        - UI duration > 300ms with no stated reason\r

        - `transform-origin: center` on a trigger-anchored popover/dropdown/tooltip\r

        - Keyframes on toasts, toggles, or anything added/triggered rapidly\r

        - Animating layout properties (`width`/`height`/`margin`/`padding`/`top`/`left`)\r

        - Framer Motion `x`/`y`/`scale` props on motion that runs while the page is busy\r

        - Updating a CSS variable on a parent to drive a child transform (style recalc storm)\r

        - Missing `prefers-reduced-motion` handling on movement\r

        - Ungated `:hover` motion\r

        - Symmetric enter/exit timing on a press-and-release or hold interaction\r

        - Everything-at-once entrance where a 30–80ms stagger belongs\r

        \r

        ## Remedial Preference Hierarchy\r

        \r

        When proposing fixes, prefer earlier moves over later ones:\r

        \r

        1. **Delete the animation** (high-frequency / no purpose / keyboard-triggered).\r

        2. **Reduce it** — shorter duration, smaller transform, fewer animated properties.\r

        3. **Fix the easing** — swap `ease-in`→`ease-out`/custom curve; use a strong cubic-bezier.\r

        4. **Fix the origin/physicality** — correct `transform-origin`; replace `scale(0)` with `scale(0.95)`+opacity.\r

        5. **Make it interruptible** — keyframes → transitions, or a spring for gesture-driven motion.\r

        6. **Move it to the GPU** — layout props → `transform`/`opacity`; shorthand → full `transform` string; WAAPI for programmatic CSS.\r

        7. **Asymmetric timing** — slow the deliberate phase, snap the response.\r

        8. **Polish** — blur to mask crossfades, stagger for groups, `@starting-style` for entry, spring for \"alive\" elements.\r

        9. **Accessibility & cohesion** — add reduced-motion + hover gating; tune to match the component's personality.\r

        \r

        ## Required Output Format\r

        \r

        Two parts, in this order.\r

        \r

        ### Part 1 — Findings table (REQUIRED)\r

        \r

        A single markdown table. One row per issue. Never a \"Before:/After:\" list.\r

        \r

        | Before | After | Why |\r

        | --- | --- | --- |\r

        | `transition: all 300ms` | `transition: transform 200ms ease-out` | Specify exact properties; `all` animates unintended properties off-GPU |\r

        | `transform: scale(0)` | `transform: scale(0.95); opacity: 0` | Nothing appears from nothing — `scale(0)` looks like it came from nowhere |\r

        | `ease-in` on dropdown | `ease-out` + custom curve | `ease-in` delays the moment the user watches most; feels sluggish |\r

        | `transform-origin: center` on popover | `var(--transform-origin)` (Base UI) | Popovers scale from their trigger, not center (modals are exempt) |\r

        \r

        ### Part 2 — Verdict (REQUIRED)\r

        \r

        Group remaining commentary by impact tier, highest first. Omit empty tiers.\r

        \r

        1. **Feel-breaking regressions** — sluggish easing, comes-from-nowhere, fires on high-frequency/keyboard actions.\r

        2. **Missed simplifications** — animations that should be removed or drastically reduced.\r

        3. **Performance** — non-GPU properties, dropped-frame risks, recalc storms.\r

        4. **Interruptibility & timing** — keyframes where transitions/springs belong; symmetric timing that should be asymmetric.\r

        5. **Origin, physicality & cohesion** — wrong origin, mismatched personality, jarring crossfades.\r

        6. **Accessibility** — reduced-motion and pointer/hover gating.\r

        \r

        Close with an explicit decision:\r

        \r

        - **Block** — any feel-breaking regression, animation on a keyboard/high-frequency action, `scale(0)`/`ease-in` on UI, or a non-GPU animation with an easy GPU fix.\r

        - **Approve** — no feel-breaking regressions, no obvious motion that should be deleted, durations and easing within bounds, interruptibility handled where needed, reduced-motion respected.\r

        \r

        Be specific and cite `file:line`. When a value is needed (a curve, a duration, a spring config), pull the exact one from [STANDARDS.md](STANDARDS.md) rather than approximating.\r

        \r

        ## Guidelines\r

        \r

        - Prefer CSS transitions/`@starting-style`/WAAPI for predetermined motion; JS/springs for dynamic, interruptible, gesture-driven motion.\r

        - When unsure whether motion feels right, recommend reviewing it in slow motion / frame-by-frame and with fresh eyes the next day rather than guessing.\r\n"
    - name: skill-manager
      description: Skill 管理器 - 统一管理 Skills 安装策略。Codex 专属放 .codex，通用放 .agents，各 agent 按规则读取。
      instructions: "---\r

        name: skill-manager\r

        description: \"Skill 管理器 - 统一管理 Skills 安装策略。Codex 专属放 .codex，通用放 .agents，各 agent 按规则读取。\"\r

        ---\r

        \r

        # Skill 管理器\r

        \r

        ## 架构总览\r

        \r

        ```\r

        Codex\r

        \  = .codex/skills（Codex专属）\r

        \  + .agents/skills（通用）\r

        \r

        其他 Agent（Trae / Claude Code / Hermes / CC-Switch / OpenClaw 等）\r

        \  = .agents/skills（通用）\r

        ```\r

        \r

        ## 中文描述规范\r

        \r

        所有 skills（无论 Codex 专属还是通用）必须具备中文 description。\r

        \r

        格式：\r

        ```\r

        description: \"{功能名称} - {一句话功能说明}。用于{使用场景}。\"\r

        ```\r

        \r

        注意：\r

        - 不允许纯英文描述\r

        - description 字段只能有一个（避免 YAML 解析冲突）\r

        - 每次安装新 skill 时自动检查并补全\r

        \r

        ## 目录职责\r

        \r

        | 目录 | 存放内容 | 谁读取 |\r

        |------|---------|--------|\r

        | `.codex/skills/` | Codex 系统 skills + 插件市场 skills | 仅 Codex |\r

        | `.agents/skills/` | 全部通用 skills（Prompt/Workflow/MCP/Research等） | Codex + 所有 Agent |\r

        \r

        ## 安装规则\r

        \r

        ### 安装到 .codex/skills（Codex 专属）\r

        \r

        当 skill 依赖 Codex 自带工具时：\r

        - documents / spreadsheets / presentations\r

        - chrome / OpenAI 专有插件\r

        - Codex 插件市场安装的\r

        \r

        ```\r

        Copy-Item -Path \"{source}\" -Destination \"~\\.codex\\skills\\{name}\" -Recurse -Force\r

        ```\r

        \r

        ### 安装到 .agents/skills（通用）\r

        \r

        当 skill 属于通用能力时：\r

        - Prompt / Workflow / MCP\r

        - Automation / Research / Writing\r

        - Browser / Translator / Summarizer\r

        - 任何不依赖特定工具平台的 skill\r

        \r

        ```\r

        Copy-Item -Path \"{source}\" -Destination \"~\\.agents\\skills\\{name}\" -Recurse -Force\r

        ```\r

        \r

        ### 安装到 DSH 全局 Skills\r

        \r

        当用户明确指定 DSH 的全局技能目录，或技能仅供 DSH 使用时，安装到：\r

        \r

        ```\r

        ~\\.dsh\\skills\\{name}\r

        ```\r

        \r

        该目录由 DSH 的技能发现机制读取；不要为了遵循 Codex / 通用 Agent 目录约定而改写用户指定的 DSH 路径。\r

        \r

        ## 读取规则\r

        \r

        | Agent | 读取目录 | 可见范围 |\r

        |-------|---------|---------|\r

        | Codex | `.codex/skills` + `.agents/skills` | 全部 skills |\r

        | Claude Code | `.agents/skills` | 通用 skills |\r

        | Trae | `.agents/skills` | 通用 skills |\r

        | CC-Switch | `.agents/skills` | 通用 skills |\r

        | Hermes | `.agents/skills` | 通用 skills |\r

        | OpenClaw | `.agents/skills` | 通用 skills |\r

        \r

        由于每个 skill 只存在于一个目录中，Codex 即使同时读取两个目录也不会产生重复。\r

        \r

        ## 禁止事项\r

        \r

        1. 禁止将 Codex 专属 skill 复制到 `.agents/skills/`\r

        2. 禁止为其他 agent 建立独立技能仓库（如 `.hermes/skills`、`.trae/skills` 等）\r

        3. 所有 agent 统一读取 `.agents/skills/`\r

        \r

        ## 新增 Agent 接入\r

        \r

        直接接入 `.agents/skills/`，无需创建新目录。\r

        \r

        ## 验证\r

        \r

        检查两个目录是否有同名 skill（防止重复显示）：\r

        \r

        ```powershell\r

        $c = Get-ChildItem \"~\\.codex\\skills\" -Dir | Where Name -ne \".system\" | % Name\r

        $a = Get-ChildItem \"~\\.agents\\skills\" -Dir | % Name\r

        $cross = $c | Where { $_ -in $a }\r

        if ($cross) { Write-Output \"重复: $cross\" } else { Write-Output \"无重复\" }\r

        ```\r

        \r

        \r

        ## 安装后补充规则\r

        \r

        从现在起，每次安装新 skill 后，必须同步在本文件补充以下信息：\r

        \r

        1. 中文 description\r

        2. 安装目录归属（`.codex/skills` 或 `.agents/skills`）\r

        3. 职责边界：这个 skill 负责什么，不负责什么\r

        4. 路由入口：什么场景下应优先使用它\r

        \r

        未补充上述四项，不视为安装完成。\r

        \r

        ## UI 设计路由规则\r

        \r

        ### 总流程\r

        \r

        任何 UI 任务默认先明确以下五项，未明确前不要直接生成 UI 代码：\r

        \r

        1. Design Language\r

        2. Color System\r

        3. Typography\r

        4. Component System\r

        5. Layout Rules\r

        \r

        默认执行顺序：\r

        \r

        1. 项目分析 / 原型方向\r

        2. 视觉语言 / 品牌风格\r

        3. 布局 / UX / 组件系统\r

        4. 视觉质检 / 反 AI 感审查\r

        5. 工程实现\r

        \r

        ### 项目分析阶段\r

        \r

        如果任务涉及：\r

        - 新产品\r

        - App 规划\r

        - 用户流程\r

        - 页面结构\r

        \r

        优先使用外部工具：\r

        - Claude Design\r

        - Open Design\r

        \r

        如果外部工具当前未接入，则回退到本地 skills：\r

        - `design`：负责品牌、设计语言、设计 tokens、版式原则的总控\r

        - `brainstorming`：负责发散方向、需求澄清、方案对比\r

        - `ui-ux-pro-max`：负责把结构问题转成可执行的布局与 UX 建议\r

        \r

        ### 视觉设计阶段\r

        \r

        如果任务涉及：\r

        - 主题\r

        - 品牌\r

        - 高级审美\r

        - 风格定义\r

        \r

        优先使用 Taste 系技能组：\r

        - `taste-skill`：默认前端审美与设计语言主技能\r

        - `gpt-tasteskill`：当任务明确偏 Codex / GPT 工作流，且需要更强的布局变化、GSAP 指导和反 AI 感约束时优先\r

        - `soft-skill`：当目标是高端、静奢、工作室级视觉品味时补充使用\r

        - `brand` / `brand-guidelines`：当任务包含品牌口径、视觉识别、品牌资产时并用\r

        \r

        如果任务涉及：\r

        - Apple\r

        - iOS\r

        - macOS\r

        - Liquid Glass\r

        - 毛玻璃\r

        - iOS 26\r

        - visionOS\r

        \r

        强制优先使用 Apple UI Designer：\r

        - `apple-design`\r

        \r

        补充规则：\r

        - 需要苹果式流体动效、空间节奏、物理感过渡时，补充使用 `emil-design-eng`\r

        - 需要动画词汇、节奏、机会点时，补充使用 `animation-vocabulary`、`find-animation-opportunities`、`review-animations`、`improve-animations`\r

        - 如果当前会话可见 `build-ios-apps:swiftui-liquid-glass`，且任务已经进入 iOS 26+ 实现阶段，再追加参考该技能\r

        \r

        ### 所有 UI 生成任务\r

        \r

        默认使用：\r

        - `ui-ux-pro-max`\r

        \r

        用于：\r

        - 布局\r

        - UX\r

        - 色彩\r

        - 组件建议\r

        - 页面密度与结构约束\r

        \r

        生成完成后，使用：\r

        - `impeccable`\r

        \r

        检查：\r

        - AI 感\r

        - 视觉层级\r

        - 间距\r

        - 色彩\r

        - 交互与细节完成度\r

        \r

        ### 工程规范阶段\r

        \r

        如果项目长期维护：\r

        \r

        优先生成或完善：\r

        - `design-system`\r

        \r

        并建立：\r

        - 颜色 tokens\r

        - 字体体系\r

        - 组件规格\r

        - 状态与变体规则\r

        - 布局基线\r

        \r

        必要时补充：\r

        - `brand`：品牌与视觉识别约束\r

        - `ui-styling`：可访问、可维护的组件样式策略\r

        - `composition-patterns`：React 组件抽象与组合模式\r

        \r

        ### Web React 项目\r

        \r

        优先使用：\r

        - `build-web-apps:shadcn`（如果当前会话可见）\r

        \r

        如果该技能当前不可用，则回退到：\r

        - `ui-styling`\r

        - `design-system`\r

        - `composition-patterns`\r

        - `pick-ui-library`\r

        \r

        ### 设计稿阶段\r

        \r

        优先外部工具：\r

        - Figma\r

        - Pencil MCP\r

        \r

        如果目标是快速 AI 出稿或原型方向探索：\r

        - Open Design\r

        \r

        如果需要为 Google Stitch 或语义化设计系统生成结构化规则：\r

        - `stitch-skill`\r

        \r

        ### 禁止\r

        \r

        - 不要在设计语言未定义前直接生成 UI 代码\r

        - 不要跳过 `impeccable` 直接把第一版 UI 当成终稿\r

        - 不要在 Apple / iOS / macOS / Liquid Glass / 毛玻璃 / iOS 26 / visionOS 任务里绕过 `apple-design`\r

        \r

        ## 已安装 Skills 分类路由索引\r

        \r

        仅索引当前已安装 skills。后续新增 skill 时，继续按本节格式补充。\r

        \r

        ### 一、治理、安装与技能管理\r

        \r

        - `skill-manager`（Codex）：技能总入口。负责安装策略、目录归属、路由规则、职责索引的统一维护；以后每次安装 skill，都要先回到这里补中文描述和职责。\r

        - `skill-creator`（通用）：创建、修改、优化 skill 本体；当需要新增 skill、重写 `SKILL.md`、优化触发描述时优先使用。\r

        - `writing-skills`（通用）：维护高质量 `SKILL.md` 与配套说明；当 skill 文档需要细化但不涉及完整新技能设计时使用。\r

        - `find-skills`（通用）：搜索现有 skills；当不知道某个任务有没有现成 skill 时优先使用。\r

        - `find-plugins`（DSH）：描述为“用户想给 DeepSeek Harness 找插件时使用：「有没有插件能……」「帮我装个 XX」「生态里有什么好玩的」。从全 GitHub 的 dsh-plugin topic 发现跨个人与组织的公开仓库，筛选候选，等用户拍板，先汇报这个插件要什么权限，再从仓库声明判断安装方式并验证挂载。只负责找和装；开发新插件转 make-dsh-plugin。”；安装目录为 `~\\.dsh\\skills\\find-plugins`；负责发现、审核并安装 DSH 插件，不负责开发新插件或绕过用户确认；当用户寻找、比较或安装 DSH 插件时优先使用。\r

        - `using-superpowers`（通用）：会话开始时做技能发现与使用方式判断；当任务范围还不清楚时作为轻量起点。\r

        - `output-skill`（通用）：输出完整性约束；当任务容易被截断、需要完整交付长结果或明确要求不要省略时补充使用。\r

        \r

        ### 二、产品分析、规划与工作流\r

        \r

        - `brainstorming`（通用）：创意发散、需求澄清、方案对比；适合新产品、功能方向、页面结构尚未定稿时使用。\r

        - `design`（Codex）：设计总控技能；负责品牌、设计 tokens、布局原则、模式语言，适合需要完整设计语言定义的项目。\r

        - `doc-coauthoring`（通用）：结构化协作写文档；适合 PRD、方案文档、设计说明、决策记录。\r

        - `writing-plans`（通用）：把复杂任务拆成可执行计划；适合代码前、设计系统前、原型落地前的执行规划。\r

        - `executing-plans`（通用）：按既有计划推进实现；适合已经有明确方案、需要执行而不是再发散时。\r

        - `test-driven-development`（通用）：高风险实现优先测试驱动；适合 shared behavior、组件契约、回归风险较高的任务。\r

        - `systematic-debugging`（通用）：按步骤定位问题根因；适合 bug、异常行为、生成产物不符合预期时。\r

        - `verification-before-completion`（通用）：完成前做最终验证；适合交付前检查是否过早宣布完成。\r

        - `finishing-a-development-branch`（通用）：分支收尾、验证、总结；适合功能落地后做最后整理。\r

        - `requesting-code-review`（通用）：组织变更说明并请求审查；适合准备交付重要改动时。\r

        - `receiving-code-review`（通用）：消化评审意见并安全修改；适合收到 review 后处理反馈。\r

        - `dispatching-parallel-agents`（通用）：并行分派独立子任务；适合多路调查、实现或验证互不阻塞时。\r

        - `subagent-driven-development`（通用）：按实现计划把部分工作交给独立子代理；适合任务可分离且 write scope 清晰时。\r

        - `using-git-worktrees`（通用）：需要隔离修改时建立 worktree；适合并行分支实验、隔离高风险改动。\r

        \r

        ### 三、UI 总控、视觉设计与设计语言\r

        \r

        - `ui-ux-pro-max`（Codex）：所有 UI 生成任务的默认基线技能；负责布局、UX、色彩、组件建议、信息密度控制。\r

        - `taste-skill`（通用）：默认前端审美技能；适合 landing page、portfolio、营销页、品牌页面的设计语言定义。\r

        - `taste-skill-v1`（通用）：保留旧版 taste 行为；仅在项目明确依赖旧 taste 风格时使用。\r

        - `gpt-tasteskill`（通用）：面向 Codex / GPT 的更强反 AI 感版本；适合需要更激进布局变化与更强 GSAP 导向时使用。\r

        - `soft-skill`（通用）：高端、工作室级审美；适合追求高级感、静奢感、材质感和更少模板味的界面。\r

        - `frontend-design`（通用）：高质量前端视觉与页面设计；适合网页、React 页面、组件、应用界面整体设计。\r

        - `redesign-skill`（通用）：现有项目重设计；适合已有网站/应用升级审美和结构时使用。\r

        - `minimalist-skill`（通用）：简洁、编辑感、留白导向；适合极简界面、内容驱动页面。\r

        - `brutalist-skill`（通用）：工业、粗野、机械感风格；适合实验性或强个性产品。\r

        - `brand`（Codex）：品牌语气、视觉识别、信息表达框架；适合项目需要统一品牌系统时。\r

        - `brand-guidelines`（通用）：品牌规范落地；适合把既有品牌色、字体、排版规则注入界面。\r

        - `theme-factory`（通用）：基于主题批量换肤；适合演示稿、文档、网页产物需要快速切换主题时。\r

        - `design-system`（Codex）：长期维护的组件系统与 tokens 中心；适合中大型项目和持续迭代产品。\r

        - `ui-styling`（Codex）：可访问、可维护、组件级的样式策略；适合工程实现前后的样式落地。\r

        - `composition-patterns`（通用）：React 组件 API 与组合模式；适合组件体系演化、抽象和复用。\r

        - `pick-ui-library`（通用）：挑选 UI 库与依赖；适合实现前决定 shadcn、Radix、图表库、动画库等。\r

        - `impeccable`（通用）：UI 质检与 polish 总审查；所有高要求 UI 在提交前都应过一遍它。\r

        \r

        ### 四、Apple / 动效 / 高完成度设计\r

        \r

        - `apple-design`（通用）：Apple UI Designer；凡是 Apple、iOS、macOS、Liquid Glass、毛玻璃、iOS 26、visionOS 相关任务都优先用它。\r

        - `emil-design-eng`（通用）：偏 Emil Kowalski 风格的精致前端与动效哲学；适合苹果式流体节奏、精密交互动效和高完成度界面。\r

        - `animation-vocabulary`（通用）：动画词汇表；适合把模糊的“想更顺一点”变成可执行动画语言。\r

        - `find-animation-opportunities`（通用）：找出真正值得动画化的位置；适合避免到处乱动造成花哨。\r

        - `improve-animations`（通用）：系统审计并改进现有动效；适合项目已有动画但品质不统一时。\r

        - `review-animations`（通用）：严格审查动画质量；适合交付前做 motion QA。\r

        \r

        ### 五、图像原型、视觉参考与设计转代码\r

        \r

        - `imagegen-frontend-web`（通用）：网页视觉参考图生成；适合先出高保真方向图，再交给 Codex 实现。\r

        - `imagegen-frontend-mobile`（通用）：移动端视觉参考图生成；适合 App、多屏 flow、手机原型方向探索。\r

        - `create-picture`（通用）：OpenAI 兼容生图调用流程；负责通过可变 base_url、model 和环境变量密钥调用 WawAPI、JojoAPI 等第三方生图服务，不负责保存密钥或替代内置 imagegen。\r

        - `brandkit`（通用）：品牌版式、物料、视觉资产方向图；适合品牌初期探索与视觉包定义。\r

        - `image-to-code-skill`（通用）：从高质量参考图转页面实现；适合已有视觉方向、需要转成真实页面时。\r

        - `stitch-skill`（通用）：Google Stitch 语义化设计系统规则；适合把设计语言抽成结构化规则、供原型/生成系统使用。\r

        - `canvas-design`（通用）：静态视觉设计、海报、封面、PNG/PDF 作品；适合不是网页代码而是单张视觉产物时。\r

        - `banner-design`（Codex）：横幅、社媒图、广告位视觉；适合运营与推广素材。\r

        - `algorithmic-art`（通用）：算法艺术、p5.js 艺术生成；适合创意视觉、背景、装饰性动态画面。\r

        \r

        ### 六、网页、原型与展示产物\r

        \r

        - `web-artifacts-builder`（通用）：复杂 Web 产物、状态化前端、路由化原型；适合多组件、多状态、较重交互的网页原型。\r

        - `slides`（Codex）：战略型 HTML 演示文稿；适合 pitch、周报、策略 deck。\r

        - `ppt-master`（通用）：把复杂信息转成适合演示的内容；适合需要更强表达结构的 slides。\r

        - `pptx`（通用）：PowerPoint 文件创建与编辑；适合必须交付 `.pptx` 文件时。\r

        - `theme-factory`（通用）：对已有网页、文档、演示做主题切换；适合一套内容多风格输出。\r

        - `slack-gif-creator`（通用）：Slack 优化 GIF；适合团队沟通、小型演示、动效说明。\r

        \r

        ### 七、浏览器、桌面与界面自动化\r

        \r

        - `agent-browser`（通用）：浏览器自动化、抓取、点击、填表、截图；适合测试网站、抓视觉证据、自动执行页面操作。\r

        - `anysearch`（通用）：实时网页与垂直搜索；适合需要事实核查、外部资料检索、网页内容提取时优先使用。\r

        - `electron`（通用）：Electron 桌面应用自动化；适合 VS Code、Figma、Slack、Notion 等桌面端流程。\r

        - `playwright`（通用）：浏览器自动化测试与截图；适合 UI 验证、E2E、回归和视觉检查。\r

        - `webapp-testing`（通用）：本地 Web 应用交互与测试；适合开发中页面的真实浏览器验证。\r

        \r

        ### 八、工程与实现支持\r

        \r

        - `python-expert`（通用）：Python 代码设计、优化、类型、调试；适合 Python 项目和脚本能力建设。\r

        - `claude-api`（通用）：Anthropic / Claude API 开发；适合 Claude SDK、缓存、工具调用与模型迁移。\r

        - `mcp-builder`（通用）：构建 MCP server；适合把外部系统接成 agent 工具。\r

        - `docx`（通用）：Word 文档处理；适合 `.docx` 读写和报告生成。\r

        - `pdf`（通用）：PDF 读取、生成、OCR、拆分合并；适合文档交付与提取。\r

        - `xlsx`（通用）：电子表格处理；适合 CSV/XLSX 数据读写与清洗。\r

        \r

        ### 九、恢复、维护与特殊能力\r

        \r

        - `codex-history-recovery`（Codex）：恢复、迁移、审计 Codex 历史；适合换 provider、换认证、会话消失时。\r

        - `hatch-pet`（Codex）：Codex 宠物制作与修复；适合桌面宠物资源开发。\r

        - `internal-comms`（通用）：内部沟通写作；适合周报、事故说明、项目更新。\r

        \r

        <!-- SKILLS-ROUTER:BEGIN -->\r

        ## Skills Router MCP 托管区块（自动生成）\r

        \r

        > 本区块由 skills-router MCP 维护，只允许机器同步更新。\r

        \r

        ### 已晋升 Skills\r

        | Skill | 根目录 | 分类 | 路由关键词 | 备注 |\r

        |---|---|---|---|---|\r

        | - | - | - | - | - |\r

        \r

        ### 待确认 Skills\r

        | Skill | 根目录 | 建议分类 | 建议关键词 |\r

        |---|---|---|---|\r

        | `agent-browser` | agents | automation | agent-browser |\r

        | `algorithmic-art` | agents | image_prototype | algorithmic-art |\r

        | `animation-vocabulary` | agents | planning | animation, animation-vocabulary, asks, bouncy, building |\r

        | `anysearch` | agents | automation | access, anonymous, anysearch, available, higher |\r

        | `apple-design` | agents | planning | animations, apple, apple-design, apple-style, approach |\r

        | `brainstorming` | agents | planning | brainstorming |\r

        | `brand-guidelines` | agents | ui_core | anthropic, brand-guidelines |\r

        | `brandkit` | agents | governance | art-directed, boards, brand, brand-guidelines, brand-kit |\r

        | `brutalist-skill` | agents | governance | aesthetics, analog, blueprints, brutalist-skill, color |\r

        | `canvas-design` | agents | planning | canvas-design |\r

        | `claude-api` | agents | governance | anthropic, anthropic-ai, claude, claude-api, haiku |\r

        | `composition-patterns` | agents | ui_core | composition-patterns, react, vercel-composition-patterns |\r

        | `dispatching-parallel-agents` | agents | engineering | dispatching-parallel-agents |\r

        | `doc-coauthoring` | agents | planning | doc-coauthoring |\r

        | `docx` | agents | artifacts_docs | docx |\r

        | `electron` | agents | automation | agent-browser, chrome, code, devtools, discord |\r

        | `emil-design-eng` | agents | governance | animation, component, decisions, design, details |\r

        | `executing-plans` | agents | planning | executing-plans |\r

        | `find-animation-opportunities` | agents | ui_core | alive, animate, animated, animations, asks |\r

        | `find-skills` | agents | governance | find-skills |\r

        | `finishing-a-development-branch` | agents | engineering | finishing-a-development-branch |\r

        | `frontend-design` | agents | planning | frontend-design, html, react |\r

        | `gpt-tasteskill` | agents | governance | advanced, aida, bans, bento, editorial |\r

        | `image-to-code-skill` | agents | governance | analyze, avoid, boards, cards-inside-cards-inside-cards, clean |\r

        | `imagegen-frontend-mobile` | agents | governance | android, app-native, clean, code, color |\r

        | `imagegen-frontend-web` | agents | governance | accurately, across, always, background-image, coding |\r

        | `impeccable` | agents | planning | accessibility, adapt, alignment, also, ambitious |\r

        | `improve-animations` | agents | planning | advisor, agents, animation, animations, apply |\r

        | `internal-comms` | agents | artifacts_docs | internal-comms |\r

        | `mcp-builder` | agents | ui_core | fastmcp, mcp-builder, node, python, typescript |\r

        | `minimalist-skill` | agents | governance | bento, clean, contrast, editorial-style, flat |\r

        | `output-skill` | agents | governance | apply, bans, behavior, cleanly, code |\r

        | `pdf` | agents | governance | - |\r

        | `pick-ui-library` | agents | ui_core | charts, command, curated, does, drag |\r

        | `playwright` | agents | ui_core | playwright |\r

        | `ppt-master` | agents | artifacts_docs | ppt-master |\r

        | `pptx` | agents | artifacts_docs | pptx |\r

        | `python-expert` | agents | engineering | python, python-expert |\r

        | `receiving-code-review` | agents | engineering | receiving-code-review |\r

        | `redesign-skill` | agents | governance | applies, apps, audits, breaking, current |\r

        | `requesting-code-review` | agents | engineering | requesting-code-review |\r

        | `review-animations` | agents | planning | against, animation, approval, code, craft |\r

        | `skill-creator` | agents | governance | skill-creator |\r

        | `slack-gif-creator` | agents | artifacts_docs | slack, slack-gif-creator |\r

        | `soft-skill` | agents | governance | agency, animations, blocks, card, cheap |\r

        | `stitch-skill` | agents | governance | agent-friendly, anti-generic, asymmetric, calibrated, color |\r

        | `subagent-driven-development` | agents | engineering | subagent-driven-development |\r

        | `systematic-debugging` | agents | engineering | systematic-debugging |\r

        | `taste-skill` | agents | governance | agent, anti-slop, applicable, audit-first, brief |\r

        | `taste-skill-v1` | agents | governance | backward, behavior, compatibility, current, default |\r

        | `test-driven-development` | agents | automation | test-driven-development |\r

        | `theme-factory` | agents | ui_core | html, theme-factory |\r

        | `using-git-worktrees` | agents | engineering | using-git-worktrees, worktree |\r

        | `using-superpowers` | agents | governance | superpowers, using-superpowers |\r

        | `verification-before-completion` | agents | engineering | verification-before-completion |\r

        | `web-artifacts-builder` | agents | ui_core | claude, html, react, shadcn, tailwind |\r

        | `webapp-testing` | agents | ui_core | playwright, webapp-testing |\r

        | `writing-plans` | agents | planning | writing-plans |\r

        | `writing-skills` | agents | governance | writing-skills |\r

        | `xlsx` | agents | artifacts_docs | excel, xlsm, xlsx |\r

        | `banner-design` | codex | governance | actions, ai-artist, ai-generated, ai-multimodal, assets |\r

        | `brand` | codex | ui_core | activate, asset, assets, brand, branded |\r

        | `codex-history-recovery` | codex | engineering | codex, codex-history-recovery, codex_home |\r

        | `design` | codex | governance | actions, banner, brand, build, chart |\r

        | `design-system` | codex | planning | architecture, brand-compliant, component, creation, design |\r

        | `hatch-pet` | codex | engineering | codex, hatch-pet |\r

        | `skill-manager` | codex | governance | agent, agents, codex, skill-manager |\r

        | `ui-styling` | codex | planning | accessible, across, adding, applications, beautiful |\r

        | `ui-ux-pro-max` | codex | planning | database, design, intelligence, searchable, ui-ux-pro-max |\r

        \r

        ### 分类索引摘要\r

        | 分类 | Skills |\r

        |---|---|\r

        | artifacts_docs | docx, internal-comms, ppt-master, pptx, slack-gif-creator, xlsx |\r

        | automation | agent-browser, anysearch, electron, test-driven-development |\r

        | engineering | codex-history-recovery, dispatching-parallel-agents, finishing-a-development-branch, hatch-pet, python-expert, receiving-code-review, requesting-code-review, subagent-driven-development, systematic-debugging, using-git-worktrees, verification-before-completion |\r

        | governance | banner-design, brandkit, brutalist-skill, claude-api, design, emil-design-eng, find-skills, gpt-tasteskill, image-to-code-skill, imagegen-frontend-mobile, imagegen-frontend-web, minimalist-skill, output-skill, pdf, redesign-skill, skill-creator, skill-manager, soft-skill, stitch-skill, taste-skill, taste-skill-v1, using-superpowers, writing-skills |\r

        | image_prototype | algorithmic-art |\r

        | planning | animation-vocabulary, apple-design, brainstorming, canvas-design, design-system, doc-coauthoring, executing-plans, frontend-design, impeccable, improve-animations, review-animations, ui-styling, ui-ux-pro-max, writing-plans |\r

        | ui_core | brand, brand-guidelines, composition-patterns, find-animation-opportunities, mcp-builder, pick-ui-library, playwright, theme-factory, web-artifacts-builder, webapp-testing |\r

        \r

        ### 机器建议\r

        - `agent-browser`：建议分类为 `automation`，建议关键词 `agent-browser`\r

        - `algorithmic-art`：建议分类为 `image_prototype`，建议关键词 `algorithmic-art`\r

        - `animation-vocabulary`：建议分类为 `planning`，建议关键词 `animation, animation-vocabulary, asks, bouncy, building, called`\r

        - `anysearch`：建议分类为 `automation`，建议关键词 `access, anonymous, anysearch, available, higher, limits`\r

        - `apple-design`：建议分类为 `planning`，建议关键词 `animations, apple, apple-design, apple-style, approach, behind`\r

        - `brainstorming`：建议分类为 `planning`，建议关键词 `brainstorming`\r

        - `brand-guidelines`：建议分类为 `ui_core`，建议关键词 `anthropic, brand-guidelines`\r

        - `brandkit`：建议分类为 `governance`，建议关键词 `art-directed, boards, brand, brand-guidelines, brand-kit, brandkit`\r

        - `brutalist-skill`：建议分类为 `governance`，建议关键词 `aesthetics, analog, blueprints, brutalist-skill, color, contrast`\r

        - `canvas-design`：建议分类为 `planning`，建议关键词 `canvas-design`\r

        - `claude-api`：建议分类为 `governance`，建议关键词 `anthropic, anthropic-ai, claude, claude-api, haiku, opus`\r

        - `composition-patterns`：建议分类为 `ui_core`，建议关键词 `composition-patterns, react, vercel-composition-patterns`\r

        - `dispatching-parallel-agents`：建议分类为 `engineering`，建议关键词 `dispatching-parallel-agents`\r

        - `doc-coauthoring`：建议分类为 `planning`，建议关键词 `doc-coauthoring`\r

        - `docx`：建议分类为 `artifacts_docs`，建议关键词 `docx`\r

        - `electron`：建议分类为 `automation`，建议关键词 `agent-browser, chrome, code, devtools, discord, electron`\r

        - `emil-design-eng`：建议分类为 `governance`，建议关键词 `animation, component, decisions, design, details, emil`\r

        - `executing-plans`：建议分类为 `planning`，建议关键词 `executing-plans`\r

        - `find-animation-opportunities`：建议分类为 `ui_core`，建议关键词 `alive, animate, animated, animations, asks, codebase`\r

        - `find-skills`：建议分类为 `governance`，建议关键词 `find-skills`\r

        <!-- SKILLS-ROUTER:END -->\r

        \r

        ---\r

        版本: 4.1.0\r

        更新: 2026-07-25\r

        架构: AI Agent Skills 统一方案\r\n"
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

Skills: codex-history-recovery, magpie-skills, pick-ui-library, review-animations, skill-manager

## Chief of Staff

None.

## Routines

None.

## Completion rule

Nothing here holds chats, memory, keys or passwords. Routines arrive paused, and each app is connected with the person's own account.
