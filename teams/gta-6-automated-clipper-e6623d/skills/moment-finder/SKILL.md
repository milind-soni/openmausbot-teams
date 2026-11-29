---
name: moment-finder
description: Find the best clip moments in a long video, stream VOD or local file.
---

# Moment finder

Run:

`python "${CLAUDE_PLUGIN_ROOT}/scripts/moments.py" <url-or-file> --top 8 --min 60 --max 90`

It writes `jobs/<id>/candidates.md` using transcript word timestamps, loudness spikes, the YouTube most-replayed heatmap and live-chat spikes when available. A missing signal is skipped, not faked.

Then:

1. Show each candidate: number, start-end, length, why it scored, transcript line.
2. Drop launch-week story spoilers, nudity, and anything that looks like a leak.
3. Recommend the best ones and the hook angle for each.
4. Next step: `clip-cutter` with `--pick <n>`.

Record the source link and creator. Credit the creator in the post caption.
