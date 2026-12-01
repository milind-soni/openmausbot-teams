---
name: figma-implement-motion
description: "Translates Figma motion and animations into production-ready application code. Use when implementing animation/motion from a Figma design — user mentions \"implement this motion\", \"add animation from Figma\", \"animate this component\", provides a Figma URL whose node is animated, or when `get_design_context` returns motion data or instructs you to call `get_motion_context`."
---

# Implement Motion

## Overview

This skill guides translation of Figma animations and transitions into runnable code (motion.dev, CSS keyframes, or framework-specific libraries).

Figma exposes motion through two tools:

- `get_motion_context` — authoritative motion tool. Returns the complete animated-node inventory, precomputed code snippets (CSS `@keyframes` + motion.dev), fallback keyframe bindings when snippets are unavailable, and recursive timeline coordination hints (`timelineCohorts`). **Source of truth for animation data and which node IDs animate.**
- `get_design_context` — the design's **structure**: layout, sizing, assets, styling, Code Connect hints, screenshot context, and sometimes **motion placement markers** on animated elements (`data-node-id`, and on split nodes `data-motion-keys` / `data-motion-wrapper-for` / `data-motion-transform-template`). It may render an animated node as a plain element (`div`, `p`, `span`, etc.) or a motion element (`motion.div`); it does not inline the animation values.

**The two are linked by node id, and that's the whole workflow.** `get_motion_context` tells you which nodes animate and gives the keyframe values, easing, timing, and snippets. `get_design_context` tells you what those nodes look like and where they sit. For every node in `get_motion_context.nodes`, find the matching `data-node-id` in design context and merge the motion into that structure — adding or wrapping a `motion.{tag}` when the structural element is plain. When design context has reused a Figma component, the motion node may also include `fallbackNodeId`; use it only as a fallback after trying the exact `nodeId`.

## Skill Boundaries

- Use this skill when the deliverable is motion code in the user's repository.
- If the user asks to create/edit animations inside Figma itself, switch to [figma-use](../figma-use/SKILL.md) and follow that skill instead.
- This skill currently covers **animations** as emitted by `get_motion_context` (snippets plus fallback keyframe tracks, including preset-authored motion resolved into those forms). Broader interactive variant flows may still need product-specific state handling in code.

## Prerequisites

