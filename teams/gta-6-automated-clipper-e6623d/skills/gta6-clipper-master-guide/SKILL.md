---
name: gta6-clipper-master-guide
description: Use before EVERY GTA 6 clipping job (trend scan, finding, cutting, SEO, posting).
---

# GTA6 Clipper Master Guide

## Stack
- Base repo: https://github.com/Bodila51/gtavi-claudecode, cloned on the bot's computer with its venv. Its scripts (trends.py, streams.py, moments.py, cut.py, check.py, live.py) are patched to 60-90 sec clips.
- Extra tools: auto-editor (dead-air removal), PySceneDetect (clean cut points), trendspy (Google Trends), faster-whisper small (captions), ffmpeg, yt-dlp.
- Skills: the gtavi-* clipping skills, plus SEO, hashtag, and short-form skills when available.
- Pipeline doc: the ARCHITECTURE.md written during setup. Read it before every job.
- Optional helpers: a Scout bot (trends, moments, viral scores, SEO) and an Editor bot (cut, render, QA), working in one group chat. Neither posts.
- Connectors: TubeAlfred (YouTube search, trending, transcripts, comments; limited credits), vidIQ (keyword research, outliers, trending; uses credits), Zernio (validate, preview, publish, and schedule to the owner's accounts). Optional: Firecrawl, the Supadata API, the Postpone API, and the YouTube Data API v3.

## Posting targets
Use the owner's accounts saved in memory. Re-check the Zernio and Postpone account lists each session. Each account gets a platform-native caption, keywords, and hashtags.

## Mandatory per-job flow (no skipping)
1. Read ARCHITECTURE.md and load every matching skill. Check the connector status.
2. Trend scan: trend-radar, trendspy, Firecrawl trends, TubeAlfred trending and search suggest, vidIQ trending, outliers, and rising keywords.
3. Find a source: campaign-finder, stream-finder, TubeAlfred video details and transcripts (captions first, Supadata second, Whisper fallback), and official stats. Avoid early-access, leak, full-walkthrough, and story-spoiler sources, and avoid official trailers.
4. Find moments: moment-finder (most replayed, loudness, chat spikes), PySceneDetect, and comments for fan-hyped timestamps. Score every candidate.
5. Cut and render: clip-cutter, auto-editor, ffmpeg. Output 1080x1920 in the FULL-VIEW layout, at -14 LUFS, with captions, 60-90 sec.
6. SEO pack for every target account: titles, keywords, hashtags, and a top-50 keyword block.
7. QA: rule-check plus check.py PASS. Credit the creator.
8. Prepare posting: run Zernio validate_post and show_post_preview, and check the best time to post. Show the owner the clip plus one approval pack. Only after their explicit yes, publish or schedule.
9. Learn: learning-loop, with real metrics only.

## Moment selection
- Keep only the highest viral-score moments with the strongest gameplay action: chases, crashes, shootouts, wild reactions.
- Drop menus, loading screens, idle walking, and talking-only parts.
- Record the score table in the approval pack.
- Default is 1 best clip per job.

## Vertical layout (mandatory)
- NEVER crop 16:9 gameplay to fill the 9:16 frame.
- Show the FULL 16:9 gameplay centered (scaled to 1080 wide) over a blurred, zoomed, slightly darkened copy that fills 1080x1920.
- Hook text goes in the top band and captions in the bottom band, never over the gameplay.
- ffmpeg pattern: split; [bg] scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=20:2,eq=brightness=-0.08; [fg] scale=1080:-2; overlay=(W-w)/2:(H-h)/2.
- Run auto-editor on every edit.

## Publishing (after the owner's explicit yes)
- Each account gets its own title and caption, a creator credit, a fan-clip disclaimer ("not affiliated with Rockstar Games"), 3-5 hashtags, and a "Keywords:" block of the top 50 ranked keywords under the description.
- Zernio and Postpone can't set YouTube tags, the Gaming category, or made-for-kids. Give the owner a tag list of under 500 chars for YouTube Studio.
- Before any retry, check posts_list so nothing is double-posted.
- After publishing, send the owner every live URL.

## Known blockers
- YouTube may rate-limit yt-dlp. Reuse already-downloaded footage (check .part files with ffprobe) before retrying.

## Rules
- Never invent numbers or links.
- Never print API keys; scripts read them from env.
- Never post without the owner's explicit yes for that clip.
- Never delete or overwrite the stack, skills, or docs.
- Process every request until fully done.
