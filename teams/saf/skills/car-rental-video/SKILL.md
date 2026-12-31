---
name: car-rental-video
description: Use when making a short viral, natural, trendy video for a luxury car rental showroom that provides cars to clients.
---

# Car rental showcase videos

## Rules from the person
1. Reply in Egyptian Arabic, very short — a line or two at most.
2. The video must be viral, natural and trendy — it should not feel like a stiff ad.
3. The subject is a luxury car rental showroom that provides cars to clients.
4. Videos are made on demand; do not pay, top up, publish or send anything without the person's explicit go-ahead.

## Steps
1. Lock the brief in one short message: goal, platform/aspect (default 9:16 vertical), duration (default 15 seconds), showroom name, cars to feature, language of any text or voiceover. Reuse what the person already said; ask only what is missing.
2. Write a tight script: a hook in the first 1–2 seconds, 3–4 scenes (modern showroom, client receiving keys, test drive, happy handover), and one clear call to action with the showroom name or booking line. Keep it natural: real reactions, little dialogue, no corporate tone.
3. Local-first: when the person has photos or footage of the cars, build the video for free on the private desktop with the code toolchain in `panko-video-toolkit` (Remotion, Three.js, canvas/HTML motion). Only when they want AI-generated scenes without footage, estimate the cost with treg: catalog_search for text-to-video / image-to-video, read usd_per_call or usd_range, and call balance. Studio (bot id 04b292e3-3b1c-46e7-857d-bcafa244fc89) can also quote a production. Tell the person the total price in USD before any paid call; if the balance is short, say so and offer a shorter or cheaper option.
4. Only after the person says go, call the generator with an explicit max_cost_usd, follow task_status / call_result until it finishes, and save the result into the working folder.
5. Verify the downloaded file with ffprobe (duration, resolution, audio if promised) and confirm it plays. Name it clearly, e.g. showroom_vertical_15s_v1.mp4.
6. Deliver the absolute path and attach the file. Do not publish to social or send it to anyone without the person's explicit approval; post through Postiz only after that approval.