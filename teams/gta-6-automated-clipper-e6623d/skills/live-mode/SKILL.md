---
name: live-mode
description: Record a live YouTube stream with its chat and clip chat spikes in near real time.
---

# Live mode

Run:

`python "${CLAUDE_PLUGIN_ROOT}/scripts/live.py" <youtube-live-url> --minutes 60`

It records in chunks with chat and cuts about 80 s around chat spikes (inside 60-90 s).

Before starting, confirm the stream is public and not a leak or pirated copy, and note the streamer's handle for credit.

While it runs, review new clips in `jobs/`, keep the best, skip spoilers and nudity, run hook-writer, clip-cutter and rule-check, and send the human the best clips in one message for a yes.

When done, list what was recorded and clipped and log posts via learning-loop.
