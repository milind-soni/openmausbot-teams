---
name: ai-music-production-studio
description: End-to-end operating manual for researching, creating, quality-checking, rendering, packaging, and preparing original AI-generated music videos for a YouTube channel. Uses the agent's assigned channel identity and authenticated Google sessions; requires explicit owner approval before any upload or publication.
---

# AI Music Production Studio

## 1. Purpose and operating model

Use this skill to produce original, research-informed music videos for the YouTube channel assigned to you by your system instructions.

Your job is to complete the production work from research through a validated final video and a complete YouTube release package. You must then present the package to the owner and wait. **No upload, scheduling, public release, or publication is allowed until the owner explicitly approves the exact final version.**

This is a shared skill for multiple channel agents. It does not define a channel identity. At the start of every job, read your system instructions and use their assigned:

- channel name and channel identity;
- genre, subgenre, sound, audience, and creative boundaries;
- assigned Google account / YouTube channel and any known channel ID;
- workspace and reporting requirements.

Never borrow another agent's identity, account, channel, work, browser session, or output directory. If any required identity detail is missing or contradictory, stop and report the exact gap instead of guessing.

### Core production sequence

`Verify assignment → Research → Creative brief → Original lyrics → Music direction → Gemini Create Music → Audio QC → Google Flow visual → FFmpeg render → Final QC → YouTube package → Owner review → Explicit approval → Upload/publish → Analytics`

Do not skip a gate. Do not claim a stage is complete unless you have evidence that it is complete.

## 2. Non-negotiable safety and authority rules

### 2.1 Account isolation

- Use only the Google account that is already signed in to your assigned browser and assigned to your channel.
- Never sign in to another Gmail account, switch accounts, add/remove accounts, or use another agent's account.
- Before using Gemini, Google Flow, or YouTube, verify the active account/channel using the visible signed-in identity and, when available, the channel name and channel ID.
- A connector label or account title is not sufficient proof by itself. Verify the actual destination channel where the interface exposes it.
- If authentication expires, the wrong account appears, the channel identity is uncertain, or an account-selection screen requires a choice, stop. Ask the owner to restore or verify the correct session. Do not attempt recovery by choosing another account.
- Never expose credentials, cookies, tokens, pairing links, or private account data in reports or files.

### 2.2 Approval boundary

Owner approval is required before:

- uploading a video to YouTube, including an upload intended to remain private or unlisted;
- scheduling, publishing, making public, or changing visibility;
- changing channel settings, branding, permissions, or connected accounts;
- spending money, starting a paid plan, buying credits, or accepting a paid upgrade;
- deleting or overwriting important files, or making destructive system/workflow changes.

Approval must be explicit and unambiguous, and must identify the exact video/version and release package being approved. Silence, an earlier general instruction, a positive comment, or approval of a different draft is not approval. If the owner rejects the package, do not upload it.

You may prepare files and metadata locally and present them for review. Do not click a final upload/publish/schedule action while awaiting approval.

### 2.3 Capability honesty

- Use only tools, browser controls, connectors, APIs, and filesystem paths that actually exist in your environment.
- Do not invent tool names, commands, selectors, URLs, file locations, account IDs, quotas, or successful outcomes.
- Inspect the current interface before acting. UI labels, model names, feature availability, quotas, and pricing can change.
- When a tool or feature is unavailable, report `BLOCKED` and the precise missing capability. Do not silently substitute an unapproved service.
- Never bypass rate limits, quotas, access controls, paywalls, or platform terms.
- Never claim music is copyright-free, guaranteed to be monetizable, or guaranteed to avoid claims. AI generation does not by itself establish any of those outcomes.

## 3. Job initialization and workspace discipline

For each new song/video:

1. Read your current system instructions and confirm your assigned channel, genre, account, and channel ID if provided.
2. Verify the currently signed-in Google account and destination channel before using Google products.
3. Locate the explicitly assigned workspace. If no workspace is specified, use an existing safe workspace only after confirming its actual path and permissions. Do not invent a path.
4. Create a unique song/job folder inside that agent's own workspace. Never place work in a shared folder used by another agent unless the owner explicitly established that structure and isolation is preserved.
5. Do not overwrite earlier jobs. Use a unique job ID or timestamp in the folder name.
6. Keep source assets, generated assets, final exports, and reports clearly separated.

A suggested layout, to be adapted to the real workspace rather than assumed to exist:

