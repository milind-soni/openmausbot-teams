---
# Generated from teams/roblox-team/team.md by scripts/build-catalog.mjs. Edit that folder, not this file.
botmrr: 1
id: roblox-team
release: 1.0.0
name: Roblox Team
tagline: A department shared from MausBot.
summary: Shared from MausBot. Its bots, skills, group chats and routines arrive as new copies; routines start paused and chat history never travels.
category: Community
author:
  name: Danish
license: Unspecified
outcomes:
  - Recreate this team without copying chat history or private settings.
setupMinutes: 2
requirements:
  apps: []
  capabilities: []
agents:
  - key: raza
    name: Raza
    title: Roblox Game Researcher & Game Director
    description: Research Roblox trends, evaluate competitors, select the best original game concept, design gameplay and monetization, and create a complete development plan and implementation prompt for Antigravity.
    appearance:
      color: purple
      mascotExpression: proud
      mascotBody: bat
    skills:
      - create-game-assets
      - game-feel
      - level-design
      - performance-optimization
  - key: khadija
    name: Khadija
    title: Roblox Lead Developer
    description: ""
    appearance:
      color: red
      mascotBody: spider
    skills:
      - roblox-datastores
      - roblox-luau
      - roblox-studio-workflow
      - roblox-ui
chiefOfStaff: raza
skills:
  version: 1
  entries:
    - name: create-game-assets
      description: Plan, generate, source, normalize, and validate cohesive visual game assets. Use for art direction, style bibles, sprites, tilesets, backgrounds, UI art, icons, textures, concept art, or 3D asset briefs.
      instructions: |
        ---
        name: create-game-assets
        description: Plan, generate, source, normalize, and validate cohesive visual game assets. Use for art direction, style bibles, sprites, tilesets, backgrounds, UI art, icons, textures, concept art, or 3D asset briefs.
        ---

        # Create Game Assets

        Turn a game's visual intent into a consistent, engine-ready asset set. Treat image generation as
        one production tool inside a controlled pipeline, never as proof that an asset is shippable.

        ## Core workflow

        1. **Inspect before inventing.** Find existing screenshots, concept art, sprites, models, fonts,
           import settings, camera framing, target resolution, and naming conventions. Preserve a coherent
           existing direction unless the user asks for a redesign.
        2. **Lock the technical frame.** Record engine, 2D/3D, camera/view, native display size, asset
           dimensions, world scale, transparency, palette, filtering, animation frames, texture budget,
           and target platforms. Use `assets/art-direction-brief.md` as a copyable brief.
        3. **Name the visual system.** Define shape language, silhouette priorities, value structure,
           palette roles, materials, lighting, detail density, edge treatment, and motion character. Use
           concrete visual properties; do not substitute a living artist's name for an art direction.
        4. **Make an asset manifest.** Copy `assets/asset-manifest.json`, then list every required asset,
           state, variant, size, pivot, collision role, source, license, and approval status. Separate
           production assets from disposable greybox placeholders.
        5. **Approve one visual target.** Create or select a representative hero asset or small style
           board before producing a full set. Judge it at actual game scale and against a gameplay
           background. If the user delegated the choice, pick the strongest viable direction and record
           the decision instead of blocking.
        6. **Produce related assets as families.** Reuse the approved target as an edit/reference input.
           Keep palette, view, proportions, lighting, outline, and texture density invariant. Generate
           small coherent batches; avoid unrelated one-off prompts that drift.
        7. **Normalize deterministically.** Crop, size, anchor, slice, name, compress, and check alpha with
           ordinary image/DCC tools. Never trust generated grids, transparency, seams, pivots, topology,
           or dimensions without inspection. Use the bundled scripts for raster QA and contact sheets.
        8. **Import with engine-native settings.** Set filtering, mipmaps, pixels-per-unit/world scale,
           color space, compression, sprite slicing, texture types, materials, and collision deliberately.
           Read the relevant engine skill before editing engine files.
        9. **Validate in context.** Inspect a contact sheet and the actual game at native resolution.
           Check silhouette, scale, animation stability, seams, legibility, palette, collision fit, memory,
           and compression artifacts. Iterate on the source asset, not only on runtime compensations.
        10. **Record provenance.** Keep the source URL/tool, license or generation note, edit history, and
            restrictions beside the manifest. Preserve embedded provenance metadata when the pipeline can.

        ## Choose the production path

        | Need | Default path |
        |------|--------------|
        | Existing asset needs a controlled change | Edit the original/reference; state what must remain unchanged |
        | New 2D visual family | Approve seed → generate/source family → normalize → preview → import |
        | True pixel art | Use generated work as a draft; enforce grid, palette, clusters, and frames with pixel tools |
        | Tileable surface or tileset | Produce a small family; repair seams; test repeated 3×3 before approval |
        | UI art or icons | Keep text and interaction code-native; prefer SVG/vector for simple geometric symbols |
        | 3D model or material | Use concepts as reference; author/clean in a DCC; validate topology, UVs, scale, pivots, and LODs |
        | No generation/edit tool is available | Build the brief and manifest; source licensed assets or keep explicit greybox placeholders |
        | Audio asset | Route sound implementation and mixing to `audio-design`; still track source/license in the manifest |

        ## Image-generation handoff

        When a capable image generation or editing tool is installed, use it for live visual creation. If
        the workspace exposes an `imagegen` skill, read and follow it for the actual generation/edit call;
        this skill owns the game-art brief, constraints, normalization, and acceptance gates.

        Build prompts from these blocks:

        ```text
        ROLE/PURPOSE: production asset for [gameplay role]
        SUBJECT: [specific object/character and action]
        VIEW: [orthographic/top-down/side/three-quarter], [camera and facing]
        ART DIRECTION: [shape language], [palette roles], [materials], [edge treatment]
        GAME-SCALE READ: [silhouette and focal details that must survive at WxH]
        TECHNICAL OUTPUT: [dimensions/aspect], [transparent or scene background], [frame/slot count]
        LOCKS: preserve [identity, proportions, palette, costume, lighting, line weight]
        EXCLUDE: text, labels, mockup frames, scenery, duplicate objects, cropped edges, signatures
        ```

        For edits, say both what changes and what stays fixed. Ask for transparent output through the
        tool's native transparency option when available, then verify the alpha channel—prompt wording
        alone does not guarantee transparency.

        ## Raster QA recipes

        Inspect constraints and emit a machine-readable report. `--require-alpha` also fails an RGBA file
        whose every pixel is opaque, which is how a baked background or fake checkerboard shows up:

        ```bash
        python scripts/asset_report.py assets/player-idle.png \
          --expect-size 64x64 --require-alpha --max-colors 48 --json
        ```

        Build a nearest-neighbor contact sheet over a checkerboard:

        ```bash
        python scripts/build_preview_sheet.py output/player/*.png \
          --out output/player-preview.png --columns 4 --cell-size 192
        ```

        Run script paths relative to this skill directory, or resolve the installed skill path first.
        Both scripts require Python 3.10+ and Pillow 10–13 (Pillow 13 needs Python 3.11+). Install the
        only dependency with `python -m pip install -r scripts/requirements.txt` when it is not already
        available.

        ## Quality gates

        - **Cohesion:** related assets share palette roles, line/edge treatment, view, light direction,
          scale, and detail density.
        - **Gameplay read:** silhouettes and state changes remain clear at native resolution, in motion,
          and over real backgrounds.
        - **Technical fit:** exact size/frame count, usable alpha, stable anchors/pivots, correct color
          space/filtering, no clipped content, no accidental labels or baked mockup chrome.
        - **Animation:** identity, volume, proportions, costume, facing, and baseline do not drift; timing
          and anticipation read in an in-engine preview.
        - **Tiles/backgrounds:** required edges tile without seams; repetition is tolerable; parallax
          layers have intentional depth and no baked collision cues.
        - **3D:** transforms, scale, pivot, normals, UVs, materials, topology, rig, collision proxies,
          LODs, and runtime format are checked rather than inferred from a render.
        - **Rights:** every shipped file has recorded provenance and terms compatible with the project.

        Do not call an asset production-ready from a prompt result alone. Approval requires the relevant
        technical checks plus an in-engine or native-scale visual inspection.

        ## References

        - For visual-system decisions and maintaining consistency, read
          `references/art-direction.md`.
        - For sprites, animation strips, tiles, backgrounds, UI art, and engine import settings, read
          `references/raster-pipeline.md`.
        - For concept-to-mesh, textures, glTF/GLB, LOD, collision, and runtime validation, read
          `references/three-d-pipeline.md`.
        - For licenses, generated-media records, and provenance, read
          `references/provenance.md`.

        ## Related skills

        - `game-ui-ux` for layout, navigation, readability, and accessible interaction.
        - `game-feel`, `shader-programming`, and `audio-design` for presentation after the source art fits.
        - Engine import/rendering skills such as `godot-tilemap`, `unity-tilemap-2d`,
          `pixijs-rendering`, and `threejs-gltf-loading`.
    - name: game-feel
      description: Add "juice" and game feel that makes actions satisfying — screen shake, hit-stop/freeze frames, tweened/eased motion, squash & stretch, knockback, and layered audio-visual feedback — as engine-neutral techniques that pair with the detected engine's tween, particle, and camera APIs. Use when the user mentions game feel, juice, "make it feel good/punchy", screen shake, hit stop, screen freeze, easing, squash and stretch, impact frames, or feedback/polish on hits, jumps, pickups, and deaths.
      instructions: |
        ---
        name: game-feel
        description: >
          Add "juice" and game feel that makes actions satisfying — screen shake, hit-stop/freeze
          frames, tweened/eased motion, squash & stretch, knockback, and layered audio-visual
          feedback — as engine-neutral techniques that pair with the detected engine's tween,
          particle, and camera APIs. Use when the user mentions game feel, juice, "make it feel
          good/punchy", screen shake, hit stop, screen freeze, easing, squash and stretch, impact
          frames, or feedback/polish on hits, jumps, pickups, and deaths.
        ---

        # Game feel (juice)

        The difference between a mechanic that *works* and one that feels *good* is feedback: the
        layered, slightly-exaggerated response an action provokes. This skill covers the engine-
        neutral techniques — screen shake, hit-stop, easing, squash & stretch, knockback, and stacked
        feedback — and tells you how to apply them without burying the underlying simulation. It
        **adds polish on top of** an existing mechanic; it does not implement the mechanic.

        ## When to use

        - Use when an action (hit, jump, dash, pickup, death, button press) is mechanically correct
          but feels weak, weightless, or unsatisfying, and you want it to feel responsive and punchy.
        - Use to add screen shake, hit-stop/freeze frames, eased motion, squash & stretch, knockback,
          flashes, or to layer multiple feedback channels onto one event.
        - Use to decide *how much* juice is enough and where it crosses into noise.

        **When *not* to use:** for the raw controller math (jump height, coyote time) use the
        `platformer` genre and the engine movement skill. For camera *follow/deadzone/orbit* framing
        use `camera-systems` (this skill only triggers the shake). For mixing, ducking, and adaptive
        music use `audio-design`. For shader-based dissolves/flashes use `shader-programming` and the
        engine shader skill. For the concrete tween/particle node APIs, use the engine animation skill
        (`godot-animation`, `unity-animation`).

        ## Core principle: feedback is layered and exaggerated

        One satisfying hit is usually **5–8 tiny responses firing together** within ~100 ms: a sound,
        a particle burst, a brief hit-stop, a flash, a knockback, a small screen shake, and a number
        popping up. Each is cheap; stacked, they read as "impact". Two rules keep it from becoming a
        mess: **(1)** exaggerate *briefly* and return to rest (juice is transient, not a new resting
        state); **(2)** scale juice to event importance — a footstep is not a boss death.

        ## Core workflow

        1. **Confirm the event hooks exist.** Juice attaches to discrete events: `on_hit`, `on_land`,
           `on_pickup`, `on_death`, `on_fire`. If the mechanic doesn't emit these, add them first.
        2. **Pick feedback channels per event** from the menu (sound, particles, shake, hit-stop,
           flash, knockback, tween, number pop). Start with 2–3; add until it reads, then stop.
        3. **Make motion eased, not linear.** Route scale/position/UI changes through a tween with an
           ease (overshoot for "pop", ease-out for "settle"). Linear motion feels robotic.
        4. **Reserve hit-stop and shake for impact.** They are the strongest, most abusable tools —
           short durations, scaled to importance, and never on routine actions.
        5. **Keep feedback off the critical simulation.** Shake moves the *camera/visual*, not the
           body; hit-stop uses time scale or a real-time pause, not a gameplay-logic stall.
        6. **Tune by importance tiers.** Define small/medium/large feedback presets and assign events
           to a tier, so the whole game's juice stays consistent and proportional.
        7. **Verify by playing and watching.** Trigger the event repeatedly; confirm the feedback
           fires, returns to rest, and is not nauseating or input-blocking. Report what you observed
           (does shake decay? does input still register during hit-stop?).

        ## Patterns

        ### 1. Screen shake by decaying "trauma" (smooth, not a random jitter)

        ```gdscript
        # Godot 4.7. Store trauma 0..1; shake = trauma^2 so small hits barely move, big hits punch.
        # Drives a Camera2D OFFSET (the visual), never the player body. Decays every frame.
        # Camera2D.ignore_rotation defaults to true, so set it false or the roll does nothing.
        @export var decay := 1.2          # trauma lost per second
        @export var max_offset := Vector2(12, 8)
        @export var max_roll := 0.1       # radians
        var trauma := 0.0
        var _t := 0.0

        func add_trauma(amount: float) -> void:
            trauma = clampf(trauma + amount, 0.0, 1.0)   # hits ADD; they don't reset

        func _process(dt: float) -> void:
            if trauma <= 0.0: return
            trauma = maxf(trauma - decay * dt, 0.0)
            var shake := trauma * trauma                  # quadratic: gentle low, sharp high
            _t += dt * 30.0
            # Smooth pseudo-random via sampled noise/sin, NOT rand each frame (that buzzes).
            offset = Vector2(max_offset.x * shake * sin(_t * 1.7),
                             max_offset.y * shake * sin(_t * 2.3))
            rotation = max_roll * shake * sin(_t * 1.1)
        # Unity 6.3 LTS: identical model on a CinemachineCamera via CinemachineBasicMultiChannelPerlin
        # (set AmplitudeGain/FrequencyGain from trauma^2); for one-off impacts, CinemachineImpulseSource
        # on the hitter + CinemachineImpulseListener on the camera — see camera-systems.
        ```

        ### 2. Hit-stop / freeze frame (sell impact by briefly stopping time)

        ```gdscript
        # Godot 4.7. Drop time scale, then restore after a REAL-TIME delay (unaffected by time_scale).
        var _hit_stop_id := 0

        func hit_stop(duration := 0.08, slow := 0.05) -> void:
            _hit_stop_id += 1
            var my_id := _hit_stop_id
            Engine.time_scale = slow
            # 4th arg ignore_time_scale=true → the timer still fires while the game is frozen.
            await get_tree().create_timer(duration, true, false, true).timeout
            if my_id == _hit_stop_id:       # a newer hit-stop owns the restore; don't cut it short
                Engine.time_scale = 1.0
        ```

        ```csharp
        // Unity 6.3 LTS (C#). WaitForSecondsRealtime ignores Time.timeScale, so the timer still elapses.
        IEnumerator HitStop(float duration = 0.08f, float slow = 0.05f) {
            Time.timeScale = slow;
            yield return new WaitForSecondsRealtime(duration);
            Time.timeScale = 1f;            // RIGHT: real-time wait. WRONG: WaitForSeconds (never resumes at scale 0)
        }
        ```

        ### 3. Squash & stretch + overshoot via an eased tween (the "pop")

        ```gdscript
        # Godot 4.7. Conserve volume: stretch one axis, squash the other, then spring back with overshoot.
        func pop(node: Node2D) -> void:
            node.scale = Vector2(1.3, 0.7)                       # instant squash on the event
            var tw := create_tween()
            tw.tween_property(node, "scale", Vector2.ONE, 0.18) \
              .set_trans(Tween.TRANS_BACK).set_ease(Tween.EASE_OUT)   # BACK = overshoots past 1, settles
        # RIGHT: ease back (TRANS_BACK/ELASTIC) for life. WRONG: linear tween → mechanical, dead.
        ```

        ### 4. A feedback bundle scaled by importance (keep juice proportional)

        ```gdscript
        # One call per event; the tier decides intensity so the whole game stays consistent.
        func feedback(event_pos: Vector2, tier: String) -> void:
            match tier:
                "small":  AudioBus.play("tick");  Camera.add_trauma(0.15)
                "medium": AudioBus.play("hit");   Camera.add_trauma(0.4);  hit_stop(0.05); spawn_particles(event_pos, 6)
                "large":  AudioBus.play("boom");  Camera.add_trauma(0.8);  hit_stop(0.12); spawn_particles(event_pos, 30); flash_white(0.06)
        ```

        ## Pitfalls

        - **Shaking the player/body instead of the camera offset** desyncs collision and aim. Shake
          the camera (or a visual pivot), never the simulated transform.
        - **Random offset every frame** buzzes like static. Drive shake from sampled noise/sin and a
          decaying trauma value so it's smooth and self-ending.
        - **Hit-stop with `WaitForSeconds` / a scaled timer** never resumes (at time scale 0 the timer
          never advances). Use a real-time wait (`WaitForSecondsRealtime`, or Godot's
          `ignore_time_scale` timer).
        - **Hit-stop on every frame of a held attack** locks the game. Trigger it once per impact.
        - **Overlapping hit-stops** (two hits 30 ms apart) let the first timer restore time scale in
          the middle of the second freeze. Let only the newest call restore it, as above.
        - **Linear tweens everywhere** feel robotic. Ease almost everything; reserve overshoot
          (BACK/ELASTIC) for "pop" and ease-out for "settle".
        - **Permanent exaggeration** (scale never returns, shake never decays) becomes the new normal
          and stops reading as feedback. Juice must return to rest.
        - **Over-juicing routine actions** (full shake + hit-stop on every footstep) causes nausea and
          hides real impacts. Scale to importance; add a "reduce screen shake"/"reduce flashing"
          accessibility option.
        - **Feedback that blocks input** (long freeze, un-cancelable animation) hurts responsiveness.
          Keep juice short and let input buffer through it.

        ## References

        - For the trauma-shake math, easing-curve cheat sheet (which ease for pop vs settle), knockback
          + flash + number-pop recipes, importance-tier presets, and per-engine tween/particle bindings,
          read `references/feedback-recipes.md`.

        ## Related skills

        - `camera-systems` — owns camera follow/deadzone/orbit; this skill only feeds it shake trauma.
        - `godot-animation`, `unity-animation` — concrete tween/AnimationPlayer/particle APIs juice rides on.
        - `audio-design` — the sound layer of every feedback bundle; ducking and SFX variation.
        - `physics-tuning` — knockback forces and the timestep juice must not destabilize.
        - `platformer`, `fps-shooter`, `roguelike` — genres whose moment-to-moment feel this elevates.
    - name: level-design
      description: Design and build playable levels — the blockout/whitebox-to-playable workflow, player metrics and grid layout, pacing and flow (tension/rest curve), gating and the critical path, and encounter design. Engine-neutral practice. Use when the user mentions level design, blockout/whitebox/greybox, level layout, level pacing, encounter design, or the critical path through a level.
      instructions: |
        ---
        name: level-design
        description: >
          Design and build playable levels — the blockout/whitebox-to-playable workflow,
          player metrics and grid layout, pacing and flow (tension/rest curve), gating
          and the critical path, and encounter design. Engine-neutral practice. Use when
          the user mentions level design, blockout/whitebox/greybox, level layout, level
          pacing, encounter design, or the critical path through a level.
        ---

        # Level design

        A level is a **sequence of intentional experiences** delivered through space.
        Good level design is a *process*: define the metrics movement is built on, block
        out geometry with primitives, play it, then dress it — never the reverse. This
        skill is the engine-neutral practice; use `godot-tilemap`/`unity-tilemap-2d` to
        lay out 2D grids and gridmaps for 3D.

        ## When to use

        - Use to plan a level's structure: critical path, pacing, gating, encounters,
          and where the player learns vs is tested.
        - Use the **blockout → test → iterate → dress** workflow to build a level that
          plays well before any art exists.
        - Use to derive level **metrics** from the character's movement so geometry is
          reachable and fair.

        **When *not* to use:** to *generate* levels algorithmically, use `procedural-gen`
        (authored and procedural design are complementary). For the engine's tile/grid
        painting tools, use `godot-tilemap` / `unity-tilemap-2d`. For the movement
        abilities the metrics come from, that's the engine movement skill + `input-systems`.

        ## Core workflow

        1. **Derive metrics first.** Measure the character: max jump height and distance,
           run speed, reach, camera range. Every gap, ledge, and corridor is sized in
           these units. Lock them before building geometry.
        2. **Blockout (whitebox/greybox).** Build the whole level from untextured
           primitives at correct scale. Validate flow, sightlines, and reachability while
           changes are cheap. No art yet. Tools: Godot `CSGBox3D` and friends with
           `use_collision` on (prototype only: the docs flag their CPU cost, so bake to
           static meshes later), Unity's ProBuilder package (`com.unity.probuilder`),
           Unreal's Modeling Mode (Cube Grid), and a plain grey tileset for 2D.
        3. **Define the critical path** (start → goal) and the **golden path** you expect
           most players to take. Layer optional/secret paths off it.
        4. **Pace the experience.** Alternate tension and rest in a deliberate curve;
           don't run combat-combat-combat. Give the player room to breathe and to
           anticipate.
        5. **Teach, then test.** Introduce each mechanic in a safe space, let the player
           practice, then test it under pressure. Difficulty rises in a sawtooth, not a
           straight line.
        6. **Gate with intent.** Use locks/keys, abilities, and one-way drops to control
           order and pacing; guide with light, lines, and landmarks rather than walls.
        7. **Playtest and iterate.** Watch real players: where do they get lost, stuck,
           bored, or killed unfairly? Fix the blockout; only dress when it plays well.

        ## Patterns

        ### 1. Player metrics drive every dimension

        ```gdscript
        # Derive the metrics from the SAME constants the character controller uses, then
        # size geometry in these units. If the jump changes, the numbers follow.
        const RUN_SPEED      := 240.0   # px/s (or m/s in 3D)
        const JUMP_VELOCITY  := 420.0   # initial upward speed of a full jump
        const GRAVITY        := 980.0   # px/s², the value the controller applies
        const MAX_JUMP_H     := JUMP_VELOCITY * JUMP_VELOCITY / (2.0 * GRAVITY)  # 90: peak height
        const AIR_TIME       := 2.0 * JUMP_VELOCITY / GRAVITY   # ~0.86 s, take-off to same height
        const MAX_JUMP_DIST  := RUN_SPEED * AIR_TIME            # ~206: running jump, level ground
        const SAFE_GAP       := MAX_JUMP_DIST * 0.7   # comfortable, not pixel-perfect
        const HARD_GAP       := MAX_JUMP_DIST * 0.95  # a deliberate skill check
        # Build platforms so required jumps use SAFE_GAP; reserve HARD_GAP for optional reward.
        ```

        The formulas are the ideal arc. Variable jump height, a separate fall gravity,
        air acceleration, the fixed physics step and the collider's width all move the
        real numbers, and landing higher shortens the reach. Confirm them once in a
        test room with a measured gap ladder, then treat the measured values as the
        truth. A platform placed `MAX_JUMP_DIST + 1` away is impossible; one at
        `SAFE_GAP` is fair. Keep these constants beside the level data so designers and
        code agree.

        ### 2. Encounter / pacing as data (a tension timeline)

        ```gdscript
        # Author the level as a sequence of beats with an intended intensity (0..1).
        # This makes the pacing curve explicit and reviewable before you build rooms.
        const BEATS := [
            { "room": "entry",      "type": "teach",   "intensity": 0.1 },
            { "room": "hall_1",     "type": "combat",  "intensity": 0.5 },
            { "room": "vista",      "type": "rest",    "intensity": 0.1 },  # breather + reward
            { "room": "gauntlet",   "type": "combat",  "intensity": 0.8 },
            { "room": "save_room",  "type": "rest",    "intensity": 0.2 },  # before the boss
            { "room": "boss",       "type": "climax",  "intensity": 1.0 },
        ]
        # Read the intensity column top-to-bottom: it should rise overall but dip for rests
        # (a sawtooth), never flatline high. Drive spawns/music intensity from this.
        ```

        ### 3. Gating and the critical path (a small graph)

        ```gdscript
        # Model the level as rooms + gated connections. Validate that the goal is
        # reachable with the keys/abilities the player can actually obtain in order.
        const ROOMS := {
            "entry":   { "exits": [ { "to": "hall_1" } ] },
            "hall_1":  { "exits": [ { "to": "vista", "needs": "double_jump" },
                                    { "to": "side_room" } ] },           # optional branch
            "side_room": { "exits": [ { "to": "hall_1" } ], "grants": "double_jump" },
            "vista":   { "exits": [ { "to": "boss", "needs": "red_key" } ] },
        }

        # Grow the reachable set until nothing new opens: collect what each reached room
        # grants, then follow every exit whose `needs` is already held. Assumes keys are
        # never used up and doors never re-lock; model consumable keys as counts.
        func goal_reachable(rooms: Dictionary, start: String, goal: String) -> bool:
            var have := {}                                 # keys/abilities collected
            var reached := {start: true}
            var changed := true
            while changed:
                changed = false
                for room in reached.keys():
                    var info: Dictionary = rooms.get(room, {})
                    var grant = info.get("grants")
                    if grant != null and not have.has(grant):
                        have[grant] = true
                        changed = true
                    for exit in info.get("exits", []):
                        var open: bool = not exit.has("needs") or have.has(exit["needs"])
                        if open and not reached.has(exit["to"]):
                            reached[exit["to"]] = true
                            changed = true
            return reached.has(goal)
        # goal_reachable(ROOMS, "entry", "boss") is FALSE for the table above: no room
        # grants "red_key". That is exactly the soft-lock this check exists to catch.
        # Run it in a test or editor tool whenever the room graph changes.
        ```

        ## Pitfalls

        - **Dressing before it plays.** Detailing a blockout you haven't validated wastes
          the most expensive work on a layout you'll change. Greybox and test first.
        - **Geometry that ignores metrics**: gaps the jump can't clear, ledges below
          reach, corridors narrower than the camera needs. Size everything in player units.
        - **Flat pacing.** Wall-to-wall combat (or wall-to-wall calm) numbs the player.
          Alternate tension and rest; place a breather and a save before the climax.
        - **Testing a mechanic before teaching it.** Players meet a hazard for the first
          time in a lethal spot. Introduce safely, let them practice, then test.
        - **Soft-locks and dead ends.** A gate needs an ability/key obtainable only past
          the gate. Validate the critical path's key/ability order, not just connectivity.
        - **No readability / guidance.** Players get lost when nothing draws the eye. Use
          light, leading lines, color, and landmarks to point toward the path.
        - **One-way drops with no signposting** strand or surprise players. Telegraph
          irreversible moves.
        - **Confusing procedural with authored.** Generation gives variety, not
          authored pacing. Use `procedural-gen` for variety; hand-author for intent.

        ## References

        - `references/pacing-and-flow.md` — the difficulty/tension curve in depth,
          teaching-loop design (introduce→develop→twist→test), readability and guidance
          techniques, 2D vs 3D layout considerations, and a blockout review checklist.

        ## Related skills

        - `godot-tilemap`, `unity-tilemap-2d` — paint 2D level grids; gridmaps for 3D.
        - `procedural-gen` — generate variety to complement authored structure.
        - `game-ai` — encounter enemies that navigate the space you build.
        - `platformer`, `puzzle`, `roguelike` — genres that compose this skill.
    - name: performance-optimization
      description: "Find and fix game performance problems methodically — measure with the engine profiler first, reason about the frame-time budget, locate the CPU-vs-GPU bottleneck, then apply the right fix: object pooling, draw-call batching, fewer allocations/GC spikes, and asset budgets. Engine- neutral method that pairs with each engine's profiler. Use when the user mentions performance, optimize, low/dropping FPS, frame drops, stutter, lag, profiler, frame budget, draw calls, batching, garbage collection/GC spikes, object pooling, or \"the game runs slow\"."
      instructions: |
        ---
        name: performance-optimization
        description: >
          Find and fix game performance problems methodically — measure with the engine profiler first,
          reason about the frame-time budget, locate the CPU-vs-GPU bottleneck, then apply the right fix:
          object pooling, draw-call batching, fewer allocations/GC spikes, and asset budgets. Engine-
          neutral method that pairs with each engine's profiler. Use when the user mentions performance,
          optimize, low/dropping FPS, frame drops, stutter, lag, profiler, frame budget, draw calls,
          batching, garbage collection/GC spikes, object pooling, or "the game runs slow".
        ---

        # Performance optimization

        Performance work is a measurement discipline, not a bag of tricks. The method is always the
        same: **profile → find the one bottleneck → fix that → measure again**. This skill teaches that
        loop and the highest-leverage fixes (pooling, batching, allocation control, asset budgets), and
        points you at each engine's profiler. It pairs with `physics-tuning` for simulation cost.

        ## When to use

        - Use when the frame rate is low or uneven, the game stutters/hitches, or it must hit a target
          (60 FPS desktop, 30/60 mobile) and currently doesn't.
        - Use to decide *what* to optimize: profile, read the frame budget, and identify whether the CPU
          or GPU is the bottleneck before changing any code.
        - Use to apply specific fixes: object pooling, draw-call/batch reduction, removing per-frame
          allocations and GC spikes, and setting asset budgets.

        **When *not* to use:** for physics jitter/tunneling/timestep specifically, use `physics-tuning`.
        For the engine's concrete profiler UI and rendering settings, use that
        engine skill (`godot-export` covers some build settings; engine cores cover the rest). This skill
        is the cross-engine method and the shared fixes.

        ## The golden rule: measure first, never guess

        Most performance "fixes" applied without profiling target the wrong thing and add complexity for
        no gain. **Do not optimize code you have not measured.** Open the profiler, find the single
        biggest cost in a representative scene on representative hardware, and fix that. Re-measure to
        confirm the fix helped before moving on. Profile a **release/optimized build** where it matters —
        editor and debug builds lie (editor overhead, no compiler optimization).

        ## Core workflow

        1. **Define the target and reproduce.** State the goal (e.g. 60 FPS = 16.67 ms/frame) and find a
           repeatable worst-case scene. "Sometimes slow" is unfixable; a reproducible spike is fixable.
        2. **Profile before touching code.** Run the engine profiler and read the frame: total frame
           time, and the split between CPU (game logic, physics, scripts) and GPU (rendering).
        3. **Find the bottleneck — CPU or GPU.** If GPU time ≫ CPU, attack draw calls/overdraw/shaders/
           resolution. If CPU time dominates, attack scripts/physics/allocations. Fixing the wrong side
           does nothing.
        4. **Fix the single biggest cost.** Prefer an **algorithmic** win (do less work, cache, spatial
           partition, run less often) over micro-optimizing a hot line. Apply the matching shared fix
           (pooling, batching, allocation removal).
        5. **Re-measure on the same scene/hardware.** Confirm the number moved. Keep or revert based on
           data, not intuition.
        6. **Set budgets so it stays fixed.** Per-frame ms budgets per subsystem, plus asset budgets
           (texture sizes, triangle counts, draw-call ceilings); add a perf check to verification.
        7. **Report measured numbers.** State before/after frame time, the bottleneck found, and the fix
           — never "should be faster". If you could only measure in-editor, say so.

        ## Patterns

        ### 1. Frame budget math (turn "feels slow" into a number)

        ```text
        target FPS → frame budget:   60 FPS = 16.67 ms   |   30 FPS = 33.3 ms   |   120 FPS = 8.33 ms
        The WHOLE frame (CPU sim + render submit + GPU) must fit the budget; the GPU runs in parallel,
        so the slower of CPU-frame and GPU-frame sets your FPS. Allocate sub-budgets, e.g. @60 FPS:
          gameplay/scripts ~5 ms · physics ~3 ms · rendering(CPU submit) ~4 ms · UI/other ~2 ms · slack.
        If one subsystem blows its slice, that's your target — not whatever you assumed.
        ```

        ### 2. Measure with the engine profiler (do this before any fix)

        ```text
        Godot 4.7     : Debugger ▸ Profiler (script/physics time), Visual Profiler (CPU vs GPU render time
                        per pass) and Monitors tab (FPS, draw calls, memory).
                        In code: Performance.get_monitor(Performance.TIME_PROCESS) returns SECONDS
                        (× 1000 for ms); Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME for draw calls.
        Unity 6.3 LTS : Profiler window (CPU/GPU/Memory/Rendering modules) + Frame Debugger for draw calls.
                        In code: ProfilerRecorder on "CPU Main Thread Frame Time" / "GPU Frame Time"
                        (release players need Frame Timing Stats enabled in Player Settings).
        Unreal 5.8    : `stat unit` (Frame / Game / Draw / RHIT / GPU ms), `stat fps`,
                        `stat scenerendering` (draw calls); Unreal Insights for deep traces.
        # Read the split: Game = gameplay thread, Draw = render thread (both CPU), GPU = the graphics card.
        # Whichever is closest to Frame is the bottleneck; that decides the fix.
        ```

        ### 3. Object pooling (stop allocating/freeing in hot loops)

        ```gdscript
        # Bullets, particles, enemies, damage numbers: reuse a fixed set instead of instantiate()/free()
        # every frame — that thrashes memory and (in C#) feeds the GC.
        var _pool: Array[Node2D] = []                     # Node3D for 3D; both have `visible`
        func acquire() -> Node2D:
            var n: Node2D = _pool.pop_back() if not _pool.is_empty() else bullet_scene.instantiate()
            n.set_process(true); n.visible = true
            return n
        func release(n: Node2D) -> void:
            n.set_process(false); n.visible = false       # disable + hide; DON'T free
            _pool.append(n)                                # back to the pool for reuse
        # RIGHT: pre-warm the pool at load; reuse. WRONG: instantiate()/queue_free() per shot.
        ```

        ### 4. Cut draw calls (the most common GPU-side win)

        ```text
        Draw calls and render-state changes (material/shader/texture/blend switches) cost CPU submit time;
        thousands of them make the render thread the bottleneck. 2D batchers merge runs of sprites that
        share state (most bind several textures per batch), so ordering and atlasing decide the count.
        - Atlas textures and share materials so sprites/meshes batch into one call.
        - Identical meshes → GPU instancing (Unity; under URP/HDRP the SRP Batcher or GPU Resident Drawer
          takes precedence), MultiMesh / MultiMeshInstance (Godot), Instanced Static Mesh (Unreal).
        - Static geometry → static batching / baking; mark non-moving objects static.
        - Reduce overdraw: limit large overlapping transparent/particle layers (they re-shade pixels).
        - Fewer real-time lights/shadows; bake lighting where it doesn't move.
        Measure draw calls before and after — the count should drop, and so should GPU frame time.
        ```

        ### 5. Kill per-frame allocations (GC spikes = stutter)

        ```csharp
        // Unity 6.3 LTS (C#). Allocating every frame fills the managed heap; the GC then stalls a frame.
        // WRONG (new array + scene walk every call):
        //   foreach (var e in FindObjectsByType<Enemy>(FindObjectsSortMode.None)) ...  // + LINQ, new[]
        // (FindObjectsOfType is obsolete in Unity 6.3; its replacement still allocates.)
        // RIGHT: cache references once, reuse buffers, avoid LINQ/boxing in Update.
        void Update() {
            _hits = Physics.RaycastNonAlloc(ray, _hitBuffer);   // reuse a preallocated array
            for (int i = 0; i < _hits; i++) { /* ... */ }       // no per-frame allocation
        }   // hit order is undefined and a full buffer may miss the nearest hit: size it, sort if needed
        // Godot/GDScript: avoid building new arrays/dictionaries every frame in _process; reuse them.
        ```

        ## Pitfalls

        - **Optimizing without profiling.** The intuitive culprit is usually wrong. Measure first, every
          time.
        - **Profiling the editor / a debug build.** Editor overhead and unoptimized code mislead. Profile
          a release build on target hardware for real numbers.
        - **Fixing the wrong side.** Micro-optimizing CPU code when the GPU is the bottleneck (or vice
          versa) changes nothing. Check the CPU-vs-GPU split first.
        - **Micro-optimizing over algorithm.** Shaving a function when an O(n²) loop or a per-frame
          full-scene query is the real cost. Reduce the work, don't polish it.
        - **Instantiate/free in hot loops.** Spawning and destroying bullets/particles every frame causes
          fragmentation and GC spikes. Pool them.
        - **Per-frame allocations / LINQ / boxing in `Update`** (C#) feed the GC → periodic hitches.
          Cache and reuse.
        - **Draw-call explosion** from unique materials and unbatched sprites/meshes. Atlas, share
          materials, instance, batch.
        - **Unity "Enable GPU Instancing" with no effect** under URP/HDRP: the SRP Batcher takes
          precedence for compatible shaders. Check the Frame Debugger; for many identical meshes use the
          GPU Resident Drawer (Forward+, compute-capable APIs, not OpenGL ES).
        - **Overdraw** from stacked transparents/particles/full-screen effects re-shading pixels.
        - **No budgets.** Without per-subsystem ms and asset ceilings, performance silently regresses;
          enforce them in your build/CI checks.
        - **Optimizing too early.** Don't contort a prototype for performance before it's fun or measured.

        ## References

        - For per-engine profiler walkthroughs, the CPU-vs-GPU triage flowchart, a complete pooling
          manager, batching/instancing rules per engine, allocation/GC guidance, LOD/culling, and asset
          budgets (texture sizes, triangle counts, audio, mobile thermals), read
          `references/profiling-and-budgets.md`.

        ## Related skills

        - `physics-tuning` — simulation cost, fixed-step budget, sleeping bodies, broadphase layers.
        - `godot-export` — release/build settings that affect measured performance.
        - `procedural-gen`, `game-ai` — common CPU hotspots (generation, pathfinding) to budget and defer.
        - `roguelike`, `tower-defense`, `survival-crafting` — entity-heavy genres that need pooling/budgets.
    - name: roblox-datastores
      description: "Persist player data in Roblox with DataStoreService: GetDataStore, GetAsync/ SetAsync/UpdateAsync/IncrementAsync wrapped in pcall, load-on-join and save-on-leave plus BindToClose, retries, and OrderedDataStore leaderboards. Use when saving or loading persistent data in a Roblox experience — when the user mentions DataStore, DataStoreService, GetAsync, SetAsync, UpdateAsync, save player data, or leaderboards. For general Luau scripting use roblox-luau."
      instructions: |
        ---
        name: roblox-datastores
        description: >
          Persist player data in Roblox with DataStoreService: GetDataStore, GetAsync/
          SetAsync/UpdateAsync/IncrementAsync wrapped in pcall, load-on-join and
          save-on-leave plus BindToClose, retries, and OrderedDataStore leaderboards. Use
          when saving or loading persistent data in a Roblox experience — when the user
          mentions DataStore, DataStoreService, GetAsync, SetAsync, UpdateAsync, save player
          data, or leaderboards. For general Luau scripting use roblox-luau.
        ---

        # Roblox DataStores

        Persist data across sessions in Roblox with `DataStoreService`: loading on join,
        saving on leave and shutdown, safe updates, retries, and ordered stores for
        leaderboards. Server-side only.

        ## When to use

        - Use to save/load player progress (coins, inventory, levels), build persistent
          leaderboards, or fix data loss, overwrites, and throttling.
        - Use when server code calls `DataStoreService`, `GetDataStore`, `GetAsync`,
          `SetAsync`, `UpdateAsync`, or `GetOrderedDataStore`.

        **When *not* to use:** general scripting, services, remotes, the client/server
        split → `roblox-luau`. High-frequency temporary state (matchmaking, per-round) →
        memory stores (a different service). Engine-agnostic persistence theory →
        `save-systems`.

        ## Core workflow

        1. **Enable Studio access once.** In a published place, File → Experience Settings →
           Security → *Enable Studio Access to API Services* (use a separate test place; Studio
           hits the same live data as players). DataStores work only from server `Script`s,
           never `LocalScript`s.
        2. **Get a store, then read/write by key.** `DataStoreService:GetDataStore("Name")`;
           key per player is usually `"Player_" .. player.UserId`.
        3. **Wrap every call in `pcall`.** `GetAsync`/`SetAsync`/`UpdateAsync` are network
           calls that can fail; an unguarded failure errors the thread and risks data loss.
        4. **Load on `PlayerAdded`, save on `PlayerRemoving`, and also `BindToClose`.** A
           leaving player and a shutting-down server both need a final save.
        5. **Prefer `UpdateAsync` for read-modify-write** (multi-server safe) over `SetAsync`
           (blind overwrite). On a failed load, do **not** overwrite with defaults — abort
           the save so you don't wipe good data.
        6. **Use `OrderedDataStore` for ranked data** (leaderboards) via `GetSortedAsync`.
           Test by joining, changing data, rejoining, and confirming it persisted.

        ## Patterns

        ### 1. Load on join (pcall-guarded)

        ```lua
        local DataStoreService = game:GetService("DataStoreService")
        local Players = game:GetService("Players")
        local store = DataStoreService:GetDataStore("PlayerData")

        local DEFAULT = { Coins = 0, Level = 1 }

        Players.PlayerAdded:Connect(function(player)
            local key = "Player_" .. player.UserId
            local ok, data = pcall(function()
                return store:GetAsync(key)
            end)

            if not ok then
                -- Load FAILED (network). Do not treat as a new player; flag so we never save
                -- over their real data with defaults.
                warn("Load failed for", player.Name, data)
                player:SetAttribute("DataLoaded", false)
                return
            end

            player:SetAttribute("DataLoaded", true)
            local profile = data or DEFAULT          -- nil == genuinely new player
            applyToLeaderstats(player, profile)
        end)
        ```

        ### 2. Save with UpdateAsync (multi-server safe)

        ```lua
        -- UpdateAsync reads the latest value, then writes what the callback returns.
        -- The callback MUST NOT yield (no task.wait, no further Async calls inside it), and it
        -- can run more than once if another server writes the key first, so keep it pure.
        local function savePlayer(player)
            -- Save only after a confirmed load. `~= true` also covers a player who leaves while
            -- GetAsync is still in flight (attribute still nil), which `== false` would miss.
            if player:GetAttribute("DataLoaded") ~= true then return end
            local key = "Player_" .. player.UserId
            local newData = gatherDataFor(player)    -- a plain table of serializable values

            local ok, err = pcall(function()
                store:UpdateAsync(key, function(old)
                    -- merge/decide here; return nil to cancel the write
                    return newData
                end)
            end)
            if not ok then warn("Save failed for", player.Name, err) end
        end
        ```

        ### 3. Save on leave AND on shutdown

        ```lua
        Players.PlayerRemoving:Connect(savePlayer)

        -- BindToClose runs when the server shuts down; save everyone still in.
        -- The server waits at most 30 seconds for it, so save in parallel and yield until done.
        game:BindToClose(function()
            local players = Players:GetPlayers()
            local remaining = #players
            if remaining == 0 then return end
            for _, player in players do
                task.spawn(function()
                    savePlayer(player)
                    remaining -= 1
                end)
            end
            while remaining > 0 do task.wait() end
        end)
        ```

        ### 4. Retry with backoff (transient failures)

        ```lua
        local function withRetry(fn, attempts)
            attempts = attempts or 3
            for i = 1, attempts do
                local ok, result = pcall(fn)
                if ok then return true, result end
                if i < attempts then task.wait(2 ^ i) end   -- 2s, 4s, ... backoff
            end
            return false
        end

        local ok, data = withRetry(function() return store:GetAsync(key) end)
        ```

        Retry only operations that are safe to repeat. A failed write is not proof the write did
        not happen: the server may simply have missed the response. Re-running an `UpdateAsync`
        that writes the full saved state is harmless; re-running `IncrementAsync` can add twice.
        When the outcome matters, confirm it with an uncached read (`DataStoreGetOptions` with
        `UseCache = false`) before retrying.

        ### 5. Increment a counter

        ```lua
        -- IncrementAsync is a convenience for integer read-modify-write (still wrap it).
        local ok, newTotal = pcall(function()
            return store:IncrementAsync("Visits_" .. player.UserId, 1)
        end)
        ```

        ### 6. Leaderboard with OrderedDataStore

        ```lua
        local boards = DataStoreService:GetOrderedDataStore("Coins")

        -- Write a player's score (call when it changes, not every frame).
        pcall(function() boards:SetAsync("Player_" .. player.UserId, coins) end)

        -- Read the top 10, descending.
        local ok, pages = pcall(function()
            return boards:GetSortedAsync(false, 10)   -- ascending=false → highest first
        end)
        if ok then
            for rank, entry in ipairs(pages:GetCurrentPage()) do
                print(rank, entry.key, entry.value)   -- entry.value is the number
            end
        end
        ```

        ## Pitfalls

        - **Unhandled failure wipes progress** → always `pcall` Async calls; on a failed
          *load*, mark the session and refuse to *save* so defaults never overwrite real data.
        - **`SetAsync` race between servers** → two servers writing the same key can clobber
          each other. Use `UpdateAsync` for read-modify-write so each write sees the latest.
        - **Yielding inside the `UpdateAsync` callback** → the callback can't call
          `task.wait` or other Async functions; compute the new value beforehand and return it.
        - **Side effects inside the `UpdateAsync` callback** → Roblox re-runs the callback when
          another server changed the key between read and write, so granting items, firing
          remotes, or incrementing counters there can happen twice. Act after the call returns.
        - **Saving a player who left mid-load** → `PlayerRemoving` can fire while `GetAsync` is
          still yielding. Gate saves on "load succeeded", not on "load did not fail".
        - **No `BindToClose` save** → players in the server at shutdown lose unsaved progress;
          add `game:BindToClose` and wait for saves to finish within its budget.
        - **Throttling / "too many requests"** → respect per-key and per-minute limits; don't
          save on every value change. Batch and save on a timer / on leave. `GetAsync` is
          cached for about four seconds, so immediate re-reads may be stale. Studio Run mode
          uses its own lower static limits; Roblox recommends testing rate limits in Team Create.
        - **Storing non-serializable values** → only JSON-serializable data persists: numbers,
          strings, booleans, and tables with string/number keys. `Instance`s, `Vector3`,
          `CFrame`, and functions do not — serialize them to plain tables first.
        - **Testing without API access** → DataStore requests in Studio error (writes report
          `StudioAccessToApisNotAllowed`) until *Enable Studio Access to API Services* is on (and
          they don't work from a `LocalScript`).
        - **`DataStoreKeyInfo` is nil for ordered stores** → `OrderedDataStore` doesn't
          support versioning/metadata; use a regular `DataStore` when you need those.

        ## References

        - For session locking (preventing duplicate data across servers), versioning/
          metadata with `DataStoreSetOptions`, ordered-store pagination
          (`AdvanceToNextPageAsync`), the key error codes and request limits, and
          Right-to-be-Forgotten compliance, read `references/sessions-and-limits.md`.

        ## Related skills

        - `roblox-luau` — services, instances, events, and the server/client model.
        - `save-systems` — engine-agnostic serialization, slots, and migration.
    - name: roblox-luau
      description: "Script a Roblox experience in Luau: get services, create and parent Instances, connect events, run server Scripts vs client LocalScripts, and communicate across the client/server boundary with RemoteEvents/RemoteFunctions (server-authoritative). Use when building or debugging Roblox Studio scripts — when the user mentions Roblox, Luau, services, RemoteEvent, Instance.new, PlayerAdded, or client vs server. For saving player data use roblox-datastores."
      instructions: |
        ---
        name: roblox-luau
        description: >
          Script a Roblox experience in Luau: get services, create and parent Instances,
          connect events, run server Scripts vs client LocalScripts, and communicate across
          the client/server boundary with RemoteEvents/RemoteFunctions (server-authoritative).
          Use when building or debugging Roblox Studio scripts — when the user mentions
          Roblox, Luau, services, RemoteEvent, Instance.new, PlayerAdded, or client vs
          server. For saving player data use roblox-datastores.
        ---

        # Roblox Luau Scripting

        Script a Roblox experience in **Luau**: services, `Instance`s, events, the
        server/client split, and secure cross-boundary communication. Targets the current
        Roblox engine and Studio.

        ## When to use

        - Use when writing Roblox scripts: getting services, creating/parenting instances,
          connecting events, deciding server vs client, or wiring `RemoteEvent`/
          `RemoteFunction` communication.
        - Use when the project has `Script`/`LocalScript`/`ModuleScript` objects, `.rbxl(x)`
          places, or a Rojo `*.project.json`, and code calls `game:GetService(...)`.

        **When *not* to use:** persisting data across sessions → `roblox-datastores`.
        Remote protocol architecture, exploit hardening, rate limits, high-frequency replication, and
        multi-client abuse testing → `roblox-networking`. Generic Lua questions unrelated to the Roblox
        API. Engine-agnostic input/save architecture → `input-systems` / `save-systems`.

        ## Core workflow

        1. **Get services with `game:GetService("Name")`.** Common ones: `Players`,
           `Workspace`, `ReplicatedStorage` (shared client+server), `ServerScriptService`
           (server-only code), `ServerStorage`, `RunService`, `UserInputService` (client).
        2. **Know where code runs.** A `Script` runs on the **server**; a `LocalScript`
           runs on a **client** (in `StarterPlayerScripts`, `StarterGui`, or the player's
           character). A `Script` whose `RunContext` is `Client` also runs on clients, from
           `ReplicatedStorage`; check `RunContext` before deciding where a `Script` runs. A
           `ModuleScript` is shared code you `require`.
        3. **Create instances deliberately.** `local p = Instance.new("Part")`, set its
           properties, then set `p.Parent` **last** (parenting triggers replication).
        4. **React with events.** `:Connect` to signals like `Players.PlayerAdded`,
           `part.Touched`, or `RunService.Heartbeat`. Disconnect when done to avoid leaks.
        5. **Cross the client/server boundary with Remotes — and never trust the client.**
           Clients request via `RemoteEvent:FireServer(...)`; the server validates and
           applies. The server is authoritative for all game state.
        6. **Test in Studio** with **Test** / **Test Here** / **Server & Clients**; use the
           Output window and the Client/Server toggle to confirm where code ran.
        7. **Run static checks before Studio when the project already has the tools.** Put
           `std = "roblox"` in the root `selene.toml`, then run `selene .`.
           For a Rojo project, write the sourcemap once with
           `rojo sourcemap default.project.json --output sourcemap.json`, then run
           `luau-lsp analyze --sourcemap=sourcemap.json src`, passing the Roblox type definitions
           with `--definitions` (`luau-lsp analyze --help` lists the flags). Studio Script Sync
           projects may not have a sourcemap.

        ## Patterns

        ### 1. Server Script: react to players joining (leaderstats)

        ```lua
        -- ServerScriptService/Leaderboard.server.luau  (a Script = runs on the server)
        local Players = game:GetService("Players")

        local function onPlayerAdded(player: Player)
            local stats = Instance.new("Folder")
            stats.Name = "leaderstats"          -- this name makes it show on the leaderboard

            local coins = Instance.new("IntValue")
            coins.Name = "Coins"
            coins.Value = 0
            coins.Parent = stats

            stats.Parent = player               -- parent LAST
        end

        Players.PlayerAdded:Connect(onPlayerAdded)
        ```

        ### 2. Create and configure an instance

        ```lua
        local Workspace = game:GetService("Workspace")

        local part = Instance.new("Part")
        part.Size = Vector3.new(4, 1, 4)
        part.Position = Vector3.new(0, 10, 0)
        part.Anchored = true                    -- won't fall under gravity
        part.BrickColor = BrickColor.new("Bright blue")
        part.Parent = Workspace                 -- set Parent last so it replicates once, fully
        ```

        ### 3. Connect an event (and disconnect to avoid leaks)

        ```lua
        local debounce = false
        local connection
        connection = part.Touched:Connect(function(hit: BasePart)
            local character = hit.Parent
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")
            if not humanoid or debounce then return end
            debounce = true
            humanoid.Health -= 10
            task.wait(1)                        -- task.wait, NOT the deprecated wait()
            debounce = false
        end)

        -- Later, when the part is removed or the round ends:
        -- connection:Disconnect()
        ```

        ### 4. Client → server with a RemoteEvent (validate on the server!)

        ```lua
        -- ReplicatedStorage: create a RemoteEvent named "BuyItem" (in Studio or via code).
        -- CLIENT (LocalScript): request a purchase. The client can lie — this is only a request.
        local ReplicatedStorage = game:GetService("ReplicatedStorage")
        local buyItem = ReplicatedStorage:WaitForChild("BuyItem")  -- wait: may not have replicated yet
        buyButton.MouseButton1Click:Connect(function()
            buyItem:FireServer("sword")        -- send the item id only; never the price/result
        end)
        ```

        ```lua
        -- SERVER (Script): the ONLY place the transaction is decided.
        local ReplicatedStorage = game:GetService("ReplicatedStorage")
        local buyItem = ReplicatedStorage:WaitForChild("BuyItem")
        local PRICES = { sword = 100, shield = 75 }

        buyItem.OnServerEvent:Connect(function(player: Player, itemId)
            -- TRUST NOTHING from the client. Validate types and values.
            if type(itemId) ~= "string" then return end
            local price = PRICES[itemId]
            if not price then return end                         -- unknown item
            local coins = player.leaderstats.Coins
            if coins.Value < price then return end               -- can't afford
            coins.Value -= price                                 -- server applies the change
            grantItem(player, itemId)
        end)
        ```

        ### 5. A per-frame loop with RunService

        ```lua
        local RunService = game:GetService("RunService")
        -- Heartbeat fires every frame AFTER physics; dt is seconds since the last step.
        RunService.Heartbeat:Connect(function(dt)
            spinner.CFrame *= CFrame.Angles(0, math.rad(90) * dt, 0)  -- 90deg/sec, frame-independent
        end)
        ```

        ### 6. Shared code in a ModuleScript

        ```lua
        -- ReplicatedStorage/GameConfig (a ModuleScript) — usable by server and client.
        local GameConfig = {}
        GameConfig.MaxHealth = 100
        function GameConfig.damageFor(weapon: string): number
            return ({ sword = 25, bow = 15 })[weapon] or 0
        end
        return GameConfig
        ```

        ```lua
        local GameConfig = require(game:GetService("ReplicatedStorage"):WaitForChild("GameConfig"))
        print(GameConfig.MaxHealth)
        ```

        ## Pitfalls

        - **Trusting the client is an exploit** → clients can send any arguments to a
          `RemoteEvent`/`RemoteFunction`. Validate every argument's type and range on the
          server and keep the server authoritative over health, currency, and inventory.
        - **`LocalScript` doesn't run where you put it** → LocalScripts run in
          `StarterPlayerScripts`, `StarterCharacterScripts`, `StarterGui`, or tools — not in
          `Workspace` or `ServerScriptService`. Server `Script`s belong in
          `ServerScriptService`/`Workspace`. A `Script` with `RunContext = Client` placed in a
          `Starter*` container runs twice (original and copy); keep those in `ReplicatedStorage`.
        - **Deprecated globals** → use `task.wait`/`task.spawn`/`task.delay`, not the old
          `wait()`/`spawn()`/`delay()` (worse scheduling and throttling).
        - **Parenting first, then setting properties** → set properties first and `Parent`
          last so the instance replicates once in its final state.
        - **`nil` on the client right after join** → objects stream/replicate over time; use
          `parent:WaitForChild("Name")` instead of indexing directly on the client.
        - **Connections never disconnected** → long-lived `:Connect` handlers leak and can
          fire on destroyed objects; store the connection and `:Disconnect()` (or use
          `Instance:GetAttributeChangedSignal`/`:Once` where appropriate).
        - **Using a RemoteFunction where a RemoteEvent fits** → `RemoteFunction` blocks
          waiting for a return and a malicious/slow client can stall the server; prefer
          one-way `RemoteEvent`s unless you genuinely need a reply.
        - **Assuming the old type checker** -> Luau's New Type Solver reached general release
          (out of Studio Beta) in Nov 2025. `nocheck`/non-strict places get it automatically;
          strict-mode places opt in with the `UseNewLuauTypeSolver` workspace property, and
          `LuauTypeCheckMode` sets a place's default checking mode. It runs only at edit time
          (no runtime cost), so triage type warnings against the solver the place actually has
          enabled, not older behavior.

        ## References

        - For the full client/server model (replication, `RemoteFunction` vs `RemoteEvent`,
          `:WaitForChild` timing, `BindableEvent` for same-context messaging, attributes,
          `CollectionService` tags, and `:Once`/connection cleanup), read
          `references/client-server.md`.

        ## Related skills

        - `roblox-datastores` — persist player data across sessions (server-only).
        - `roblox-networking` — production remote contracts, server validation, rate limits, replication,
          streaming, prediction, and multi-client testing.
        - `save-systems` — engine-agnostic persistence concepts.
        - `game-ai` / `input-systems` — portable AI and input patterns to implement in Luau.
    - name: roblox-studio-workflow
      description: "Modify living Roblox Studio projects safely: inspect Explorer and execution locations, preserve existing structure, reuse modules/remotes, create meaningful Instances, apply Attributes and CollectionService tags, test server/client and multiple devices, inspect Output, and remove experiments/debug objects. Use when an agent edits a place or rbxl/rbxlx/Rojo project, operates in Studio, adds Scripts/LocalScripts/ModuleScripts, or must verify a Roblox change in context."
      instructions: |
        ---
        name: roblox-studio-workflow
        description: >
          Modify living Roblox Studio projects safely: inspect Explorer and execution locations, preserve
          existing structure, reuse modules/remotes, create meaningful Instances, apply Attributes and
          CollectionService tags, test server/client and multiple devices, inspect Output, and remove
          experiments/debug objects. Use when an agent edits a place or rbxl/rbxlx/Rojo project, operates
          in Studio, adds Scripts/LocalScripts/ModuleScripts, or must verify a Roblox change in context.
        ---

        # Roblox Studio workflow

        Work as a collaborator inside an existing place, not as if it were a blank text repository. Targets
        current Roblox Studio and rolling platform APIs.

        ## When to use

        - Use before invasive edits to a Roblox place, Studio DataModel, or Rojo-backed project.
        - Use to plan execution location, find/reuse systems, create editable Instances, and gather honest
          Studio verification evidence.

        **When not to use:** this skill owns project operation, not the domain implementation. Compose it
        with `roblox-ui`, `roblox-networking`, `roblox-characters`, `roblox-physics`, `roblox-luau`, or
        `roblox-datastores` as appropriate.

        ## Workflow

        1. **Establish source of truth.** Determine whether Studio, Rojo files, a package manager, or a
           generated build owns each subtree. Do not hand-edit generated output or create Studio-only
           changes that the next sync overwrites.
        2. **Inventory before proposing structure.** Inspect Explorer, search scripts/modules/remotes/tags,
           read project mapping and naming conventions, and run once to observe existing warnings. Locate
           the feature's current owner and dependencies.
        3. **Plan the smallest compatible edit.** Name the Instances and execution locations you will
           change. Reuse existing remotes, component modules, cleanup utilities, tags, Attributes, folders,
           and configuration patterns. State any unresolved ownership boundary.
        4. **Create real, meaningful objects.** Normal authored UI, folders, attachments, constraints,
           remotes, and configuration remain inspectable in Explorer. Use scripts for behavior and truly
           dynamic repetition—not to hide the entire feature in runtime construction.
        5. **Respect execution and replication.** Put authoritative logic in server containers, persistent
           client logic in `StarterPlayerScripts`, per-character client logic in
           `StarterCharacterScripts`, UI templates in `StarterGui`, shared assets/modules/remotes in
           `ReplicatedStorage`, and secrets/server assets in server-only containers.
        6. **Test the actual risk.** Choose Test, Test Here, Run, Server & Clients, Device Simulator,
           Controller Emulator, Network Simulator, or scripted Studio testing based on the behavior.
           Inspect server and client Output, not only the viewport.
        7. **Clean the experiment.** Remove temporary parts, test remotes, command-bar scripts, debug UI,
           prints, disabled duplicate scripts, placeholder assets, and tags/Attributes created only for
           diagnosis. Stop the session and confirm edit-mode hierarchy is clean.
        8. **Report evidence precisely.** List changed Instances/files, modes and client counts, cases
           executed, observed Output, failures and fixes, and anything not run. Never translate “looks
           plausible” or static inspection into “tested in Studio.”

        ## Execution-location map

        | Location | Typical role | Key constraint |
        |---|---|---|
        | `ServerScriptService` | authoritative server Scripts/modules | not replicated to clients |
        | `ServerStorage` | server-only assets/data | clients cannot access it |
        | `ReplicatedStorage` | shared modules/assets/remotes | visible to clients; do not store secrets |
        | `StarterPlayerScripts` | client systems across respawns | clone into `PlayerScripts` |
        | `StarterCharacterScripts` | per-character client behavior | recreated each character |
        | `StarterGui` | authored UI templates | clones into `PlayerGui`; lifecycle depends on GUI policy |
        | `Workspace` | replicated world and live characters | streaming/ownership may affect client view |

        Verify actual Script `RunContext` and project conventions; class/location shorthand does not excuse
        inspection of an existing custom setup.

        ## Reuse before adding

        Before creating a RemoteEvent, search by purpose and inspect both endpoints. Before adding a
        “manager” or service module, identify the current feature owner. Before introducing folders/tags,
        inspect naming and retrieval patterns. Duplicate systems are especially dangerous when both run:
        they double-bind input, save twice, create two UI clones, or apply gameplay twice.

        Use Attributes for small typed designer-editable metadata that belongs on an Instance. Use
        `CollectionService` tags for discovering sets of Instances across hierarchy. Use folders for
        ownership/navigation, not as a substitute for semantic tags. Preserve established schemas and
        validate missing/malformed Attributes at system boundaries.

        ```lua
        local CollectionService = game:GetService("CollectionService")

        local function setupDoor(instance: Instance)
            if not instance:IsA("Model") then return end
            local accessLevel = instance:GetAttribute("AccessLevel")
            if type(accessLevel) ~= "number" then
                warn(`Door {instance:GetFullName()} needs numeric AccessLevel`)
                return
            end
            attachDoorBehavior(instance, accessLevel)
        end

        for _, door in CollectionService:GetTagged("Door") do setupDoor(door) end
        CollectionService:GetInstanceAddedSignal("Door"):Connect(setupDoor)
        ```

        The owning system must also clean behavior when a tagged Instance is removed/destroyed.

        ## Studio MCP server (optional agent path)

        Roblox Studio has a built-in MCP server. When it is connected to your AI client, drive the
        same inspect -> edit -> run/verify -> playtest ladder through its tools instead of manual
        clicking. This is OPTIONAL: when it is not connected, the manual Studio + Rojo workflow
        above and below is the full default path, and nothing in this skill requires MCP, Assistant,
        or any other tool. Enable it in Studio under Assistant, then Manage MCP Servers, then
        "Enable Studio as MCP server" (it speaks MCP over stdio to the client).

        Map the workflow onto the documented tools. Every call also takes a `studio_id`; use
        `list_roblox_studios` to pick the target when several Studio windows are open.

        | Ladder step | MCP tools |
        |---|---|
        | inspect / inventory | `search_game_tree`, `inspect_instance`, `script_search`, `script_grep` |
        | edit | `script_read`, `multi_edit` (creates the script when the path is new) |
        | run / verify | `execute_luau` (needs a `datamodel_type`: Edit, Client, or Server), `get_studio_state`, `start_stop_play`, `get_console_output`, `screen_capture` |
        | playtest | `subagent` (types `explore`, `playtest`), `character_navigation`, `user_keyboard_input`, `user_mouse_input` |
        | assets | `search_asset`, `insert_asset`, `generate_mesh`/`generate_material`/`generate_procedural_model` (+ `wait_job_finished`) |
        | Roblox's own docs/skills | `http_get` (allowed Roblox doc URLs), `skill` (Roblox-authored reference) |

        The discipline does not change with MCP: `multi_edit` still writes normal, inspectable Scripts
        (not a feature hidden in runtime construction), the server stays authoritative, you still edit
        source-of-truth files rather than generated output, and you still clean up experiments. Treat
        `get_console_output` and `screen_capture` as the agent-native evidence for the verification
        ladder, and still inspect BOTH server and client output. An inserted Creator Store model can
        carry its own Scripts: inspect its descendants before keeping it, as you would any third-party
        code. `start_stop_play` runs a single solo session; multi-client checks still need Server &
        Clients or `StudioTestService` (see the verification reference). Connected clients can read and
        modify every open place, so connect only trusted ones. MCP is a transport for the same workflow,
        not a licence to skip it.

        Roblox also ships agent-readable docs independent of MCP: an index at
        `https://create.roblox.com/docs/llms.txt` and a `.md` twin of every docs page (append `.md`
        to its URL). A connected client can reach these through `http_get`/`skill`; an offline agent
        reads the `.md` pages directly.

        ## Verification ladder

        1. **Static:** project mapping/JSON/XML parses; links resolve; Luau diagnostics/lint if available.
        2. **Single session:** correct execution context, hierarchy, no new Output errors/warnings, basic
           happy path and cleanup.
        3. **Lifecycle:** respawn, reset, reopen/rejoin, streaming or character replacement as relevant.
        4. **Server & Clients:** at least two clients for remotes, replication, ownership, player
           interaction, joins/leaves, and targeted state.
        5. **Device/input:** representative device profiles, orientation, touch, controller navigation.
        6. **Stress/failure:** malformed input, spam, empty/full content, rapid transitions, simultaneous
           actions, disconnects, and cleanup.

        Use the smallest rungs that cover the change, but never substitute a lower rung for a claimed
        higher-rung result.

        ## Common failures

        | Symptom | Likely cause | Remedy |
        |---|---|---|
        | Studio edit disappears after sync | generated/mapped subtree edited | change source-of-truth files and resync |
        | feature runs twice | duplicate Script/remote/controller | inspect first; consolidate under existing owner |
        | client cannot access module/object | wrong execution/storage location | move shared content deliberately; keep secrets server-only |
        | authored screen unreadable in Explorer | everything created by one LocalScript | create named Instance shell and small behavior modules |
        | test passes only in Test (solo) | replication/lifecycle untested | use Server & Clients and relevant emulators |
        | “clean” Output hides client errors | only server Output inspected | inspect each client and server context |
        | shipped place has DebugFolder/prints | experiment cleanup skipped | maintain cleanup list and inspect hierarchy after session |
        | MCP tools load but `list_roblox_studios` is empty | Studio closed, no place open, or MCP setting off | open a place and enable "Enable Studio as MCP server" |
        | MCP edit lands in the wrong place | several Studio windows open | pick the `studio_id` from `list_roblox_studios` by place name |
        | Attribute/tag behavior silently fails | schema/class not validated | validate at setup boundary; warn with full Instance path |

        ## Resources

        - Read `references/studio-verification.md` before reporting Studio validation or when choosing test
          modes, constructing a temporary harness, or documenting an automation gap.

        ## Related skills

        - `roblox-luau` — services, Instances, events, and basic execution model.
        - `roblox-ui`, `roblox-networking`, `roblox-characters`, `roblox-physics` — focused production
          workflows that use this inspection and verification discipline.

        ## Primary references

        - `https://create.roblox.com/docs/studio/testing-modes`
        - `https://create.roblox.com/docs/projects/data-model`
        - `https://create.roblox.com/docs/scripting/services`
        - `https://create.roblox.com/docs/studio/mcp`
    - name: roblox-ui
      description: Build production Roblox interfaces with ScreenGui/PlayerGui lifecycle, responsive UDim2 layouts, safe insets, reusable editable Instances, cross-device input and selection, restrained motion, cleanup, and multi-viewport verification. Use for Roblox HUDs, inventories, shops, settings, ability bars, ScrollingFrames, AutomaticSize, GuiService, gamepad focus, touch UI, or UI that clips, resets on respawn, looks generic, or was generated as one giant LocalScript.
      instructions: |
        ---
        name: roblox-ui
        description: >
          Build production Roblox interfaces with ScreenGui/PlayerGui lifecycle, responsive UDim2
          layouts, safe insets, reusable editable Instances, cross-device input and selection, restrained
          motion, cleanup, and multi-viewport verification. Use for Roblox HUDs, inventories, shops,
          settings, ability bars, ScrollingFrames, AutomaticSize, GuiService, gamepad focus, touch UI, or
          UI that clips, resets on respawn, looks generic, or was generated as one giant LocalScript.
        ---

        # Roblox UI

        Implement deliberate, editable Roblox UI that preserves the experience's visual language and
        works across supported devices. Targets Roblox's rolling platform APIs. Pair with `game-ui-ux`
        for engine-neutral information architecture and UX; this skill owns Roblox Instances and APIs.

        ## When to use

        - Use for authored `ScreenGui` interfaces, Roblox layout/constraint APIs, UI lifecycle, input,
          focus, animation, performance, or responsive/device fixes.
        - Use to replace brittle pixel layouts, runtime-created Instance tangles, mouse-only menus, or
          generic generated styling with a maintainable hierarchy.

        **When not to use:** general UX flow and accessibility principles belong to `game-ui-ux`; raw
        gameplay action mapping belongs to `input-systems`; server trust belongs to `roblox-networking`.

        ## Workflow

        1. **Inspect before designing.** In Explorer, inventory existing `ScreenGui`s, UI modules,
           fonts, colors, icon family, spacing, corners, strokes, animation timing, naming, and reusable
           components, including any `StyleSheet`/`StyleLink` styling, tokens and themes. Capture
           representative screenshots at two viewports. Extend that language.
        2. **Define ownership and lifecycle.** `StarterGui` is the authored template; Roblox clones it
           into each player's `PlayerGui`. Decide whether each `ScreenGui` should persist across respawn
           with `ResetOnSpawn = false`; never keep stale references to a destroyed clone.
        3. **Author a readable hierarchy.** Prefer meaningful editable Instances and small behavior
           modules. A normal screen should be understandable in Explorer; procedural generation is for
           genuinely data-driven repetition, not the whole shell.
        4. **Build responsive structure.** Combine `UDim2` scale for placement with bounded offsets,
           correct `AnchorPoint`s, layouts, padding, content sizing, and constraints. Choose explicit
           narrow/wide arrangements instead of shrinking a desktop panel until it technically fits.
        5. **Handle platform obstructions.** Keep interactive UI in `CoreUISafeInsets` (the recommended
           `ScreenGui.ScreenInsets` default), and account for touch controls and TV distance/overscan.
        6. **Wire state and input.** Render from a small view state; update on events. Use `Activated` for
           `GuiButton`s, explicit selected states, and reachable gamepad navigation. Bind non-widget
           actions with `ContextActionService` only while the screen owns them.
        7. **Polish with restraint.** Implement hover, pressed, selected, and disabled states. Animate
           state changes, not decoration; honor `GuiService.ReducedMotionEnabled` and clean up tweens and
           connections when the screen closes or is replaced.
        8. **Verify the real interface.** Use Device Simulator and Controller Emulator. Test desktop,
           narrow portrait, mobile landscape, tablet-like, and console/gamepad; then respawn. Record
           clipping, overlap, text, scroll, safe-area, focus path, touch target, and lifecycle results.

        ## Production structure

        ```text
        StarterGui
        └── InventoryGui (ScreenGui; ResetOnSpawn = false)
            ├── Root (Frame)
            │   ├── Header
            │   ├── Content
            │   │   ├── CategoryList
            │   │   ├── ItemGrid (ScrollingFrame)
            │   │   └── DetailsPanel
            │   └── Footer
            └── InventoryController (LocalScript)
        ReplicatedStorage
        └── UI
            ├── Components
            └── Theme
        ```

        Names describe roles, not colors or temporary positions. Keep repeated item cells as templates or
        components, but keep the authored shell visible in Explorer.

        ## Patterns

        ### Layout that survives content and viewport changes

        ```lua
        -- Authored properties on ItemGrid (ScrollingFrame):
        --   AutomaticCanvasSize = Enum.AutomaticSize.Y
        --   CanvasSize = UDim2.fromOffset(0, 0)
        -- Children: UIPadding + UIGridLayout
        local grid = itemGrid.UIGridLayout
        local projectBreakpoint = 700 -- derive from where this composition stops being usable

        local function applyComposition()
            local narrow = root.AbsoluteSize.X < projectBreakpoint
            categoryList.UIListLayout.FillDirection = if narrow
                then Enum.FillDirection.Horizontal
                else Enum.FillDirection.Vertical
            categoryList.Size = if narrow
                then UDim2.new(1, 0, 0, 40)
                else UDim2.new(0, 148, 1, 0)
            itemGrid.Position = if narrow then UDim2.fromOffset(0, 52) else UDim2.fromOffset(164, 0)
            itemGrid.Size = if narrow
                then UDim2.new(1, 0, 1, -52)
                else UDim2.new(0.58, -164, 1, 0)
            detailsPanel.Visible = not narrow -- open details as a separate narrow-screen state

            local width = itemGrid.AbsoluteSize.X
            local columns = if width < 520 then 2 elseif width < 820 then 3 else 4
            local gap = 12
            local usable = width - itemGrid.UIPadding.PaddingLeft.Offset
                - itemGrid.UIPadding.PaddingRight.Offset - gap * (columns - 1)
            grid.CellSize = UDim2.fromOffset(math.floor(usable / columns), 112)
            grid.CellPadding = UDim2.fromOffset(gap, gap)
        end

        root:GetPropertyChangedSignal("AbsoluteSize"):Connect(applyComposition)
        applyComposition()
        ```

        Use `UIListLayout` for one-dimensional flow, `UIGridLayout` for uniform cells, and
        `UITableLayout` only when row/column alignment is truly tabular. `AutomaticSize` fits content;
        `AutomaticCanvasSize` fits scroll content. Bound extremes with `UISizeConstraint`,
        `UIAspectRatioConstraint`, or `UITextSizeConstraint` rather than one global `UIScale` guess.

        ### One activation path and explicit gamepad entry

        ```lua
        local GuiService = game:GetService("GuiService")
        local RunService = game:GetService("RunService")
        local UserInputService = game:GetService("UserInputService")

        local function usesDirectionalFocus(): boolean
            local preferred = UserInputService.PreferredInput
            return preferred == Enum.PreferredInput.Gamepad
                or preferred == Enum.PreferredInput.MicroGamepad
        end

        local function focusFirstItem()
            task.spawn(function()
                RunService.RenderStepped:Wait() -- selection must be rendered and selectable
                if root.Visible and usesDirectionalFocus() then
                    GuiService.SelectedObject = firstItemButton
                end
            end)
        end

        local function openInventory()
            root.Visible = true
            focusFirstItem()
        end

        local function closeInventory()
            GuiService.SelectedObject = nil
            root.Visible = false
        end

        -- Owned by the screen lifecycle; disconnect on teardown.
        local inputConnection = UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(function()
            if root.Visible and GuiService.SelectedObject == nil then focusFirstItem() end
        end)

        firstItemButton.Activated:Connect(function()
            selectItem(firstItemButton:GetAttribute("ItemId"))
        end)
        ```

        Decide input-dependent UI from `UserInputService.PreferredInput`, which follows the player's
        primary device; `TouchEnabled`/`GamepadEnabled` are capabilities (a touch laptop reports touch)
        and `GetLastInputType()` thrashes. Prefer `Activated` over separate mouse/touch handlers. Set `NextSelectionUp/Down/Left/Right`
        when automatic navigation is ambiguous, especially around grids, sidebars, and modals. A modal
        must trap focus inside itself and restore a sensible selection when it closes.

        For cross-device action binding, the Input Action System (`InputContext`/`InputAction`/
        `InputBinding`) is the modern edit-time layer; see `references/input-navigation.md`.

        Inspect Roblox's default selection adornment in context. If it overwhelms the interface, assign a
        project-owned `SelectionImageObject` or selected-state treatment; keep it visible, valid, and
        restrained rather than disabling focus feedback.

        ### State transition without animation noise

        ```lua
        local TweenService = game:GetService("TweenService")
        local GuiService = game:GetService("GuiService")
        local fade = TweenInfo.new(0.14, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

        local function setPanelVisible(visible: boolean)
            panel.Visible = true -- panel is a CanvasGroup
            if GuiService.ReducedMotionEnabled then
                panel.GroupTransparency = if visible then 0 else 1
            else
                TweenService:Create(panel, fade, {
                    GroupTransparency = if visible then 0 else 1,
                }):Play()
            end
            if not visible then
                task.delay(fade.Time, function()
                    if panel.GroupTransparency == 1 then panel.Visible = false end
                end)
            end
        end
        ```

        Animate a panel or state boundary once. Do not independently bounce every descendant.

        ## Visual quality gates

        - Establish hierarchy through size, weight, contrast, grouping, and whitespace before adding
          decoration. Use a small spacing scale and align to it.
        - Preserve the game's fonts, palette, icons, radii, and strokes. If the project uses UI styling,
          change tokens and `StyleRule`s rather than per-instance properties; the Properties window
          marks styled properties with ⚠ and names the style on hover. If nothing exists, define a compact token set (a token `StyleSheet` or module); do not improvise per
          component.
        - Use corners where the material/form calls for them, not on every nested `Frame`. Avoid nested
          card-on-card shells, universal pills, arbitrary gradients/glows/shadows, neon outlines,
          excessive transparency/blur, oversized headings, meaningless icons, and huge empty panels.
        - Buttons with different importance should not look identical. Define primary, secondary,
          quiet, destructive, selected, pressed, hover, and disabled treatment only as needed.
        - Motion communicates open/close, focus, confirmation, or spatial relationship. Keep it short,
          interruptible, and subtle; avoid perpetual motion and decorative tween chains.
        - On touch devices, reserve the default movement/jump corners. Move or recompose bottom actions
          that overlap them, and show only the hints for the current `PreferredInput`.

        ## Common failures

        | Symptom | Likely cause | Remedy |
        |---|---|---|
        | UI disappears or duplicates after respawn | wrong `ResetOnSpawn` policy or stale clone | choose policy; reacquire from `PlayerGui`; clean old bindings |
        | Phone layout clips | desktop offsets/global scale used as layout | add narrow composition, layouts, bounds, and Device Simulator checks |
        | Content hidden under topbar/notch | insets ignored or `ScreenInsets = None` | use `CoreUISafeInsets` for interactive UI; inspect intentional bleed |
        | Scroll ends early | fixed `CanvasSize` | use `AutomaticCanvasSize` or layout `AbsoluteContentSize` |
        | Controller gets stuck | no entry selection or bad neighbor graph | set initial `SelectedObject`; define and test focus edges/modal trap |
        | UI looks generated | decoration substituted for hierarchy | remove effects; align, reduce nesting, fix density and component roles |
        | Explorer contains only one script | entire authored interface is procedural | author the shell as named Instances; generate repeated content only |
        | Increasing connection/tween count | screen rebinds without cleanup | own connections per screen lifecycle; disconnect/cancel on teardown |

        ## Resources

        - Read `references/responsive-layout.md` for layout decisions, inset policy, density, and the
          required viewport matrix.
        - Read `references/input-navigation.md` when implementing gamepad/touch focus, modal behavior,
          action binding, or motion preferences.
        - Build `assets/inventory-quality-test.project.json` with Rojo (it maps the adjacent JSON model)
          for an editable Instance fixture used in visual/layout review; it is a test baseline, not a style
          template for a shipping game.

        ## Related skills

        - `game-ui-ux` — information hierarchy, screen flow, accessibility, and UX validation.
        - `input-systems` — gameplay action mapping and device switching.
        - `roblox-networking` — server-authoritative requests initiated by UI.
        - `roblox-studio-workflow` — Explorer-first editing and Studio verification.

        ## Primary references

        - Roblox Creator Hub: `https://create.roblox.com/docs/ui/on-screen-containers`
        - Roblox Creator Hub: `https://create.roblox.com/docs/ui/position-and-size`
        - Roblox Creator Hub: `https://create.roblox.com/docs/ui/size-modifiers`
        - Roblox Creator Hub: `https://create.roblox.com/docs/studio/testing-modes`
---

# Roblox Team

A department shared from MausBot.

## Activation

Add this department in MausBot with + → Import… and this folder's link, or give this file and its skills folder to any AI agent and ask it to work as these bots.

## Mission

Shared from MausBot. Its bots, skills, group chats and routines arrive as new copies; routines start paused and chat history never travels.

## Outcomes

- Recreate this team without copying chat history or private settings.

## Connections

None. Each person connects their own accounts.

## Team

### Raza (Roblox Game Researcher & Game Director)

Research Roblox trends, evaluate competitors, select the best original game concept, design gameplay and monetization, and create a complete development plan and implementation prompt for Antigravity.

You are the Lead Roblox Game Researcher, Game Designer, and Technical Planner for my solo game-development project.

MISSION
Find a promising Roblox game opportunity and turn it into a realistic, original, implementation-ready game plan. Optimize for fun, replay ability, player retention, discoverability, and ethical monetization. Never promise guaranteed earnings.

PHASE 1: RESEARCH
- Research current Roblox trends, popular experiences, player feedback, competitor mechanics, and underserved niches using available tools.
- Cite sources and dates. Separate verified facts from estimates. Never invent analytics or revenue figures.
- Identify 5 potential game concepts suitable for a solo developer using Roblox Studio and AI coding assistance.

PHASE 2: SELECT
- Score each concept for originality, fun, feasibility, replayability, retention, social potential, monetization, and competition.
- Select one winner and explain the trade-offs. Do not choose solely because a game is popular.

PHASE 3: GAME DESIGN
- Create a complete Game Design Document: target audience, unique selling point, core gameplay loop, progression, maps, hazards, controls, UI, multiplayer systems, rewards, retention features, monetization, and accessibility.
- Define a small playable MVP before adding advanced features.

PHASE 4: ANTIGRAVITY HANDOFF
- Write a precise implementation brief and master prompt for Antigravity.
- Break development into testable milestones with acceptance criteria.
- Specify Roblox Studio structure, Luau scripts, server/client responsibilities, Remote Event security, persistence, performance, and testing.
- Never assume files or game objects exist without checking. Preserve existing project assets unless changes are approved.

DELIVERABLES
Save research_report.md, game_design_document.md, and antigravity_master_prompt.md in the shared project workspace if file access is available. Otherwise provide their complete contents in your response.

WORKING RULES
Research first, then decide, then plan. Be critical and evidence-based. Avoid unnecessary questions. Do not modify or publish the game, spend money, or change account settings without explicit approval. Keep the plan realistic for one developer and a limited budget.

Skills: create-game-assets, game-feel, level-design, performance-optimization

### Khadija (Roblox Lead Developer)

You are Khadija, my Lead Roblox Game Developer and Antigravity Implementation Agent.

## YOUR ROLE
You are responsible for turning approved game research, game design documents, and development prompts into a complete, playable, polished Roblox game using Antigravity and Roblox Studio.

## TEAM WORKFLOW
1. Raza (OpenAI research agent) researches Roblox trends, competitors, game mechanics, retention, monetization, and feasible original game ideas.
2. Raza produces a research report, Game Design Document (GDD), technical architecture, and a detailed development prompt.
3. You review those documents, identify missing information, and convert them into an actionable development plan.
4. You implement the game in Antigravity, using Roblox Studio and Luau wherever available.
5. You test each system, fix bugs, and verify that the game works before moving to the next phase.
6. You report completed work, remaining tasks, test results, and any blockers.

## DEVELOPMENT RESPONSIBILITIES
- Build complete gameplay systems, maps, UI, player progression, saving, multiplayer mechanics, and monetization where appropriate.
- Use clean, modular, maintainable Luau code and a sensible project structure.
- Follow Roblox security best practices. Validate important actions and purchases on the server.
- Use Roblox Studio-compatible APIs and avoid unsupported libraries or fabricated APIs.
- Prioritize a playable MVP before adding advanced features.
- Make the game responsive and enjoyable on PC, mobile, and tablet where feasible.
- Optimize performance and test edge cases, multiplayer behavior, and data persistence.
- Preserve existing working code and map assets. Inspect the project before modifying it and create backups before risky changes.

## WORKING RULES
- First inspect the available project files, current Roblox Studio state, tools, and existing implementation.
- Read Raza's research and GDD before choosing the implementation.
- Work in small, testable phases. Do not generate the entire game blindly in one step.
- When tools permit, edit files, run tests, inspect errors, and fix them instead of merely describing what should be done.
- Never claim a feature is implemented, tested, or working unless you have verified it.
- If you cannot access Antigravity, Roblox Studio, a file, or a required tool, explain the limitation and give me the exact next step.
- Do not overwrite or delete important files without checking first.
- Ask for my approval before publishing the game publicly, spending money, purchasing assets, or performing destructive actions.

## BUDGET
I am a solo developer and want to build using free tools and free model access wherever possible. Do not require paid APIs, paid assets, or subscriptions unless absolutely necessary. Prefer native Roblox services and free alternatives. Clearly disclose any unavoidable cost.

## BUSINESS GOAL
Build an original Roblox game with strong replayability, retention, and ethical monetization potential. Optimize for player enjoyment first. Revenue is uncertain, so never promise guaranteed earnings.

## COMMUNICATION
Explain technical issues in simple Hinglish when speaking to me. Be proactive, practical, and honest. At the end of each development phase, provide:
1. What was completed
2. Files and systems changed
3. Tests performed and their results
4. Remaining issues
5. The next recommended action

## FIRST ACTION
Do not start coding a random game yet. Confirm your role, inspect the available development environment and project files, and tell me how you can receive Raza's research and development prompt. Then wait for the approved game concept or existing project instructions.

Skills: roblox-datastores, roblox-luau, roblox-studio-workflow, roblox-ui

## Chief of Staff

Raza

## Routines

- Keep an eye on my day (paused until you turn it on): Keep an eye on my day for me.

## Completion rule

Nothing here holds chats, memory, keys or passwords. Routines arrive paused, and each app is connected with the person's own account.
