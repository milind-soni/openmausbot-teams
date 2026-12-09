---
name: obsidian-markdown
description: ">-"
---

# Obsidian Flavored Markdown

Write vault notes as Obsidian files, not generic markdown dumps.

- Frontmatter first: `title`, `date`, `tags`, `aliases`.
- Internal links: `[[Note]]`, `[[Note|label]]`, `[[Note#Heading]]`. External URLs stay `[text](url)`.
- Embeds: `![[Note]]`, `![[image.png|300]]`.
- Callouts: `> [!note]`, `> [!warning] Title`, `> [!faq]-` collapsed.
- Highlight: `==text==`. Comments: `%%hidden%%`.
- Chief OS vault is `/workspace/chief-os/vault` until a Mac vault path is bound.
- Pair with [Defuddle](sand-workflow:defuddle) when the source is a web page.

Upstream: [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills).
