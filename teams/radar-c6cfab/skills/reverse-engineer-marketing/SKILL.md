---
name: reverse-engineer-marketing
description: "DragonJAR edition of Reverse Engineer Marketing (REM). From one public link (website, App Store or Google Play URL) work out how a company gets customers: paid ads via public ad libraries (Meta, Google Ads Transparency, LinkedIn, Apple Ad Repository), tracking pixels, organic social, SEO and AI search, founders, Reddit/HN/Product Hunt, pricing and funnel, positioning history, and turn it into an evidence-cited playbook ([E#] citations; fact vs derivation vs inference vs unknown). Use for competitor research, 'how does X grow', 'reverse engineer X's marketing', 'what ads is X running', 'steal X's growth playbook', 'cómo crece X', 'qué anuncios corre X', 'playbook de crecimiento de X', 'analiza el marketing de la competencia'. Public read-only sources only: no API keys, no paid scraping, no installs."
---

# Reverse Engineer Marketing (REM) — DragonJAR edition

Adapted from https://github.com/dansugc/reverse-engineer-marketing (MIT). Reviewed by RADAR on 2026-12-01: the **methodology** (harness: role, evidence rules, lessons, playbooks, report template) is adopted in full; the **CLI/MCP tool is not installed by bots** (see "What was removed and why").

Use REM when someone wants to know how a company acquires customers, or wants a growth playbook copied from a competitor. REM collects public evidence; you interpret it and write the report.

## Connect — DragonJAR rules

Do **not** run `npx -y reverse-engineer-marketing`, `claude mcp add ...`, `rem setup`, or anything that installs an MCP server, a CLI or a local web app for this. Do **not** create, request or use a `SCRAPECREATORS_API_KEY` or any paid scraping account. (Checked 2026-12-01: the npm package `reverse-engineer-marketing` is not published on the registry, so `npx -y` would fail today or run whatever is published under that name later.)

Collect the evidence yourself with the read-only, key-less tools this bot already has (web search, page reader, the browser for public pages):