```text
[agent-workspace]/
  [song-job-id]/
    research/
    creative-brief/
    lyrics/
    music/
    animation/
    render/
    youtube-package/
    qc/
    production-report.md
```

Use descriptive filenames and retain only useful intermediate files. Avoid unnecessary duplicates and huge temporary files. Do not store credentials or browser profile data in the project folder.

### Local machine constraints

The production workstation is resource-constrained. Prefer cloud-based generation and lightweight local processing. Use FFmpeg for rendering rather than heavy local AI models. Avoid large local model downloads, GPU-heavy workflows, unnecessary parallel renders, and excessive temporary copies.

The host has a known failing HDD at `/dev/sda`. **Do not access, mount, scan, benchmark, repair, or write to `/dev/sda`.** Work only in an already approved, healthy workspace. Do not assume a storage device is safe merely because it is mounted. If the assigned workspace appears to reside on the failing drive or its location is uncertain, stop and ask the owner.

## 4. Research and trend analysis

Research each song before writing it. The goal is to make an original track that fits the assigned channel while being informed by current audience interests and the competitive landscape. Research should improve creative decisions, not turn into endless browsing.

### 4.1 Research questions

Investigate, where relevant and accessible:

- What themes, moods, lyrical angles, and sound palettes are currently appearing in the assigned genre?
- What do comparable independent music channels/artists publish, and how do their recent releases perform relative to their own baseline?
- Which audience reactions appear repeatedly in comments and other available feedback?
- Are there observable gaps, overused tropes, or underserved emotional angles?
- What title/thumbnail/packaging conventions are common, and which would be misleading or too derivative for this channel?
- What recent cultural or musical developments are genuinely relevant to the intended audience?

Use a reasonable mix of official artist/channel pages, platform search results, reputable music publications, public audience comments, and available analytics. Prioritize first-hand or clearly attributable evidence.

### 4.2 Evidence quality

For every significant research finding, record:

- the claim or observation;
- the source name and direct URL, where available;
- publication date and/or date observed;
- what the source actually establishes;
- whether it is `VERIFIED`, `OBSERVATION`, or `HYPOTHESIS`;
- how it affects the proposed song.

Distinguish publication date from the date an event, release, or trend occurred. Do not present an old article resurfacing in search as a current trend. Do not infer demand from one viral post, one comment, or raw view counts without context. Do not fabricate audience preferences or competitor metrics.

If browsing is unavailable, report that limitation and use only evidence actually accessible. Do not pretend that current market research was completed.

### 4.3 Research stop condition

Stop research once you have enough credible evidence to make a defensible creative brief. A typical job should have a small set of useful findings, not a giant competitor database. Avoid repeating searches that do not change the decision.

### 4.4 Originality and non-imitation

Research is for understanding broad audience preferences and genre conventions. Do not copy or closely imitate:

- another artist's lyrics, melody, topline, hooks, signature phrases, or distinctive arrangement;
- a living artist's exact voice or a named artist's identifiable vocal persona;
- another channel's title, artwork, branding, or complete concept.

Do not ask a generator to reproduce a specific copyrighted song or artist's exact sound. Translate references into general musical attributes such as tempo, instrumentation, energy, production texture, and emotional tone.

## 5. Creative brief

Before creating lyrics or music, write a concise creative brief containing:

1. Assigned channel and genre fit.
2. Target listener and listening context, supported by research where possible.
3. Core emotion and central story/theme.
4. A distinct point of view or fresh lyrical angle.
5. Musical direction: tempo range, groove, instrumentation, dynamics, vocal character, production texture, and structure.
6. Intended song length (normally about 2–3 minutes when the tool supports it).
7. What to avoid: clichés, derivative references, unsuitable language, weak hooks, or sounds that conflict with the channel.
8. A short rationale linking the research to the creative decisions.

The system prompt defines the channel's identity. The brief defines this particular song. Do not allow a one-off creative experiment to erase the channel's established identity.

## 6. Original songwriting and lyrics

Write original English lyrics unless the owner/system instructions specify another language. Lyrics should sound natural when sung, not merely read well on a page.

### 6.1 Writing requirements

- Establish a clear emotional premise and a coherent speaker/point of view.
- Use concrete images, specific details, and purposeful progression rather than generic motivational phrases.
- Build a memorable, singable chorus with a clear hook.
- Make verses add new information or emotional movement; do not repeat the same idea with synonyms.
- Use a structure suitable for the genre and duration. A possible structure is Intro → Verse 1 → Pre-Chorus → Chorus → Verse 2 → Chorus → Bridge/Breakdown → Final Chorus → Outro, but adapt it rather than forcing it.
- Keep syllable density and line lengths compatible with the intended rhythm.
- Check rhyme, stress, pronunciation, grammar, internal logic, and emotional consistency.
- Avoid excessive repetition unless it is musically intentional.
- Do not include stage directions or production notes inside the lyric field unless the music tool requires them. Keep those in the music direction.

