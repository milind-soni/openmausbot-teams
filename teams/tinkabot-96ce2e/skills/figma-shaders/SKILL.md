---
name: figma-shaders
description: "**MANDATORY prerequisite** — load this skill before calling `create_shader` or `update_shader`. Use when the user asks to create, author, change, fix, or iterate on a shader effect, shader fill, custom effect, custom fill, or procedural shader in Figma."
---

# Create and update Figma shaders

Load this skill before every `create_shader` or `update_shader` call. It covers account-library shader authoring through the Figma MCP server. Reading or applying an existing shader does not require this skill.

Shaders have two kinds:

- `effect` samples and transforms the rendered layer beneath it. Use it for blur, distortion, glow, color grading, pixelation, halftone, or other post-processing.
- `fill` generates pixels without an input raster. Use it for gradients, patterns, noise, textures, and procedural backgrounds.

Do not silently switch kinds during an update. The `kind` passed to `update_shader` must match the existing shader.

## Create workflow

1. Decide whether the request is an effect or fill. Ask only when the visual intent does not resolve the distinction.
2. Resolve `planKey`. Reuse one supplied by the user; otherwise call `whoami`. Use the sole eligible plan automatically, or ask the user to choose when several materially different plans are available.
3. Call `create_shader` once with a concise name, description, selected `kind`, and `planKey`. This creates a starter scaffold, not the requested final shader.
4. Call `get_shader` with the returned `id`, then read every source URI. If the client cannot read MCP resources, call `get_shader` with `includeSource: true` instead. This establishes the runtime imports and the scaffold's fixed metadata contract.
5. Author the complete replacement `main.ts` for the requested result.
6. Call `update_shader` with the returned `id`, the same `kind`, `files: [{ path: "main.ts", content: "..." }]`, and a specific `commitMessage`. Use `metadata` when changing the name, description, or animation capabilities. Set `metadata.isAnimated: true` when the source reads time-related frame inputs and `metadata.usesMouse: true` when it reads `frame.mousePosition`.

Never stop after `create_shader`: the starter scaffold is only a structural starting point.

## Update workflow

1. Identify the shader with `list_shaders`, then call `get_shader`. Use its `type` (`effect` or `fill`) as the required update kind.
2. Read every source URI returned by `get_shader` before editing. If the client cannot read MCP resources, call it with `includeSource: true`. Treat those files as the current source of truth.
3. Preserve existing controls and behavior unless the user asks to change them.
4. Call `update_shader` with the complete replacement `main.ts` in the `files` array, not a diff or partial fragment. An empty `files` array is valid only for a metadata-only update.

## Version notes

For every `update_shader` call, check the tool's advertised input schema and include each field below when that field is exposed:

- `versionDescription`: A concise, nonblank, single-line summary of the changes delivered, focused on the user-visible result.
- `versionDetail`: One or two nonblank sentences explaining the key implementation detail. Keep the detail proportional to the change, support it with the work performed, and avoid repeating the summary.

If either field is absent from the advertised schema, omit that field and continue the update. Always include the required `commitMessage`. Do not send empty placeholders or claim unperformed work.

## Authoring rules

- Before writing the `main.ts` replacement, read [Shader source authoring](references/authoring.md). It contains the required module shape, WebGPU lifecycle, supported parameter schemas, effect/fill alpha rules, and WGSL failure checklist.
- Match animation metadata to the source. Set `metadata.isAnimated: true` if `main.ts` reads `frame.time`, `frame.deltaTime`, or `frame.frame`, and set `metadata.usesMouse: true` if it reads `frame.mousePosition`. Set the corresponding value to `false` when removing the last such use. `update_shader` applies these metadata fields to the fixed `features.json` manifest even though that file cannot be replaced directly.
- Prefer `frame.time` for animation so skipped frames do not change the result. It is an absolute millisecond clock; convert it to seconds with `Number(frame.time) * 0.001` when useful.
- Expose controls for values users are likely to tune per layer; hardcode implementation details.
- Keep numeric ranges bounded and defaults visually useful.
- For effects, sample the input raster intentionally. For fills, do not assume an input raster exists.
- Treat a non-error `update_shader` result as success. Record the returned version when present; a successful response may omit it.
- On a build error, use the returned compiler output to make the smallest source correction and retry once. If it still fails, surface the error instead of repeatedly rewriting the shader.
- If the tool reports that animation or mouse input is unavailable, treat that as a terminal capability gate: do not retry or attempt to bypass it. Offer to author a static shader whose exposed properties can be keyframed in Motion mode instead.

