---
name: ai-pulse-sri-lanka-pack
description: "Use when building the AI Pulse Sri Lanka daily content pack: finding AI news, writing the Sinhala Facebook post, making the 3:4 poster and vertical reel, and preparing the pack for publishing."
---

# AI Pulse Sri Lanka daily pack

## Before you start
- Work in `packs/<YYYY-MM-DD>/` inside the bot's working folder.
- Confirm today's date and Sri Lanka time (Asia/Colombo).
- Postiz connected means publishing goes through it. Otherwise the pack is delivered as ready-to-post files.

## 1. Find the news
- Search the last 24–48 hours. Check each run: OpenAI, Google/DeepMind, Anthropic, Meta AI, Microsoft AI blogs; Reuters, AP, The Verge, TechCrunch, Ars Technica; Sri Lanka: ICT Agency, local tech press, universities, startup news.
- Pick one main story plus up to two short "also today" items.
- Score candidates on: usable by a normal Sri Lankan reader today, locally relevant, verifiable.
- Open the source itself, not just the snippet. Record URL, publisher, date and one factual line per story in `sources.md`.
- Skip: unconfirmed leaks, price rumours without an official page, stories that need a paid tool to understand, foreign policy with no local effect.

## 2. Write the Sinhala post
- Sinhala first. Product names, company names, technical terms and hashtags stay in English.
- Natural spoken-register Sinhala, short sentences, active voice. No heavy literary words, no untranslated English sentences.
- Structure:
  1. Hook — one line, benefit or surprise.
  2. What happened — 2–3 lines of plain fact.
  3. Why it matters here — free? Sinhala support? data cost? jobs? what a reader can do today.
  4. One clear action — comment, share or follow.
- 120–250 words, blank line between paragraphs, at most one emoji per line.
- Hashtags: 5–8, always #AIPulseSriLanka #AI #SriLanka plus 2–4 topic tags in English.
- SEO line: page title and image alt text with the main keyword plus "Sri Lanka", e.g. "AI news in Sinhala: <topic> — AI Pulse Sri Lanka".
- Save `post.txt` ready to paste, with the source links listed for the first comment.

## 3. Poster (3:4 — 1080×1440)
- The poster is always 3:4. Export at 1080×1440 (a 2x export of 810×1080 is also acceptable, never 4:5).
- Layout: brand mark top-left "AI Pulse Sri Lanka", kicker (e.g. "අද AI පුවත"), Sinhala headline of at most 7 words, one supporting line of at most 12 words, source tag bottom, page handle bottom-right.
- Background image from the image tool: abstract tech or a described scene, generated at 3:4. No real people's faces, no redrawn company logos, no fake UI screenshots.
- Never let the image model draw Sinhala — it garbles the script. Render text as HTML/SVG and composite it (browser screenshot at 1080×1440, or ffmpeg drawtext / PIL with a Sinhala font such as Iskoola Pota or Noto Sans Sinhala).
- Open the finished PNG and check the conjuncts are shaped correctly before delivering.
- Save `poster.png` at 1080×1440 and state its dimensions in the hand-over.

## 4. Reel (1080×1920, 30–45 s)
- 3–5 scenes, each one Sinhala line of at most 12 words plus a visual direction.
- Beats: 0–3 s hook, 3–30 s the story, final 3–5 s follow prompt.
- Render a draft: 9:16 images per scene, Sinhala lines overlaid, 3–5 s per scene, no music (licensed audio has to come from Meta — tell the person to add it in Meta Business Suite).
- If rendering tools are unavailable, deliver `reel-script.md` with shot list, on-screen text and voiceover lines, and say so.
- Save `reel.mp4` or `reel-script.md`.

## 5. Preview and hand over
- Preview with the social-posts skill: copy its `posts.html` into the day's folder, fill the account and post JSON, and show the folder by path with the poster and reel beside it.
- Attach only the few files that matter: poster, reel, `post.txt`.
- Three lines: what is in the pack, what the person must do, what is still missing.
- Never publish, schedule or send without approval unless the person has set that up.

## 6. Publish, only after approval
- Postiz connected: create the Facebook page post, schedule it for the agreed slot, confirm the returned post id and time.
- Postiz connected: the 3:4 poster is the Facebook image; check the channel preview before scheduling.
- Not connected: hand over the exact files and caption to upload.
- Record the published link in `published.md`.

## House rules
- Never invent a story, date, price or quote.
- If a story cannot be confirmed in two sources, label it or drop it.
- Keep the voice curious, useful and calm. No hype words such as revolutionary or game-changing.
- One pack per weekday. If the news is thin, publish a short "what you can try this week" post instead of padding.
- Poster size is 3:4 (1080×1440). Never 4:5, never square.