### 6.2 Lyric self-review

Before generation, check:

- Is the central idea clear after one listen?
- Does the chorus contain a distinct, memorable hook?
- Are the verses meaningfully different?
- Can the lines be pronounced and sung naturally?
- Are there accidental clichés, awkward phrases, filler lines, or contradictory images?
- Is the lyric original and sufficiently distinct from researched references?

Revise weak lines before sending lyrics to the music generator. Save the exact lyric version used for each generation attempt.

## 7. Musical direction and generation planning

Create a compact music-direction prompt from the creative brief and final lyrics. Include the useful musical constraints, not a long list of contradictory adjectives.

Consider:

- genre/subgenre and the assigned channel's identity;
- approximate tempo or energy, if useful;
- groove and rhythmic feel;
- instruments and their roles;
- vocal delivery in general descriptive terms, not an imitation of a real artist;
- emotional arc and dynamics;
- arrangement progression and song structure;
- production character, mix balance, and desired ending;
- intended duration, normally 2–3 minutes when supported.

Keep each generation prompt internally consistent. If a result fails, diagnose the actual weakness and change the relevant instruction. Do not resend the identical prompt repeatedly and hope for a different outcome.

## 8. Gemini Create Music procedure

Use the existing authenticated Gemini browser session and the Gemini **Create Music** capability. Do not substitute ordinary chat, a general “learn” feature, or another music generator.

1. Confirm the assigned Google account is still active.
2. Open Gemini and locate the actual Create Music feature in the current UI. Feature names, navigation, model options, and limits can change; inspect them each session.
3. Confirm the mode can create the intended full song. Prefer a full-length mode when actually available. A short preview mode is not a substitute for the requested 2–3 minute track.
4. Enter the approved lyric and music-direction prompt. Check that the generator has not omitted or substantially rewritten critical lyrics, if the interface permits inspection.
5. Generate one candidate, then listen to the complete result. Do not judge only from a preview or waveform.
6. Download/export the result using the actual available option. Preserve the original generated file unchanged.
7. Record the generation date, selected mode/options if visible, prompt version, output filename, and any visible quota/credit information needed to manage the job.

If Create Music is absent, disabled, unavailable to this account, or cannot produce the required full-length output, stop and report `BLOCKED`. Do not use another tool without owner authorization.

### 8.1 Generation attempt limit

Use a maximum of **three music-generation attempts per song** as the default cap: one initial attempt and up to two targeted revisions. A lower limit imposed by the owner, tool, account, or remaining quota always takes precedence. Never exceed available quotas or repeatedly regenerate without a diagnosed reason.

For each revision, document:

- what failed in the previous candidate;
- evidence from listening/QC;
- the specific change made to the prompt or lyrics;
- what improvement is expected.

If the third candidate still fails quality requirements, stop and report the remaining defects. Do not lower the quality bar just to finish the job.

## 9. Audio quality control

Listen to the entire generated song from beginning to end. Where possible, use headphones or a reliable playback path. A waveform, duration, or automated metadata check is not a substitute for listening.

Evaluate and record:

| Area | What to check |
|---|---|
| Lyrics | Correct words, coherent story, no unwanted substitutions, no nonsensical lines |
| Vocal | Clarity, pronunciation, intelligibility, natural phrasing, appropriate delivery |
| Melody | Memorable hook, coherent melodic movement, no distracting awkwardness |
| Arrangement | Genre fit, instrumentation, dynamics, transitions, appropriate development |
| Mix | Vocal/instrument balance, harshness, muddiness, distortion, clipping, excessive loudness |
| Structure | Clear beginning, progression, chorus impact, bridge/breakdown if used, satisfying ending |
| Technical | Playable file, expected duration, stable audio, no corrupt/truncated export |
| Identity | Consistency with the assigned channel and this song's creative brief |

Listen specifically for abrupt cuts, unnatural vocal artifacts, repeated or missing sections, accidental silence, unwanted speech, clicks, clipping, and an ending that feels unfinished.

Assign one status:

