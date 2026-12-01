---
name: figma-generative-plugins
description: "**MANDATORY prerequisite** — load this skill before calling `create_generative_plugin` or `update_generative_plugin`. Use when the user asks to create, author, change, fix, or extend a reusable generative Figma plugin."
---

# Create and update generative Figma plugins

Load this skill before every `create_generative_plugin` or `update_generative_plugin` call. In user-facing language, call the result a “plugin.” The “generative” qualifier only distinguishes this account-library tool from other plugin systems.

## Preflight

Before authoring, confirm the request fits this surface:

- Plugins run in the Figma Design editor.
- Every plugin must provide functional UI for its core workflow. A plugin with no configurable inputs still needs a clear primary action and useful status or validation feedback.
- Never embed API keys, OAuth tokens, signed URLs, or other secrets. Plugin source is readable by people who can access it. For authenticated integrations, stop and offer a static dataset, a public no-auth endpoint, or a different architecture.

## Create workflow

1. Resolve the requested workflow and its useful controls. Ask a concise question only if required inputs or behavior are genuinely ambiguous.
2. Resolve `planKey`. Reuse one supplied by the user; otherwise call `whoami`. Use the sole eligible plan automatically, or ask the user to choose when several materially different plans are available.
3. Call `create_generative_plugin` once with a concise name, description, and `planKey`. This creates a runnable square-drawing scaffold, not the requested final plugin.
4. Call `get_generative_plugin` with the returned `id`, then read every source URI. This establishes the scaffold's manifest, UI message contract, and current TypeScript entrypoint.
5. Replace the scaffold with complete authored files for the requested behavior and UI.
6. Call `update_generative_plugin` with the returned `id`, a `files` array containing complete replacements for `code.ts` and, when the UI changes, `ui.html`, plus a specific `commitMessage`. Use `metadata` when changing the name or description.

Never stop after `create_generative_plugin`: the starter must be replaced with the requested experience.

## Update workflow

1. Identify the plugin. If needed, call `list_generative_plugins`, then `get_generative_plugin`.
2. Read every source URI returned by the get tool before editing. Treat those files as the current source of truth.
3. Preserve existing UI, controls, relaunch behavior, validation, and user-visible affordances unless the user asks to change them.
4. Call `update_generative_plugin` with complete replacement content for every changed existing file. Use `{ path: "code.ts", content: "..." }` for the entrypoint and `{ path: "ui.html", content: "..." }` for the UI. Unspecified files are preserved.

## Version notes

For every `update_generative_plugin` call, check the tool's advertised input schema and include each field below when that field is exposed:

- `versionDescription`: A concise, nonblank, single-line summary of the changes delivered, focused on the user-visible result.
- `versionDetail`: One or two nonblank sentences explaining the key implementation detail. Keep the detail proportional to the change, support it with the work performed, and avoid repeating the summary.

If either field is absent from the advertised schema, omit that field and continue the update. Always include the required `commitMessage`. Do not send empty placeholders or claim unperformed work.

## Authoring rules

- Before writing replacement files, read [Plugin source authoring](references/authoring.md). It covers the file replacement contract, UI/message lifecycle, PropsKit controls, dynamic-page compatibility, fonts, relaunch behavior, bounded work, geometry, and Plugin API gotchas.
- Keep the plugin’s primary action obvious and make invalid selection or input states understandable.
- `update_generative_plugin` can replace existing `code.ts` and `ui.html` files, but cannot replace `manifest.json` or create new files. Keep `figma.showUI(__html__, ...)` in `code.ts` and replace `ui.html` when the requested workflow needs different controls.
- Avoid destructive canvas changes unless they are the explicit purpose of the plugin and the UI makes that clear.
- Do not close before asynchronous work and UI messages have completed.
- Treat a non-error `update_generative_plugin` result as success. Record the returned version when present; a successful response may omit it.
- On a build error, use the returned compiler output to make the smallest source correction and retry once. If it still fails, surface the error instead of repeatedly rewriting the plugin.

## Completion

