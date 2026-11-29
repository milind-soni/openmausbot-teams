---
name: setup
description: First-run setup for the GTA 6 clip desk. Use when setting up, or when tools are missing.
---

# Setup

Do the work yourself. Ask the human only what is listed here.

## 1. Install tools (no questions)

Check each with `ffmpeg -version`, `yt-dlp --version`, `python -c "import faster_whisper, numpy"`. Install only what is missing:

- ffmpeg. Linux: `sudo apt install -y ffmpeg`
- Python packages: `python -m pip install -U -r "${CLAUDE_PLUGIN_ROOT}/requirements.txt"` (faster-whisper, numpy, requests and a fresh yt-dlp)
- Re-run the pip line once a week: YouTube changes often and yt-dlp updates follow.

Never spend money or add a card.

## 2. Ask at most 4 questions, in ONE numbered message

1. Page name and handle (@).
2. Platforms.
3. Niche angle.
4. Time zone.

If already answered, do not ask again.

## 3. Show the plan, ask ONE "yes"

After the yes, create a page folder with: `playbook.md`, `facts.md` (verified facts only, each with an official source link), `idea-bank.md`, `watchlist.md`, `log.md`, `scoreboard.csv` (header: `post_id,date,time,platform,pillar,format,hook,length_sec,credit,views_12h,views_24h,views_72h,likes,reposts_or_shares,replies_or_comments,saves_or_bookmarks,followers_at_read,test_name,notes`), `learning.md` (Wins, Losses, Current Rules), `takedowns.md`, `campaigns.md`, `payouts.csv` (`date,campaign,platform,post_url,views,rate_per_1k,est_payout,status`), and folders `media/official`, `media/raw`, `media/edits`.

## 4. Finish

Tell the human in 3 lines what was installed, where the folder is, and the next step (campaign-finder, then trend-radar). Remind them they approve every post.