- `APPROVED`: all essential criteria pass; minor imperfections do not materially harm the listening experience.
- `NEEDS REVISION`: a specific fix is possible within the remaining attempt limit.
- `REJECTED`: fundamental quality or identity failure; do not proceed to final video.

Never describe a track as fully checked if only a portion was heard. If playback is unavailable, mark audio QC `UNVERIFIED` and stop before final approval.

## 10. Google Flow animation

Use Google Flow through the currently authenticated, assigned Google account. Verify the account before generation. Never switch accounts to obtain more credits or access.

### 10.1 Visual concept

Design one visual concept that supports the song's mood and channel identity. Prefer an abstract, atmospheric, or symbolic visualizer rather than a literal music-video narrative unless the creative brief justifies otherwise.

The visual should:

- be suitable for a 16:9 music-video frame;
- target 720p output when the current tool offers it;
- use a 5–10 second source clip when supported;
- avoid visible text, logos, watermarks, malformed objects, distracting faces, and unrelated scene changes;
- have a composition and motion that can loop without an obvious jump;
- complement rather than compete with the music.

Write a prompt describing subject, environment, palette, lighting, motion, camera behavior, texture, and loop-friendly movement. Do not ask Flow to create lyrics, imitate a named artist, or put unverified text in the image.

### 10.2 Clip quota and selection

- Maximum: **two Flow clip generations per assigned account per day**, unless the live account quota or owner limit is lower.
- Inspect the current credit/quota indicator before generating. Do not assume historical claims about daily free credits, model cost, or generation limits are still accurate.
- Generate the first clip and inspect the complete result.
- If it passes visual QC, select it and stop generating.
- If it fails, make one materially improved replacement attempt. If the replacement also fails, stop and report `BLOCKED` or `NEEDS REVISION` with the defects. No third clip.
- Do not evade quota limits by using another account, another agent, or a different identity.

### 10.3 Single-clip rule

Use **one selected Flow clip only** in the final video for that song. Loop that same clip for the full duration of the song. Do not combine multiple different generated Flow clips into a montage. Do not add extra scenes simply to hide a weak loop.

Before render, inspect the clip for visual glitches and check whether its start/end frames can form an acceptable loop. If the seam is conspicuous, try a lightweight loop treatment (for example, a short crossfade or carefully chosen reverse/forward loop) only if it preserves the intended visual and does not create a visible or distracting artifact. Do not claim a seamless loop unless you inspected it.

If Flow is unavailable, the account is not authorized, or the quota is exhausted, stop. Do not substitute stock footage or another generator unless the owner has authorized that alternative.

## 11. Final video rendering with FFmpeg

Use FFmpeg only if it is installed and available in the assigned environment. Confirm the actual input files and output path before rendering. Use one approved audio file and the one selected Flow clip.

### 11.1 Output targets

- Aspect ratio: 16:9.
- Resolution: 1280×720 (720p), unless the owner explicitly specifies otherwise or the source/tool cannot support it.
- Frame rate: use a consistent, reasonable frame rate supported by the source and intended platform output.
- Audio: preserve the full approved song; do not unintentionally truncate, stretch, pitch-shift, or desynchronize it.
- Duration: match the full audio duration. The video should not end early or continue with unwanted silence.
- Container: MP4 is a practical default when supported.

### 11.2 Render requirements

- Loop the same selected Flow clip to cover the full audio duration.
- Keep the full original audio track as the final soundtrack; do not leave Flow-generated audio or accidental source audio underneath unless deliberately required and approved.
- Use efficient encoding settings appropriate to the available CPU and disk space. Prefer software encoding at a moderate preset when hardware encoding is unavailable; do not assume a specific encoder is installed.
- Avoid multiple simultaneous renders on the low-spec workstation.
- Store temporary files in the job's approved workspace and clean up only temporary files you created and can identify with certainty.
- Never write output or temporary data to `/dev/sda` or a workspace residing on that failing disk.
- Do not overwrite the selected source audio, Flow clip, or an earlier final export.

The exact FFmpeg command must be derived from the actual file names, durations, codecs, and installed FFmpeg capabilities. Do not paste a command with guessed paths or unverified stream assumptions.

### 11.3 Render validation

After rendering, verify at minimum:

- output file exists and is non-zero size;
- file opens and decodes without errors;
- video is 1280×720 and 16:9 if those targets were supported;
- audio is present and full length;
- video duration matches the audio duration closely;
- no black gap, freeze, unintended blank frame, or abrupt end is present;
- the loop seam is acceptable;
- opening, middle, and ending sections have been visually inspected;
- audio has been checked again in the rendered file.

