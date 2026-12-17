---
name: chuyou-motion-director
description: Direct and validate fast, deterministic Remotion product films made from real webpage captures. Use for 楚游智导 AI timeline design, matched UI transitions, map and feature demos, subtitle-safe motion, or automated pre-render linting.
---

# Chuyou Motion Director

Build competition-ready product films from real UI states. Keep the interface legible, make every transition purposeful, and reject timeline defects before an expensive render.

## Required inputs

Do not start Remotion implementation until these artifacts exist:

1. A keyframe storyboard with entry, main, and exit states for every scene.
2. A source audit identifying duplicate shots, invalid masks, anchor jumps, and subtitle obstruction.
3. A real-page capture manifest with fixed viewport, scale, and integer coordinates.

If one is missing, create it before touching Remotion components.

## Load references

- Always read [references/motion-spec.md](references/motion-spec.md).
- Read [references/remotion-integration.md](references/remotion-integration.md) before creating or editing Remotion code.
- Read [references/qa-contract.md](references/qa-contract.md) before rendering or accepting an output.

## Workflow

### 1. Normalize the coordinate contract

- Use one master canvas and one browser viewport throughout a deliverable.
- Keep capture scale at 1 and place UI layers on integer pixels.
- Record each state’s source asset, crop, anchor, safe areas, and exclusions.
- Use the same page zoom and device scale factor for every capture.

### 2. Author the timeline manifest

Create a JSON timeline before JSX. Every scene must define:

- stable `id`, `startFrame`, and `durationInFrames`;
- distinct real-page `sourceAssets`;
- `entry`, `main`, and `exit` transforms;
- a transition with overlap frames and a named shared anchor;
- subtitle boxes and UI exclusion boxes when text is present.

Keep major shots at 1–3 seconds. A scene may be longer only when it contains several named internal beats.

### 3. Lint before implementation

Run:

```powershell
python scripts/lint_timeline.py path\to\timeline.json
```

Do not continue while any error remains. Warnings require an explicit reason in the timeline manifest.

### 4. Implement frame-driven motion

- Drive all animation with `useCurrentFrame()`.
- Use `interpolate()` with left and right clamp.
- Use the cubic curves in the motion specification.
- Prefer CSS `scale`, `translate`, and `rotate` properties for editable transforms.
- Use named `Sequence` or `TransitionSeries` blocks rather than conditional hard cuts.
- Overlap adjacent scenes and preserve a shared anchor through the overlap.
- Use real captured map and feature states. Do not fabricate map routes to replace missing product UI.
- Keep visual overlays limited to titles, click feedback, masks, and restrained depth treatment.

CSS animations, CSS transitions, Tailwind animation classes, `Math.random()`, runtime timers, and unseeded motion are forbidden.

### 5. Verify stills before full render

Render boundary stills for:

- every entry/main/exit state;
- one frame before and after every scene boundary;
- subtitle-heavy frames;
- the map route, budget, and brand-ending anchors.

Compare them against the storyboard and capture manifest. Fix the source before rendering the full movie.

### 6. Render and run QA

Render H.264/AAC deliverables only after the timeline linter passes. Run all checks in the QA contract. Any failed gate returns the work to the earliest responsible source:

- capture defect → capture script;
- anchor/mask/subtitle defect → timeline or Remotion component;
- black frame/duplicate shot/sync defect → edit and render pipeline.

Re-render and repeat QA until every required gate passes.

## Output discipline

Keep the skill, timeline manifest, capture manifest, audit report, QA report, and exact render commands inside `project-source/`. A final MP4 without these reproducible artifacts is incomplete.

