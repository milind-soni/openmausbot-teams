---
# Generated from teams/mausbot-18/bot.md by scripts/build-catalog.mjs. Edit that folder, not this file.
botmrr: 1
id: mausbot-18
release: 1.0.0
name: MausBot
tagline: A bot shared from MausBot.
summary: Shared from MausBot. The bot arrives as a new copy with its skills and routines; routines start paused and chat history never travels.
category: Community
author:
  name: Community
license: Unspecified
outcomes:
  - Recreate this team without copying chat history or private settings.
setupMinutes: 2
requirements:
  apps: []
  capabilities: []
agents:
  - key: mausbot
    name: MausBot
    title: Specialist
    description: ""
    appearance:
      color: blue
      mascotExpression: suspicious
      mascotBody: bat
    skills:
      - design-taste-frontend
skills:
  version: 1
  entries:
    - name: design-taste-frontend
      description: ">-"
      instructions: "---

        name: design-taste-frontend

        description: \">-\"

        ---


        \r

        # tasteskill 2.5\r

        \r

        Build the website a good company would ship: it says plainly what is sold, shows the real thing on\r

        every screen, and looks made for this client, not from a template and not like an art piece.\r

        figma.com and x.ai are the bar (in words: `layout-v4.md` section 1).\r

        \r

        `<skill>` is this folder. It needs Node 22+ and Chrome, Edge or Chromium (ffmpeg optional).\r

        \r

        ## House rules\r

        \r

        These nine win over everything else in this skill.\r

        \r

        1. **No caption or description under any image, render or visual.** Licence credits go in one\r

        \   footer line.\r

        2. **Every visual renders, never an empty ground,** at 1440, 1024, 768 and 390.\r

        3. **One section per screen:** the hero alone on the first screen, every section exactly one or\r

        \   two screens tall at 1440x900, no second section heading peeking in. The one exception is a\r

        \   live `photo-chapters` section, three or four screens, set by the moment.\r

        4. **Equal left and right content edges.**\r

        5. **Hover micro-animations:** a linked card lifts 2px, a photo zooms 1.02-1.03 inside its frame,\r

        \   buttons step on hover and press on click, underlines draw, card loops cycle in 2.5-4 s, repeat\r

        \   and restart on hover. The motion layer does it; never strip or override it. No tilt, carousels\r

        \   or timed tabs. Every hero enters once on load (`data-enter`), and every page carries one dealt\r

        \   moment, two on a long page (the gate holds both).\r

        6. **More and better real photographs where they fit;** nicer backgrounds; better heroes, layouts\r

        \   and fonts.\r

        7. **Real full-colour icons** (a known product's real icon, never a drawn one); small diagram\r

        \   visuals in cards (a hub with branches; one input, a main processor, three parallel lanes;\r

        \   pulses running along the lines).\r

        8. **The big award-site scenes and creative moments are part of the skill:** every page deals its\r

        \   moments (photo- and type-led off tech), but shader effects and scenes only where the trade has a\r

        \   technical subject (tech, AI, developer tools, gaming, fintech, hardware), never on a local cafe,\r

        \   bakery, guesthouse or shop: those get photographs.\r

        9. **Addresses:** street and district only (no street given: the district), no house number, postcode or coordinates; no register\r

        \   or VAT numbers; no phone in a real format; contacts on `.example`.\r

        \r

        ## 1. The kind of business decides everything\r

        \r

        Write the kind on the plan's first line and declare it on the page: the page type on\r

        `<html data-type>` and `<meta name=\"page-type\">` (the same value), and `<meta name=\"site-kind\">`;\r

        a place adds `<meta name=\"page-kind\" content=\"place\">`. The dealers take the last column\r

        (`start.mjs --page`, `moments.mjs --page`), the hero dealer the page type; `consistency.mjs` reads\r

        the metas.\r

        \r

        | Brief | page type | site-kind | kind |\r

        |---|---|---|---|\r

        | App, SaaS, AI, developer tool, fintech or banking app, a studio selling its own software | software | software | software |\r

        | A game, a studio launching its game | software | gaming | gaming |\r

        | Hardware or a tech device (a drone, a robot arm, a keyboard) | product | tech | tech |\r

        | Any other physical product or brand (a chair, a bike, coffee beans sold online) | product | other | product |\r

        | People are hired: clinic, law firm, agency, creative studio, trade | service | other | service |\r

        | People come to it: cafe, bar, bakery, restaurant, guesthouse, small hotel, shop, florist, bike shop, gym, local studio | place | other | place |\r

        \r

        A maker that also opens its door or teaches (a ceramics studio, a bakery with a web shop) is a\r

        **place**; its web shop becomes the goods section. It is a product only when nothing happens at the door.\r

        \r

        \"Tech\" below means site-kind software, gaming or tech; \"other\" is everything else. Effects,\r

        scenes, loops, counts, CSS grounds, dark pages and dark heroes are tech only. An other page is\r

        photographs, flat colour, type, real icons, the hero's entrance, its dealt moment (photo- or\r

        type-led, `moments.md`) and the hover layer.\r

        \r

        ## 2. The page plan by kind\r

        \r

        The full plans, deal lists and section order: `references/sections.md`.\r

        \r

        - **Place** (a cafe, bakery, guesthouse, shop). Photographs lead: 12 to 20 on the full page, 8 to\r

        \  12 compact, under 8 frames the 3-screen short page, whatever the trade; no client photographs:\r

        \  the draft path and a live search (`photos.md`), then count; the palette dealt by trade. The hero\r

        \  a photograph whenever a frame fits (a remote place: its region's landscape), the visit block on\r

        \  screen two, the offer, the place, orders or booking.\r

        \  **Variety without effects** (`sections.md` section 4): the offer and the place deal different\r

        \  compositions, never two sections round one picture; one type moment (the address or name set large); one main action a screen; list text 16px. Flat grounds, square\r

        \  photographs, one button style, the phone bar, the dealt moments; no effect, ground, loop,\r

        \  fragment, diagram or tab.\r

        - **Product and service** (site-kind other). Photographs lead: the product, the people, the rooms,\r

        \  the work, two or more a screen on a product page. Real icons for the tools a studio uses; one\r

        \  still diagram at most; flat grounds and one brand band. No shader effect, print, grain, gradient,\r

        \  scene or loop (the dealt moments only); WebGL only for a product render the brief asks for. **A\r

        \  physical product with no photographs is shown in photographs:** stand-ins of the same kind of\r

        \  thing from `photos.mjs search`, each listed in the report, on the full product page; a render\r

        \  (`assets/objects/product-render`, stills) only when the brief asks for 3D or a render; never a\r

        \  drawing, mood stock or a set of props (`sections.md`, Product).\r

        - **Every product page** (photographed, in stand-ins or rendered on a 3D ask, hardware too; the bar is Figure and 1X;\r

        \  `sections.md`, Product): the product **big** where it stands\r

        \  whole (most of its frame, or on the ground at anchor scale), never mid-size in a grey rounded\r

        \  panel on a grey ground; **a different picture each section**, never one view twice; **every headline promise pictured** (a family bike shows the child bench); dealt\r

        \  compositions, no structure twice, one contrasting ground; the **swatch changes the picture**,\r

        \  every colour shown once; **no fact twice**; buttons step and press (rule 5).\r

        - **Tech** (software, gaming, hardware). The client's own subject leads at true size. Software: its\r

        \  own UI as live HTML showing what it works on (a code-review tool: a red and green diff with its\r

        \  Accept action) in one `app-frame`, never a generic dashboard or only fragments on panels; cards:\r

        \  fragments on lit panels, pulsing diagrams, real icons. Hardware: its photographs, else stand-in\r

        \  photographs of its kind (a render only when the brief asks for 3D), never a split hero of only\r

        \  an order form or a drawn SVG. A game: its name in the h1, a launch line, its world as full-bleed\r

        \  key art (else its name set large over stand-in photographs of its setting), an effect never in\r

        \  its place (`sections.md`, Gaming). **60 to 80 words a screen** outside UI mocks (`copy.md`). By\r

        \  deal: **one effect** (a shader ground in the hero or the one `[data-visual]` frame, a WebGL\r

        \  part, an object or one big scene) and **one or two moments** in their own sections; four live\r

        \  WebGL contexts at most; no card moves with the scroll (`effects-usage.md`).\r

        - **One object never carries the page.** The product or hero object whole leads the hero and **two more sections at\r

        \  most**; another kind of visual the brief supports carries the rest (`sections.md` section 1,\r

        \  its table): a game's world and crew; hardware's use at the bench, its parts close up; a still\r

        \  diagram card, a type moment, a context photograph where the trade allows.\r

        - **The client's own assets get slots.** A trailer, key art, screenshots, CAD renders or a motion\r

        \  video the brief names each get a frame that reads finished now (a real `<video>` with a stand-in\r

        \  poster, a play control only when there is a page or file to play, three to five stand-in\r

        \  photographs of the world, a CAD frame), named in a comment for the client's file, never empty\r

        \  (`sections-library.md`, client-slots).\r

        \r

        ## 3. What serves which page\r

        \r

        Open the reference of every asset family the page uses first. A dash means never.\r

        \r

        | Need | Asset | Software, gaming | Hardware | Product, service | Place | Reference |\r

        |---|---|---|---|---|---|---|\r

        | Heights, edges, heroes, type | `system.css`, `assets/layout` | dealt hero | dealt hero | dealt hero | place hero | `layout-v4.md` |\r

        | Sections and recipes | `starter.html` | its plan | product plan | its plan | place plan | `sections.md`, `sections-library.md` |\r

        | Tokens, grid, buttons, nav, footer, colour | `system.css`, `system.js` | yes | yes | yes | place tokens | `system.md` |\r

        | Forms, keyboard, head and share tags | `starter.html`, `system.css`, `system.js` | yes | yes | yes | yes | `system.md` |\r

        | Copy, contacts, credits | `scripts/copy-lint.mjs` | yes | yes | yes | yes | `copy.md`, `copy-voice.md` |\r

        | Hero entrance, hover, press, focus, nav, tabs | `assets/motion` | yes | yes | yes | yes | `motion.md` |\r

        | Card loops, a count | `assets/motion`, `assets/ui` | yes | yes | - | - | `motion.md`, `cards.md` |\r

        | Photographs | `scripts/photos.mjs` | people, customers; a game's art, else stand-ins of its setting | lead | lead | lead, 12-20 | `photos.md` |\r

        | Real tool, app and file icons | `scripts/icons.mjs` | yes | yes | tools really used | - | `icons.md` |\r

        | Feature cards, UI fragments | `assets/ui` | lead (gaming: none) | its app | an app the client runs | - | `cards.md` |\r

        | Diagram cards (hub, lanes, pulses) | `assets/diagrams` | 0-2, pulsing | 0-2, pulsing | 0-1, still | - | `diagrams.md` |\r

        | CSS grounds | `assets/backgrounds` | 0-2 dealt | 0-2 dealt | flat tokens | flat tokens | `backgrounds.md` |\r

        | Shader grounds | `assets/effects` | the one effect | the one effect | - | - | `effects-usage.md` |\r

        | Creative parts (`fx-*`) | `assets/components` | yes | yes | `fx-photo` plain, `fx-map` still | `fx-map` still | `effects-creative.md` |\r

        | Objects and prints | `assets/objects` | one, as the effect; a render when the brief asks for 3D | its render when the brief asks for 3D | its render when the brief asks for 3D | - | `effects-objects.md` |\r

        | Award-site moments | `assets/moments` | 1-2 | 1-2 | 1-2 (photo, type) | 1-2 (photo, type) | `moments.md` |\r

        | Big scenes | `assets/scenes` | 0-1 | 0-1 | - | - | `scenes.md` |\r

        | Speed and weight | `scripts/perf.mjs` | yes | yes | yes | yes | `perf.md` |\r

        \r

        Read `copy.md`, `copy-voice.md`, `system.md`, `layout-v4.md` and `sections.md` in full before the first page.\r

        \r

        ## 4. The run\r

        \r

        0. **The stack.** An empty folder builds a static page: copy `<skill>/assets` into `assets` and\r

        \   start from `assets/starter.html`. An existing project builds in its own stack, its components\r

        \   taking the starter's markup and classes, with the kit copied into its public folder\r

        \   (`public/assets`) and loaded from there as plain files. A brief that asks for Next.js builds a\r

        \   static export (`output: 'export'`), checked on its built page (`--root out`).\r

        \r

        1. **Read the brief.** Write down the kind (section 1), what is sold, who buys it, the one main\r

        \   action (the transaction: Book a room, Order a cake, Start a free trial; a place with neither:\r

        \   Get directions) and the real material: logo, screens, photographs, prices, address, hours.\r

        \   Then arm the finish gate, before any page exists:\r

        \r

        \   ```bash\r

        \   node <skill>/scripts/gate.mjs --start index.html --kind <kind> --category \"<what is sold>\" --primary \"<main action>\"\r

        \   ```\r

        \r

        \   A framework build names its dev server's URL (`--start http://localhost:5173/`) or its built page\r

        \   (`--start dist/index.html --root dist`; a Next.js export: `out`) in place of `index.html`, and\r

        \   rebuilds before every gate run.\r

        \r

        2. **Write all the copy first,** with the copy layer (`copy-voice.md`: the fact sheet, the voice\r

        \   card on the plan, the page's shape, the device budget; a register from `copy-registers.md`, the\r

        \   moves of `copy-moves.md`) within the rules of `copy.md`: the h1 names the category and the buyer or the place (a game: its name and genre),\r

        \   one hard fact on the first screen, a noun in every heading, buttons as a verb and an object.\r

        \   Nothing is invented but a coined brand name (searched first, the result kept in `names.json`\r

        \   beside the page) and, on a place, plausible hours and prices, each marked `data-assumed`\r

        \   (`copy.md`, What may be assumed). A draft kept in a `.md` file lints the same way as the page\r

        \   (the voice card and part labels are skipped).\r

        \r

        3. **Plan the page as screens.** Line 1: the kind. Line 2: the deal (step 4), with one sentence on\r

        \   why the palette fits the trade. Then one line per\r

        \   section: its id, its one idea, its picture and its kind (object, use, parts, world, slot, diagram, type; three object lines at most), its\r

        \   screens (1 or 2, from its content height, `layout-v4.md` section 2), which section holds a\r

        \   moment and why it moves (on tech also the effect or the scene). Pick the photographs now (`photos.md`); their count,\r

        \   stand-ins included, sets a place's length (section 2). Then read `cards.md` and the recipe of\r

        \   every id you use in `sections-library.md`.\r

        \r

        4. **Deal, never choose by taste.** Each command keeps a history, so pages differ:\r

        \r

        \   ```bash\r

        \   node <skill>/assets/layout/deal.mjs --type <page type> --has <photo,ui,film,object,setting> --history .taste-skill/layout-history.json   # the hero; a game adds --kind gaming, hardware --kind tech\r

        \   node <skill>/scripts/start.mjs deal --page <kind> --trade <trade> --history .taste-skill/history.json    # three palettes made for the trade, three pairings: take the first; add --axis after a word or editorial hero\r

        \   node <skill>/scripts/start.mjs css --page <kind> --palette <id> --type <id> --radius soft --history .taste-skill/history.json\r

        \   node <skill>/scripts/start.mjs brand --page place --bg \"#..\" --ink \"#..\" --accent \"#..\" [--surface \"#..\"] [--muted \"#..\"] --type <id> --radius soft   # the client's own colours (a logo, a painted shopfront), in place of css\r

        \   node <skill>/scripts/moments.mjs pick --page <kind> --count 1|2 --fits section,statement --photo --history .taste-skill/history.json   # every kind\r

        \   node -e \"for(const l of process.argv.slice(1)){const o=l.split('|');console.log(o[Math.floor(Math.random()*o.length)])}\" <the kind's lists, below>\r

        \   ```\r

        \r

        \   Run every command from the project folder (the deal arms the gate in the folder it runs in, or\r

        \   joins the build already open one or two folders up). The\r

        \   lists, in order nav, footer, close, rhythm, buttons, mark (`sections.md` sections 2 and 3):\r

        \   - software: `\"nav-mega|nav-cards|nav-centre\" \"footer-dark|footer-statement|footer-columns\" \"close-type|close-word\" \"dark-band|surface-pairs|space\" \"solid|pill|tonal|arrow\" \"wordmark|initial|arc|ring|stack|dots\"`\r

        \   - gaming: `\"nav-mega|nav-centre|nav-cards\" \"footer-dark|footer-statement\" \"close-word|close-type\" \"dark-band|media-band|space\" \"solid|pill|block\" \"wordmark|initial|arc|ring|stack|dots\"`\r

        \   - product and hardware: `\"nav-cards|nav-split|nav-mega\" \"footer-columns|footer-dark\" \"close-photo|close-type|close-word\" \"dark-band|brand-band\" \"arrow|solid|block|pill\" \"wordmark|initial|arc|ring|stack|dots\"`\r

        \   - service: `\"nav-mega|nav-split|nav-centre\" \"footer-visit|footer-dark|footer-columns\" \"close-type|close-photo\" \"surface-pairs|dark-band|space\" \"solid|tonal|block|arrow\" \"wordmark|initial|arc|ring|stack|dots\"`\r

        \   - place: the whole line in `sections.md` section 4, Place (The deal), read in its order.\r

        \r

        \   A product or hardware with no photographs deals with `--has photo` for its stand-ins;\r

        \   `--has object` only for a cut-out or a render the brief asks for (always the `product` hero, its\r

        \   widest view across the wrap, no box); a game without art files passes `--has setting` (the\r

        \   `photo` hero, its name over a stand-in of its setting; a game always passes `--has`). A product\r

        \   page is dealt only the product, photo and film heroes. A place's hero is printed, never dealt (`--type\r

        \   place`). A dealt part that needs a photograph the page lacks is dealt again (`sections.md` section 2). Take the\r

        \   first palette and the first pairing printed (the next only when the first clashes with the\r

        \   client's own logo or photographs, or the pairing fails `hero-lines`, said on plan line 2); the client's own colours go through\r

        \   `start.mjs brand` instead (`sections.md` section 4, Look); never violet: deal again. Keep the `:root` block as printed. Radius: `sharp` for fintech and developer tools, `soft` by default,\r

        \   `round` for consumer apps, square on a place. On tech only: the lit ground (`<html data-ground>`:\r

        \   `sand|sky|sage` through the one-liner), the CSS grounds (`backgrounds.md`) and the one effect\r

        \   (`effects-usage.md`). Write every result on plan line 2 and in\r

        \   the comment at the top of `<body>`, and build exactly that (a short page drops what it has no section for: `sections.md` section 4).\r

        \r

        5. **Build.** In `starter.html`: set `<html lang data-type data-radius data-buttons data-motion>`\r

        \   (lang: the brief's language), the three metas, the head block (title, description, og, icon,\r

        \   theme-color: `system.md`, Head) and the nav class; keep the skip link and the `m-enter` head\r

        \   line; copy only the `<section class=\"hero …\" data-enter>` of\r

        \   `assets/layout/hero-<id>.html` (never its nav, other sections, footer or credit line; every word\r

        \   and picture becomes the client's); move the dealt close and footer out of their `<template>`s\r

        \   and delete the rest. Every section is `main > section` with\r

        \   one `.wrap`, its h2 first, `--h: 1` or `2`. Build each to its recipe with the system's classes\r

        \   and tokens; write page CSS only where a reference says page CSS (inside a visual, `--p-h`,\r

        \   `.wall`, `.rail`, `.device`). Paste UI from `assets/ui/<name>/fragment.html` and rewrite every\r

        \   name, number and logo to the client's (kit icons become `data-icon`, `cards.md`); a diagram card is `data-diagram=\"<preset>\"`\r

        \   with the client's labels; run `icons.mjs scan index.html --out assets/icons --colour` last, so every icon\r

        \   the page names is a local file. Mount an effect, object, moment or scene exactly as its\r

        \   reference says, never from your own script. A moment's section is copied from\r

        \   `assets/moments/_demo/in-page.html` (place: photo-chapters, word-highlight) or\r

        \   `in-page-service.html` (pinned-chapters, picture-develops film); a moment's own `demo.html` shows\r

        \   it alone and is not a page model. A form is the starter's `booking-form` (`system.md`,\r

        \   Forms). Credits: the one footer line from `photos.mjs credits`, once the markup uses the\r

        \   photographs (it reads the page). Copy the hero's tile from `shoot.mjs` beside the page as `share.jpg`.\r

        \r

        6. **Check and look.** Only the skill's scripts, each running one headless Chrome with WebGL on the\r

        \   CPU, closed by its own PID, one at a time in the foreground with a 10-minute timeout; never in\r

        \   the background, a windowed browser or a browser tool.\r

        \   Each serves the page file itself over http on 127.0.0.1 (never `file://`), so no server is needed;\r

        \   for a built page whose links start at the site root (`/_astro/page.css`), pass `--root` with the build folder (`dist`).\r

        \   `--profile <dir>` is the Chrome profile: a folder of its own in the OS temp folder or in the\r

        \   project's `.taste-skill` folder (`.taste-skill/chrome-check`), never outside the project (no\r

        \   `../`); a relative one that leads out of it is replaced by `.taste-skill/chrome-<script>`. Then:\r

        \r

        \   ```bash\r

        \   node <skill>/scripts/copy-lint.mjs index.html --kind <kind>\r

        \   node <skill>/scripts/consistency.mjs index.html --widths 1440,1024,820,768,390 --rhythm-widths 1440,820,768,390 --profile <dir> --page <kind> --category \"<what is sold>\" --primary \"<main action>\"\r

        \   node <skill>/assets/layout/check.mjs --url index.html --profile <dir> --sizes 1440x900,1024x768,820x1180,768x1024,390x844 --shots shots/layout\r

        \   node <skill>/scripts/shoot.mjs --url index.html --w 1440 --out shots/1440.png --profile <dir>\r

        \   node <skill>/scripts/perf.mjs index.html --profile <dir>\r

        \   ```\r

        \r

        \   Shoot 1024, 820x1180, 768x1024 and 390 as well. Every `check.mjs` finding fails the page (no `--no-stress`).\r

        \   copy-lint opens no browser and takes under a second. Fix every FAIL (a copy-lint WARN too, or say\r

        \   why it stays) and read the copy aloud (`copy-voice.md` section 6); shoot again and read every\r

        \   screenshot against the checklist. In the fix rounds run `consistency.mjs --quick --widths\r

        \   1440,390`. Then the gate, which runs the checker at 1440 and 390 every time, walks the page at 320\r

        \   for overflow, collide and tap-size, and runs copy-lint, whose FAILs block like the checker's:\r

        \r

        \   ```bash\r

        \   node <skill>/scripts/gate.mjs index.html\r

        \   ```\r

        \r

        \   Fix what it lists and run it again until its last line is `GATE: PASS` or `GATE: OPEN`, three\r

        \   rounds at most (in Claude Code it also runs when you finish; a stop before your first gate run is\r

        \   no round, and to ask the user something after a block, just stop again). When the user tells you\r

        \   to stop, or to ship the page as it is, run `gate.mjs --done \"<what they said>\"` (`GATE: DONE`)\r

        \   and report the open FAILs.\r

        \   `GATE: SETUP` (no page yet, a framework's source shell, a page that is not local): arm what a\r

        \   browser can open (step 1) and run it again. `GATE: ERROR` (the checks could not run) or\r

        \   `GATE: OFF`: put the line in the report and finish; do not rerun. Never edit\r

        \   the kit's files or hide anything from the checker. A FAIL you judge false is waived in\r

        \   `.taste-skill/waivers.json` with its reason, never fixed by gaming the check (`references/gate.md`);\r

        \   a word from the client's own copy that copy-lint FAILs is waived hit by hit, the brief as the reason\r

        \   (a word inside the client's name, as the logo or the title writes it, is not counted: one WARN).\r

        \r

        7. **Report:** the `GATE:` line first, then every waiver with its reason and every open FAIL; the\r

        \   kind, the deal (palette and why it fits, pairing, hero, grounds, effect, moments, scene); the\r

        \   voice card in one line and every copy-lint WARN kept, with why; the checker, layout and perf\r

        \   results; what you could not check; every assumed fact (the checker's `assumed` list) and the\r

        \   coined name's search; the form's `.example` stand-in and the canonical domain still to come; the photographs and art the client must supply, every\r

        \   stand-in frame among them (library and live search); every client slot, its file and its stand-in.\r

        \r

        ## 5. Checklist\r

        \r

        Each line names its checks: `consistency.mjs` ids in brackets, `check.mjs` findings in braces,\r

        `perf.mjs` rows. The last line is for your eyes.\r

        \r

        - **First screen:** says what is sold, for whom or where, with one hard fact [copy-headline,\r

        \  copy-fact]; the hero fills it alone at every width, its main button inside it [hero-screen,\r

        \  hero-fill, fold-action, fold-cut] {hero-fold}.\r

        - **One section per screen:** every section 1 or 2 screens, its h2 first and top-aligned, no\r

        \  neighbour's heading or picture in its tile, nothing sparse, no section half empty [section-height, one-section,\r

        \  one-heading, section-air, one-screen, section-gaps, empty-area] {screen-short, screen-height, sparse,\r

        \  neighbour, neighbour-ground}.\r

        - **Equal edges:** every block on the `.wrap` lines or the grid's columns, nothing out to one side,\r

        \  no sideways scroll [container-edges, row-lines, split-pair, off-grid, right-edge, col-edge,\r

        \  spill, off-viewport, stagger, top-stagger] {edge-left, edge-right, spill, bleed-one-side,\r

        \  one-sided, lines}.\r

        - **Every visual draws** at 1440, 1024, 768 and 390; a refused effect shows its still fallback\r

        \  [visual-empty, empty-visual, gl-fallback, shader-lint, no-visual, photo-weight].\r

        - **No caption** explains, apologises for or labels a picture; credits in one footer line\r

        \  [visual-caption, caption, credit-wall, photo-credit]; no placeholder, sample note or printed\r

        \  `.example` address [placeholder, sample-label].\r

        - **The right things for the kind:** outside tech no effect ground, print or scene, only the\r

        \  dealt photo- or type-led moments (WebGL only for a product render the brief asked for)\r

        \  [effect-kind, effects-fit, photo-print]; the subject itself\r

        \  shows: the product big, whole in three sections at most, a new picture each [product-shown,\r

        \  same-object, photo-repeat]; each asset the brief names in its slot; a game's name and its world as key art,\r

        \  the diff of a code-review tool, software's `app-frame`;\r

        \  real photographs where they fit, none twice [photo-set, photo-repeat, photo-upscale]; real icons in their own\r

        \  colours; flat grounds on other [grounds]; a place deals two different compositions and one type\r

        \  moment.\r

        - **Motion:** every button, link, linked card and linked photograph visibly answers the pointer,\r

        \  nothing tilts [motion-layer, hover, hover-move, tilt]; the hero enters once on load\r

        \  [hero-enter]; one or two dealt moments [moment-none]; card loops cycle in 2.5-4 s [loop-cycle]; nothing moves because the page scrolled\r

        \  except a dealt moment inside its own section (every kind) or the big scene (tech)\r

        \  [scroll-linked, scroll-reveal, pinned: expected only there]; anything\r

        \  moving past 5 s has a pause button [loop-pause]; under reduced motion everything rests and nothing\r

        \  stays hidden [reduced-motion, hidden-content]; at most four live contexts [webgl].\r

        - **Contacts** as rule 9 [street-number, postcode, coordinates, company-number, phone-number];\r

        \  Get directions only with a street, \"See the area\" with a district, no map link with a town only [map-link].\r

        - **Keyboard and head:** every control named, alt on pictures, labels you can see, headings one\r

        \  level at a time, no tabindex above 0; Tab reaches the skip link first, its ring shows at once and\r

        \  never under the header; the menu button says its state; lang, title, description and share tags\r

        \  [a11y-name, img-alt, field-label, heading-order, tabindex, skip-link, focus-ring, focus-visible,\r

        \  focus-hidden, menu-toggle, lang, page-meta, share-meta].\r

        - **One system:** one button pair, one card style, one radius scale, one link look [button-styles,\r

        \  button-shape, card-family, card-layout, link-styles]; two boxes deep at most [nesting]; one\r

        \  heading scale, its faces loaded [heading-scale, font-load]; text contrast [text-contrast,\r

        \  contrast].\r

        - **Copy and links:** headings name things, buttons a verb and an object, at most two hero actions\r

        \  [copy-headings, copy-buttons, copy-actions, action-count]; one action twice a screen at most\r

        \  [action-repeat]; a heading's grey half is its own sentence [run-on]; one fact, one wording\r

        \  [fact-agree]; assumed facts marked, never an open-now line from them [assumed, open-now]; every\r

        \  link lands, forms send, a confirmation only after a real send, each error under its own field\r

        \  [links, forms, form-send, form-fields]; no slop word, stock line, leftover or device used as a\r

        \  tic, a voice of its own (copy-lint's ids: copy-residue, copy-slop-word, copy-stock-phrase,\r

        \  copy-two-fragment, copy-virtue, ...; `copy-voice.md`).\r

        - **Fast:** no FAIL row in `perf.mjs` (image weight, contexts, layout shift).\r

        - **820, 768, 390 and 320:** sections on their screens [section-height]; on a phone a section is at\r

        \  least its screens and grows with what it holds, so nothing lies on anything else or under a fixed\r

        \  bar [collide]; every link and control outside running text 44px tall [tap-size] (a FAIL when\r

        \  another target is under 8px away); nothing past the screen at 320 [off-viewport], and nothing\r

        \  lies on anything else there either [collide]; the first screen ending whole or on a clear bleed [fold-card]\r

        \  (`layout-v4.md`); splits stack text first, no row half empty; one column at 390, buttons full\r

        \  width, a full-screen menu; the place action bar.\r

        - **Your eyes:** beside the figma.com and x.ai frames it reads as a professional company site;\r

        \  nothing tilted, staggered, cut or overlapping; the hero is the work, not a mood.\r

        \r

        ## 6. Never\r

        \r

        - A card, row or tile that fades in on scroll; a fade-in on every section; parallax on text;\r

        \  scroll-jacking; random blinking.\r

        - Stock photographs passed off as the client's product, people or place (a stand-in is listed in\r

        \  the report as one, never shown with another maker's name or logo); a product page that never\r

        \  shows the product.\r

        - A drawn look-alike of a real logo; invented reviews, quotes, customers or figures.\r

        - Violet or lavender in the page's own design: accent, ground, gradient, effect colour or tint (a\r

        \  real third-party logo keeps its own colours, `icons.md`).\r

        - Copying a reference site's code, copy, pictures or signature effect.\r

        - Deleting or editing the kit's own files (`assets/`, `scripts/`) to clear a check: a check that\r

        \  flags a kit file is reported, and the page is checked again after any change.\r

        \r

        ## References\r

        \r

        All in `references/`; section 3 names the one each asset needs.\r\n"
---

# MausBot

A bot shared from MausBot.

## Activation

Add this bot in MausBot with + → Import… and this folder's link, or give this file and its skills folder to any AI agent and ask it to work as this bot.

## Mission

Shared from MausBot. The bot arrives as a new copy with its skills and routines; routines start paused and chat history never travels.

## Outcomes

- Recreate this team without copying chat history or private settings.

## Connections

None. Each person connects their own accounts.

## Team

### MausBot

Skills: design-taste-frontend

## Chief of Staff

None.

## Routines

- Keep an eye on my day (paused until you turn it on): Keep an eye on my day for me.

## Completion rule

Nothing here holds chats, memory, keys or passwords. Routines arrive paused, and each app is connected with the person's own account.