- Figma MCP server connected and accessible.
- Node ID parsed from the Figma URL the user provides. URL format: `https://figma.com/design/:fileKey/:fileName?node-id=1-2` — extract `fileKey` (the segment after `/design/`) and `nodeId` (the value of the `node-id` query parameter, e.g. `42-15`).
- Target codebase. Motion output format adapts to stack (see [Framework Recommendations](#framework-recommendations)).

## Tool Choice

For motion implementation, use both tools with distinct roles:

| Situation | Tool | Why |
|---|---|---|
| Understanding static structure, assets, styles, Code Connect, or visual layout | `get_design_context` | Gives the component/page code reference and asset URLs you need to place animated nodes correctly. |
| Fetching animation data for any node | `get_motion_context` | Purpose-built for motion and the source of truth for timing, easing, snippets, and keyframes. |
| A node has motion markers (`data-motion-keys`, `data-motion-wrapper-for`) | Markers for split *placement*, `get_motion_context` for *values* | Split markers tell you which tracks go on which element; the keyframes/easing/timing and animated-node inventory come from `get_motion_context`. |

`get_motion_context` accepts `recursive: true` (capped at 500 nodes) when you need descendants' motion in one call.

## Required Workflow

### Step 1: Confirm static design context is available

```
get_design_context(fileKey=":fileKey", nodeId="<node-id>")
```

If `get_design_context` has already been called for this node, reuse that output. If not, call it normally now.

Use it as the **structure of record** — hierarchy, sizing, styling, assets, Code Connect hints, screenshot context, and any motion placement markers it happens to include (Step 3). The animated-node inventory and animation values come from `get_motion_context` (Step 2).

### Step 2: Fetch authoritative motion data

```
get_motion_context(fileKey=":fileKey", nodeId="<node-id>", recursive=true)
```

Response shape (one entry per animated node):

- `codeSnippets` — pre-generated CSS `@keyframes` and motion.dev strings. **Use these directly.** Do not regenerate them from fallback track data.
- `textAnimations` — Always implement these text-group animations. If `codeSnippets` are also present, apply both; the snippet does not replace `textAnimations`.
  - Use `derivedTimingInfo`: each group starts at `startMs + orderPosition * staggerStepMs` and plays for `groupDurationMs`. `startMs` already includes `delayMs`; do not add it again. `presetDurationMs` covers the full staggered sequence, not each group.
  - Compute `orderPosition` from `grouping` and `order`, not always the character index (`CENTER_OUT` starts symmetric pairs together). Convert milliseconds to seconds for Motion.dev, and fit the supplied easing into `groupDurationMs`, including springs.
- `keyframeBindings` — bound keyframe tracks, including preset-derived motion resolved into track data, included only as fallback data when both snippet formats are missing.
- `motionSummary` — one-line-per-field natural-language description of the animation. Present **only when there's no snippet** (keyframe-bindings-only motion codegen couldn't express as CSS/motion.dev). Build from it when present; ignore it whenever a snippet exists.
- `fallbackNodeId` — optional fallback id for matching componentized design context. If `nodeId` is an instance-qualified id such as `I4005:6111;30:8005`, D2R may render the reusable component body with the backing component id instead, such as `4002:3957`. In that case, `fallbackNodeId` is the `data-node-id` to look for if exact `nodeId` lookup fails.

Recursive responses also include `timelineCohorts` — a **top-level** array (not per-node) of nodes sharing one timeline: `{ rootNodeId, durationMs, loopMode: 'once' | 'loop' | 'boomerang', memberNodeIds[] }`. For coordinated multi-node motion, drive all `memberNodeIds` from one shared lifecycle using `durationMs` (÷1000 for seconds) and `loopMode` — don't infer timing from sibling order.

Implementation details that matter for LLMs:

- When a snippet exists, `motionSummary`, `timelineDurationMs`, and `transformOrigin` may be omitted to shrink the payload — the snippet already carries duration + transform-origin (motion.dev `duration` / `style={{ transformOrigin }}`, or CSS `animation` / `transform-origin`) and the cohort carries `durationMs`. A missing field never means "no animation."
- Recursive responses dedupe exact duplicate snippets. A snippet may be replaced with a comment pointing to the first node with identical motion; reuse the same component, variant, class, or constants instead of writing a second animation.
- The MCP server infers CSS vs motion.dev snippets from `clientFrameworks`; if the response only contains one snippet format, adapt that format to the user's stack rather than assuming the other format failed.

### Step 3: Merge static and motion context

- Start from `get_motion_context.nodes`, not from visible `motion.*` tags in the static JSX. **Every returned node is animated.** Match each motion node back to `get_design_context` by exact `nodeId` / `data-node-id` first. If and only if there is no exact match, try `fallbackNodeId` / `data-node-id`. Fall back to node name/type and screenshot position only after both ids fail.
- **Exact id match wins over `fallbackNodeId`.** `fallbackNodeId` points at the backing component id that D2R may emit inside a reusable component. It is shared by every instance of that component. If the exact `nodeId` exists in design context, apply motion there and ignore the fallback. This is critical for root-instance animation: one instance can rotate or move differently from another instance of the same component, and applying that motion to the shared component body would animate all instances incorrectly.
- **Apply each motion node to the matching design-context structure, keyed by `data-node-id`.** The matching `data-node-id` is the structural anchor, not always the final DOM element that receives motion. Use the snippet shape and placement markers to decide whether motion goes on that exact element, a wrapper, an inner element, or an inlined SVG path. `get_design_context` may already emit `motion.{tag}` with values stripped, or it may emit a plain structural element (`div`, `p`, `span`, component root, etc.). If it is plain and the snippet targets the element itself, convert it to the appropriate `motion.{tag}` or add a motion wrapper while preserving the node's text, children, classes/styles, attributes, and `data-node-id`. Load [references/examples-and-anti-examples.md](references/examples-and-anti-examples.md) to see examples of this merging step.
- **Componentized child motion usually matches by fallback.** When design context extracts a Figma instance into a reusable React component, children inside that component body often have backing component ids (`4002:3957`) while motion context reports live instance ids (`I4005:6111;30:8005`). In this case, use `fallbackNodeId` to find the component-body `data-node-id`, but keep the motion scoped to the rendered instance you are implementing. If there are multiple instances and only one has different root motion, exact id matching keeps that per-instance motion separate.
- Split nodes carry a `data-motion-keys` / `data-motion-wrapper-for` marker — see _Handling interleaved transforms_ below.
- **Preserve `display: contents` wrappers — unless the group itself animates.** Layout-transparent group wrappers come through as `contents` (Tailwind `contents`), usually alongside a dead `absolute`/`inset-[…]` (those do nothing on a `contents` box). For a _static_ group, keep `display: contents` and let the children position against the nearest real ancestor — converting the wrapper's `inset` into a positioned box reparents the children to a smaller box, so they render too small / shifted inward. For an _animated_ group (the group node itself has motion), `display: contents` can't carry a transform — replace it with a real positioned wrapper and apply the group motion there. Load [references/gotchas.md](references/gotchas.md) before implementing this case.
- **`get_motion_context` is the complete animated-node inventory.** Some animated nodes render as plain (non-`motion`) elements — component instance roots (plain positioning `<div>`), text (`<p>`), masks — that still carry a `data-node-id`. Walk every node in the motion response and apply its motion to the element with the matching `data-node-id`, wrapping or converting as needed. If an animated node has no element at all in the output (e.g. an animated mask flattened into a static `mask-image`), don't drop it silently — leave a `// TODO: <nodeId> motion unsupported` comment and call it out in your summary.
- If a node appears in motion context but not in the static JSX, add the element needed to represent it — design-context code is a reference, not a complete animation inventory.
- On conflict between design and motion context (timing/easing/animated values), prefer `get_motion_context`.
- **Path-level SVG motion: inline the SVG and animate the real `<path>`.** When `get_motion_context` targets a vector's path (`PATH_TRIM`, `motion.path`, `stroke-dasharray`) but design context renders it as an `<img>`, inline the SVG and apply the snippet to the `<path>`, keeping the layout wrapper. Load [references/svg-and-path-motion.md](references/svg-and-path-motion.md) for the full how-to for this case (motion.path, `pathLength="1"`, wrapper+path layering, CSS path-trim).

#### Handling interleaved transforms

A node with **both** a static base transform and animated transforms is split across nested elements so the two compose correctly instead of fighting: an id-less `motion.div` carrying `data-motion-wrapper-for="<nodeId>"` (the OUTER wrapper) wraps a static-transform div (e.g. `rotate-45` + `hypot()` sizing — or the wrapper itself carries `data-motion-transform-template="<css>"`) which wraps the INNER node (`data-node-id`). Keep the `wrapper > static-transform div > inner` nesting — collapsing it breaks sizing and the base transform.

- **Place tracks by `data-motion-keys`.** The wrapper's `data-motion-keys` (transform tracks — `x`/`y`/`rotate`/`scaleX`/`scaleY`/`skewX`) go on the OUTER wrapper; the inner element's `data-motion-keys` go on the INNER element. A snippet's `scale` key represents both `scaleX` and `scaleY`, so place it on the wrapper when the wrapper lists both axes.
- **Re-apply a `data-motion-transform-template`.** If the wrapper carries one, put its CSS before the animated transform. Preserve any snippet `transformTemplate` and forward both arguments: `transformTemplate={(values, generated) => "<css> " + snippetTemplate(values, generated)}`. Native local snippets use `(_, generated)` and need that generated transform string; keep their emitted `transformOrigin`. Templates that place pivots explicitly use `transformOrigin: '0 0'`: for those, prefix `"translate(50%, 50%) <css> translate(-50%, -50%) "` so the wrapper CSS still pivots about its centre. Keep the snippet template in either case; replacing it with `generated` would lose an explicit transform chain.
- **Offset the animated transform by the static base (avoid double rotation).** `get_motion_context` gives the node's _absolute_ transform, which already includes whatever static base those divs apply. A `rotate` snippet of `[45, 125, 125]` over a `rotate-45` base means the wrapper animates the **offset** `[0, 80, 80]` (= absolute − 45), not the absolute — else the 45° applies twice and the element sits at 90° at rest. Tracks with no static base (e.g. `x`/`y` starting at 0) pass through unchanged. See the interleaved-transform example.
- **Keep layout transforms separate from Motion transforms.** For every `motion.*` element that animates `rotate`, `scale`, or `skew`, verify it does not also rely on Tailwind layout transforms such as `-translate-x-1/2` or `-translate-y-1/2` for centering/positioning. Those utilities share the CSS `transform` property that Motion.dev writes inline, so Motion's transform can erase the layout translate. If both are needed, split the element into a static layout wrapper carrying the centering/positioning transform and an inner `motion.*` element carrying animated rotate/scale/opacity, or encode the layout offset in Motion itself (`x: "-50%"`) and keep it present for every keyframe.

### Step 4: Apply the motion in code

- **motion.dev present in snippets?** Use the motion.dev code verbatim for React targets. Import from `motion/react` — unless the codebase already uses another motion library (Framer Motion, React Spring, GSAP), in which case adapt the snippet to it. Load [references/framework-recommendations.md](references/framework-recommendations.md) when adapting to another stack or choosing a library.
- **CSS keyframes present?** Use for vanilla/non-React targets, or when the codebase has no React motion library.
- **No snippets (keyframe-bindings-only)?** Build equivalent motion.dev/CSS from `keyframeBindings` + `motionSummary`, taking loop timing from the cohort's `durationMs` / `loopMode` and reading `transformOrigin` / duration from the structured fields. Rare — snippets are normally present, including for SwiftUI/iOS (which get the CSS format).

### Step 5: Validate

- Read the component's existing motion imports/conventions before adding new ones. If the user already uses Framer Motion / React Spring / anime.js, adapt rather than forcing motion.dev.
- Spot-check one animation runs end-to-end (reload, observe, iterate) before batching changes across many nodes.
- Load [references/gotchas.md](references/gotchas.md), which covers specific bugs and edge cases seen in Figma motion output, and correct any such cases in the generated code.

## Critical Rules

These are the general principles. Specific gotchas (rotation pivots, HOLD semantics, color interpolation, etc.) live in the categorized [references](#references). When a linked reference is mentioned in this skill text and the situation applies, load that file before continuing.

1. **Respect the tool's output's *values*, not its layout.** Preserve the exact timing, easing, keyframe values, and `transformOrigin` from `codeSnippets` — don't regenerate them from `keyframeBindings` or the structured fields when snippets exist (regenerating loses fidelity on custom bezier easings, spring approximations, and overshoot values). `transformOrigin` is **per element**: apply each scaling/rotating node's own — including nested scalers, not just the outer wrapper — or the element pivots from the default center and grows/spins from the wrong corner (see the per-element-`transformOrigin` example). Keep the snippet's own `style.transformOrigin` even when it has a `transformTemplate`: explicit pivot templates use `'0 0'`, while native local templates retain the node's origin. But the snippet is one node's data, not a copy-paste template: when many nodes share it, factor it per Rule 7 instead of pasting the block N times.
2. **Match the user's existing motion stack.** Read the component's imports and any sibling animations before adding dependencies. If the user already has Framer Motion, React Spring, anime.js, GSAP — adapt the output to their stack rather than forcing motion.dev.
3. **Honor `prefers-reduced-motion`.** Any motion added must soften or disable under `@media (prefers-reduced-motion: reduce)` — typically skip the `animate` (render the initial/resting state) or cut the duration to near-zero. This is an accessibility default, not an opt-in.
4. **Validate one animation end-to-end before batching.** Build, reload, and watch one full timeline loop — confirm each animated node appears at the time its keyframe track says it should. "Renders without error" is not "renders correctly." Motion failures compound when you batch — a wrong easing on one node is easy to spot; the same bug across twenty nodes is hours of untangling.
5. **Don't fabricate motion.** If a node has no motion data in the response, leave it static. Do not borrow easing/duration defaults from elsewhere in the design, and do not auto-animate "because the rest of the component is animated."
6. **Download assets and reference local files.** `get_design_context` / `get_motion_context` return assets as expiring URLs (`/api/mcp/asset/...`), often SVG. Download each asset into the project with `curl -L` and reference the downloaded file, or inline its contents (e.g. inline the SVG and render via `NSImage(data:)` on SwiftUI). Do not reference the temporary asset URLs in application code. For path-level SVG motion, inline the SVG and animate the real path instead of leaving it behind an `<img>`. Don't pass downloaded SVG files to the `Read` tool as images: SVG isn't a supported image format, so the read can fail or stall.
7. **Factor out repeated motion — never copy-paste the snippet per element.** Many nodes usually share the *same* animation differing only by a stagger delay, offset, or target value. Implement the shared motion **once** — a reusable animated component or a `variants` object parameterized by the values that vary — render from a mapped array (`items.map(...)`), and pull repeated literals (durations, easing arrays, offsets) into named constants. The animation's *values* stay verbatim from the snippet (Rule 1); the *code* stays DRY. The same transition object pasted 15+ times (800 lines that should be 150) is a low-quality result — fidelity and maintainability are both graded.

## Framework Recommendations

Rule 2 covers the general posture: prefer the user's existing stack. When none exists, defaults:

- **React**: [motion.dev](https://motion.dev) (the `motion` package). The tool returns motion.dev code directly — use it.
- **Vanilla / non-React web**: CSS `@keyframes` with `animation` shorthand, returned directly by the tool.
- **SwiftUI**: Native `.animation(...)` modifiers, translated from the **CSS** snippet (`get_motion_context` emits no SwiftUI code, but SwiftUI/iOS clients still get the CSS format; fall back to `keyframeBindings` / `motionSummary` / cohort only when snippet-less). **Use only real SwiftUI APIs** — no modifier takes a Figma/CSS easing directly, so load [references/framework-recommendations.md](references/framework-recommendations.md#swiftui-translation), map the easing to its SwiftUI equivalent, and verify rather than invent. This path is evolving; confirm with the user if unsure.

**For established effect classes, prefer a library over hand-rolled CSS.** Effects like glass/glassmorphism, confetti, particle systems, physics-based interactions, and scroll-linked motion have battle-tested library implementations that handle cross-browser quirks, accessibility, and performance far better than generated keyframes. Load [references/framework-recommendations.md](references/framework-recommendations.md) for the full library-by-effect-class table. Surface these as recommendations, not mandates — the user decides.

## Examples

Load [references/examples-and-anti-examples.md](references/examples-and-anti-examples.md) when you need worked examples or failure patterns. It covers the simple merge flow, plain text elements that need `motion.*` added, interleaved static+animated transforms, SVG path-level motion, and anti-examples for DOM rebuilding, node-id/position drift, and missing per-element `transformOrigin`.

## References

Six deep dives, fetched on demand. General frontend concerns (performance, units, accessibility mechanics) are handled by the critical rules above — these references focus on Figma-specific signal only. If this skill names one of these files in an inline instruction, load that file before continuing with that part of the task.

- [references/examples-and-anti-examples.md](references/examples-and-anti-examples.md) — worked examples and failure patterns. Load when applying the merge workflow, handling interleaved transforms, or checking whether a generated implementation has rebuilt the DOM, swapped node positions, or dropped `transformOrigin`.
- [references/gotchas.md](references/gotchas.md) — Figma-specific motion bugs and their fixes. Rotation/scale origin on nested groups, HOLD easing semantics, CUSTOM_SPRING preservation, independent axis scaling ambiguity, color interpolation. Load when troubleshooting unexpected runtime behavior. **Always load [references/motion-lint-rules.md](references/motion-lint-rules.md) alongside this file** — gotcha entries reference specific lint rules that must be surfaced to the user.
- [references/svg-and-path-motion.md](references/svg-and-path-motion.md) — implementing motion that targets an SVG vector path (inline the asset, `motion.path`, `pathLength="1"`, wrapper+path layering, CSS path-trim). Load when a vector's snippet targets the path, not a wrapper transform.
- [references/framework-recommendations.md](references/framework-recommendations.md) — motion.dev, CSS keyframes, SwiftUI defaults, library-by-effect-class table (glass, confetti, particles, physics, scroll-linked). Load before hand-rolling an effect.
- [references/unsupported-and-fallbacks.md](references/unsupported-and-fallbacks.md) — Figma motion features that don't export cleanly today (text animations, path animations, masks/booleans, variants/transitions). Includes video/lottie fallback guidance. Load when the tool response seems incomplete. **Always load [references/motion-lint-rules.md](references/motion-lint-rules.md) alongside this file** — unsupported entries reference specific lint rules that must be surfaced to the user.
- [references/motion-lint-rules.md](references/motion-lint-rules.md) — Linting rules: known export limitations (errors and warnings) that must be surfaced to the user. Load when generating motion code to check whether any active limitations apply.

---

# Helper file: references/examples-and-anti-examples.md

# Examples and Anti-Examples

Worked end-to-end examples, each pairing the `get_design_context` structure with the `get_motion_context` data (joined by `data-node-id`) and the resulting code.

## Simple example

A single element with all of its motion on one tag. `get_design_context` gives the structure; `get_motion_context` gives the animation for that node id:

```tsx
// get_design_context — structure
<div data-node-id="1:379">
  <motion.div data-node-id="1:380"> <img src={imgVector} /> </motion.div>
</div>

// get_motion_context for 1:380 — animation
<motion.svg initial={{ rotate: 0, scale: 1 }} animate={{ rotate: [0, 360], scale: [1, 2] }}
  transition={{ duration: 10, ease: [0.5, 0, 0.5, 1], repeat: Infinity }} />
```

Merge the snippet's `initial`/`animate`/`transition` onto the node's element, keeping its structure — declaratively, values straight from the snippet:

```tsx
<div data-node-id="1:379">
  <motion.div
    data-node-id="1:380"
    initial={{ rotate: 0, scale: 1 }}
    animate={{ rotate: [0, 360], scale: [1, 2] }}
    transition={{ duration: 10, ease: [0.5, 0, 0.5, 1], repeat: Infinity }}
  >
    <img src={imgVector} />
  </motion.div>
</div>
```

## Plain text element example

Some animated nodes have no `motion.*` marker in `get_design_context`. Treat `get_motion_context` as the source of truth: if it returns motion for a node id, find the matching `data-node-id` in the static structure and make that element motion-capable without changing its text, spans, classes, or attributes.

```tsx
// get_design_context — plain text element, NO motion marker, yet 16:2894 animates
<p
  data-node-id="16:2894"
>
  <span>{`+4.3% `}</span>
  <span>vs last week</span>
</p>

// get_motion_context for 16:2894 — scale animation
<motion.div
  initial={{ scaleX: 1, scaleY: 1 }}
  animate={{ scaleX: [1, 1.18, 1, 1], scaleY: [1, 1.18, 1, 1] }}
  transition={{
    scaleX: { duration: 2, times: [0, 0.175, 0.375, 1], ease: ["easeOut", "easeInOut", "linear"], repeat: Infinity },
    scaleY: { duration: 2, times: [0, 0.175, 0.375, 1], ease: ["easeOut", "easeInOut", "linear"], repeat: Infinity },
  }}
/>
```

```tsx
// result — keep the text structure, convert the matching element to motion.p
<motion.p
  data-node-id="16:2894"
  initial={{ scaleX: 1, scaleY: 1 }}
  animate={{ scaleX: [1, 1.18, 1, 1], scaleY: [1, 1.18, 1, 1] }}
  transition={{
    scaleX: { duration: 2, times: [0, 0.175, 0.375, 1], ease: ["easeOut", "easeInOut", "linear"], repeat: Infinity },
    scaleY: { duration: 2, times: [0, 0.175, 0.375, 1], ease: ["easeOut", "easeInOut", "linear"], repeat: Infinity },
  }}
>
  <span>{`+4.3% `}</span>
  <span>vs last week</span>
</motion.p>
```

If the target framework or DOM semantics make `motion.p` awkward, wrap the `<p>` in a layout-neutral `motion.div` instead — but keep the `data-node-id` associated with the animated node and do not rewrite the spans or text content.

## Interleaved transform example

A vector with a static 45° base rotation *and* an animated rotate/translate. `get_design_context` nests three layers — an animated wrapper, a static-transform + sizing div, and the node — and the wrapper carries the markers:

```tsx
// get_design_context (layout classes trimmed; the static rotate-45 + hypot sizing are the point)
<motion.div
  data-motion-wrapper-for="1:356"
  data-motion-keys="rotate,x,y" {/* all the motion lives on this wrapper */}
>
  <div className="rotate-45 w-[hypot(…)] h-[hypot(…)]"> {/* static rotation + sizing — NOT a motion node */}
    <div data-node-id="1:356"> <img src={imgVector} /> </div>
  </div>
</motion.div>

// get_motion_context for 1:356 — ABSOLUTE (rotate starts at the 45° base)
animate={{ rotate: [45, 125, 125], x: [0, 200, 200], y: [0, 0, 0] }} transition={{ … }}
```

Keep all three layers and put the wrapper's tracks (`rotate,x,y`) on the wrapper — but the middle div *already* applies the 45° statically, and `get_motion_context`'s `rotate` is absolute (also starts at 45). Subtract the base so the wrapper animates the **offset** (`[0, 80, 80]` = `[45,125,125] − 45`); `x`/`y` have no static base so they pass through:

```tsx
<motion.div
  data-motion-wrapper-for="1:356"
  initial={{ rotate: 0, x: 0, y: 0 }}
  animate={{ rotate: [0, 80, 80], x: [0, 200, 200], y: [0, 0, 0] }} {/* rotate offset by the 45° base */}
  transition={{ /* from the snippet */ }}
>
  <div className="rotate-45 w-[hypot(…)] h-[hypot(…)]"> {/* static 45° base + sizing — kept verbatim */}
    <div data-node-id="1:356"> <img src={imgVector} /> </div>
  </div>
</motion.div>
```

Two misses to avoid: (1) collapsing the middle `rotate-45` + sizing div — the vector then sizes to the wrapper's box (too big) and loses its base rotation; (2) putting the absolute `rotate: [45, …]` on the wrapper on top of that static 45° — it double-rotates to 90° at rest. Keep every static div, and offset the wrapper's animated transform by whatever base those divs apply.

## SVG example

Path-level motion — inline the SVG asset and animate the real `<path>`. Two independent questions decide where the motion goes: does the **wrapper transform** animate (→ inlined `<svg>` becomes `motion.svg`) and does the **path geometry** animate (→ inlined `<path>` becomes `motion.path`). They compose.

The case to internalize: a node that is a **plain `<div>` with no motion marker** in `get_design_context` but still animates — because the motion targets the path *inside* the opaque `<img>`, which the markers can't see. Only `get_motion_context` reveals it, so walk every node there:

```tsx
// get_design_context — plain div, NO motion marker, yet 1:51 animates
<div data-node-id="1:51"><img src={imgVector2} /></div>

// get_motion_context for 1:51 — a bare motion.path (path-trim draw)
<motion.path pathLength={1} initial={{ strokeDasharray: '0 1', strokeDashoffset: 0 }}
  animate={{ strokeDasharray: ['0 1', '1 1', '1 1'] }}
  transition={{ duration: 2, ease: 'linear', times: [0, 0.75, 1], repeat: Infinity }} />
```

```tsx
// result — inline the SVG; svg stays plain, only the <path> becomes motion.path
<div data-node-id="1:51">
  <svg viewBox="0 0 341.469 102.312">
    <motion.path
      d="M15.7347 82.6128…" pathLength={1}
      initial={{ strokeDasharray: '0 1', strokeDashoffset: 0 }}
      animate={{ strokeDasharray: ['0 1', '1 1', '1 1'] }}
      transition={{ duration: 2, ease: 'linear', times: [0, 0.75, 1], repeat: Infinity }}
    />
  </svg>
</div>
```

Full worked set — wrapper-only (`motion.svg` opacity), path-only (above), and both layers together — with the inlining mechanics (`pathLength="1"`, preserving `<defs>`, wrapper+path layering): [svg-and-path-motion.md#worked-examples](svg-and-path-motion.md#worked-examples).

## Anti-example: don't rebuild the DOM

`get_design_context` is the structure of record — here a wrapper node around the vector (classNames trimmed; the point is the hierarchy and the ids):

```tsx
<div data-node-id="1:347">
  <motion.div data-node-id="1:348"> {/* the animated node */}
    <img src={imgVector} />
  </motion.div>
</div>
```

`get_motion_context` is the animation for node `1:348` (a `skewX` on the vector):

```jsonc
{ "nodeId": "1:348", "codeSnippets": { "motionDev":
  "<motion.svg initial={{ skewX: 0 }} animate={{ skewX: [0, 28.648, 28.648] }} transition={{ skewX: { duration: 10, times: [0, 0.3, 1], ease: [[0.5, 0, 0.5, 1], 'linear'], repeat: Infinity } } }} />" } }
```

What NOT to do — flatten the tree and animate one element:

```tsx
// ❌ the 1:348 wrapper is gone, data-node-ids dropped, motion put straight on the img
<div>
  <motion.img src="/vector.svg" initial={{ skewX: 0 }} animate={{ skewX: [0, 28.648, 28.648] }} transition={/* … */} />
</div>
```

Why it's wrong: `get_design_context` already gives the correct DOM — keep its hierarchy and `data-node-id`s, and layer the motion *onto* that tree. The `motion.div` wrapper (`1:348`) must survive; the only change is inlining the vector as an `<svg>` (the snippet returns `motion.svg`, so animate the inlined svg, not an `<img>`) and attaching the snippet's `initial`/`animate`/`transition` verbatim.

## Anti-example: keep each node's position bound to its id

A rotating group with two mirror-image copies of a vector — a left and a right one. `get_motion_context` animates the group *and* the RIGHT copy (`1:245`). `get_design_context` puts each copy where it belongs via its `inset` (Tailwind `inset-[top right bottom left]`, so the 4th value is the left edge):

```tsx
<motion.div data-node-id="1:243"> {/* group — rotates, so both children rotate with it */}
  <motion.div className="inset-[8.53%_4.32%_8.3%_52.53%]" data-node-id="1:245"> {/* left edge 52.53% = RIGHT; also rotates */}
    <img src={imgVector1} />
  </motion.div>
  <div className="inset-[8.53%_52.45%_8.3%_4.4%]" data-node-id="1:246"> {/* left edge 4.4% = LEFT; static */}
    <img src={imgVector2} />
  </div>
</motion.div>
```

What NOT to do — swap the two siblings' positions while transcribing:

```tsx
// ❌ 1:245 (the animated node) given the LEFT inset, 1:246 given the RIGHT inset
<motion.div style={{ left: "4.4%", right: "52.53%" }} data-node-id="1:245"> … </motion.div> {/* now on the left */}
<div        style={{ left: "52.45%", right: "4.32%" }} data-node-id="1:246"> … </div>        {/* now on the right */}
```

The motion still attaches to the right node id (`1:245`), but its position drifted to the sibling's — so the WRONG copy does the extra rotation. Mirror-image pairs (left/right, top/bottom) are exactly where this slips.

Why it's wrong / do instead: take every node's values from `get_design_context` — position, sizing, structure, attributes, text — and keep them bound to the SAME `data-node-id` the motion targets. `get_design_context` is the source of truth for everything except the animation; only the motion values come from `get_motion_context`. Keep the *values* verbatim, but adapt the styling *format* to the target project — `get_design_context` returns React + Tailwind as a reference, so convert the Tailwind classes to the project's styling (e.g. inline styles / its CSS) when it has no Tailwind, without changing what they encode. Don't infer placement from element order or `data-name`, and don't re-derive any value — the animated node must keep its own design-context output, or the right motion plays on the wrong element.

## Anti-example: `transformOrigin` is per element

A scaling icon where `get_motion_context` returns a `transformOrigin` on _each_ scaling node — here both the outer group and the inner icon grow from the bottom-right:

```tsx
<motion.svg data-node-id="1:3576" style={{ transformOrigin: '100% 100%' }} animate={{ scaleX: [0,1,1], scaleY: [0,1,1] }} … />
<motion.svg data-node-id="1:3577" style={{ transformOrigin: '100% 100%' }} animate={{ scaleX: [0,0,1,1], scaleY: [0,0,1,1] }} … />
```

What NOT to do — apply `transformOrigin` to the outer element but forget the nested one:

```tsx
<motion.div data-node-id="1:3576" style={{ transformOrigin: "100% 100%" }} animate={{ scaleX: [0,1,1], scaleY: [0,1,1] }}>
  {/* ❌ no transformOrigin → defaults to center 50% 50%, so this icon grows from the wrong corner */}
  <motion.div data-node-id="1:3577" animate={{ scaleX: [0,0,1,1], scaleY: [0,0,1,1] }}>
    …
  </motion.div>
</motion.div>
```

Apply each node's own `transformOrigin` (`100% 100%` on both here) so every scaler grows from the corner the snippet specifies. A scale or rotate with no `transformOrigin` pivots from the default center — the growth/spin starts at the wrong corner even though the keyframe values are correct.


---

# Helper file: references/framework-recommendations.md

# Framework Recommendations

When to use which motion library, and when to reach for a specialized library for a specific effect. Everything here is a **recommendation**, not a mandate — defer to the user's existing stack.

## Default motion frameworks

| Target | Default | Why |
|---|---|---|
| React | [motion.dev](https://motion.dev) (the `motion` package) | Tool emits motion.dev code directly. Supports keyframes, springs, scroll-linked, gesture, layout transitions. |
| Vanilla / non-React web | CSS `@keyframes` with `animation` shorthand | Tool emits CSS directly. No runtime cost. |
| SwiftUI | Native `.animation(...)` modifiers, `withAnimation`, `matchedGeometryEffect` | Tool does not emit SwiftUI code; translate from preset/keyframe data — use only real SwiftUI APIs and map easing per [SwiftUI translation](#swiftui-translation). Path is evolving — confirm with user if uncertain. |
| Android (Compose) | `animate*AsState`, `Animatable`, `updateTransition` | Tool does not yet emit Compose code; translate from preset data. |

If the user's codebase already uses Framer Motion, React Spring, GSAP, anime.js, or a similar library, **adapt the output to that library** rather than pulling in motion.dev. Check imports in the target file before suggesting a new dependency.

## SwiftUI translation

`get_motion_context` does not emit SwiftUI code — you translate from the preset/keyframe data. Two rules:

**1. Emit only SwiftUI APIs that exist.** There is no SwiftUI modifier that takes a Figma (or CSS) easing type directly, so don't reach for an invented convenience method — map to the real animation surface, and verify against Apple's documentation if you're unsure a method exists:

- Timing curves: `.linear(duration:)`, `.easeIn` / `.easeOut` / `.easeInOut(duration:)`, `.timingCurve(_:_:_:_:duration:)`
- Springs: `.spring(duration:bounce:)`, `.interpolatingSpring(mass:stiffness:damping:initialVelocity:)`
- Multi-stop keyframes (iOS 17 / macOS 14+): `KeyframeAnimator` / `KeyframeTimeline` with `LinearKeyframe`, `CubicKeyframe`, `SpringKeyframe`, `MoveKeyframe`

**2. Map the emitted easing to its SwiftUI equivalent.** Translate the easing the tool actually emits (a `cubic-bezier(...)` / `step-end` string, or a spring descriptor) — not a guessed name. These are intended equivalents, not guaranteed-exact transforms:

| Emitted easing | SwiftUI | Notes |
|---|---|---|
| `linear` | `.linear(duration: d)` | Exact. |
| `cubic-bezier(x1, y1, x2, y2)` (Figma BEZIER) | `.timingCurve(x1, y1, x2, y2, duration: d)` | Copy the four control points verbatim. Overshoot curves (points outside `[0,1]`) pass through, but eyeball the result. |
| spring (Figma SPRING / CUSTOM_SPRING) | `.spring(duration: d, bounce: b)` | Figma motion spring reads include `bounce` only. Prefer the emitted bounce value for SwiftUI. If you are starting from physical spring constants, use `figma.motion.physicalSpringToNormalized({ mass, stiffness, damping })` before writing Figma motion. |
| `step-end` (Figma HOLD) | No timing curve — hold the previous value, then snap at the segment boundary (apply the change with `.animation(nil)` / instant, or in `KeyframeAnimator` repeat the value then `MoveKeyframe`). | Mirrors the CSS `step-end` mapping in [gotchas.md](gotchas.md). |

After translating, **verify one animation end-to-end** (SKILL Critical Rule 4) — especially spring feel, which is the most likely to drift across parameterizations.

## Library-by-effect-class

For these effect classes, prefer a well-known library over hand-rolled keyframes. These effects have browser quirks, accessibility considerations, and performance edges that are hard to get right by hand — and that a library handles for you.

| Effect class | Preferred libraries | Notes |
|---|---|---|
| **Glass / glassmorphism** | CSS `backdrop-filter` first; reach for library only for refractive/liquid effects | Simple glass (blur + transparency + border) is a handful of CSS properties. Fancy liquid/refractive glass often needs WebGL or a specialized library. |
| **Confetti / particle bursts** | [`canvas-confetti`](https://github.com/catdad/canvas-confetti), [`react-confetti`](https://github.com/alampros/react-confetti), [`party-js`](https://party.js.org/) | Trying to recreate in keyframes produces 50+ lines of CSS with poor browser compatibility. One-liner with the library. |
| **Persistent particle systems** | [`tsParticles`](https://particles.js.org/), or `three.js` / `react-three-fiber` for 3D | Backgrounds, snow, embers, etc. Hand-rolled keyframes can't fake volume and depth well. |
| **Scroll-linked motion** | `motion/react`'s `useScroll` + `useTransform`; GSAP `ScrollTrigger` for complex sequences | Scroll-linked requires IntersectionObserver or RAF plumbing. Both listed libraries wrap this correctly including resize handling. |
| **Text reveal / typewriter / per-character animation** | [`splitting.js`](https://splitting.js.org/), `motion/react` `<TextReveal>` pattern, `anime.js` text plugins | Hand-rolling per-character animation is fragile (breaks on ligatures, RTL, dynamic content). |
| **SVG path morphing** | GSAP `MorphSVGPlugin`, [`flubber`](https://github.com/veltman/flubber), `motion/react` path utilities | Interpolating between arbitrary SVG paths is nontrivial math. Libraries handle point-count mismatch. |
| **SVG path drawing (stroke reveal)** | `motion/react` `<motion.path>` + `pathLength`; GSAP `DrawSVGPlugin`; plain CSS `stroke-dasharray`/`stroke-dashoffset` for simple cases | Simple stroke reveal is a CSS one-liner; complex or segment-synced needs a library. |
| **Drag / gesture interactions** | `motion/react`'s `drag` prop; `@use-gesture/react` | Touch/pointer handling across devices is a mess. These libraries normalize it. |
| **Spring physics** | Use the user's existing motion library's spring primitive — never hand-roll as cubic-bezier | `motion.dev`, `react-spring`, `framer-motion` all have spring primitives. Approximating as bezier loses the physics model. |

## Anti-patterns

- **Don't recreate `backdrop-filter` with nested filters or canvases** when the browser supports it natively. Safari still has partial support on some OS versions — feature-detect, don't polyfill with DOM tricks.
- **Don't chain 50+ CSS `@keyframes` to fake particles.** If the effect requires dozens of independently-moving elements, reach for canvas or a particle library.
- **Don't approximate a spring with a cubic-bezier** unless the user explicitly asks. Springs are physics; beziers are shape. The feel is different and the tool's output will preserve the distinction.
- **Don't add `will-change: transform` to everything.** It forces GPU layer promotion and hurts memory. Apply only to elements actively animating, and remove after.

## Related

- Back to [../SKILL.md](../SKILL.md)
- [gotchas.md](gotchas.md) for specific Figma motion bugs
- [unsupported-and-fallbacks.md](unsupported-and-fallbacks.md) for features without clean export paths


---

# Helper file: references/gotchas.md

# Figma Motion Gotchas

Specific bugs and edge cases seen in Figma motion output. Consult when runtime behavior doesn't match the design, or when the tool's `codeSnippets` are missing and you need to hand-roll.

Everything here is **Figma-specific** — general CSS/animation wisdom is not repeated. If a behavior is standard browser motion, it's not in this file.

> **User-facing messaging lives in [motion-lint-rules.md](./motion-lint-rules.md).** This file covers technical workarounds only. When you encounter one of these issues, check the lint rules for the appropriate severity and message to surface.

## HOLD easing is `steps(1, jump-end)`, not linear

**Symptom**: A HOLD-eased track renders as a linear ramp instead of holding the previous keyframe value until the exact boundary.

**Why**: HOLD preserves the previous keyframe's value until the segment boundary, then snaps. The correct CSS equivalent is `steps(1, jump-end)` (also spelled `step-end`). Substituting `linear` or a cubic-bezier approximation produces a visible ramp.

**Fix**: Use the tool's emitted easing verbatim — it will be `step-end` / `steps(1, jump-end)` for HOLD. Do not approximate.

**Edge case**: On the *final* segment, HOLD preserves the last keyframe value (i.e. the end state persists). This is a Figma convention — don't "fix" it by substituting the previous keyframe's value.

## Duration-0 animations should be skipped entirely

**Symptom**: Emitting a motion.dev or CSS `@keyframes` block with `duration: 0` can cause unexpected opacity flashes or layout jumps at mount.

**Why**: Fade with duration 0 previously rendered opacity unexpectedly; the fix collapses zero-duration segments to an instantaneous state change.

**Fix**: If a keyframe track has duration 0, apply the final state as a static style — do not emit an animation block. Motion libraries vary in their duration-0 handling, so be conservative.

## Animated mask layers: position works, mask properties don't

**Symptom**: A design with animated groups behind a mask layer positions correctly (the mask follows the group as it animates), but the mask's own properties — mask size, image, position — aren't animatable.

**Why**: Mask positioning during group animation is handled in `sites-runtime/src/attributes/masks.ts`. However, there is no code path that animates the mask *itself* as a property; no keyframe tracks target mask-size or mask-position.

**Fix**: If the user's intent is to animate the mask image/size/position itself, surface this as unsupported. Animating a *masked* group is fine.

## Animation on Groups which emit as display: contents

**Symptom**: The motion payload shows valid group-level transforms (for example `TRANSLATION_X`, `SCALE_XY`, or `OPACITY` on a Figma group), but the generated app appears static or only partially animated. This often shows up on Group nodes: the payload had correct keyframes, but the React tree emitted wrappers with `className="... contents ..."`, so scale/translation did not reliably affect the visible children.

**Why**: CSS `display: contents` removes the element's own layout box. Transform, scale, rotation, opacity, and transform-origin semantics need an actual rendered box to operate predictably. Figma groups can have a visual bounding box, but a generated `display: contents` wrapper does not. Applying motion to that wrapper either becomes a no-op or affects descendants differently from Figma's group-level transform.

**Fix**: Do not attach motion transforms to a `display: contents` wrapper. When a Figma group has motion, emit or insert a real wrapper element with `position: absolute`/explicit bounds (or another layout-preserving display value) and apply the group motion to that wrapper.

This applies only when the **group itself animates**. A _static_ `display: contents` wrapper (no motion on the group) must be **preserved as-is** — see SKILL.md Step 3, "Preserve `display: contents` wrappers" — because converting it into a positioned box reparents its children to a smaller box and shrinks them. So: static contents wrapper → keep it; animated group that emitted as contents → replace it with a real box.

Introducing a real wrapper must not change the static layout. Preserve the Figma node's visual bounds and coordinate space relative to the same parent, keep child offsets visually unchanged after reparenting into the wrapper, and set explicit width/height when transform origin or child positioning depends on the wrapper box. Verify the static frame still matches before judging motion fidelity; a wrapper with correct keyframes but wrong bounds can make the motion look like an export bug.

**Lint rule:** "Groups get display: contents — Warning" in [motion-lint-rules.md](./motion-lint-rules.md).

## Motion transform overrides class-based layout transforms

**Symptom**: An element positioned with a class transform, such as Tailwind `left-1/2 -translate-x-1/2`, jumps off-center or loses its centering once rotate/scale motion is applied. At the end state, the computed transform may settle to `none` even though the layout class is still present.

**Why**: Tailwind translate utilities and Motion.dev rotate/scale/skew animations both write the CSS `transform` property. Motion writes an inline transform, which has higher priority than the class-generated transform. When Motion's animated transform becomes identity (`rotate(0) scale(1)`), it may still serialize as `transform: none`, wiping out the class-based translate.

**Fix**: Split layout transforms from animated transforms. Put static centering/positioning transforms on a non-motion wrapper, then put Motion's rotate/scale/opacity props on an inner element. If the offset is itself part of the animation layer, encode it in Motion (`x: "-50%"`, `y: "-50%"`) and preserve that offset across all keyframes. Do not rely on class-based `translate-*` utilities on the same element that Motion controls via `rotate`, `scale`, `skew`, `x`, or `y`.

## Color interpolation happens in RGB by default

**Symptom**: An animated color transition from saturated red → saturated blue passes through muddy gray rather than purple.

**Why**: Naive RGB interpolation produces the gray midpoint. Perceptually correct paths require OKLCH or HSL interpolation, which motion.dev supports via `color-interpolation-filters` or explicit color-space hints.

**Fix**: If the tool emits a color interpolation hint, use it. For hand-rolled color animations, prefer OKLCH interpolation when the endpoints are saturated and visually distant.

## Rotation pivot may land on the wrong side of the element

**Symptom**: A rotation animation is generated faithfully from `codeSnippets`, but the animated element never appears on-screen — it orbits below or above the viewport for the entire loop. Common on orbiting-body / satellite patterns where multiple elements share a rotational pivot but have different starting positions.

**Why**: Figma encodes `transformOrigin.y` as a positive scalar relative to element height (e.g. `3.098` ≈ "pivot at 309.8% of element height from top"). The runtime resolves it against the parent frame to a single scene point shared by sibling animations. The exported `transform-origin: x% y%` doesn't carry that resolution: when the element sits *below* the conceptual pivot in scene Y, the literal CSS value places the pivot even further below, and the orbit ends up entirely off-screen.

**Fix**: If a rotation animation's element is never on-screen during the loop, try negating `(transformOrigin.y - 1) * 100%` as the CSS Y. For `transformOrigin.y = 3.098`, that's `-209.8%`. Verify by watching one full loop. This is a debugging check, not a definitive rule — the underlying resolution logic isn't fully documented.

## Static assets bake the t=0 state of animated properties

**Symptom**: An element with an opacity (or transform) animation that *starts* at zero / off-screen ships as a permanently-invisible asset. Animating the parent's opacity back to 1 doesn't recover visibility — multiplied by the SVG group's baked `opacity="0"`, the product stays 0.

**Why**: Figma's asset exporter renders the design at timeline t=0 and serializes the result. Properties animated from an invisible initial state (opacity 0, off-canvas translate, scale 0) are present in the static asset.

**Fix**: When an animated element renders blank despite a correct opacity animation, inspect the asset bytes (`curl <asset-url>`) and check for hardcoded `opacity` / `transform` on the root group. Either inline the SVG with the static values stripped, or move the opacity animation onto a wrapper element whose initial state is `opacity: 1`.

## Performance

- Apply `will-change` only to elements that are actively animating, not everywhere — it forces GPU layer promotion and costs memory.
- Never approximate a spring as a cubic-bezier. Springs are physics; beziers are shape, and the feel differs. For a 2-keyframe track use Motion.dev's `type: "spring"`; for 3+ keyframes keep the baked easing array.

## Don't preserve these: no known issues

If the tool returns `codeSnippets`, trust them. The gotchas above describe cases where (a) the tool doesn't emit snippets, (b) the runtime has a known limitation, or (c) the LLM is adapting snippets to a different library and needs to preserve non-obvious semantics.

## Related

- Back to [../SKILL.md](../SKILL.md)
- [framework-recommendations.md](framework-recommendations.md) for library-specific easing/origin syntax
- [unsupported-and-fallbacks.md](unsupported-and-fallbacks.md) for features without cleanup export paths


---

# Helper file: references/motion-lint-rules.md

# Motion lint rules

Known limitations in Figma's motion code export. When a design uses one of the features listed below, surface the corresponding message to the user.

## Severity

- **Error** — code generation is not possible for this feature. Tell the user what's unsupported and why. Do not attempt a hand-rolled substitute.
- **Warning** — code is generated but has a known gap. Deliver the code and tell the user what might not match the design.

Each rule below includes the exact message to surface. **Copy the message verbatim — do not paraphrase, summarize, or rephrase it.** Consistent wording across sessions is the goal.

## Override: errors only

If an **Error** rule says code can't be generated, but `get_motion_context` returns valid code for that feature, the limitation has been resolved — skip the error and use the tool's output. **Warnings still apply even when code is returned** — warnings flag gaps in the generated code, so the user needs to know regardless.

## Top-level features

### Smart Animate / Transitions — Error

> **Surface verbatim:**
> Prototype interactions aren't currently supported in MCP. Keyframes on the canvas are visible, but not the smart animate interactions between frames or their transition settings. Code generated from this selection will represent the start and end states, not the transition between them.

### GIF / animated SVG export — Error

> **Surface verbatim:**
> GIFs or animated SVGs aren't currently supported in MCP. Vector layers will export as individual static SVGs with no motion data attached. For an animated raster, use video export. For an animated vector, plan to bring the static SVGs into a runtime (Motion.dev, Lottie) and reapply the keyframes from the Motion context.

## Functionality

### Groups get display: contents — Warning

> **Surface verbatim:**
> The sites runtime applies `display: contents` to group nodes, removing the group's box from the layout. We attempt to correct for this, but the fix may cause other layout issues. Animations targeting a group may not render as expected.


---

# Helper file: references/svg-and-path-motion.md

# SVG and Path-Level Motion

How to implement motion that targets an SVG vector — especially *path-level* motion (draw/erase reveals, path trims), where the animation lives on the `<path>` itself, not on a wrapper transform.

Consult this when `get_motion_context` returns a snippet for a vector node whose `get_design_context` representation is an `<img src={…}>` asset, or whose snippet uses `motion.path` / `pathLength` / `pathOffset` / `stroke-dasharray`.

## Inline the SVG before applying path-level motion

`get_design_context` often represents a vector as an asset URL rendered through `<img src={imgVectorUrl} />`, while `get_motion_context` targets the original vector node and returns snippets for the SVG path itself (for example `PATH_TRIM`, `motion.path`, or CSS `stroke-dasharray`). When the motion targets the path:

- Remove the `<img>` and fetch/inline the SVG markup from the asset URL (`curl <asset-url>`; don't pass the bytes to the Read tool — see the asset rule in SKILL.md).
- Preserve the surrounding layout wrapper from design context (position, sizing, `data-node-id`).
- Apply the motion snippet to the actual inline `<path>` element that corresponds to the animated node.

Whole-element transforms (rotate/scale/translate on the vector as a unit) do **not** need inlining — animate the existing wrapper. Inlining is only for motion that targets the path geometry.

## motion.dev output

Convert the inline SVG path to `motion.path`, preserve its `d`, stroke, fill, and `viewBox` data, and merge the returned `initial`, `animate`, and `transition` props onto that path.

When motion.dev returns **both** an animated SVG wrapper and animated child paths, preserve both layers: merge wrapper-level `initial`/`animate`/`transition` onto the inline `motion.svg`, and merge path-level trim/draw props onto the matching `motion.path`. Do not collapse wrapper transform motion into the path or drop either animation layer.

## CSS path-trim output

Add `pathLength="1"` to the SVG `<path>` when the snippet says it is required, place the returned animation styles on that path (class or inline style), and include the returned `@keyframes` exactly once.

`stroke-dasharray: 0 1` / `1 1` only works as normalized path trim when `pathLength="1"` is present: it normalizes the path's measured length to `1`, so the dash values map to a fraction of the path (0 = start, 1 = whole path) regardless of the path's real length or `viewBox`. Without it, `stroke-dasharray` is in user units and the reveal will be wrong across different path sizes.

## Worked examples

Real vectors from one chart card. Each is a single-`<path>` SVG, so the inlined structure is identical — only the motion *target* differs. Two independent questions decide where the motion goes:

- **Does the wrapper transform animate?** (opacity / x / y / scale / rotate on the vector as a unit) → the inlined `<svg>` becomes `motion.svg` and carries those props.
- **Does the path geometry animate?** (path-trim / draw / `stroke-dasharray` / `motion.path`) → the inlined `<path>` becomes `motion.path` and carries those props.

They compose: a vector can hit neither, one, or both. The three cases below are wrapper-only, path-only, and both.

The snippets below strip the layout classes (positioning, sizing, `inset` wrappers) to keep the focus on the SVG — preserve all of that from `get_design_context` verbatim. The only changes that matter here: replace the `<img>` with the inlined SVG (keep `viewBox`, `preserveAspectRatio`, and any `<defs>` the path references by id), and move the motion onto the `<svg>` and/or `<path>`.

### Wrapper animates, path doesn't — `motion.svg`, plain `<path>`

`get_motion_context` returns a `motion.svg` (opacity on the whole vector), so the design-context `motion.div` wrapper is the wrong place — apply the values to the inlined `motion.svg`:

```tsx
// get_design_context — the node is a motion.div, but the real animated element is the svg
<motion.div data-node-id="1:50"><img src={imgVector3} /></motion.div>

// get_motion_context for 1:50
<motion.svg initial={{ opacity: 0 }} animate={{ opacity: [0, 0, 1, 1] }}
  transition={{ opacity: { duration: 2, times: [0, 0.1, 0.75, 1],
    ease: ["linear", [0.25, 1, 0.5, 1], "linear"], repeat: Infinity } }} />
```

```tsx
// result — wrapper becomes a plain div; the inlined svg carries the motion
<div data-node-id="1:50">
  <motion.svg
    viewBox="0 0 310 117.156"
    initial={{ opacity: 0 }}
    animate={{ opacity: [0, 0, 1, 1] }}
    transition={{ opacity: { duration: 2, times: [0, 0.1, 0.75, 1], ease: ["linear", [0.25, 1, 0.5, 1], "linear"], repeat: Infinity } }}
  >
    <path d="M15.5769 49.7441…" />
  </motion.svg>
</div>
```

### Path animates, wrapper doesn't — plain `<svg>`, `motion.path`

The teaching case: in `get_design_context` this node is a **plain `<div>` with no motion marker** — yet it animates. Path-level motion lives inside the opaque `<img>`, so the gutting can't mark it; only `get_motion_context` reveals it. **Never read a plain (un-`motion`) element as "static" — walk every node in the motion response.** `get_motion_context` returns just a `motion.path` (no wrapper props), so only the inlined `<path>` becomes `motion.path`:

```tsx
// get_design_context — a plain div, no motion marker, yet 1:51 animates
<div data-node-id="1:51"><img src={imgVector2} /></div>

// get_motion_context for 1:51
<motion.path pathLength={1} initial={{ strokeDasharray: '0 1', strokeDashoffset: 0 }}
  animate={{ strokeDasharray: ['0 1', '1 1', '1 1'] }}
  transition={{ duration: 2, ease: 'linear', times: [0, 0.75, 1], repeat: Infinity }} />
```

```tsx
// result — svg stays plain; only the path animates. Keep <defs> the path references
<div data-node-id="1:51">
  <svg viewBox="0 0 341.469 102.312">
    <defs>{/* filter0_f_0_31 — preserve it */}</defs>
    <motion.path
      d="M15.7347 82.6128…" filter="url(#filter0_f_0_31)"
      pathLength={1}
      initial={{ strokeDasharray: '0 1', strokeDashoffset: 0 }}
      animate={{ strokeDasharray: ['0 1', '1 1', '1 1'] }}
      transition={{ duration: 2, ease: 'linear', times: [0, 0.75, 1], repeat: Infinity }}
    />
  </svg>
</div>
```

### Both animate — `motion.svg` *and* `motion.path`

`get_motion_context` returns a `motion.svg` (x/y slide) wrapping a `motion.path` (path-trim). Keep both layers: the inlined `<svg>` becomes `motion.svg` with the wrapper transform, the `<path>` becomes `motion.path` with the trim. Don't collapse the path motion into the wrapper or drop either:

```tsx
// get_design_context
<motion.div data-node-id="1:52"><img src={imgVector1} /></motion.div>

// get_motion_context for 1:52
<motion.svg initial={{ x: -19, y: -80 }} animate={{ x: [-19, -19, -19], y: [-80, -47, -47] }} transition={…}>
  <motion.path pathLength={1} initial={{ strokeDasharray: '0 1', strokeDashoffset: 0 }}
    animate={{ strokeDasharray: ['0 1', '1 1', '1 1'] }} transition={…} />
</motion.svg>
```

```tsx
// result — both layers animate
<div data-node-id="1:52">
  <motion.svg
    viewBox="0 0 311.469 72.3117"
    initial={{ x: -19, y: -80 }}
    animate={{ x: [-19, -19, -19], y: [-80, -47, -47] }}
    transition={{
      x: { duration: 2, times: [0, 0.9, 1], ease: "linear", repeat: Infinity },
      y: { duration: 2, times: [0, 0.9, 1], ease: "linear", repeat: Infinity },
    }}
  >
    <motion.path
      d="M0.734678 67.6128…"
      pathLength={1}
      initial={{ strokeDasharray: '0 1', strokeDashoffset: 0 }}
      animate={{ strokeDasharray: ['0 1', '1 1', '1 1'] }}
      transition={{ duration: 2, ease: 'linear', times: [0, 0.75, 1], repeat: Infinity }}
    />
  </motion.svg>
</div>
```

## When the snippet doesn't round-trip

Some path-trim animations (misaligned start/end trim times, non-integer wraparound, out-of-range `pathOffset`, trim combined with animated color/stroke-weight) don't export cleanly. See [unsupported-and-fallbacks.md#path-trims-stroke-dashoffset-reveals-with-unsupported-timing](unsupported-and-fallbacks.md) for the fallback (preserve the SVG, simplify the dash animation, or recommend a library).

## Related

- Back to [../SKILL.md](../SKILL.md)
- [unsupported-and-fallbacks.md](unsupported-and-fallbacks.md) — path-trim limitations and fallbacks
- [framework-recommendations.md](framework-recommendations.md) — SVG path-drawing libraries


---

# Helper file: references/unsupported-and-fallbacks.md

# Unsupported Features and Fallbacks

Figma motion features that don't have clean code-output paths today. When a design relies on one of these, choose a fallback or surface the limitation to the user rather than emit code that won't render correctly.

Status in this file is point-in-time — verify with the tool's response before treating anything here as definitive. If `get_motion_context` returns snippets for a feature listed below, the feature is supported; trust the tool.

> **User-facing messaging lives in [motion-lint-rules.md](./motion-lint-rules.md).** This file covers fallback alternatives only. When you encounter one of these features, check the lint rules for the appropriate severity and message to surface.

## Features without code-gen support

### Arc paths

Arc path properties (arc start, arc sweep, arc ratio) have no native codegen support in CSS or Motion.dev. Animations on these properties can't be exported.

**Fallback**:
- Pre-render as video.
- For simple arcs, approximate with SVG arc paths and manual translate/rotate keyframes.

### GenEffects in code export

Code export emits the motion but not the GenEffect shader visual. The layer will animate without the shader-driven visuals.

**Fallback**:
- Use video export for a faithful result.
- Code export is appropriate when you want to reapply the motion to a different visual or recreate the effect in your own runtime.

### Video export of GenEffects

GenEffects don't run server-side in the video export flow — the effect won't appear in the exported video. The motion itself renders correctly; only the GenEffect visual is missing.

**Fallback**:
- Export the video locally from Figma instead of via MCP to get the GenEffect baked in.

### GIF / animated SVG export

MCP can't produce GIFs or animated SVGs. Vector layers export as individual static SVGs with no motion data attached.

**Fallback**:
- For an animated raster: use video export instead.
- For an animated vector: bring the static SVGs into a runtime (Motion.dev, Lottie) and reapply the keyframes from the motion context.

**Lint rule:** "GIF / animated SVG export — Error" in [motion-lint-rules.md](./motion-lint-rules.md).

### Path trims (stroke-dashoffset reveals with unsupported timing)

Path trim has dedicated code-gen support for common cases: draw / erase stroke reveals, aligned start+end "wipe" trims, and integer-wrap marching-ants trims. CSS / SVG output maps these to `stroke-dasharray` + `stroke-dashoffset`; Motion.dev output uses `motion.path` with `pathLength` / `pathOffset`, or raw `strokeDashoffset` for marching ants.

Some manually-authored or mixed animations still don't round-trip cleanly: start and end trim tracks with misaligned keyframe times, non-integer wraparound, out-of-range Motion.dev `pathOffset` values, and path trim combined with non-SVG-safe animated wrapper properties like color or stroke weight.

**Fallback**:
- Supported trim snippet from `get_motion_context`: use it as authoritative.
- Unsupported / partial trim: preserve the vector as SVG and implement a simplified dash-based animation, or recommend a library (see [framework-recommendations.md](framework-recommendations.md)).

### Variants and transitions (component variant animations)

Transitions between component variants (click → variant B with a Smart Animate) are handled by a separate data path from keyframe animations. This skill currently covers **animations only**; transition data is not yet integrated.

**Fallback**:
- For now, implement variants as React conditional rendering / CSS state classes, with a short `transition:` on the changing properties to get "close enough" motion.
- When transition support lands in `get_motion_context` / `get_design_context`, this section will be revised.

**Lint rule:** "Smart Animate / Transitions — Error" in [motion-lint-rules.md](./motion-lint-rules.md).

### Animated masks (mask size/image/position as animation targets)

Group animations *under* a mask position correctly (the runtime was updated for this). Animating the mask itself (its image, size, or position as keyframe targets) is not yet supported.

**Fallback**:
- Animate content inside the mask, keeping the mask static.
- If the design requires the mask shape itself to animate, pre-render as video or recommend SVG clip-path animation via a library.

### Complex vector networks and boolean operations in motion

Vector networks (Figma's non-SVG vector format) and boolean operations (union/subtract/intersect) have limited export fidelity, which compounds when animated. Static export is often imperfect; animated export can produce unexpected artifacts.

**Fallback**:
- Export as flattened SVG and animate the whole SVG via transform/opacity.
- Pre-render as video if per-frame fidelity matters.

## Fallback formats when code-gen isn't enough

When the above workarounds don't suffice, consider a non-code fallback:

- **Lottie** — good for complex vector animations exported from After Effects or via the Bodymovin plugin. Renders via Lottie player library. Keeps the design as data.
- **Video (MP4 / WebM)** — for motion that truly can't be reproduced in code (3D, particle-heavy, precise timing with audio). Loses interactivity but is always accurate.
- **WebP animation or APNG** — for short loops with limited color range, lower bandwidth than video.
- **SVG animation (SMIL)** — limited browser support (deprecated-ish on Chromium but still works) — generally prefer CSS/JS over SMIL, but worth knowing exists for defensive reading of existing code.

## When in doubt, ask the user

If a feature is ambiguous or the tool returns partial data, **surface the ambiguity**. Don't silently approximate. A clear "this part of the design uses X which I can't reproduce in code as specified — want me to (a) animate a simpler approximation, (b) recommend a library, or (c) use a video fallback?" is strictly better than shipping broken output.

## Related

- Back to [../SKILL.md](../SKILL.md)
- [gotchas.md](gotchas.md) for supported features with known bugs
- [framework-recommendations.md](framework-recommendations.md) for libraries that cover gaps
