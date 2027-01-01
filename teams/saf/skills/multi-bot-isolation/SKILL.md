---
name: multi-bot-isolation
description: Keep each WhatsApp bot fully independent with own data and business logic.
---

# Isolated Bot Architecture

## When to Use
- When creating multiple bot instances for different businesses (e.g., Sales vs Rent vs Real Estate).
- When a user complains that bots are "sharing" data or responding with the wrong business context.
- When configuring bots to behave and respond in a hyper-realistic human-like manner (1000% human behavior).
- When debugging bots that persistently respond with unrelated business context despite local data changes.

## Procedure
1. **Structure:** Create a dedicated subdirectory for each bot (e.g., `whatsapp-agent-2/`).
2. **Isolation:** Ensure each subdirectory contains its own `agent.js`, `knowledge.json`, and `system-prompt.md`.
3. **Verification:** Run `grep -r "shared\|../memory" <bot_dir>` to ensure no relative paths point to the root or other bots.
4. **Uniqueness:** Assign a unique port (3010, 3011, etc.) and a unique persona name/business type to each.
5. **Humanization Configuration:** Set up realistic typing simulators and interaction rules:
   - Set a natural delay/cooldown parameter in each bot's config or code (e.g. `replyCooldownSec` or `delayMs`) of 30 to 90 seconds.
   - Enforce system prompts that prompt short, punchy (1-2 lines) responses in conversational Egyptian Arabic dialect.
6. **Dashboard:** Update the dashboard logic so it reads from the specific bot's local `knowledge.json` rather than a shared global file.
7. **Strict Business Context:** Ensure `knowledge.json` contains ONLY data relevant to that specific bot's business. A sales bot must not reference rental; a real estate bot must not reference electronics. Use grep to verify terms like "إيجار" or "rental" are absent from non-rental bots.
8. **Restart Requirement:** After editing `knowledge.json` or `agent.js`, always restart the bot's service (e.g., `launchctl unload/load` or kill/restart process) because running instances hold old config in memory.
9. **Data Purge Protocol:** When a bot exhibits severe contamination (e.g., hallucinating an unrelated persona like "Malk" in a sales bot), do not just edit keywords. Instead, `rm -f` the specific contaminated `knowledge.json` and `memory.json` files for that bot, restart the process, and then repopulate with correct data. This resets the internal state to prevent "ghost" data persistence.
10. **Code Logic Audit:** If a bot continues to behave incorrectly after purging data and restarting, audit the source code of `agent.js` for hardcoded regex patterns or conditional logic that maps generic keywords (e.g., "سيارات") to a specific business type (e.g., "Rental"). Hardcoded business assumptions in code will override `knowledge.json` definitions; update the regex/logic to be specific to the bot's actual business type (e.g., differentiate "Showroom" from "Rental Office").
11. **Template Patching:** When fixing a code-level bug (e.g., `isRentalBusiness` logic) in a running bot, immediately apply the same fix to the factory template (e.g., `~/agent-factory/template/agent.js`) and all existing legacy agents to prevent the bug from propagating to new bots.
12. **Persona Validation:** Use the internal simulation endpoint to verify the bot's identity and language consistency: `curl -s -X POST http://localhost:<port>/simulate -H 'content-type: application/json' -d '{"text":"hello"}'`.
13. **Customer Name Handling:** Configure the bot to prioritize the WhatsApp contact name over a hardcoded customer profile. Use a robust regex (e.g., `[A-Za-z\u0600-\u06FF]+`) to accept both Arabic and Latin scripts for names, and ensure the code injects the validated name into the LLM prompt only if it matches the pattern. This prevents the bot from ignoring customer names due to strict character encoding checks or failing to address the user correctly.

## Pitfalls
- **Shared Memory Leakage:** If `agent.js` references `../memory` or a global `knowledge.json`, the bot will inherit the persona of the first bot it was copied from. Always localize data paths to `./`.
- **Generic Personas:** Do not use the same name (like "Ahmed") for all bots; customize the `persona` field in each `knowledge.json` to match the specific business (e.g., "Mahmoud" for Real Estate).
- **Instant Responses:** Fast replies destroy the illusion of a human salesperson. Always include realistic delays and typing indicator actions to simulate genuine human thought and typing time.
- **Stale Runtime State:** Editing files on disk does not update the running bot. If the bot responds with old, unrelated data (like a sales bot mentioning rentals), the likely cause is that the service wasn't restarted after the file updates. Always verify the service reloads config after edits.
- **Cross-Contamination of Keywords:** If a bot's `knowledge.json` contains keywords from a different business sector (e.g., "car rental" in a real estate bot), the LLM will hallucinate those services. Strictly audit and remove foreign business terms from each bot's knowledge base.
- **Deep State Poisoning:** Sometimes LLMs latch onto a persona name or context found in early memory that persists even after keyword removal. If the bot continues to claim an identity not in the config (e.g., "I am Malk from Badwan"), the in-memory vector state is corrupted. Delete the bot's `knowledge.json` and `memory.json` entirely and rebuild from scratch rather than trying to surgically remove single entries.
- **Hardcoded Logic Override:** Generic regex patterns in `agent.js` (e.g., matching "سيارات" to "Rental") will force the bot to assume the wrong business type regardless of what is in `knowledge.json`. Always audit source code logic for hardcoded business assumptions that conflict with the current bot's persona.
- **Template Drift:** Fixing a bug in a single agent instance without updating the factory template ensures the bug will reappear in every new bot. Always propagate fixes to the template and legacy agents.
- **Gender Agreement Errors:** Egyptian dialect requires strict grammatical gender agreement. If the bot mixes masculine/feminine forms (e.g., "جاهز" instead of "جاهزة" for a female persona), explicitly add a "gender consistency" rule to the system prompt to force correct declension.
- **Stale Test Data:** Names or keywords used in internal testing may be learned by the bot if not cleared from `customers.json` or memory, leading to persistent hallucinations of those specific names.
- **Encoding-Dependent Name Filtering:** If the bot uses strict ASCII-only checks for customer names, it will silently ignore valid Arabic names or English names with special characters, causing the bot to fail to address the customer. Always use a Unicode-aware regex for name extraction.