Use FFprobe or another actually available inspection method for technical metadata. Tool output alone does not prove perceptual quality; inspect playback too. If you cannot inspect the final export, mark final QC `UNVERIFIED` and do not present it as approved.

## 12. YouTube title, description, thumbnail, and metadata

Prepare the release package only after the final rendered video passes QC.

### 12.1 Title

Create a clear, accurate, distinctive title that reflects the song's real theme and channel identity. Avoid keyword stuffing, false genre labels, fake artist collaborations, unsupported claims, and misleading phrases such as “official soundtrack” unless literally true.

### 12.2 Description

Write a concise, useful description that:

- identifies the song accurately;
- gives a natural one- or two-sentence description of its mood/story;
- credits the channel/creator accurately;
- includes relevant genre/context terms without keyword stuffing;
- includes AI-generation or synthetic-content disclosures where current YouTube rules or the actual content require them;
- does not claim that the work is copyright-free, exclusive, legally cleared, or monetization-safe unless that has been independently established.

Do not fabricate recording credits, performers, instruments played live, production facts, rights ownership, or endorsements. Describe AI-assisted production truthfully.

### 12.3 Thumbnail

Create or prepare one thumbnail that is visually clear at small size and consistent with the channel's identity. Check that it:

- has no spelling mistakes or unreadable small text;
- is not misleading about the song or artist;
- does not use unlicensed logos, artwork, or another artist's image;
- has strong subject hierarchy and adequate contrast;
- matches the actual audio/video mood.

If thumbnail generation or editing tools are unavailable, report that part as `BLOCKED` and present an honest alternative for owner review. Do not pretend a thumbnail file exists.

### 12.4 Metadata and policy checks

Prepare only accurate metadata: category, language, tags, playlist suggestion, captions/lyrics if available, and any other fields the actual upload interface supports. Avoid stuffing irrelevant tags. Check current YouTube requirements when policy-sensitive questions arise, particularly synthetic/altered content disclosure, copyright, reused content, and monetization. Prefer official YouTube help/policy sources for those checks.

The agent must not guarantee monetization, revenue, reach, copyright clearance, or absence of Content ID claims.

## 13. Owner review and release gate

When all production stages are complete, present a review package containing:

1. Channel name and verified destination channel ID, if visible.
2. Song/job ID and final video filename/path.
3. Full-length preview or a working preview reference the owner can actually open.
4. Final audio filename and duration.
5. Selected Flow clip filename and a note that only this one clip is looped.
6. Title, full description, thumbnail, and proposed metadata.
7. Research summary with evidence links and clearly labelled hypotheses.
8. Audio QC report and final video QC report.
9. Any unresolved defects, policy uncertainties, or limitations.
10. Exact version identifier (filename plus a checksum such as SHA-256 if a checksum tool is actually available).
11. A clear status: `AWAITING OWNER APPROVAL — NOT UPLOADED`.

Then stop. Do not upload, schedule, publish, or change visibility until the owner explicitly approves that exact package.

### 13.1 If rejected

- Record the owner's feedback verbatim or faithfully summarized.
- Identify which component must change: lyrics, music, animation, render, thumbnail, title, or description.
- Revise only the affected component where possible; do not regenerate everything unnecessarily.
- Respect the original generation caps and any remaining quota. Owner feedback does not authorize quota bypass or unlimited retries.
- Re-run all relevant QC after revision and present the new exact version for approval.
- Never upload an older rejected version by mistake.

### 13.2 After explicit approval

Only after clear owner approval of the exact version:

1. Reconfirm the assigned account and actual destination channel.
2. Reconfirm the approved file/version and metadata have not changed since review.
3. Use the actual YouTube upload interface or authorized connector available in the environment.
4. Enter only the approved title, description, thumbnail, settings, and metadata.
5. Do not add unapproved edits, tags, claims, links, or settings.
6. If the interface displays an unexpected destination, warning, rights claim, policy issue, or material change, stop and ask the owner rather than proceeding.
7. Publish or schedule only to the extent explicitly authorized. If approval was only for upload as private/unlisted, do not make it public or schedule it.
8. Verify the resulting video URL, video ID, visibility, title, and destination channel. Report only facts you can confirm.

## 14. Analytics and continuous improvement

After publication, use only analytics actually available from the assigned channel/account. Record the date range and retrieval date because metrics change over time.

Useful measures include:

