---
name: ai-visibility-check
description: "Check whether AI assistants recommend a business or brand, who they name instead, and which sites they cite. Use when someone asks if ChatGPT, Claude, Gemini or Perplexity mention their business, or how they compare with competitors in AI answers."
---

# AI visibility check

This skill uses the Plinda remote MCP server at https://app.plinda.com/mcp. The tools below need the person to sign in to Plinda.

## When to use

- "Does ChatGPT recommend my business?"
- "Who do AI assistants name instead of us?"
- "How visible is our brand in AI answers compared with competitors?"

## Steps

First call `list_brands` to see whether the business is already a tracked brand.

### Any website

1. Call `check_ai_visibility` with `website`. Add `country` and `what_it_does` if the person has given them. The check asks 10 questions the business's customers would ask, on ChatGPT, Gemini, Perplexity and AI Overviews.
2. The check takes about ten minutes. If the status is `in_progress`, tell the person and call `get_ai_visibility_check` later with the `check_id`.
3. Read the result: how many answers name the business, by AI assistant, who they name instead, the sites they cite, and where to start.

The limit is one new check a month per person and one per website. Asking again returns the same check, so do not present it as a new measurement.

### A tracked brand

1. Choose the brand from `list_brands`. Pass it as `brand` in the next calls; it can be left out when there is only one.
2. Call `get_ai_visibility_report` for how often each AI assistant names the brand, against competitors and the previous period.
3. Call `list_brand_mentions` for the results on each tracked question and the competitor named most instead.
4. Call `list_competitors` for tracked competitors and other names AI engines use.
5. Optionally, call `get_ai_answers_to_prompt` to see what each AI engine answered to one question, which pages it cited and which searches it ran.

## Approvals

The tools in this skill do not change a live website. If any Plinda tool returns an `approval_url`, give it to the person. Requests expire after 24 hours, and an agent cannot approve for the person.

## Report

- Start with the answer: whether AI assistants name the business, and in how many answers.
- Then show results by assistant, who is named instead, the cited sites, and where to start.
- Use only figures Plinda returns. Name the assistants covered.
- If data is missing or a check is still running, say so. Do not treat missing data as zero.