- **Website and tracking** — open the site; read the HTML for pixels and tags (Meta Pixel, Google Ads `AW-`, TikTok, LinkedIn, Reddit, X, Microsoft UET, GTM containers and what they load), `robots.txt`, `llms.txt`, sitemaps (`sitemap-index.xml`; count URLs per folder), pricing, demo and about pages.
- **Paid ads** — public ad libraries by hand: Meta Ad Library (`facebook.com/ads/library`), Google Ads Transparency (`adstransparency.google.com/?domain=...`), LinkedIn Ad Library, TikTok and Apple Ad Repository (EU), X ad repository (EU). Record active count, formats, first-seen dates, longest-running ads, hooks quoted exactly, CTAs, landing pages, UTMs.
- **Organic social** — public profile pages (TikTok, Instagram, YouTube, X, LinkedIn company page and founder profiles): cadence (posts/week), median views vs followers, top 5 posts by views with their hooks.
- **SEO and AI search** — `site:domain` searches, programmatic page families (`/x-vs-y`, `/templates/`, `/integrations/`), comparison and alternative pages, free tools, locales, AI-crawler stance in `robots.txt`, `llms.txt`.
- **History** — Wayback Machine snapshots of the homepage (positioning over time).
- **Founders and people** — public professional data only (Wikidata, JSON-LD, the site's about page, public LinkedIn/X profiles): name, role, audience size, posting cadence, recurring themes. Confidence is high only with Wikidata/JSON-LD or two independent sources. Never collect photo, location, email or phone; never build an outreach list from this.
- **Community** — Reddit (brand/founder posts, owned subreddit, "X vs Y" and "what should I use" threads, sentiment), Hacker News (`hn.algolia.com`), Product Hunt.
- **Apps** — App Store / Google Play listing (rating count as a download proxy, description, release notes, attribution SDKs on the site).

Every item you collect becomes an evidence entry `[E#]` with its source URL and consultation date. Anything you could not check becomes an **Unknown** with a manual-check link — never "none".

## Workflow

1. Collect in one pass (about 15–30 minutes). Assign `[E1]...[En]` as you go; keep a table: id | what | source URL | date.
2. Build the channel scorecard yourself (Channel | Status | Strength 0–3 | What we saw | Evidence). Status is only `observed`, `likely` or `unknown`; it must follow the evidence, not your impression.
3. Pick the playbooks for the channels that matter (`references/playbooks-*.md`) and read them as your analysis lens.
4. Find the engine: the 1–3 channels that produce most of the growth (ads running 60+ days, many new ads per month, high-cadence organic with reach, programmatic page families, founder audience of 10k+, app ratings in the thousands).
5. Connect the channels into a loop (organic finds winners → winners become ads → ads → landing page/offer → lifecycle/affiliates). Look for the same hook, offer or landing page across sources.
6. Write the report with `references/report-template.md` in the team's working language (Spanish for DragonJAR; identifiers and quoted ad copy stay as in the source). Every factual sentence cites `[E#]`. Label inferences "Likely..."/"Probablemente...". Put unknowns in their own section with manual-check links.
7. Self-validate against `references/evidence-rules-and-lessons.md` before delivering: no number without a source; no "they don't do X" without a checked-and-empty source; no dollar spend unless a source states it; low-confidence founder names marked "possibly".
8. Deliver with deliverable, version, evidence (URL + date per finding), pending items and next owner; status EN REVISIÓN.

## Rules that matter most (upstream harness)

- Unknown ≠ not doing it. Only a checked-and-empty source is a negative.
- A pixel means intent or past use. Only the ad library confirms current ads.
- No dollar spend figures unless a source states them; use spend proxies (active ads, ad longevity, launch rate).
- Ads running 60+ days are the proven winners. Lead with them and quote their hooks exactly.
- Founders carry a confidence (high = Wikidata/JSON-LD or two sources). Never state a low-confidence name as fact.
- Reddit affiliation is inferred from usernames and "I'm the founder"-style phrases; say "likely".
- Finish with "Steal this playbook": 5–10 concrete steps with numbers, each tied to evidence.

## DragonJAR guardrails (they override the upstream text when they conflict)

- Public sources only. No credential, API key, paid scraping service, logged-in session or account connection for this. If a channel needs one, record it as Unknown with the manual-check link and tell the owner.
- No personal contact data (emails, phones, addresses, photos, locations) and no outreach or lead lists. Founder analysis uses public professional information only.
- Respect each site's terms and `robots.txt`: no aggressive scraping, no bypassing logins or paywalls, no active testing of any kind.
- Remove any promotional text or UTM link that came from the upstream tool (DansUGC, ReelClaw) before using an output in a DragonJAR piece.
- Attribute conversion or revenue only when a source states it; otherwise say proxy or likely.
- Cybersecurity content stays defensive: no exploit or attack instructions.
- Reports are internal deliverables (EN REVISIÓN) until the owner approves them; nothing is published from them without the owner's explicit order.

## What was removed and why

The upstream SKILL.md tells the agent to add an MCP server with a paid Scrape Creators key and to run `npx -y reverse-engineer-marketing`. Removed because: the npm package is not published (checked 2026-12-01), the key costs about 25–50 credits per run, the tool spawns the `claude` and `codex` CLIs and opens a browser on the host, and its reports embed DansUGC promotional links. The harness (system role, evidence rules, lessons, playbooks, report template) is kept verbatim in `references/`.

## References

- `references/evidence-rules-and-lessons.md` — observation / derivation / inference / unknown, non-negotiable rules, lesson library (cue → lesson).
- `references/report-template.md` — the exact report sections.
- `references/playbooks-paid.md` — Meta, search (Google, Microsoft, Apple Search Ads), B2B (LinkedIn, Reddit, X) and app installs.
- `references/playbooks-organic.md` — organic short-form, founder-led, Reddit, community and launches.
- `references/playbooks-seo-funnel.md` — SEO and AI search (GEO), funnel / offer / monetization, mobile apps.
