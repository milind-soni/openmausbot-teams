---
name: ai-music-and-audio
description: Use when creating, generating, analyzing, or visualizing music/audio with songwriting craft, AI music tools, AudioCraft/MusicGen, HeartMuLa, or spectrogram feature workflows.
---


# AI Music and Audio

## Overview

Use this umbrella for music/audio tasks that combine creative writing, AI generation, and technical audio inspection. Start by classifying the request as lyric/songwriting, hosted-style prompt generation, local/open-source generation, or audio feature visualization.

## When to Use

- Writing lyrics, song structures, genre prompts, or Suno-style music prompts.
- Generating music/sound locally with AudioCraft/MusicGen/AudioGen or HeartMuLa.
- Creating or debugging AI music generation environments.
- Producing spectrograms or features such as mel, chroma, and MFCC for audio analysis.

## Workflow Selection

| Task | Path |
|---|---|
| Lyrics/craft | Structure, rhyme/meter, emotional arc, section tags, phonetic AI-singer tweaks. |
| Suno-style prompt | Separate style/genre description from bracketed performance tags in lyrics. |
| AudioCraft/MusicGen | Install/check GPU, choose model size, generate from text, save WAV/MP3. |
| HeartMuLa | Use when user wants the specific open-source Suno-like stack from lyrics + tags. |
| Audio analysis | Use spectrogram/feature CLI, select time slices, export images/grids. |

## Creative Songwriting Notes

- Pick a structure deliberately: verse/chorus/bridge, AABA, through-composed, or custom.
- Keep imagery concrete and singable; avoid prose that only reads well on the page.
- Use metatags sparingly for AI singers: `[Verse]`, `[Chorus]`, `[Bridge]`, `[Instrumental]`, `[Build]`, etc.
- For parody/adaptation, preserve scansion and stress patterns before polishing wording.

## Local Generation Notes

- Confirm hardware and Python version constraints before installing large model stacks.
- Use smaller models for quick validation, then scale up only after the pipeline works.
- Save generated audio to explicit output paths and attach/deliver media when requested.
- Keep environment patches/tool-specific compatibility notes in references.

## Audio Visualization Notes

- Use spectrograms for time-frequency inspection, chroma for harmonic content, MFCC for timbral features.
- For long files, slice a representative segment rather than rendering huge full-length plots by default.
- Verify output image/audio files exist before reporting completion.

## Common Pitfalls

1. **Mixing prompt fields.** Hosted music tools often separate style text from lyrics/metatags.
2. **Ignoring hardware limits.** Local generation may need GPU VRAM and version-pinned dependencies.
3. **No artifact verification.** Always check generated WAV/MP3/PNG paths.
4. **Over-tagging songs.** Too many bracket tags can make AI vocals worse.

## Verification Checklist

- [ ] Request classified as writing, generation, or analysis.
- [ ] Tool/model path chosen and prerequisites checked.
- [ ] Output artifact path verified when generating media.
- [ ] Final response includes usage notes and any unverified local constraints.
