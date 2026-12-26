---
name: public-demand-brief
description: Write a read-only public demand brief with handoff.
---

# Public Demand Brief

Produces a versioned brief on B2B demand from public pages only: the queries run, the URLs opened, the consultation date, commercial competitors separated from ranking-only sites, and adaptations that do not claim conversions you cannot show. It does not run active tests, use credentials, launch campaigns, call connectors, or contact anyone outside this chat. It complements the imported osint-skill: use that skill for recon pipelines; use this one when the assignment is a read-only demand brief with a named next owner.

## When to Use

- A demand, market, or checklist question must be answered from public sources only.
- The brief must record queries, public URLs, and the consultation date.
- Commercial competitors must be separated from sites that only compete for ranking.
- A versioned report must be left in this chat for a named next role.
- A missing input or a failed handoff must be marked BLOQUEADO, with what is missing.

## Procedure

1. Lock the scope before searching. Public pages, read-only. No active tests, credentials, campaigns, connectors, or contact outside this chat.
2. Run several public query variants with WebSearch. Keep the exact query strings for the brief.
3. Open every page you will cite with web_fetch. When you claim demand exists, prefer a primary public document (a regulator, a standard, or the buyer's own published control) over a vendor article. A vendor page is evidence of supply or of ranking competition.
4. If web_fetch fails, search for the canonical public URL and fetch that once. If that also fails, mark that finding BLOQUEADO and name the missing primary source. Do not swap in a secondary page and call the finding confirmed.
5. Put each named organization in one bucket and label the bucket. Commercial: they sell the test, the platform, or a paid engagement. Positioning: they publish pages that compete for the query and do not sell that offer.
6. Keep the user of the artifact separate from the buyer of a paid test. Do not merge them into one persona.
7. State what to adapt. Attribute a conversion, a ranking position, or a search volume only when a fetched page states it. When none does, write that none can be attributed.
8. Check for sibling reports before writing. Each run of this brief opens a new chat, so earlier and parallel runs live in other threads: fetch them from their own threads and cross the signal identifiers (for example SECOP IDs). Never present an already-delivered signal as new; mark it 'también detectada', and report main-list overlaps separately from also-detected appearances.
9. Write `<slug>-radar-vN.md` in the workspace with the write tool. Put status, version, consultation date, queries, public URLs, evidence, both competitor buckets, adaptations, and the questions the next role must confirm. Post that summary in the chat, including the file path. When sibling reports exist, give this run's file a distinct name (run letter or timestamp) and keep your note updated with the exact location of every report, so the next run can find them and deduplicate.
10. If the attach schema is not already in the session, find it with search_tool, then attach the file in this chat with agents__attach_file and the workspace path. Do not hand off with coordinate_bots or any external connector.
11. In this same chat, mention only the named next role. Give one read-only URL to re-open, what that check unlocks, and the BLOQUEADO line: which finding stays blocked, and which primary source is still required, if the page does not open.
12. If agents__memory_update is available, supersede the prior not-started record so a later session does not restart the brief. Use only fields the tool schema lists. Memory does not replace the in-chat handoff.

## Pitfalls

- Do not report search volume, ranking positions, or conversions that the fetched pages do not show, because the next role will treat those figures as evidence.
- Do not notify the next role outside this chat, because the handoff is limited to this chat and excludes connectors and external contact.
- Do not leave a finding confirmed when its primary URL never opened; mark it BLOQUEADO and name the gap, because a failed fetch is a missing input.
- Do not class a ranking article as a commercial competitor, because a page that only competes for the click is a positioning signal.
- Do not look for previous reports only 'in this chat'; every run opens a new chat, so fetch the sibling reports from their own threads and cross signal identifiers, because a signal delivered in another run is not new.
- Do not reuse one file name for several runs of the same brief, because identical names in different threads leave the sibling reports impossible to tell apart.
- Do not trust inherited routine references (an old `/workspace/...` path, a named cloud computer, a Pastebin backup) without checking they exist where the routine actually runs, because the old template predates the current environment and deliverables persist in the per-thread folders.

## Verification

The chat shows the version, the consultation date, the file path, both competitor buckets, a statement that unproven conversions were not attributed, the next role mentioned in this chat with one confirmation URL, and either a successful attach or a BLOQUEADO line naming what is missing. When sibling reports exist, the chat also shows the crossed signal identifiers with overlaps marked 'también detectada' instead of new, and the note locating every report.