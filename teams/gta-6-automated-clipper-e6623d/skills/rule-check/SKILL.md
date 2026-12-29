---
name: rule-check
description: Check a finished clip against specs, campaign rules and banned content. Use before every upload.
---

# Rule check

Run:

`python "${CLAUDE_PLUGIN_ROOT}/scripts/check.py" <clip.mp4> --campaign campaigns.md`

It checks length (60-90 s), 1080x1920, audio, campaign rules, and banned content (leaks, play early, piracy).

Then:
1. Show PASS or FAIL per check.
2. On FAIL, fix the cause and re-run. Don't argue with a failed check.
3. Read the caption too: creator credit, no invented facts, no "official" wording.
4. If campaign rules are unknown, ask the human to paste them.
5. Only after all checks pass, send the clip, caption and credit and wait for "yes". Never auto-upload.
