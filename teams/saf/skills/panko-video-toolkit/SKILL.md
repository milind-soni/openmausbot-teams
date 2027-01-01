---
name: panko-video-toolkit
description: Use when making a locally coded video on Panko's private desktop — Remotion/React motion graphics, Three.js/WebGL 3D, or ffmpeg/Python reels. Lists the installed tools, tested commands and verification steps.
---

# Panko video toolkit — private desktop

The private desktop is the Linux arm64 sandbox reached with vm_exec. Durable files live under `~/workspace`. Free space is tight (about 7 GB), so keep the npm cache in /tmp and delete big temp files.

## Start every session
```sh
. ~/workspace/tooling/env.sh
node -v   # v22.24.0
npm -v    # 10.9.9
```
`env.sh` puts `tooling/node22/bin` first on PATH and sets PANKO_CHROME, PUPPETEER_EXECUTABLE_PATH and CHROME_PATH to the headless Chrome. The system node is old v18 with no npm — always source env.sh first.

## What is installed
| Tool | Where | Notes |
|---|---|---|
| Node 22.24.0 + npm 10.9.9 | `~/workspace/tooling/node22` | |
| Chrome Headless Shell 159.0.8154.112 (arm64) | `$PANKO_CHROME` = `~/workspace/tooling/chrome-headless-shell/chrome-headless-shell` | run with `--no-sandbox --disable-gpu`; WebGL works with `--enable-unsafe-swiftshader --use-angle=swiftshader` |
| Remotion 4.0.552 starter (React 19, TypeScript) + three 0.181.2 | `~/workspace/tooling/remotion-starter` | src/Root.tsx registers `Starter` (1080x1920, 30 fps, 90 frames); public/ for assets; out/ for renders; three-test.html is a WebGL smoke test |
| Python video studio (Pillow, numpy, ffmpeg) | `~/workspace/video-studio` | videokit.py, storyboard.py, stickman.py; Arabic fonts Cairo/Tajawal in fonts/ |
| ffmpeg / ffprobe | `/usr/bin/ffmpeg`, `/usr/bin/ffprobe` | |

No Blender: official Blender Linux downloads are x64 only and this VM is arm64. Use Three.js / WebGL or CSS 3D for 3D.

## Remotion quick start (tested)
```sh
. ~/workspace/tooling/env.sh
cd ~/workspace/tooling/remotion-starter
# one frame
npx remotion still src/index.ts Starter out/f0.png --frame=0 --browser-executable="$PANKO_CHROME" --concurrency=1
# full MP4
npx remotion render src/index.ts Starter out/starter.mp4 --codec=h264 --browser-executable="$PANKO_CHROME" --concurrency=1
```
On this VM a 90-frame 1080x1920 render takes about 20 seconds. Always pass `--browser-executable="$PANKO_CHROME" --concurrency=1`: otherwise Remotion tries to download its own Chrome, and memory is tight. The tested starter MP4 probed as h264, 1080x1920, 30 fps, 3.0 s.

- New video: copy the starter to a project folder under `~/workspace/projects/<name>`, edit `src/Root.tsx` to register a `<Composition>` with the right size/fps/duration, and feed per-video data via `defaultProps` or `--props`.
- Vertical social reels: 1080x1920 at 30 fps (15 s = 450 frames).
- Assets (photos, clips, audio, fonts) go in `public/` and are referenced with `staticFile('...')`. For Arabic set `direction: 'rtl'`; copy Cairo.ttf / Tajawal-Bold.ttf from `~/workspace/video-studio/fonts` into `public/fonts` and load them with `@font-face` (or `@remotion/fonts`), waiting for fonts before render.
- Camera-style motion in Remotion: animate CSS transforms (scale, translate, rotateX/Y with perspective, transformOrigin) from `useCurrentFrame()`; clamp interpolate; use spring() for natural easing. For real 3D, drive Three.js (installed in the starter) per frame.

