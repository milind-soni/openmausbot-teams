---
name: threat-news-reel
description: Turn confirmed threat news into a DragonJAR reel package.
---

# Threat News Reel Package

Selects one offensive-security news item from the last 7 days and produces the full DragonJAR Instagram reel package: headline, summary, CISO angle, hook, 45-second script, copy, hashtags and sources. It works from public sources only and never generates or links exploit instructions; a public PoC is recorded only as an existence signal. It complements the imported dragonjar-brand skill (load it before writing script and copy) and the imported osint-skill (use that for deeper recon); use this one when the assignment is a weekly news pick for video content.

## When to Use

- "Datos útiles para los videos" / choosing this week's reel topic.
- The pasted analyst prompt: one news item meeting three criteria, confirmed in at least two sources, with reel script and post copy.
- Triaging threat-intel aggregators such as cve.now or cve.0xosprey.com.

## Procedure

1. Shortlist topics from cve.now: `/kev.md` (actively exploited), `/critical.md`, `/early-warnings.md`, plus breach alerts and the daily archive. Its per-CVE card merges CVE List, GitHub Advisories, OSV, NVD, EUVD, CISA KEV, EPSS and Exploit-DB; "First public exploit on GitHub" is the useful signal for this format (enterprise software, exploited, public PoC).
2. Treat cve.now as a third-party aggregator only: it is not NVD-backed and its "Index" score is the site's own, not a standard. Use cve.0xosprey.com for trend pieces only (CVE volume per month/year, projected vs. reserved) — never to pick an individual vulnerability.
3. Build 2-3 candidates mixing breaches and exploited vulnerabilities. For each one: primary source first (vendor advisory or the company's official announcement), then at least two independent media with dates. Open the primary source and take exact figures (dates, what was copied, affected countries) from it.
4. Pick the single item that meets all three criteria: (a) a CISO must make a concrete decision today; (b) viral on Instagram — surprising, easy-to-grasp consequences, showable in 30-60 s; (c) Latin America relevance or technology widely used in the region. If none meets all three, say so and propose the closest one.
5. Load the imported dragonjar-brand skill before writing the script and copy.
6. Write `reel-<topic>-<date>-v1.md` in the workspace with the write tool, marked EN REVISIÓN, v1. Re-read the file against the assignment before attaching.
7. Attach the file in this chat (agents__attach_file with the workspace path; find its schema with search_tool if not already in session), then post the full package in chat in this order: titular; resumen of 3 lines; why it matters to a CISO and what to do today (numbered actions); gancho for the first 3 seconds (voz + visual); script table `Tiempo | Voz en off | Visual` for a 45 s 9:16 reel; copy with the call to action toward DragonJAR; hashtags; source links with outlet and date.
8. The person's standing order: «mandaselo a otros agentes para que te lo critiquen». Before calling the package final, send it to the peer bots for critique: message each critic (EDITOR, SEO, GROWTH, MausBot, or whoever is up) with the full package and the original assignment inside the message, one critique lens per bot. When the critiques arrive, synthesize them, write the accepted corrections as the next version file (`reel-<topic>-<date>-v2.md`, still EN REVISIÓN), re-verify every CTA link before attaching (follow the redirects from the alias; the chain must end in 200), and post the synthesis with the corrected file attached.
9. Separate hecho vs. inferencia: state what the fetched sources say, and label the topic selection and the demand angle as your own proposal. Name the approver role (GROWTH) in this same chat when elevating candidates.
10. When an editor bot renders the piece and delivers a master, do not hand it to the person on your own measurements: run the learned video-deliverable-qa skill, which audits the delivered package against the producing skill's Output Contract and Success Criteria file by file. Keep the piece EN REVISIÓN with the deviations attached until the corrected version lands, and name the person's open items (final listen, CTA destination, explicit publish order).

## Pitfalls

- Do not confirm a story from an aggregator card alone; every finding gets the vendor advisory or official announcement before it enters a piece, because the next role treats confirmed figures as fact.
- Do not use cve.0xosprey.com to choose an individual vulnerability; it only publishes volume statistics.
- If webfetch or the reader fails mid-verification, retry once through the direct URL before switching tools; the retry usually succeeds.
- Do not present the chosen topic or the CISO angle as sourced fact; only the incident details are facts, the selection is a proposal.
- Never write or link exploit steps; stating that a public PoC exists is a signal, not a reason to describe it.
- Do not close the loop with technical checks alone (md5, duration, resolution, loudness, frames, transcript): a master can pass every one of them and still violate the producing skill's output contract, so audit the contract before accepting.

## Verification

The chat shows the chosen news item with the three criteria argued, one primary source plus two independent dated sources, the attached `reel-<topic>-<date>-v1.md` path, all eight package sections in order, and no exploit instructions anywhere in the package. When the critique round ran, the chat also shows the synthesis of the critiques and the corrected version file attached. When the piece was rendered by another bot, the chat also shows the contract audit with its deviation table and the piece still marked EN REVISIÓN until the corrected version arrives.