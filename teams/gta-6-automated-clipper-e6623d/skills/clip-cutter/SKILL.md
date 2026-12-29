---
name: clip-cutter
description: Use after moment-finder, or when the user says cut it or make the clip.
---

# Clip cutter

Run:

`python "${CLAUDE_PLUGIN_ROOT}/scripts/cut.py" jobs/<id> --pick <n> --layout blur|facecam --hook "TEXT"`

- `blur`: full 16:9 video centered over a blurred copy. Default for gameplay (never crop gameplay to fill the frame).
- `facecam`: gameplay with the streamer's camera shown. Use for reactions.

Before running, get 3 hook options from `hook-writer` and use the best one.

After running:

1. Check the mp4 is 1080x1920, the hook shows in the first 2 seconds, and captions are readable.
2. Run auto-editor to remove dead air, then `rule-check`. Fix and re-cut until it passes.
3. Every clip is 60 to 90 seconds. End on the payoff.
4. Show the human the file and caption and ask for "yes". Do not upload anything.