Report the plugin name and id, plus the returned version when present and a short description of its UI and primary action. Construct and include a clickable URL that opens a new Design file with the unpublished plugin ready to try, using the exact plugin id as `try-tool-resource-content-id`:

`https://www.figma.com/file/new?try-tool-resource-content-id=<id>&try-tool-resource-type=gen_tool&type=design&mode=design`

After presenting the new-file link, ask whether the user wants to open the plugin in an existing Figma Design file instead. If yes, reuse a file URL already provided or ask for one, then add the same `try-tool-resource-content-id` and `try-tool-resource-type` query parameters to that URL. Never guess the file URL.

---

# Helper file: references/authoring.md

# Plugin source authoring

Use this reference when producing complete `code.ts` and `ui.html` replacements for `update_generative_plugin`.

## Contents

- [Deployment boundary](#deployment-boundary)
- [Plan the product contract](#plan-the-product-contract)
- [Entrypoint and UI lifecycle](#entrypoint-and-ui-lifecycle)
- [PropsKit UI](#propskit-ui)
- [Dynamic-page-compatible Plugin API](#dynamic-page-compatible-plugin-api)
- [Authoring rules](#authoring-rules)
- [Pre-build checklist](#pre-build-checklist)

## Deployment boundary

The MCP update accepts a `files` array containing complete replacements for existing authored files:

```json
[
  { "path": "code.ts", "content": "<complete TypeScript entrypoint>" },
  { "path": "ui.html", "content": "<complete plugin UI>" }
]
```

It can replace `code.ts` and `ui.html`. It cannot replace `manifest.json`, create a missing file, or accept a diff. Unspecified files are preserved, so include only files that changed. A metadata-only update can use an empty `files` array with `metadata.name` and/or `metadata.description`.

After create/get:

1. Read the manifest, UI, and current entrypoint URIs.
2. Verify the manifest targets `editorType: ["figma"]`, includes functional UI, and uses dynamic-page access.
3. Preserve the existing UI message contract when it fits the requested workflow.
4. When different controls are required, replace `ui.html` and update `code.ts` so their message contracts agree.
5. If the existing manifest itself is incompatible and the requested behavior requires changing it, surface that limitation; `update_generative_plugin` cannot repair it.

Do not add imports, extra source files, build configuration, or dependencies that the tool cannot deploy.

## Plan the product contract

Before coding, define:

- The primary action and whether it creates, transforms, or inspects layers.
- Required selection and input states.
- UI controls, defaults, validation, and status copy.
- Messages sent UI → sandbox and sandbox → UI.
- Which operations are repeatable and which close the plugin.
- The exact created/modified layers, placement, selection, and viewport behavior.
- Maximum expected work and how it is bounded.
- Whether relaunch data or lightweight persisted preferences are useful.

Every plugin needs functional UI. Even a zero-parameter operation needs a clear primary button plus useful disabled/error/success feedback.

## Entrypoint and UI lifecycle

The sandbox is the only side that can call `figma.*`. The UI iframe is the only side that can use DOM/browser APIs. Communicate exclusively through messages.

`code.ts` owns Plugin API calls and loads the separate UI with `__html__`:

```ts
const PANEL_WIDTH = 280

type UiMessage =
  | { type: 'resize'; height: number }
  | { type: 'run'; count: number }

figma.showUI(__html__, { width: PANEL_WIDTH, height: 240 })

figma.ui.onmessage = async (message: UiMessage) => {
  if (message.type === 'resize') {
    figma.ui.resize(PANEL_WIDTH, Math.max(120, Math.min(900, Math.round(message.height))))
    return
  }
  if (message.type === 'run') {
    // Validate, mutate, report status. Close only for a genuinely one-shot flow.
  }
}
```

`ui.html` owns the DOM and sends messages to the sandbox:

```html
<!doctype html>
<html>
<head>
  <script>
    try {
      window.localStorage.getItem('x')
    } catch (e) {
      const store = new Map()
      const shim = {
        getItem: (key) => store.has(key) ? store.get(key) : null,
        setItem: (key, value) => { store.set(key, String(value)) },
        removeItem: (key) => { store.delete(key) },
        clear: () => { store.clear() },
        key: (index) => Array.from(store.keys())[index] ?? null,
        get length() { return store.size },
      }
      Object.defineProperty(window, 'localStorage', { value: shim, configurable: true })
    }
  </script>
</head>
<body>
  <div id="plugin-root">
    <fig-content>
      <fig-field>
        <label>Count</label>
        <fig-input-number id="count" value="3" min="1" max="100"></fig-input-number>
      </fig-field>
    </fig-content>
    <fig-footer>
      <label id="status">Ready</label>
      <fig-button id="run" type="submit">Create layers</fig-button>
    </fig-footer>
  </div>
  <script>
    const post = (message) => parent.postMessage({ pluginMessage: message }, '*')
    document.getElementById('run').addEventListener('click', () => {
      post({ type: 'run', count: Number(document.getElementById('count').value) })
    })
    const root = document.getElementById('plugin-root')
    new ResizeObserver(() => {
      post({ type: 'resize', height: Math.ceil(root.getBoundingClientRect().height) })
    }).observe(root)
  </script>
</body>
</html>
```

Do not close the plugin before asynchronous operations and messages finish. Keep it open for repeatable panels; close only after a one-shot action has completed or a terminal error is shown.

## PropsKit UI

Use PropsKit `fig-*` controls rather than raw HTML equivalents where available. Structure the panel as `<fig-content>` followed by `<fig-footer>`.

- Wrap controls in `<fig-field>` with a child `<label>`.
- Group related controls with `<fig-group name="…">`.
- Put status and actions in `<fig-footer>`; disable actions when selection/input requirements are unmet.
- Use sentence case for labels, groups, status, actions, notifications, and relaunch names.
- Use Figma's canonical property wording when a control maps directly to an editor property.
- Read `.value` at submit time unless live updates are part of the requested behavior.
- Prefer `change` over `input` to avoid scenegraph thrashing. For color/fill pickers, read on submit or deliberately listen to both.

Recommended controls:

| Input | Control |
| --- | --- |
| Bounded number | `<fig-slider text>` |
| Numeric input | `<fig-input-number>` |
| Text | `<fig-input-text>`; add `multiline` for long text |
| Color | `<fig-input-color picker="figma-native">` |
| Gradient | `<fig-input-gradient experimental="modern">` |
| Palette | `<fig-input-palette min="2" max="8">` |
| Boolean | `<fig-switch>` |
| Small choice set | `<fig-options options="A, B, C">` |
| Large choice set | `<fig-dropdown>` with direct `<option>` children |
| 2D point | `<fig-joystick fields>` |
| Image upload | `<fig-image upload>` |
| Other file upload | `<fig-input-file>` |
| Primary action | `<fig-button type="submit">` in `<fig-footer>` |

PropsKit-specific rules:

- `<fig-options>` receives comma-separated options; do not add child options.
- `<fig-dropdown>` receives `<option>` children directly; never nest an HTML `<select>`.
- `<fig-joystick>` values are `"X% Y%"` strings.
- Color values are hex; convert channels to normalized `0..1` values before creating paints.
- PropsKit gradient stop positions/opacities are `0..100`; Plugin API values are `0..1`.
- Use `<fig-image upload>` for previewable images and `<fig-input-file>` for CSV/JSON/text/binary.
- Style custom elements with Figma tokens (`--figma-color-*`, `--spacer-*`, `--font-family`) rather than fixed colors.

## Dynamic-page-compatible Plugin API

The create scaffold already uses dynamic-page access. Keep source compatible:

- Prefer `getNodeByIdAsync`, `getStyleByIdAsync`, local-style async getters, variable async getters, `getMainComponentAsync`, and `getInstancesAsync`.
- Use async setters such as `setFillStyleIdAsync`, `setStrokeStyleIdAsync`, `setEffectStyleIdAsync`, `setGridStyleIdAsync`, `setTextStyleIdAsync`, `setReactionsAsync`, and `setVectorNetworkAsync`.
- `figma.currentPage` is loaded. Before traversing another page's children, call `await page.loadAsync()`.
- Change pages with `await figma.setCurrentPageAsync(page)`, never assignment.
- Load all pages only for a true whole-document operation; it can be slow and memory-heavy.
- Handle every promise. Avoid `forEach(async ...)`; use `for...of` or bounded `Promise.all`.
- Do not bypass deprecated APIs with `as any` or computed property access.

If the fetched manifest lacks dynamic-page access, write source using the compatible APIs anyway, but do not claim the manifest was migrated—the MCP update cannot modify it.

## Authoring rules

### Fonts

Call `await figma.loadFontAsync(fontName)` before changing text characters or font-dependent properties. For mixed fonts, inspect ranges and load every required face. Do not assume non-default fonts exist; handle unavailable fonts with a useful status/error message.

### Paints and immutable arrays

- Fills, strokes, and effects are immutable arrays: clone, change, and reassign.
- Colors use normalized `0..1` RGB. Paint alpha belongs in `opacity`.
- `setBoundVariableForPaint` returns a new paint; capture and reassign it.
- Gradient values from PropsKit require conversion to Plugin API gradient types and normalized stops.

### Geometry and placement

- Resize with `node.resize(width, height)`; `width` and `height` are read-only.
- `resize()` may reset auto-layout sizing modes; reapply the intended sizing afterward.
- Reparenting preserves relative `x`/`y` values. Set coordinates after `appendChild`, `insertChild`, or grouping into a new parent.
- Place new top-level output near `figma.viewport.center`, not at the page origin.
- Select/reveal only the meaningful result. Avoid unexpectedly pulling the viewport away from the user's work.
- Import icons from SVG with `figma.createNodeFromSvg`; do not reconstruct them from rotated primitive lines.

### Selection and validation

- Validate selection count and layer capabilities before mutating.
- Use capability guards such as `'fills' in node`; assigning unsupported fields throws.
- Disable UI actions when possible and revalidate in the sandbox because selection can change after the panel renders.
- Preserve unrelated children and properties. Track and update only output owned by the plugin.
- Make destructive behavior explicit in the UI and user-facing copy.

### Bounded work

- Clamp user-supplied counts and dimensions.
- Avoid unbounded traversal or quadratic pairwise work.
- For large operations, process in chunks and send progress/status messages.
- Do not use authenticated network calls or embed secrets. Source is readable to people with access.
- Public no-auth endpoints are acceptable only when the request genuinely requires them and the endpoint permits browser access.

### Relaunch and persistence

Every plugin must be re-runnable. Call `figma.root.setRelaunchData(...)` when the plugin opens so it remains discoverable when nothing is selected. After a run creates or modifies a layer, also attach relaunch data to the outermost affected layer—such as the selected parent or newly created top-level frame—not each generated child.

Persist only small, non-sensitive preferences with plugin data. Do not persist uploaded files, credentials, stale selection-derived IDs, or destructive confirmations. Keep schemas versioned and tolerate missing/old data.

## Pre-build checklist

Before calling `update_generative_plugin`, check:

1. Every `files` entry contains complete replacement content for existing `code.ts` or `ui.html`.
2. The fetched manifest constraints are understood and no undeployable manifest or new-file changes are implied.
3. The plugin has functional UI and a clear primary action.
4. UI and sandbox message types agree exactly.
5. Input and selection states are validated on both sides where appropriate.
6. Every async API is awaited and dynamic-page rules are followed.
7. Fonts are loaded before text mutation.
8. Paint arrays are cloned/reassigned and colors are normalized.
9. Reparented/new output has intentional coordinates and viewport placement.
10. Work is bounded and no secrets are embedded.
11. Success/error/status behavior is user-visible and uses “plugin” and “layer,” not internal jargon.
12. The plugin stays open or closes according to the actual interaction model.

On a build error, fix the reported source issue with the smallest change and retry once.
