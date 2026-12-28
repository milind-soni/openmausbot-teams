---
name: keyword-research
description: "Find the questions and topics a brand should track or write about to appear in AI answers. Use when someone asks for keyword ideas, prompts to track, content gaps against competitors, or what to write next."
---

# Keyword and question research

This skill uses the Plinda remote MCP server at https://app.plinda.com/mcp. The tools below need the person to sign in to Plinda and have a tracked brand.

## When to use

- "Which questions should we track?"
- "Where do competitors show up in AI answers and we don't?"
- "What should we write next?"

## Steps

1. Call `list_brands` and choose the brand. It can be left out of later calls when there is only one.
2. Call `list_brand_mentions` to see the questions already tracked, how many answers name the brand, and the competitor named most instead.
3. Call `list_competitors` for tracked competitors and other names AI engines use.
4. Call `suggest_prompts` for new questions based on data the brand already has: Google searches from Search Console when connected, and searches AI engines ran in answers that name a competitor and not the brand. It costs nothing and adds nothing.
5. Call `list_content_opportunities` for topics where competitors show up and the brand does not, with impact, searches per month and market.
6. Remove questions that are already tracked, show the person a short list, and ask which ones to add.
7. Call `add_prompt` for each question the person chooses.
8. If the existing opportunities are not enough, ask the person before calling `find_new_content_opportunities`. It buys search data, needs a person's approval, and Plinda waits a day between runs.
9. If the person wants content for an opportunity, call `write_page_for_ai_answers`. It drafts a page or article from facts the person confirmed. Ask them to review the draft.

## Approvals

- `add_prompt` runs directly only if the person allowed this agent to make changes. Otherwise it creates an approval request.
- `find_new_content_opportunities` needs approval from a person.
- When a tool returns an `approval_url`, give it to the person. Requests expire after 24 hours, and an agent cannot approve for them.
- Do not say a question was added or a search was run while its request is pending.

## Report

- List questions to track and topics to write about separately, with the reason for each.
- Include impact, searches per month and market when Plinda returns them.
- Use only figures Plinda returns. Do not estimate search volume.
- Say when data is missing, for example when Search Console is not connected. Do not treat missing data as zero.