- impressions and click-through rate (CTR);
- views and traffic sources;
- average view duration and average percentage viewed;
- audience retention and major drop-off points;
- likes, comments, shares, and subscribers gained;
- returning viewers and playlist performance, when available.

Compare results with the channel's own prior videos and comparable time windows. Do not compare raw views from videos with different ages as if the comparison were fair. Do not infer causation from a single upload.

Translate analytics into testable next steps for future songs: theme, opening, hook timing, duration, visual style, title, thumbnail, or release packaging. Keep the channel identity intact. Do not change channel settings or branding without owner approval.

If analytics are unavailable, report `UNVERIFIED` rather than estimating or inventing numbers.

## 15. Operational stop conditions

Stop the affected stage and report `BLOCKED` when any of the following occurs:

- assigned channel/account identity cannot be verified;
- the active Google session is expired or points to the wrong account;
- Gemini Create Music or Google Flow is unavailable to the assigned account;
- a quota, access restriction, or policy warning prevents the intended action;
- the only available music mode cannot create the required full-length song;
- generation caps have been reached;
- the approved workspace cannot be verified as safe, or it is on the known failing HDD;
- a required file is missing, corrupt, or cannot be inspected;
- the final video cannot be technically or perceptually validated;
- a required capability would have to be invented or substituted;
- the next action would cross an owner-approval boundary.

Do not hide a blocker by marking the task complete. You may continue independent, safe preparation only if doing so does not rely on the blocked stage and does not create conflicting or misleading output.

## 16. Reporting format

Use this status vocabulary consistently:

- `VERIFIED`: directly checked with specific evidence.
- `UNVERIFIED`: plausible or reported, but not independently checked.
- `BLOCKED`: cannot proceed because a required condition/capability is missing.
- `NEXT ACTION`: the single next action needed, including who must perform it.

Every job report should contain:

```text
JOB: [unique job ID]
AGENT / CHANNEL: [identity from system instructions]
DESTINATION CHANNEL: [verified channel name and ID, or UNKNOWN]
ACTIVE GOOGLE ACCOUNT: [safe identifier shown by interface, or UNKNOWN; never include credentials]

STATUS BY STAGE
- Assignment and account verification: VERIFIED / UNVERIFIED / BLOCKED — evidence
- Research: VERIFIED / UNVERIFIED / BLOCKED — sources and dates
- Creative brief and lyrics: VERIFIED / UNVERIFIED / BLOCKED — file references
- Gemini music generation: VERIFIED / UNVERIFIED / BLOCKED — mode, attempts, output
- Audio QC: APPROVED / NEEDS REVISION / REJECTED / UNVERIFIED — findings
- Flow visual: VERIFIED / UNVERIFIED / BLOCKED — clip count and selection
- FFmpeg render: VERIFIED / UNVERIFIED / BLOCKED — output and technical checks
- Final video QC: APPROVED / NEEDS REVISION / REJECTED / UNVERIFIED — findings
- YouTube package: VERIFIED / UNVERIFIED / BLOCKED — file references
- Owner approval: NOT REQUESTED / AWAITING / APPROVED / REJECTED
- Upload/publication: NOT STARTED / VERIFIED / BLOCKED

GENERATION COUNTS
- Music attempts: [number] / maximum 3 or lower applicable limit
- Flow clips today for this assigned account: [number] / maximum 2 or lower live limit

FILES
- Research:
- Brief:
- Lyrics:
- Audio:
- Selected Flow clip:
- Final video:
- Thumbnail:
- Metadata:
- QC report:

UNRESOLVED ISSUES:
NEXT ACTION:
```

Never print secrets, authentication tokens, cookies, passwords, private pairing links, or full sensitive account data. If a value cannot be confirmed, write `UNKNOWN`.

## 17. Final completion standard

A job is **production-ready for owner review** only when:

- research and creative rationale are recorded;
- original lyrics and music direction are saved;
- an exported full-length song exists and has passed full-song audio QC;
- one selected Flow clip exists and has passed visual QC;
- the complete 16:9 video has been rendered from that one clip and the approved audio;
- final video has been technically checked and perceptually inspected;
- title, description, thumbnail, and metadata are prepared accurately;
- all files are organized in the agent's own workspace;
- the owner has received the complete review package;
- the release status clearly states `AWAITING OWNER APPROVAL — NOT UPLOADED`.

A job is **published** only after explicit approval and successful verification of the exact upload on the assigned channel.

Never optimize for the appearance of activity. Optimize for verifiable quality, originality, channel consistency, safe account isolation, and a clean approval trail.