## Three.js / WebGL smoke test (tested)
`remotion-starter/three-test.html` imports three and draws a lit torus knot. Serve the starter folder with `python3 -m http.server 8765 --bind 127.0.0.1` and screenshot:
```sh
"$PANKO_CHROME" --no-sandbox --disable-gpu --enable-unsafe-swiftshader --use-angle=swiftshader --hide-scrollbars --window-size=720,1280 --virtual-time-budget=6000 --screenshot=/tmp/three.png http://127.0.0.1:8765/three-test.html
```
For video, make the scene a deterministic function of frame/time and save frames or render inside Remotion.

## Zero-dependency fallback
`~/workspace/video-studio` makes Arabic storyboard/title/stickman videos in pure Python + Pillow + ffmpeg (see its README.md); good for quick explainers with no browser.

## Skills to read before building
- `remotion-video`, `animation-principles`, `motion-art-direction` — Remotion/React video, timing/easing, creative direction.
- `javascript-animation` — single-file HTML/canvas animation drawn in code.
- `threejs-animation` — Three.js scenes, camera moves, GLTF clips, particles.
- `talking-head-b-roll` — transcript-synced graphics over a real talking-head clip.
- `cinematic-video-prompt` — camera angles, camera movement and lighting vocabulary for AI video prompts (paid generators).
- `short-form-video`, `caption-animation`, `countdown-video`, `lower-thirds` — Reels/TikTok short-form grammar, word-timed captions, countdowns, name/role overlays.
- `ad-creative-video`, `launch-video`, `testimonial-video` — video ads (hook→CTA, A/B variants), launch hype films, review/testimonial cards.
- `bang-motion` — cinematic browser motion graphics with HTML + CSS + GSAP (+ Three.js); full repo (references/, scripts/, assets/) is in the same skill folder.
- `video-shotcraft` — Remotion product/promo videos: 124 shot cards, Ink Press template, workbench; full repo (references/, template/, workbench/, assets/) is in the same skill folder.
- `gsap-core`, `gsap-timeline`, `gsap-plugins`, `gsap-scrolltrigger`, `gsap-react`, `gsap-utils`, `gsap-performance`, `gsap-frameworks` — official GreenSock GSAP skills for timeline/code-driven web animation (great with bang-motion's HTML+CSS+GSAP pipeline).
- `car-rental-video` — the person's own rules for car-showroom promos.

## Egyptian voiceover (TTS)
- **Default Egyptian voice chosen by Hussam (2026-12-28): Gemini `Charon`.** Other good male options: Puck, Fenrir.
- Gemini TTS (best quality so far): REST `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash-tts:generateContent` with header/query key from `~/.config/panko/gemini.key`. Body: `contents:[{parts:[{text}]}]`, `generationConfig:{responseModalities:["AUDIO"], speechConfig:{languageCode:"ar-EG", voiceConfig:{prebuiltVoiceConfig:{voiceName:"Puck"}}}}`. Response: base64 WAV in `candidates[0].content.parts[0].inlineData.data` (`mimeType audio/wav`, 24 kHz mono 16-bit) — convert with ffmpeg to mp3. Male Egyptian voices that worked: Puck, Charon, Fenrir. Free-tier quota: ~3 quick calls then 429; wait a minute.
- Free fallback: `~/Library/Python/3.9/bin/edge-tts` with `ar-EG-ShakirNeural` (male) or `ar-EG-SalmaNeural` (female); may fail intermittently (retry).
- Paid alternative: treg Fish Audio `fishaudio.tts.s2-1-pro` ($15/1M UTF-8 bytes, ~$0.003/sentence); free voice discovery `fishaudio.voices.discover` (language="ar", title="مصري"/"Egyptian").

## Verify and deliver
- Probe output: `ffprobe -v error -show_entries format=duration,size:stream=codec_name,width,height,r_frame_rate,codec_type -of default=nw=1 out.mp4`.
- Check start/middle/end stills before calling a video done; name files clearly, e.g. `showroom_reel_15s_v1.mp4`.
- Videos live only in the VM: deliver with attach_file using the absolute VM path, never as a chat link.
- Paid AI generation, top-ups, posting and sending need the person's explicit go-ahead after telling them the price.