## Completion

Report the shader name, kind, and id, plus the returned version when present. Briefly identify the controls or behavior that were added. Construct and include a clickable URL that opens a new Design file with the unpublished shader ready to try, using the exact shader id as `try-tool-resource-content-id`. Set `try-tool-resource-type` from the shader kind: `gen_effect` for an effect and `gen_fill` for a fill.

`https://www.figma.com/file/new?try-tool-resource-content-id=<id>&try-tool-resource-type=<gen_effect|gen_fill>&type=design&mode=design`

After presenting the new-file link, ask whether the user wants to open the shader in an existing Figma Design file instead. If yes, reuse a file URL already provided or ask for one, then add the same `try-tool-resource-content-id` and resolved `try-tool-resource-type` query parameters to that URL. Never guess the file URL.

Replace the type placeholder with exactly one value; do not include angle brackets or the pipe in the returned URL.

---

# Helper file: references/authoring.md

# Shader source authoring

Use this reference when producing the complete `main.ts` replacement passed to `update_shader` as `{ path: "main.ts", content: "..." }`. This MCP workflow cannot replace `features.json` directly, but `update_shader.metadata.isAnimated` and `update_shader.metadata.usesMouse` update its capability fields.

## Contents

- [Plan before writing](#plan-before-writing)
- [Required module contract](#required-module-contract)
- [Runtime lifecycle](#runtime-lifecycle)
- [Animation and mouse input](#animation-and-mouse-input)
- [WebGPU patterns](#webgpu-patterns)
- [Controls and parameters](#controls-and-parameters)
- [Effect and fill contracts](#effect-and-fill-contracts)
- [WGSL rules](#wgsl-rules)
- [Pre-build checklist](#pre-build-checklist)

## Plan before writing

Resolve these pieces together before coding:

1. Kind: `effect` or `fill`.
2. Visible controls: names, types, defaults, ranges, units, and which values stay hardcoded.
3. Capabilities: whether the source reads time or mouse input and which metadata flags that requires.
4. GPU resources: shader modules, buffers, samplers, textures, layouts, and passes.
5. Bindings: every WGSL binding must match the JavaScript bind group.
6. Uniform layout: field order, padding, and total byte size.
7. Alpha contract: premultiplied for effects, straight for fills.

Do not write until the controls, uniforms, WGSL bindings, and JavaScript resources agree.

## Required module contract

Author valid TypeScript. The build runs TypeScript and ESLint in process, so type annotations and normal function-local declarations are supported.

```javascript
import { defineProperties } from "figma:shaders"

export default function Effect() {}

export function setup(device, frame) {
  // Compile shader modules and allocate format-independent GPU resources.
  // Store persistent values on frame.state.
}

export function render(device, frame) {
  // Read frame.params, write uniforms, encode passes, and submit.
}

defineProperties(Effect, {
  // User-editable controls.
})
```

Rules:

- The only allowed import is `defineProperties` from `figma:shaders`.
- Keep `defineProperties` at module scope.
- Do not declare module-scope `var`, `let`, or `const`; the runtime strips top-level declarations and the build rejects them. Put runtime constants inside `setup`/`render` or on `frame.state`.
- Shader entry points are `vs_main` and `fs_main`; compute conventionally uses `main`.
- Every complete WGSL module string begins with `diagnostic(off,derivative_uniformity);` as its first non-empty declaration.
- Uniform buffer sizes are multiples of 16 bytes.
- Buffers written by `queue.writeBuffer` need `GPUBufferUsage.COPY_DST`.
- Textures written by `writeTexture` need `GPUTextureUsage.COPY_DST`.
- Build pipelines lazily in `render()` and cache them by `frame.output.format`. Never hardcode `rgba8unorm`.

## Runtime lifecycle

`device` is a real `GPUDevice`. `frame` provides:

| Field | Meaning |
| --- | --- |
| `frame.input` | Input `GPUTexture` or `null`. Effects may sample it; fills must not. |
| `frame.output` | Target texture. Render into `frame.output.createView()`. |
| `frame.params` | Values declared by `defineProperties`. |
| `frame.state` | Persistent mutable bag for modules, buffers, samplers, layouts, and pipelines. |
| `frame.time` | Absolute animation clock in milliseconds. |
| `frame.deltaTime` | Milliseconds since the previous rendered frame. |
| `frame.frame` | Zero-based rendered-frame counter. |
| `frame.mousePosition` | Layer-local mouse position. |

Use `frame.output.width` and `frame.output.height` for dimensions. Allocate format-independent resources once in `setup`. Write live params into buffers and construct input-dependent bind groups in `render`, because the input texture may be recreated.

Available JavaScript includes WebGPU enums, `Float32Array`, integer typed arrays, `Math`, collections, JSON, and promises. There is no DOM, `window`, `document`, `navigator`, `fetch`, console, timer, animation-frame, microtask, `Float64Array`, or `Float16Array`. Use `Math.sin`, `Math.max`, and similar JavaScript forms—not bare WGSL-style math in JavaScript.

## Animation and mouse input

Animation and mouse-driven shaders require source and manifest metadata to agree:

- If the source reads `frame.time`, `frame.deltaTime`, or `frame.frame`, pass `metadata: { isAnimated: true }` to `update_shader`.
- If the source reads `frame.mousePosition`, pass `metadata: { usesMouse: true }`.
- When removing the last use of one capability, pass its metadata value as `false`. Omitted metadata preserves the existing manifest value.

Prefer the absolute `frame.time` clock over accumulating `frame.deltaTime` in `frame.state`; absolute time remains stable when rendering skips frames.

`frame.mousePosition.x` and `.y` are local layer pixels. Normalize coordinates against the output dimensions when the visual should resize with the layer.

## WebGPU patterns

Prefer a six-vertex fullscreen quad with interleaved clip-space position and UV:

```javascript
frame.state.quad = device.createBuffer({
  size: 6 * 4 * 4,
  usage: GPUBufferUsage.VERTEX,
  mappedAtCreation: true,
})
new Float32Array(frame.state.quad.getMappedRange()).set([
  -1, -1, 0, 1,  1, -1, 1, 1,  -1, 1, 0, 0,
  -1, 1, 0, 0,   1, -1, 1, 1,   1, 1, 1, 0,
])
frame.state.quad.unmap()
```

Its vertex layout is:

```javascript
buffers: [{
  arrayStride: 16,
  attributes: [
    { shaderLocation: 0, format: "float32x2", offset: 0 },
    { shaderLocation: 1, format: "float32x2", offset: 8 },
  ],
}]
```

Create the render pipeline only when the output format changes:

```javascript
if (frame.state.pipelineFormat !== frame.output.format) {
  frame.state.pipeline = device.createRenderPipeline({
    layout: "auto",
    vertex: {
      module: frame.state.shaderModule,
      entryPoint: "vs_main",
      buffers: [{
        arrayStride: 16,
        attributes: [
          { shaderLocation: 0, format: "float32x2", offset: 0 },
          { shaderLocation: 1, format: "float32x2", offset: 8 },
        ],
      }],
    },
    fragment: {
      module: frame.state.shaderModule,
      entryPoint: "fs_main",
      targets: [{ format: frame.output.format }],
    },
    primitive: { topology: "triangle-list" },
  })
  frame.state.pipelineFormat = frame.output.format
}
```

Allocate uniform buffers once and write them every render. Prefer `vec4f` slots so padding is explicit:

```javascript
frame.state.uniforms = device.createBuffer({
  size: 16,
  usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST,
})
device.queue.writeBuffer(
  frame.state.uniforms,
  0,
  new Float32Array([frame.params.amount, frame.output.width, frame.output.height, 0]),
)
```

Build bind groups that contain `frame.input` each render. If compute feeds render, encode both passes on one command encoder before submitting.

## Controls and parameters

Expose values users will tune per layer. Keep implementation details hardcoded inside `setup` or `render`; do not invent module-scope constants.

| Type | Use | Important shape |
| --- | --- | --- |
| `boolean` | On/off behavior | `{ type: "boolean", defaultValue: true }` |
| `string` | Genuine free text only | `{ type: "string", defaultValue: "Hello" }` |
| `number` slider | Bounded continuous value | Include `min`, `max`, `step`, `control: "slider"` |
| `number` input | Free numeric value | `control: "input"`, optional `unit` |
| numeric select | Modes/presets | `control: "select"`, numeric option values `0,1,2...` |
| `color` | RGBA control | Channels are normalized `0..1` |
| `gradient` | Two-to-eight color stops | Ordered positions `0..1`; pack a fixed eight-stop uniform plus count |
| `point` | Center/origin | Prefer `mode: "canvas_and_ui"`, `unit: "%"` |
| `point-radius` | Center plus radius | Radius percent is relative to the smaller layer dimension |
| `point-point-line` | Two endpoints | Prefer percent units for resize-relative geometry |
| `point-angle-radius` | Polar control | Angle is degrees |
| `color-point` | Coupled position and color | Prefer over separate controls for one visual feature |

Dropdowns must be numeric selects. Do not use a string with `control: "select"`; it becomes unstable after edits.

Percent positions are layer-relative and should be divided by 100 for UVs. Pixel values are absolute local pixels and do not scale with layer resizing.

## Effect and fill contracts

### Effects

- Guard `frame.input == null` before calling `createView()`.
- Input and output use premultiplied alpha. When changing opacity, scale the full RGBA value, not alpha alone.
- Clamp offset UVs before sampling unless transparent out-of-bounds reads are intentional.

```wgsl
let opacity = 0.5;
color *= opacity;
```

### Fills

- Do not bind or sample `frame.input`.
- Output uses straight alpha. Scale only the alpha channel when changing opacity.

```wgsl
let opacity = 0.5;
color.a *= opacity;
```

## WGSL rules

- `let` is immutable; use `var` for mutated values and accumulators.
- Do not use function-scope `const`.
- Do not assign multi-component swizzles. Replace the entire vector.
- Array literals use `array(v1, v2)`, not `[v1, v2]`.
- Matrices are constructed from columns.
- `select(falseValue, trueValue, condition)` uses the opposite ordering from a C ternary.
- Avoid reserved or ambiguous names such as `texture`, `sampler`, `sample`, `min`, `max`, `meta`, and WGSL keywords.
- Use WGSL builtins such as `@builtin(position)`; never use GLSL `gl_*` names.
- Use `textureSample` for filtered normalized UV sampling and `textureLoad` for integer texels.
- `textureSample`, derivatives, and gathers must execute in uniform control flow. For a sample needed inside a per-fragment branch, sample first and use `select`, or use `textureSampleLevel(..., 0.0)`/`textureLoad` deliberately.
- Fixed-bound loops are preferable. Avoid per-pixel loop bounds or breaks around implicit-derivative sampling.

## Pre-build checklist

Before calling `update_shader` with `files: [{ path: "main.ts", content: source }]`, check:

1. Kind matches the existing resource.
2. Source is the complete module, not a diff.
3. `metadata.isAnimated` matches any use of `frame.time`, `frame.deltaTime`, or `frame.frame`.
4. `metadata.usesMouse` matches any use of `frame.mousePosition`.
5. Time values are treated as milliseconds and preferably derive from the absolute clock.
6. No top-level runtime declarations.
7. Bindings and bind-group entries match exactly.
8. Uniform sizes and writes match and are 16-byte aligned.
9. Pipelines track `frame.output.format`.
10. Effects guard and sample input; fills never bind input.
11. Alpha handling matches the kind.
12. WGSL starts with the diagnostic directive and uses valid entrypoint names.
13. No mutated `let`, swizzle assignment, bracket array literal, GLSL builtin, or non-uniform implicit-derivative sample.

On a build error, fix the specific compiler failure with the smallest change and retry once.
