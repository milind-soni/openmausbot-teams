---
name: seo-geo-audit
description: "Audit how ready a website is for AI answers (GEO/AEO): crawler access, llms.txt, AI visibility, cited sites and wrong claims. Use when someone asks whether AI can read their site, or what to fix to appear in AI answers."
---

# SEO and GEO audit

This skill uses the Plinda remote MCP server at https://app.plinda.com/mcp. `check_ai_crawlers` works on any website without signing in. The other tools need sign-in and a tracked brand.

## When to use

- "Can AI crawlers read my site?"
- "Audit my site for AI search."
- "What should I fix first to appear in AI answers?"

## Steps

1. Call `check_ai_crawlers` for the website. It shows which AI crawlers may read the site according to robots.txt, and whether the site has an llms.txt.
2. If the person is signed in, call `list_brands` and choose the brand. If the site is not a tracked brand, report the crawler results and say the remaining steps need one.
3. Call `get_robots_and_llms_txt` for the brand's robots.txt, llms.txt and IndexNow state. If a file is unreadable, say that; do not claim it is missing.
4. Call `get_ai_visibility_report` for how often AI assistants name the brand, against competitors.
5. Call `list_sites_ai_cites` for the sites AI engines cite in the category's answers.
6. Call `find_wrong_ai_claims` for wrong or negative claims and the sites that repeat them. Call something a wrong fact only if Plinda lists it as one.
7. Call `get_next_steps` for what to do now, in order, and why.

## Reading crawler results

Some AI crawlers fetch pages to answer people's questions. Others collect content for training models. Blocking the first kind can keep a site out of AI answers; blocking the second is a separate choice for the site owner. Use the purpose Plinda gives for each blocked bot, and do not assume every block is a mistake.

## Approvals

- `allow_ai_crawlers_in_robots_txt` and `publish_llms_txt` change the live site. Use them only if the person asks for the change.
- Both always wait for the person's approval. Give them the `approval_url` from the tool answer.
- Requests expire after 24 hours. An agent cannot approve for the person.
- Do not say a change is live while its request is pending.

## Report

- Group findings into crawler access, visibility, cited sites and wrong claims, then list the next steps in the order Plinda gives.
- Use only figures Plinda returns.
- Say when data is missing or a step could not run. Do not treat missing data as zero.
- robots.txt states what crawlers are allowed to read. It does not prove that they visited or that an assistant will cite the site.
