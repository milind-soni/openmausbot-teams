---
name: defuddle
description: ">-"
---

# Defuddle

Extract clean markdown from web pages. Prefer over WebFetch for articles, docs, and blog posts. Do **not** use for URLs ending in `.md` — those are already markdown.

Upstream: [kepano/obsidian-skills defuddle](https://github.com/kepano/obsidian-skills/tree/main/skills/defuddle)

## Install
`npm install -g defuddle` if `defuddle` is missing.

## Run
Always wrap with a timeout so slow URLs do not hang the session (burnout):

```bash
timeout 30 defuddle parse "<url>" --md
```

Known-slow pages: `timeout 60`. On timeout (exit 124), fall back to WebFetch or tell John. Do not silently retry.

Save into the Chief OS / Obsidian vault when clipping:

```bash
timeout 30 defuddle parse "<url>" --md -o /workspace/chief-os/vault/00\ Inbox/<slug>.md
```

Always `--md`. Optional: `-p title`, `-p description`, `-p domain`.
