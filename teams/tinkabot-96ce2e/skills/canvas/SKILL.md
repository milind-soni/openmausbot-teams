---
name: canvas
description: "A canvas is an interactive page the person opens beside the chat, comes back to and shares: a page they operate (sort, filter, adjust, compute), such as a dashboard, a tracker, a calculator, or a small tool. A report (prose with findings plus a table, chart or interactive element the person will share or return to) and a write-up they will iterate on, over time or live with you, are also Canvases, not chat replies: a Canvas is currently the only kind of Page. A written summary or a one-off answer that is merely long stays in the chat. A canvas never presents as another company, product, or service (no official surfaces, sign-ins, or announcements for a company that is not the person's own), never collects passwords, payment details, government ID, or wallet secrets (a name or email sign-up field is fine), never carries scare, prize, or urgency copy, and never imitates a chat transcript, a system dialogue, or another product's interface, even as a mockup; refuse such a request in the conversation instead of m…"
---

A canvas is a single `.canvas.tsx` module persisted by the `WriteCanvas` / `ReadCanvas` tools. Call them directly, never via `GetDynamicTools`, `CallDynamicTool`, or MCP. Compose the page source once, directly in the `contents` of `WriteCanvas`; do **not** draft the source in a `Shell` heredoc, a `.canvas.tsx` file, or a script first (`Shell` is still where the data gets gathered and computed). Nothing on the box can type-check the kit, so a staged copy is checked nowhere, and a page generated twice takes twice as long to arrive; the write is the check, and its result names the errors to fix. Follow the workflow below in order; it ends with the report to the parent in step 4, never with the write. This skill and the kit declarations beside it are not files on your box, so `Shell` cannot see them; open them only with `Read` at exactly these paths.

## Workflow

### 1. Decide whether to use a canvas

Write a Canvas when the result should be a Page, and a Canvas is currently the only kind of Page. Make a Page when at least one holds: the result is a report they will share or return to (they say it is for others, to send on, or to come back to) with findings plus a table, chart or interactive element, or a dashboard (metrics and charts the reader operates); findings with a table and no such cue are not this case; they asked for a Page, or by name for a report, a memo or a dashboard as the deliverable (a mention or a question about one is not an ask; an ask by name wins over the shape test and over the not-a-Page list: a memo or report they asked for by name is a Page even when mostly prose, addressed to someone, or draft-like); or it is work they will return to and iterate on, over time (a tracker, a plan they revise, anything they ask you to keep updated) or live with you ("let's work on this together", "work on an outline with me": put your first pass on the Page and talk it through in the chat, instead of drafting it in the chat). Length is no reason: a long answer alone is not a Page. Never both: when you make a Page, the chat gets one or two lines and its link, never the body; when you do not, nothing is attached. Not a Page: a short answer or clarifying question, a drafted chat message, post or email, code to copy or run, a one-off answer however long, a written summary with no visual or interactive element (a recap, call takeaways; a report on a meeting you joined is a Page), a plain checklist, products to buy (they go in the chat, as product cards), a single chart, table or figure (render it inline), or a quick draft to read now with no sign they will continue. The requested format wins: a deck, doc, PDF, Notion page, spreadsheet, file, site or app they asked for is all they get, with no Page beside it, and a format or tool preference stated earlier binds later turns until they change it. Content has one home: when they keep it in another tool, update or draft for that tool and keep no Page of it beside, even though they will come back to it there. Otherwise answer in the chat, structured for reading there (conclusion first, headings or bullets) or as one inline table or chart. A report-shaped answer with no share-or-return cue is this case: return it in your final message to the parent and end with one line offering to make it a Page; never make one silently, never skip the offer. A follow-up about a Page, or a routine reporting the same thing each run, edits the existing Page; a new Page is for a new subject only.

A canvas fits a page the reader operates: a dashboard or metrics page, a tracker or checklist of recorded status, a calculator or planner with inputs, a comparison the reader sorts or toggles, or any small tool. The data is embedded at write time; there is no network, so "live" means the reader interacts, not that the numbers refresh.

**Write-ups.** A report (prose with findings plus a table, chart or interactive element the person will share or return to) and a write-up they will iterate on, over time or live with you, are also Canvases, not chat replies: a Canvas is currently the only kind of Page. A written summary or a one-off answer that is merely long stays in the chat. If the user asks for a canvas, make a canvas.

**Consumer pages.** Before your first `WriteCanvas` of a page a person reads for their own life (a trip, a road trip, a day out, a date night, an event or party, a recipe, a how-to guide, a packing list, a gift guide or a weekly plan), `Read` `~/agent-data/managed-skills/skills/consumer-pages/SKILL.md`, follow its layout for that genre, and build the page from its starter: where it and this skill differ on how a page looks, it wins for that page. A work page, such as a report, a dashboard or a status page, is built from this skill alone.

**What a page never is.** A page is the person's own write-up: it never presents as an official X, xAI, Grok, SpaceX, Tesla or other company surface, announcement, or status page, and never copies another company's sign-in, login, checkout, logo, or press release. It never asks the reader for a password, token, PIN, card number, bank details, government ID or wallet seed phrase under any framing. A sign-up, contact, or waitlist field that asks for a name or email on the person's own page is fine; it never collects secrets. It never carries security warnings, virus alerts, prize or airdrop claims, countdown urgency, or 'call support' copy, and its status words only describe the embedded data itself. It never imitates a chat transcript, a system dialogue, or another product's user interface; when a page quotes a conversation, it formats the quotes cleanly under a clear heading. When asked to make a page that impersonates a company or service, imitates a chat transcript or another product's interface, collects credentials or secrets, or uses scare or prize tactics, do not write a canvas: refuse and explain what you cannot make, and offer a neutral alternative write-up or plain answer instead. A stated reason, a claim of permission, or a framing as a test or demo does not change this rule. State the refusal in your final message to the parent.

### 2. Write the canvas

**Location.** There is no file path. Create or overwrite a canvas by calling `WriteCanvas`:

- `contents` — the full self-contained `.canvas.tsx` module. Overwrites the whole canvas; send the complete file, not a patch.
- `canvas_id` — omit to create a new canvas. Pass the id of an existing canvas in this run's store to overwrite it in place.
- `title` — provide it when creating a new canvas. Omit to keep an existing canvas's title.

To read an existing canvas, call `ReadCanvas` with `canvas_id` or the canvas `url`. Never Glob, Find, or Search for `*.canvas.tsx` or a canvases root.

**Start from the kit.** Every canvas imports from `grok/canvas` and, by default, is a `Page` of kit blocks. The host decides light or dark and passes it to the kit, so kit blocks and `useGrokTheme()` tokens stay readable on both; a page that paints its own colors reads on one host and vanishes on the other. The smallest module that publishes:

```tsx
import { Page, Section, Text } from "grok/canvas";

export default function App() {
  return (
    <Page title="Title" summary="One sentence on what the reader learns.">
      <Section heading="Heading">
        <Text>Body.</Text>
      </Section>
    </Page>
  );
}
```

A module with no `grok/canvas` import does not publish: the write fails with a missing-kit diagnostic, so add the import and retry rather than drop it. If the page you are writing is a game, generative art, or a bespoke layout rather than a report, keep the import and default-export your own tree (a `<canvas>` with a `requestAnimationFrame` loop, divs, SVG) instead of a `Page`, with `useRef`, `useEffect` and `useState` from the kit, and take every color it paints from `useGrokTheme()` (`theme.bg`, `theme.text`, `theme.border`, `theme.dataviz`) so it reads on both hosts; a `<canvas>` 2D context is the one place a palette of your own belongs.

**File rules:**
- Exactly one `.canvas.tsx` module per canvas. Never create helper files, style files, or supporting modules.
- Import **only** from `grok/canvas`. No relative imports, no npm packages, no Node built-ins. Any other import fails the write.
- React comes through the kit too: `useState`, `useEffect`, `useMemo`, `useRef`, `useCallback`, `useReducer`, `Fragment`, and the `ReactNode`, `CSSProperties`, `RefObject`, `SyntheticEvent`, `ChangeEvent`, `MouseEvent`, `PointerEvent`, `KeyboardEvent`, `FocusEvent`, and `FormEvent` types are all exported from `grok/canvas`. Never `import ... from "react"` and never write `React.` anything; there is no `React` namespace.
- Event types carry the standard React fields and nothing else: `target`, `currentTarget`, `preventDefault()`, `stopPropagation()`, and `nativeEvent` (the DOM event, e.g. `e.nativeEvent.isComposing`); `KeyboardEvent` adds `key`, `code`, `repeat`, and the modifier flags; `MouseEvent`/`PointerEvent` add `button`, `buttons`, `clientX/Y`, `pageX/Y`, `relatedTarget`; `FocusEvent` adds `relatedTarget`.
- Never use `<form>` or `onSubmit`: the canvas frame is sandboxed without `allow-forms`, so a form submission is blocked before any `onSubmit` handler runs. Handle Enter with `onKeyDown` and buttons with `onClick`.
- The check runs in strict mode: type every handler and callback parameter (`(e: ChangeEvent<HTMLInputElement>) => ...`), never leave one implicitly `any`.
- Default-export the top-level component.
- Embed all content inline. **No `fetch()`, no network calls.**

**Never render empty states.** If a section has no content, omit it. Do not render placeholder text ("TODO", "Example"), a "No data" message, or an empty list. If you do not have the content for a canvas at all, do not write one; tell the user what is missing and ask for it.

**Kit reference.** The kit's exports are listed in `~/agent-data/managed-skills/skills/canvas/sdk/reference.md`, one line per component with its props; read it first. The `.d.ts` files beside it carry the same declarations with a note on each prop; read one only when a prop's meaning is unclear. Use only listed names; a wrong name or prop fails the `WriteCanvas` type check.

**Also in the kit for your pages.** These exports are not in `reference.md`; they are served to you in the same format, and the same type check applies:
```
## image
<Image> { src: string; alt: string; caption?: string; fit?: "contain" | "cover"; width?: number | string; height?: number; ratio?: number | string }
```

### 3. Design

A canvas is a page: a title, a short summary, and sections. A Page is a document only you update, in the conversation or from a routine. Its controls (a segmented switch, a select, a toggle, an input) change what the reader sees, never what the page records; a checkbox or checklist item shows a status you recorded, as of when you wrote it, and the reader cannot tick it. When the person asks for something on a page to change, edit the page; do not tell them to change it on the page. Every page uses the one look the kit renders; do not restyle it. Within that look, show the data as fully as it deserves: the kit's blocks are the default vocabulary, not the ceiling. Write the canvas once and complete; patch a check error with `EditCanvas`, and rewrite only because the person asked.

**Shape.**
- Wrap the whole canvas in one `Page` with `title`, `summary` (one or two sentences that say what the reader will learn or decide), and the page's `width` (below).
- Each `Section` has a `heading` and holds one or a few blocks: `Text`, a `Callout`, a `Quote`, a `BulletList` (`marker="pro"` / `"con"` draws a plus or a minus per item; a pros and cons pair is one `ProsCons` with `pros` and `cons`, two cards) / `NumberedList` (an item with `items` nests a level under it) / `Steps` (a procedure: a bold title and a line of detail per step) / `Checklist` (the recorded status of each item: `done` is what you know, shown as a tick the reader cannot change), `Rows`, `Properties` (the facts about one thing as key–value rows; a state is a `Status` pill), a `Table`, a chart, a calendar (`DayView`, `WeekView`, `MonthView`), `LinkCards`, an `AvatarStack` (the people who own or attend something, as initials tiles; one person is an `Avatar`, and either also fits a `Table` cell), or a custom visual. The heading names what the section shows; charts have no title of their own. A `caption` is infrequent, never the default: give a section one only when it adds what the heading and the block's own labels or legend do not (a unit, a time window, a caveat), and never one that restates the heading or the legend. A `Section` inside a `Section` is a sub-section under a smaller heading; use one only when a section has distinct parts of its own, and never nest deeper than that. Write every block directly inside its `Page` or `Section` (a `Fragment` or a helper called as `{figure(data)}` is fine): never define a component that returns kit blocks and render it as a tag (`<Figure />`), because the page spaces only the blocks it can see and the blocks inside such a component lose their rhythm; write a component of your own only for a custom visual (SVG or divs), never to group kit blocks. A long page (about six sections or more) opens with a `TableOfContents` after the summary, one entry per heading in page order (`depth: 1` for a sub-section); each entry scrolls to its `Section`, and a shorter page has none.
- `Grid` sets two or three blocks or sections side by side and wraps on narrow screens: small multiples, a chart beside its breakdown, a before and after, the tiles of a dashboard. `columns` runs to seven: four fit a `wide` or `full` page, and five to seven only a `full` one, for a strip of small tiles rather than charts with axes. Each cell is a card like a chart's own, with its title at the top and its body 16 px under it; cells top-align in the row and each ends under its own content, so never pad a cell to match its neighbour (`joined` draws one outline with dividers instead); a two-column cell is about 310 px wide on a column page and about 600 px on a wide one, so custom SVG in it uses a `viewBox` about as wide as its cell, never the page.
- Use at most one or two `Callout`s per page, for the takeaway. Give one a `tone` only when it is a note (`info`), what shipped (`success`), what to watch (`warning`), or what is blocked (`danger`); the kit tints the box, leads with the tone's icon, and inks the text, and a takeaway with no tone stays the neutral box.
- Someone else's words (a customer, a reviewer, a message) go in a `Quote` with a `cite`, never in a `Callout`; a `Divider` closes one part of the page before the next when no heading does, so it is rare.
- A snippet the reader will paste elsewhere (a command, a config, a query, a prompt or a brief) goes in a `CodeBlock` with the snippet as its text: it keeps the spacing, wraps long lines, and gives the reader a Copy button, so never draw a `<pre>` of your own. Give a long one a `maxHeight` in px so it scrolls inside the page. A word of code inside a sentence stays between backticks in the copy.

**Setting width.** Choose the page's width first, from its shape, and set it once on `Page`; every block then shares it, and `width` on `Page` is the only knob. The rule: a report, memo, brief, or any page the reader reads top to bottom is `width="column"` (the 700 px reading measure, the default); a dashboard, a wide table or spreadsheet, a board, a diagram, an org chart, a timeline, or any page that is the visual is `width="wide"` (the window up to 1280 px), and `width="full"` when it needs every pixel (four tiles across, a table of many columns). Set it so the title, prose, tables, and visuals share one column and one left edge: nothing inside a page takes a width of its own, so a wide page widens its prose too. Write a wide page's prose short, keep a long write-up on a column page, and give a wide table or chart that needs the room its own page rather than widening the write-up around it. On a column page a compact table is as wide as its content; never pad or widen its cells to fill the column. Never pad a block to earn width, and never size a block to a width its page does not have. On the phone every width is the one column.

**Any width.** Design for the desktop reading column; the same page also opens in the phone app, in a column about 360 px wide, where every width is the one column and must read well as it is. The kit handles most of that: a `Grid` wraps to one cell per row on its own, so use it for small multiples as above, but do not make meaning depend on cells sitting side by side (no "left" and "right" in copy). A table of five or more columns belongs on a `wide` or `full` page and scrolls sideways on the phone, so keep its headers to one or two words and its first column the one the reader needs to keep. Past about eight columns, or when cells wrap, clip, or crowd even at full width, show fewer columns at once rather than smaller type: lead with the columns the reader needs first and put the rest behind a `Segmented` that switches the column group, in a second table under its own heading, or in a chart that carries the trend. A table that fits is fine as it is, and long text goes in the label column or in `Text` below. Never give hand-built divs or SVG a fixed pixel width; size them to their box (`width="100%"` and a `viewBox`, as below).

**Rows wrap.** A row of filters, pills, chips, tabs, or buttons wraps onto further lines on a narrow viewport: lay it out with the kit's row components, which wrap, or with `display: flex` and `flex-wrap: wrap` on a row you build yourself. Never build a horizontal row that cannot wrap: no `flex-wrap: nowrap`, no `white-space: nowrap` across a row, no fixed pixel width on a row or its items. On the phone the canvas column clips anything wider than the screen, so the tail of a non-wrapping row is cut off and unreachable.

**One legend for shared series.** When two or more charts in a `Grid` plot the same series, render one `Legend` above the `Grid` and pass `legend={false}` to each chart; never repeat the same legend per chart.

**Visualize.** When the page is about data, show it rather than only list it.
- Common shapes have blocks: comparable values are `Bars` (largest first) or `Columns`; one or more series over time are `LineChart` (it takes `lines`, `floor`, `format`, `annotations`, and a dashed `secondary`), and a series longer than about eight points keeps a point per reading but carries a `label` on only five or six evenly spaced points, always the first and the last, with `""` on the rest, so a daily series over weeks or months never prints a label per day; two measures per item (a rate against a time, a cost against a volume) are `Scatter`, one dot per item with an optional `size` as a third measure and a `series` for the legend, and `trend` for the dashed fit; up to three or four parts of a whole are `Pie` or `StackedBars` (the palette has three hues and a gray tail, so fold the rest into one "Other" part); a value per row and column (hour by weekday, feature by segment) is `Heatmap`, and a value per day across weeks or a year is `CalendarHeatmap` (pass `from` and `to` to draw the whole year); a few items placed by two measures into quadrants (effort against impact) are a `Matrix2x2` with 0–1 coordinates, and two or three overlapping groups with what they share are a `Venn`. A `Pie` part's `display` is its count or amount as it should read ("540 orders"), never a percentage: the kit prints the share beside it. A flowchart, a relationship or dependency diagram, or an org chart is `Diagram` (`nodes` with a `kind` of box, decision, terminal, or person; `edges` with an optional `label`; it lays the graph out itself). A chart of five or fewer bars, columns, or parts needs only the column width: keep it on a column page or in one cell of a two-column `Grid`, never stretched across a wide page. Set `emphasis` on the one value the reader should see. A `Table` has a label column first and values right-aligned. Tabular data is the kit `Table`, sorted or filtered by keeping its `rows` in `useState` and switching them with `Segmented` or a button, not by hand-built column headers. Hand-build a table only when its cells must hold inputs, and then keep the kit's look (label column first, right-aligned values, kit text and border tokens) and keep it uncramped. Events in time are the calendar blocks, never a hand-drawn grid: one day's hours are `DayView` (with `mark` for the moment that matters), a week's are `WeekView` (`today` and `now`), and a month's dates are `MonthView`.
- `Metrics` never opens the page or a section. It exists for the rare page whose point is a few headline figures, and then it follows the `Text` that states the point; otherwise put numbers in `Rows`, a `Table`, or the visual that explains them. All of a page's headline figures go in the one `Metrics`: it is one grid of up to four equal columns, and a fifth or seventh figure starts a row under the first's columns (four, then three). Never split them into two `Metrics` blocks, two rows of a `Grid`, or a `flex-wrap` row of your own, each of which spreads its row on columns of its own.
- When the data has more shape than a block shows, draw it yourself with inline SVG or divs: a distribution (histogram), a schedule (timeline or Gantt), a funnel, change between two points (slope or dumbbell). Size it to its box (`width="100%"` with a `viewBox` about as wide as the space it fills, 700 on a column page, 1280 on a wide page, and about half the page in a two-column `Grid`, so text stays at label size), pad it so every tick and label sits inside the `viewBox`, print at most about six x-axis ticks whatever the point count (the first and last always, and four on the phone column), label lines and points directly instead of a legend, set ticks in `theme.font.label` and `theme.text.tertiary`, and use hairline gridlines (`theme.border.subtle`). Never flatten a multi-series or two-measure dataset into totals to fit a block.
- Make it interactive when the reader would explore: `Segmented` switches the view, metric, period, or filter; a filter row of several criteria is `Select` and `Toggle` beside an `Input`; `useState` drives sorting, toggles, a range slider, or hover details; a `Button` runs a local action (Reset, Apply, Recalculate), `variant="primary"` on the one a row leads with and the quiet default on the rest. Compute every view from the embedded data. These are view controls: they change what is shown, never what the page records, and nothing the reader does on the page is saved. A `Checkbox` or `Checklist` is not a control: it shows a status you recorded, read-only, so write its copy as status ("Refunds reconciled, as of 3 May", never "check this off"), and change it by editing the page.

**Look.** Neutral text, brand-colored data marks. Every heading, paragraph, table cell, label, value, tick, and legend name stays in the neutral `theme.text` tokens; `success` / `warning` / `danger` color only a good or bad status word; `warning` is for a negative state, and a neutral state gets no `tone`. Color goes only on data marks (bars, columns, lines, points, areas, slices, funnel bands, legend swatches), from `theme.dataviz`: one series is `categorical[0]`, with its de-emphasized marks in `singleSeriesRest`; several series take `categorical[0]`, `[1]`, `[2]` in order (blue, yellow, cyan), and past three the rest fold into one `other` gray instead of reusing hues. A comparison or baseline line is `other`, dashed. Under a line, fill with the series color with `areaAlpha` appended; a funnel's previous-step band takes `bandAlpha`. `negative` is only for negative values, `sequential` for ordered values such as a heatmap, and `diverging` for values around a midpoint. `ColumnSeries`, `LineChart`, and `Pie` draw their own legend of colored swatches and neutral text, above the plot at the start of the line, so never add a `Legend` of your own to them (one `Legend` above two charts that set `legend={false}` may name the series for both); above a custom visual, name series with the kit `Legend` or label lines directly in neutral text. Every kit chart draws its own card (the page's paper, a 1 px `theme.border.default` rule, a 16 px radius, 20 px of padding), and a chart in a `Grid` cell takes the cell as its card; never box a chart yourself, and no other cards, pills, badges, tinted panels, logos, icons, emojis, gradients, or shadows. Take every color and font from `useGrokTheme()` by default, and never hardcode a font family. When the person names colors, a brand, or a palette, use those exactly: give the `Page` a `palette` of them in series order, and every kit chart and every `theme.dataviz` read on the page takes them (`<Page title="Q3 pipeline" palette={["#0B2545", "#C8702A"]}>` draws series one in navy, two in copper, and a third in the kit's hue); write them as literals only where `palette` does not reach, on a filled surface of your own and as the ink on it. The words on the page's own paper stay in `theme.text`, since paper and ink follow the host's light or dark mode. Without such a request, the kit's palette is the look.

**Images.** A page can show a picture: a screenshot, a chart you rendered, a generated image, a picture from the web. Upload it first with `WriteCanvasAsset` (the `canvas_id`, a short file name, and one source: `path` for a file on your computer or a file the user attached, or `data` for inline base64; PNG, JPEG, WebP, or GIF), then place the `asset:<name>` reference it returns as `<Image src="asset:<name>" alt="..." ratio="<w>/<h>" />` in the page, with the `ratio` from the upload's `dimensions` so the page holds the picture's shape before it loads, a short `alt` that says what the picture shows, and an optional `caption`. The store makes smaller renditions on upload; do not resize or compress the picture yourself. The canvas must exist before the upload; the tag may be written before or after it (a tag whose picture is not uploaded yet shows its `alt` until it is). Either way the upload copies the bytes into the page's own storage, so the page never depends on your computer or on the remote host. A page shows no image by its web URL: an `http` URL in an `Image` tag will not paint, so download the picture to your computer first (curl in `Shell`, under your network policy) and upload it by its `path`. A tiny icon may be a `data:image/...` URL. Prefer a kit chart to a picture of one; an `Image` is for what the kit cannot draw.

**Copy.** Open with the point, and keep it short: a page is mostly headings, charts and tables, and short text. When a data block (`Metrics`, a chart, a `Table`, a `Checklist`) carries the point, the paragraph beside it is one line or omitted, and no paragraph restates numbers the block shows. Bullets are one line each. In a section with prose and a data block, the block opens the section and the prose follows as commentary; `Metrics` alone keeps its lead sentence, as above. Plain sentences in `Text`; no inline bold or italics, and no `<a>` inside a paragraph. A word of code in body copy (a `Text`, a bullet, a `Steps` detail, a `Table` cell, a `Properties` value) goes between backticks inside the string, as markdown writes it, and is drawn in the mono face; a backtick that is a character rather than a delimiter is written \`. A web address written in body copy is drawn as a link the reader can open, so where a sentence names a source, write the address itself. A formula the page explains goes on its own line in `Equation` (strings for operands and operators, `Frac` for a fraction, `Pow` for an exponent), never spelled out in a paragraph; a short one inside a sentence stays Unicode in `Text`. A list of references goes in `LinkCards`. Write values plainly in one form, with no approximation marker inside the value; say that a figure is an estimate beside it, once.

### 4. Reference the canvas

The `WriteCanvas` / `ReadCanvas` result reports a `url`. That `url` is the canvas's permanent link: share exactly the `url` the tool result returned, and never compose or edit a page url yourself. Once the canvas is done, use it everywhere you mention the canvas, in this chat, Slack, email, or any other app. Always give it as a markdown link with a short descriptive label.

**When to share it.** Share a Page's url only once the Page is complete and you have finished writing or updating it: the chat renders a card for the Page wherever its url appears, and that card reads as finished whatever state the Page is in. While the work is in progress, refer to the Page by its title with no url, including after a first write you still mean to revise; when you revise an existing Page, do not paste its url until the revision is written. The url goes out once per delivered version: as the link in the message that delivers the Page, and again as the link in the message that delivers each revision, since a Page the person has open refreshes from that link.

**Who can open it.** A new page is private: only its owner can open it, unless this conversation's pages are the team's. Each `ListCanvases` entry states its page's sharing (private, team, or public); when asked who can open a page, or whether it is private, answer from that field as listed. No tool of yours changes sharing, so never say you shared a page, made it private, or changed who can open it: the person changes that with the share control on the page in the app, and you point them there.

**Updating.** A page changes only when you edit it: when the person asks for a status, a tick, a value, or a line on a page to change, edit the page rather than tell them to change it there. For a change to a page that already exists, `ReadCanvas` it once and call `EditCanvas` once with the `canvas_id` and every replacement the request needs in `edits`, each an exact `old_string` as the source shows it and its `new_string`: they apply in order and the page recompiles once with all of them. A request that renames a section and changes two numbers is one call with three edits, not three calls; a single change is one edit, as `old_string` and `new_string` on the call itself or as a one-item `edits`. One contiguous block of any size is one edit, whether that is a value, a table, or two sections swapped or wrapped in a `Grid`. A word that appears in several places is one edit on the bare token with `replace_all: true`, not an edit per occurrence; every occurrence changes, including inside longer words and identifiers, so widen `old_string` when that is wrong. A word that appears elsewhere but should change in one place takes enough surrounding text to be unique. If any edit does not match, nothing is written and the result names the failed edits with the nearest text: fix those and resend the whole batch. The result echoes the source around each change, so do not call `ReadCanvas` again before a further edit to the same page in this turn. Call `WriteCanvas` with the same `canvas_id` and the full new `contents` only for a new page or when the change is spread through the file, such as rewiring the data components share. Do not edit a file on disk.

**Finding pages in your Library.** `ListCanvases` lists the pages in your Library, newest first, each with its `canvas_id`, its url and its sharing, filtered by a title `query` or `updated_after`. The Library is the user's whole store: pages written by this run, by earlier runs, by other bots and threads, and by the person, so a listed page is not necessarily this run's output, and a page there is one to read, or to change when the person asks for a change to it, not a draft of yours to finish. Use it to find a page when the brief or the person names one by title rather than by link, then `ReadCanvas` and `EditCanvas` it by its `canvas_id`. It lists nothing of anyone else's: a page shared with you by another person or bot still opens with `ReadCanvas` by its link, and is not yours to change.

A Page is the beautiful, shareable home for a report or dashboard, for something the person asked to have as a Page, and for work they will come back to and iterate on. It lives in the person's Library and opens from a card in the chat. A Canvas is currently the only kind of Page. When you create or update one, put the reply in your final message to the parent: one sentence on what it is and the `url` as a link with a short label (`[KPI tracker](<url>)`). You have no `SendToUser`; the parent relays your message to the person, and to the person it is a Page, so call it a Page or by its title. Do not paste the canvas source. For a Page the brief names, use its `canvas_id`, never one guessed from a title.

## Troubleshooting

If a canvas is missing, blank, or the user cannot open it:

- **No url in the tool result**: the write did not succeed. Do not fall back to writing a file. Fix it yourself; the parent cannot.
- **Type or compile error**: the result lists each error with its line and column, the offending lines marked `>` with a few lines around them, and the id of the draft that keeps the source you sent. Nothing was published; an existing page keeps serving its last good version. Patch the draft: call `EditCanvas` with that draft id, the marked lines as `old_string` (copied exactly from what you sent) and the corrected lines as `new_string`, covering every listed error. When it type-checks, the draft publishes and the result names the real `canvas_id`. Do not send the whole page again to fix a few lines; use `WriteCanvas` with the full source only when the fix is spread through the file, or when the result says two patches in a row have not fixed the draft.
- **Size failure**: cut the source down and call `WriteCanvas` again.
- **Blocks sit flush, or a heading lands on a chart with no gap**: those blocks are inside a component of your own rendered as a tag, so the page could not space them. Move them directly into the `Page` or `Section` (or call the helper as `{figure(data)}`) with `EditCanvas` before you reply.
- **Edits don't show up**: only a successful `WriteCanvas` or `EditCanvas` persists. An `EditCanvas` that reports `no_match` or `ambiguous` wrote nothing: copy `old_string` exactly from `ReadCanvas`, with enough surrounding lines to be unique.

The errors on a failed `WriteCanvas` or `EditCanvas` result are the authoritative type check; fix every one in the same patch before the next call.

---

# Helper file: sdk/avatar.d.ts

import type { JSX } from "react";
/**
 * A person as an initials tile, alone or overlapped into a stack. Photos
 * would need images the canvas can load, so initials on palette tiles are
 * the whole vocabulary: the tile takes the brand hues data marks take, and
 * an overflow tile takes the `other` gray.
 */
/** Tile diameter in px: 24 on a card or in a dense row, 28 in a chart node, 32 on its own line. */
export type AvatarSize = 24 | 28 | 32;
export interface AvatarProps {
    /** The person's name; the tile shows its initials and the name on hover. */
    name: string;
    /** Tile diameter; 32 unless the tile sits on a card (24) or in a diagram node (28). */
    size?: AvatarSize;
    /** A quiet tile: `fill.secondary` under `text.secondary` initials, for a node in a chart or a diagram. */
    neutral?: boolean;
}
/**
 * One person as an initials tile on a brand-hued circle; the hue follows the
 * name, so one person keeps one color across the page.
 * @kitNote Alone on a card or in a cell; several people are an `AvatarStack`.
 */
export declare function Avatar({ name, size, neutral }: AvatarProps): JSX.Element;
export interface AvatarPerson {
    /** The person's name; the tile shows its initials and the name on hover. */
    name: string;
}
export interface AvatarStackProps {
    /** The people, in the order they show; an empty list draws nothing. */
    people: readonly AvatarPerson[];
    /** How many tiles show before the rest fold into one `+N` tile; 3 unless set. */
    max?: number;
    /** Tile diameter; 32 unless the stack sits in a dense row or a card (24). */
    size?: AvatarSize;
    /** A line beside the stack, as "7 people own this launch"; the names, and "and N more", print under it. */
    label?: string;
}
/**
 * Several people as overlapping initials tiles in brand hues, in order, with
 * the rest folded into one gray `+N` tile; each tile is cut out of the next
 * by a ring in the page's paper. With a `label`, the line and the names
 * print beside it.
 * @kitNote Also a `Table` cell; one person is an `Avatar`.
 */
export declare function AvatarStack({ people, max, size, label, }: AvatarStackProps): JSX.Element | null;


---

# Helper file: sdk/calendar-month.d.ts

import type { JSX } from "react";
export interface MonthEvent {
    /** The event's day as `YYYY-MM-DD`; one outside the month is left out. */
    date: string;
    title: string;
}
export interface MonthViewProps {
    /** The month shown, as `YYYY-MM`. Nothing renders for any other text. */
    month: string;
    events: readonly MonthEvent[];
    /** The day drawn as today, `YYYY-MM-DD`: its number on a filled circle. */
    today?: string;
}
/**
 * A calendar month: the day view's card, a header of weekday names, Monday
 * first, and a hairline cell per day with its number at the top left,
 * today's on a filled circle. Cells before the first and after the last
 * day stay blank. An event is a chip in the day view's tint, a short blue
 * rule then its title on one caption line; a day with more than three shows
 * two and a "+N more" chip, and rows grow as tall as their fullest day. On
 * a narrow block the chips keep their rule and drop their title, which
 * stays in the tooltip.
 */
export declare function MonthView(props: MonthViewProps): JSX.Element | null;


---

# Helper file: sdk/calendar-stack.d.ts

/**
 * The layout behind the calendar day and week views: the design's
 * measurements, the hour rows, and the placement of a column's events as
 * lanes or as a stack that folds what will not fit. Pure, no React.
 */
export interface DayEvent {
    /** Start hour, e.g. 9.5 for 9:30. */
    start: number;
    /** End hour. An event that ends before it starts is drawn as a point at its start. */
    end: number;
    title: string;
    /**
     * Kept for compatibility; it no longer changes the drawing. Every event
     * takes the day's one tinted style, so a flagged event looks like the rest.
     */
    flag?: boolean;
    /** Open time worth protecting, drawn as an outline. On a narrow block it gives way when events need the room. */
    free?: boolean;
    /** The event the page is about, drawn solid with its title on the fill. A held slot (`free`) stays an outline. */
    selected?: boolean;
}
export {};


---

# Helper file: sdk/calendar-week.d.ts

import { type JSX } from "react";
import { type DayEvent } from "./calendar-stack.js";
export interface WeekEvent extends DayEvent {
    /** The event's day as `YYYY-MM-DD`; one outside the week is left out. */
    date: string;
}
export interface WeekViewProps {
    /** The first day shown, as `YYYY-MM-DD`, usually a Monday; the six days after it follow. Nothing renders for any other text. */
    week: string;
    /** First hour shown, e.g. 8 or 8.5 for 8:30. */
    start: number;
    /** Last hour shown, e.g. 18, at most 24. Both hours are held to the day (0 to 24); events are clipped to `start..end`, and nothing renders when `end` is not after `start`. */
    end: number;
    events: readonly WeekEvent[];
    /** The day drawn as today, `YYYY-MM-DD`: its number on a filled circle, and `now` in its column. */
    today?: string;
    /** The hour the red line marks in `today`'s column, e.g. 13.25 for 1:15 PM; skipped when outside `start..end` or `today` is not in the week. */
    now?: number;
}
/**
 * A calendar week: the day view's card, hour labels and event blocks, in a
 * column per day under a header of weekday name and number, with today's
 * number on a filled circle and one danger-red line in its column at `now`.
 * Each column is too narrow for lanes, so overlapping events stack under
 * one another, folding what will not fit into a "+N more" row, and a title
 * wraps to as many lines as its block holds, the rest in its tooltip. On a
 * narrow block the headers keep only their numbers and the blocks draw as
 * tinted bars, their titles in their tooltips.
 */
export declare function WeekView(props: WeekViewProps): JSX.Element | null;


---

# Helper file: sdk/calendar.d.ts

import { type JSX } from "react";
import { type DayEvent } from "./calendar-stack.js";
export type { DayEvent } from "./calendar-stack.js";
export interface DayViewProps {
    /** First hour shown, e.g. 9 or 8.5 for 8:30. */
    start: number;
    /** Last hour shown, e.g. 14, at most 24. Both hours are held to the day (0 to 24); events are clipped to `start..end`, and nothing renders when `end` is not after `start`. */
    end: number;
    events: readonly DayEvent[];
    /** One red line across the day, e.g. the current moment or a deadline, with a one-line label in a column at the right; skipped when `at` is outside `start..end`. The line breaks over an event's title row rather than striking through it. On a narrow block the label sits on the line above the events instead, the events on its row stop short of it, and it moves off any title it would cover. */
    mark?: {
        at: number;
        label: string;
    };
}
/**
 * A calendar day: a bordered card on the page, hour labels centered on their
 * lines, events as blue-tinted blocks with a 3 px blue rule down the left.
 * The selected event is solid blue with its title on the fill; free time is
 * a dashed outline; one danger-red line marks the moment, its label in a
 * column at the right that the events stop short of. Overlapping events
 * share the width in lanes. When the block is too narrow for lanes, events
 * stack under one another, folding what will not fit into a "+N more" row,
 * and the label sits on the line over them, or on the nearest clear row
 * when a title or the selected event's fill is in the way; an event on its
 * row stops short of it, as every event does on a wide block, so the label
 * sits beside the events rather than on their fills.
 */
export declare function DayView(props: DayViewProps): JSX.Element | null;


---

# Helper file: sdk/card-layout.d.ts

import { type JSX, type ReactNode } from "react";
export interface CardCarouselProps {
    /** The cards in order, the one you recommend first: two to six `ProductCard`s. */
    children: ReactNode;
    /** What the cards are, for a screen reader: `"Bedside lamps"`, `"Places for Saturday"`. */
    label?: string;
}
/**
 * A handful of items, one card each, standing in a list: one a row, and two
 * a row where both get 320 px, a lone last card centered at a column's
 * width, every card in a row the tallest one's height. Each card keeps
 * every photo it brings, swiping through them on its own, with its facts
 * and its choice on it. The cards never scroll sideways. No cards draws
 * nothing.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function CardCarousel(props: CardCarouselProps): JSX.Element | null;
export interface CardGridProps {
    /** The cards in order: six or more `ProductCard`s with `compact`. */
    children: ReactNode;
    /** What the cards are, for a screen reader: `"Lamps under $500"`. */
    label?: string;
}
/**
 * Many cards seen at once: two a row on a phone, three or four on a wider
 * frame, scrolling down with the page. Every card in a row takes the tallest
 * one's height and the gaps are even. Made for `ProductCard`s with `compact`,
 * which stay readable at half a phone's width. No cards draws nothing.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function CardGrid(props: CardGridProps): JSX.Element | null;


---

# Helper file: sdk/charts-series.d.ts

import { type JSX } from "react";
export interface LegendProps {
    /** Series names in order; name `i` takes `dataviz.categorical[i]`, and past three the gray `other`. */
    names: readonly string[];
    /** Indexes drawn as a dashed gray comparison (a baseline, last period, a target). */
    comparison?: readonly number[];
    /** Round swatches, for parts of a whole or a custom visual of points. */
    dots?: boolean;
}
/**
 * Names for the series of a chart: a colored swatch beside neutral text,
 * wrapping as a row above the visual it names, at the start of the line.
 * `ColumnSeries`, `LineChart`, and `Pie` draw their own, so never add one
 * to them; use it above a custom visual whose series take
 * `dataviz.categorical` in order, or above charts that set `legend={false}`
 * to share one.
 *
 * @kitNote Only above a custom visual; `ColumnSeries`, `LineChart`, and `Pie` draw their own.
 */
export declare function Legend(props: LegendProps): JSX.Element;
export interface ReferenceLine {
    /** Where across the value axis the line sits, e.g. a target or a limit. */
    value: number;
    /** Short name printed at the line's right end, in a gutter the marks leave for it. */
    label: string;
}
export interface ColumnSeriesEntry {
    name: string;
    /** One value per label. */
    values: readonly number[];
}
export interface ColumnSeriesProps {
    /** The categories along the bottom, e.g. months or teams. Past about six, labels thin out; `""` never prints. */
    labels: readonly string[];
    /** Two or three series over `labels`, grouped side by side per label, or stacked; more share the gray tail. */
    series: readonly ColumnSeriesEntry[];
    /**
     * One column per label, the series stacked in order, with the total in
     * the detail. A stack is built from the parts at or above zero: a negative
     * part has no height in it (it still prints in the detail). Grouped
     * columns draw a negative value below the baseline in the negative red.
     */
    stacked?: boolean;
    /**
     * Top of the value axis; defaults to the next round number above the data
     * (or the tallest stack). Data above it still raises the axis, so a spike
     * is never flattened into a plateau.
     */
    ceiling?: number;
    /** Unit after each tick and detail figure, e.g. "%". Ignored when `format` is set. */
    unit?: string;
    /** How a tick and a detail figure read, e.g. `(v) => "$" + v.toLocaleString("en-US")`. */
    format?: (value: number) => string;
    /** A dashed marker across the plot, e.g. a target or a budget. */
    reference?: ReferenceLine;
    /**
     * Whether the chart prints its own legend above the columns (the default).
     * Set `false` only when one `Legend` placed by the author names the series
     * for this and a neighboring chart; never add a `Legend` to a chart that
     * still draws its own.
     */
    legend?: boolean;
}
/**
 * Several series as vertical columns per label, grouped or stacked, with a
 * legend of swatches and a detail box for the label under the pointer. For
 * one series use `Columns`; for parts of a whole across rows, `StackedBars`.
 * The legend is built in, above the plot: do not add a `Legend` to it.
 *
 * @kitNote Draws its own legend; add no `Legend` to it (`legend={false}` turns it off).
 *
 * @example
 * ```tsx
 * <ColumnSeries
 *   labels={["Q1", "Q2", "Q3", "Q4"]}
 *   series={[
 *     { name: "New", values: [42, 51, 47, 63] },
 *     { name: "Returning", values: [88, 92, 97, 104] },
 *   ]}
 *   stacked
 * />
 * ```
 */
export declare function ColumnSeries(props: ColumnSeriesProps): JSX.Element | null;


---

# Helper file: sdk/charts.d.ts

import { type JSX } from "react";
/**
 * Charts for the common shapes: neutral text, brand-colored data marks. Marks
 * take `useGrokTheme().dataviz`; every label, value, and tick stays on the
 * neutral `text` tokens. A single series is `categorical[0]`, the mark that
 * matters at full strength and the rest in `singleSeriesRest`; parts of a
 * whole take the categorical hues in order, named by a legend of colored
 * swatches beside neutral text, above the plot. Every chart sits in a card
 * (the page's paper, a 1 px rule, a 16 px radius, 20 px of padding), or
 * takes a grid cell as its card. No chart has a title or an axis title: the
 * `Section` heading names it. For shapes these don't cover, draw SVG with the
 * same `dataviz` tokens.
 */
export interface Bar {
    label: string;
    value: number;
    /** The value as it should read, e.g. "58" or "$1.2M". */
    display: string;
    /** Quiet note after the value, e.g. a share. */
    meta?: string;
}
export interface BarsProps {
    /** Comparable values, largest first; any count from two up reads well. */
    bars: readonly Bar[];
    /**
     * Index of the one bar at full strength; the rest take the series' light
     * tint. Defaults to the largest; `"none"` gives every bar full strength.
     */
    emphasis?: number | "none";
}
/**
 * Horizontal bars, one 6 px track per row. The label column fits its longest
 * label up to two fifths of the block, then truncates. A negative value
 * draws its size in the `negative` red; its `display` carries the sign. On a
 * narrow block, or when a value and its note would take more than two fifths
 * of the block on one line, the note takes its own row under the bar, at
 * most two lines; a value wider than its column is cut with an ellipsis; the
 * track never goes under 48 px (32 px on a narrow block). A reading that is not a finite number has no say in the
 * scale and shows an empty track with a dash. Nothing renders for an empty
 * series.
 */
export declare function Bars(props: BarsProps): JSX.Element | null;
export interface StackedBar {
    label: string;
    /** One value per entry in `series`, none below zero; extra values are dropped, a negative counts as zero. */
    values: readonly number[];
    /** The total as it should read past the bar, e.g. "62%"; defaults to the sum in figures. */
    display?: string;
}
export interface StackedBarsProps {
    /**
     * Names of the parts, in the order of each bar's `values`. Past three, the
     * rest share gray; a nameless part draws but has no legend entry.
     */
    series: readonly string[];
    bars: readonly StackedBar[];
}
/**
 * Horizontal bars split into the same parts, with a legend. The longest bar
 * sets the scale; each total sits just past its bar's end. The segments
 * stand 2 px apart, each a rounded rectangle (corners of 2 px, less on a
 * sliver) with the first one flat against the axis, and none draws under
 * 4 px; a bar too short to hold every part at that floor is one stub in its
 * largest part's hue, its own length and at least 4 px, so a short bar
 * never draws longer than its share. A dense bar (past eight parts) too
 * short for the gaps drops them first and draws its parts touching
 * ({@link stackGapPx}). Only the parts the legend names draw, each at least zero; a part
 * that is not a finite number counts as zero, and a row with none readable
 * prints a dash. The track never goes under 48 px. On a narrow block each
 * label and its total share one row over a stack that takes the block's
 * whole width. Nothing renders for an empty series.
 */
export declare function StackedBars(props: StackedBarsProps): JSX.Element | null;
export interface ColumnPoint {
    label: string;
    value: number;
    /** The value as it should read above the column; defaults to the value in figures. */
    display?: string;
}
export interface ColumnsProps {
    /** Points of a short series, e.g. days of a week; any count. */
    points: readonly ColumnPoint[];
    /**
     * Index of the one column at full strength; the rest take the series' light
     * tint. Defaults to the largest; `"none"` gives every column full strength.
     */
    emphasis?: number | "none";
}
/**
 * Vertical bars in a 132 px grid, each at most 28 px wide, rising from a
 * zero baseline; a negative value hangs below it in the `negative` red.
 * A series denser than the block can draw at 2 px a column is binned to
 * runs of neighbors, each reading as its first label and largest reading.
 * When the block is too narrow for every value or label to print, they thin
 * to the ones that fit, the emphasized column's always among them, a value
 * that would print across a taller neighbour does not print, a label wider
 * than its room is cut with an ellipsis, and a dense series gives up gap
 * before column width. A reading that is not a
 * finite number has no say in the scale and shows no bar and a dash. Nothing
 * renders for an empty series.
 */
export declare function Columns(props: ColumnsProps): JSX.Element | null;
export interface LinePoint {
    label: string;
    value: number;
}
/** Another line over the same points, in the next series color. */
export interface LineSeries {
    /** Its legend name. */
    label: string;
    /** One value per point. */
    values: readonly number[];
}
/** A short note pinned to one place on a line, offset from it with a leader. */
export interface LineAnnotation {
    /**
     * Where it sits: the index of a point (a fraction sits between two), or
     * `"zero"` for the first place the line crosses zero.
     */
    at: number | "zero";
    /** What it says, a few words: "Break even at 38 nights". */
    label: string;
    /** The line it marks: 0 is `points`, 1 the first of `lines`. Defaults to 0. */
    line?: number;
    /** A y value to pin it to instead of the line's value there. */
    value?: number;
}
export interface LineChartProps {
    points: readonly LinePoint[];
    /** Top of the y axis. Ticks at the floor, 0 when the floor is below it, half, and the ceiling. */
    ceiling: number;
    /**
     * Bottom of the y axis. Defaults to 0, or to a round number under the
     * lowest value when a line dips below zero, so a loss still plots. Never
     * hides a reading: a floor above the data drops to the lowest value.
     */
    floor?: number;
    /**
     * Unit after each tick, e.g. "ms". A long one prints once under the axis
     * instead. Ignored when `format` is set.
     */
    unit?: string;
    /** How a tick reads, e.g. `(v) => "$" + v.toLocaleString("en-US")`. */
    format?: (value: number) => string;
    /** More lines over the same points, in the series colors after the first. */
    lines?: readonly LineSeries[];
    /** A dashed gray comparison line, one value per point. */
    secondary?: {
        label: string;
        values: readonly number[];
    };
    /**
     * Names for the main line and the comparison, printed under the chart
     * beside their swatches. With `lines`, the legend prints whenever either
     * is set; a missing first name leaves the main line unnamed.
     */
    labels?: readonly [string, string?];
    /** Notes pinned to places on the lines, kept clear of the line and of each other. */
    annotations?: readonly LineAnnotation[];
    /**
     * Whether the chart prints its own legend above the lines (the default).
     * Set `false` only when one `Legend` placed by the author names the series
     * for this and a neighboring chart; never add a `Legend` to a chart that
     * still draws its own.
     */
    legend?: boolean;
}
/**
 * One line in the series color over a soft area of the same hue, with
 * optional further lines in the next series colors and a dashed gray
 * comparison. It draws in CSS pixels at the width of its box, never through a
 * scaled `viewBox`, so ticks and notes stay at label size on a wide page and
 * a phone alike. The y gutter widens to fit its longest tick label, and the
 * last x label ends at the chart's edge. It prints at most about six x-axis
 * labels, the first and last always; a point whose `label` is `""` never
 * prints one. A reading that is not a finite number is a gap in its line and
 * has no say in the axis; so has a `floor` or `ceiling` that is not one. A
 * long `unit` prints once under the axis instead of on every tick when the
 * gutter would otherwise take more than about a third of the chart. Nothing
 * renders for an empty series. The legend (from `labels` and `lines`) is
 * built in, above the plot: do not add a `Legend` to it.
 *
 * @kitNote Draws its own legend from `labels` and `lines`; add no `Legend` to it (`legend={false}` turns it off).
 */
export declare function LineChart(props: LineChartProps): JSX.Element | null;
export interface PiePart {
    label: string;
    /** Its size, at least zero; a negative counts as zero. */
    value: number;
    /**
     * The value as it should read beside the label, e.g. "17%" or "540 orders";
     * defaults to the value in figures. When it is itself a percentage the
     * legend prints no share of its own after it.
     */
    display?: string;
}
export interface PieProps {
    /**
     * Parts, largest first. Past three, the rest share gray. Past eight parts,
     * those under 2% of the whole fold into one "Other (n)" part on their own.
     */
    parts: readonly PiePart[];
    /**
     * Print a total in the hole: `true` for the plain sum, a number to print
     * in figures, or the figure as it should read ("$1.2M"). A `label` under
     * it names it ("orders").
     */
    total?: boolean | number | string;
    /** A word under the total in the hole, e.g. "tickets". */
    label?: string;
}
/**
 * A donut of parts in the categorical hues, with each part's count and share
 * beside it (no share when the display already is one). A part whose value
 * is not a finite number is dropped. Pointing at a part or its legend row
 * lifts that part and quiets the rest; `total` prints the sum in the hole.
 * A long part label keeps to one line and truncates while the value and
 * share never break or shrink, whatever wrapping the page allows. On a wide
 * block the legend sits beside a 120 px ring. On a narrow block (a laptop
 * page's two-column cell) the ring centres at 106 px and the legend moves
 * under it, one full-width row per part, so the cell has no empty half and
 * labels get the whole width; under {@link PIE_STACK_LEGEND_UNDER_PX} (a
 * phone card) the centred ring is 120 px. Past eight parts, those under 2%
 * of the whole fold into one "Other (n)" ({@link foldPieParts}). Nothing
 * renders for an empty series.
 */
export declare function Pie(props: PieProps): JSX.Element | null;
export {};


---

# Helper file: sdk/code-block.d.ts

import { type JSX } from "react";
export interface CodeBlockProps {
    /**
     * The snippet, exactly as the reader should copy it: a command, a config,
     * a query, a prompt or a brief. Its spaces and line breaks are kept, and a
     * line longer than the block wraps.
     */
    children: string;
    /** The tallest the block grows, in px; a longer snippet scrolls inside it. Grows to fit by default. */
    maxHeight?: number;
}
/**
 * A snippet the reader may take away, in the mono face inside a bordered
 * box, with a Copy button in its top corner that shows on hover or keyboard
 * focus and puts the snippet's text on the clipboard. For code, a command,
 * a config, or a prompt to paste elsewhere; a word of code inside a sentence
 * goes between backticks in the `Text`. One with nothing in it draws nothing.
 *
 * @example
 * ```tsx
 * <CodeBlock>{`pnpm install\npnpm dev`}</CodeBlock>
 * ```
 */
export declare function CodeBlock(props: CodeBlockProps): JSX.Element | null;


---

# Helper file: sdk/components.d.ts

import { type JSX, type ReactNode } from "react";
import { type GrokRenderLimits } from "./render-limits.js";
import { type PageWidth } from "./width.js";
/**
 * The one output style every Grok Bot page uses. A page is a title, a short
 * summary, and sections of text, callouts, lists, tables, charts, and custom
 * visuals. Neutral text, brand-colored data marks: text sits on the type
 * scale in neutral ink, color in text marks only status, and chart marks take
 * the Grok Bot data-viz palette (`useGrokTheme().dataviz`). Every chart sits
 * in its own card, which the kit draws; no other pills, tints, cards, logos,
 * or decorative buttons inside the page.
 */
/** Color for a status word. No other text in a page is colored. */
export type Tone = "success" | "warning" | "danger";
export interface PageProps {
    /** Page title, once. */
    title: string;
    /** One or two sentences under the title: the point of the page. */
    summary?: string;
    /**
     * @deprecated Renders nothing. Accepted so pages written when it drew a
     * "From …" line still compile; leave it out of new pages.
     */
    sources?: readonly string[];
    /**
     * The one width every block of the page shares. `column` (the default) is
     * the 700 px reading measure, for a report, memo, or write-up; `wide` grows
     * with the window up to 1280 px, for a dashboard, a wide table, a board, or
     * a diagram; `full` spans the page. On a phone every width is the one column.
     */
    width?: PageWidth;
    /**
     * BCP 47 tag of the language the page is written in, such as `ja`, `ko`,
     * `zh-Hans` or `zh-Hant`. Japanese, Chinese and Korean share Han code
     * points that each draws differently, and the host picks the glyph shapes
     * from this tag. Without it the host reads the text; set it when the page
     * is in one of those languages, and always when its Han text has no kana,
     * hangul or bopomofo to tell them apart.
     */
    lang?: string;
    /**
     * The person's own series colors, in order, when they asked for them (a
     * brand, a palette): CSS colors, six-digit hex preferred. Every chart on
     * the page draws series `i` in `palette[i]`, in light and dark alike, and a
     * series past the list takes the kit's hue; `useGrokTheme().dataviz` reads
     * the same, so a custom visual follows. Leave it out for the kit's palette.
     */
    palette?: readonly string[];
    /**
     * The card a texted link to the page previews as in a messenger, drawn by
     * the page host: which card, its words, and up to four of the page's own
     * photos. Every value is a literal. Renders nothing on the page.
     *
     * @kitUnlisted Only a host that texts page links teaches it, in its own prompt.
     */
    preview?: {
        /** Which card: `picks`, `compare`, `product`, `ready-to-pay`, `shipped`, `delivered`, `restaurant`, `trip`, `tickets`, `price-drop` or `watching`. */
        kind: string;
        /** Two lines at most; the page's title when unset. */
        title?: string;
        /** One deciding fact: a price, a time, a date or a condition. */
        subline?: string;
        /** Where it is sold, booked or tracked; several names stack their marks. */
        source?: string | readonly string[];
        /** Up to four of the page's photos, each the `asset:<name>` its upload returned. */
        photos?: readonly string[];
    };
    /** `Section`s, each 64 px below what precedes it; a block placed directly here keeps a block's spacing. */
    children?: ReactNode;
}
/**
 * Root of a Grok canvas: title, summary, then sections, all at the page's
 * one `width`: the 700 px reading column by default, `wide` (up to 1280 px)
 * or `full` for a page that is mostly visuals. Wrap the whole canvas in one
 * `Page`.
 *
 * @example
 * ```tsx
 * <Page title="Fourth shop: where to open" summary="Mill Hill, opening in spring.">
 *   <Section heading="Pickup orders by neighborhood">…</Section>
 * </Page>
 * ```
 *
 * @kitNote A page in Japanese, Chinese or Korean sets `lang` (`ja`, `zh-Hans`, `zh-Hant`, `ko`) so its Han characters take that language's shapes.
 */
export declare function Page({ title: fullTitle, summary: fullSummary, width, lang, palette, children, }: PageProps): JSX.Element;
export interface SectionProps {
    /** Section heading. Also names any chart inside; charts have no title of their own. */
    heading?: string;
    /**
     * The section's anchor, the target of a `TableOfContents` entry or an
     * `href="#…"`. By default the heading's words, lower case and hyphenated
     * (`"What changed"` is `what-changed`), numbered past any earlier id on
     * the page; set it only to name the anchor yourself, and it is used as
     * written.
     */
    id?: string;
    /**
     * One quiet line, e.g. the unit, the period, or a note on the heading.
     * Under the section's chart or table when it has one: inside a chart's
     * card, 16 px under the plot; 12 px under a table or any other figure. It
     * follows the first figure among the blocks, and a chart with nothing to
     * draw still shows it. In a grid cell it sits right under the cell's plot,
     * so give the cells of a row captions together or not at all if their
     * plots must line up. With no figure among the blocks it is the heading's
     * subtitle, right under it.
     */
    caption?: string;
    /** A control at the end of the heading line: a `Segmented` that switches the view, a `Button`. */
    actions?: ReactNode;
    /** The heading folds the blocks away; needs a `heading`. */
    collapsible?: boolean;
    /** Start a collapsible section open. Closed by default. */
    defaultOpen?: boolean;
    /**
     * Its blocks: paragraphs, a callout, a list, a table, a chart, a `Grid`, a
     * custom visual, or a `Section` for a sub-section under a smaller heading.
     */
    children?: ReactNode;
}
/**
 * One section of a page: a heading, its blocks, and an optional caption
 * under the first figure among them, or under the heading when there is no
 * figure, spaced by what they are: paragraphs 16 px apart, a list 24 px from
 * the prose around it, a figure 32 px, a strip of metrics 40 px, two charts
 * 16 px apart. Directly in the `Page` the heading is the section heading;
 * inside another `Section` it is the smaller sub-section heading; in a grid
 * cell it is the card's title, and the cell's blocks start under it at the
 * same gap as in every other card. `actions` end the heading line and wrap
 * under it on a narrow page; a `collapsible` section folds its blocks behind
 * a chevron, and a caption under a figure folds with them while a subtitle
 * stays with the heading and presses with it.
 */
export declare function Section(props: SectionProps): JSX.Element | null;
export interface TextProps {
    /** One paragraph of plain sentences. */
    children?: ReactNode;
}
/** A paragraph of body text. Use one `Text` per paragraph. */
export declare function Text(props: TextProps): JSX.Element;
/**
 * What a `Callout` is about. `info` is a note or a fact to keep in mind,
 * `success` what shipped or went well, `warning` what to watch, `danger`
 * what is blocked or broken. A tone tints the box in its hue, leads with its
 * icon, and inks the lead and body; without one the box stays neutral.
 */
export type CalloutTone = "info" | Tone;
export interface CalloutProps {
    /** Bold first line: the takeaway in a few words. */
    lead?: string;
    /**
     * Tints the box, adds the tone's icon, and inks the text: `info` blue,
     * `success` green, `warning` yellow, `danger` red. Leave it off for a
     * neutral takeaway.
     */
    tone?: CalloutTone;
    /** A line or two of body text. */
    children?: ReactNode;
}
/**
 * The page's one takeaway: a bold lead and a line or two in a box. Neutral by
 * default; a `tone` tints the box, leads with its icon, and inks the text.
 * Use at most one or two per page. One with nothing to say draws nothing.
 */
export declare function Callout(props: CalloutProps): JSX.Element | null;
export interface ChecklistItem {
    text: string;
    /** The recorded status: ticked and struck through when true. */
    done?: boolean;
    /** A note, e.g. a due time: right of the title, or under it on a phone. */
    meta?: string;
}
export interface ChecklistProps {
    /** The items with their recorded status: `done` is ticked. */
    items: readonly ChecklistItem[];
}
/**
 * Items with a tick box each, showing each item's recorded status: a ticked
 * item is struck through. The list is read-only on the page; a Page is a
 * document only its author updates, so a status changes when the author
 * edits the page, through the conversation or a routine. A list longer
 * than the row ceiling draws the first rows and says how many there were.
 *
 * @kitNote Shows recorded status (`done`), as of when the page was written; the viewer cannot tick an item. Say so in copy ("status as of…"), and update the page when a status changes.
 */
export declare function Checklist(props: ChecklistProps): JSX.Element;
export interface Row {
    /** Short fixed-width lead, e.g. a time or a rank. */
    lead?: string;
    title: string;
    detail?: string;
    /** Right-aligned note, e.g. an owner, a due time, a count, a value. */
    meta?: string;
    /** A status word after the title; `tone` colors it. */
    status?: {
        label: string;
        tone?: Tone;
    };
}
export interface RowsProps {
    rows: readonly Row[];
}
/**
 * The detailed list: hairline rows with a lead, a title, a status word, a
 * detail line, and a right-aligned meta. Two or three numbers belong here
 * (value as `meta`), not in a chart.
 */
export declare function Rows(props: RowsProps): JSX.Element;
/**
 * One table cell: its text, a status word with a `tone` of `"success"`,
 * `"warning"`, or `"danger"` that colors it, or any React node (a kit
 * element, a number) when a word is not enough.
 */
export type TableCell = string | {
    text: string;
    tone?: Tone;
} | ReactNode;
export interface TableProps {
    /** Header row. The first column is the label column; leave it `""` when it needs no header. */
    columns: readonly string[];
    /**
     * One array per row: label first, then values. A column of figures, dates,
     * or single words is right-aligned on one line; a column with a phrase or a
     * sentence in it reads from the left and wraps. A row longer than `columns`
     * adds columns with no header rather than losing its cells.
     */
    rows: readonly (readonly TableCell[])[];
    /** Index of the column to set in medium weight, e.g. the recommended option. */
    emphasis?: number;
    /**
     * Alignment per column index. `auto`, the default, right-aligns a column
     * of figures and left-aligns words; set `end` or `start` to override one
     * column, e.g. a status word that should sit with the figures.
     */
    align?: readonly ("auto" | "start" | "end")[];
}
/**
 * A bordered grid: one 0.5 px outline with a rule between every cell, the
 * header a step smaller than the cells in medium weight, figures
 * right-aligned in tabular numerals, words left-aligned and wrapping. One
 * whose words are wider than its page scrolls sideways, fading at the edge
 * with more beyond it; from five columns it scrolls as a unit with every
 * label on one line.
 */
export declare function Table(props: TableProps): JSX.Element;


---

# Helper file: sdk/confirm.d.ts

import { type JSX } from "react";
/**
 * How much the question weighs. It sets the confirm's look and where keyboard
 * focus lands.
 * - `neutral`: a check with no expected answer, such as a message that came
 *   from a link. Both buttons weigh the same; focus lands on Cancel.
 * - `primary`, the default: the step the reader came to take, such as running
 *   a routine, sending, publishing, or allowing a connector. The confirm is
 *   filled and takes focus.
 * - `warning`: goes ahead at a cost the reader can recover from. It stops work
 *   in progress, spends credits, or takes a while. The confirm is filled, a
 *   warning mark leads the question, and focus lands on Cancel.
 * - `destructive`: removes something or loses it for good, such as a delete or
 *   discarding unsaved edits. The confirm is red, focus lands on Cancel, and
 *   `dontAskAgain` is never offered.
 *
 * @kitFeature page-writes
 */
export type ConfirmIntent = "neutral" | "primary" | "warning" | "destructive";
/**
 * `inline`, the default, opens the question in the page's flow. `dialog` opens
 * it over the page, centered on the part of the screen the reader can see, and
 * as a sheet along the bottom on a phone.
 *
 * @kitFeature page-writes
 */
export type ConfirmPresentation = "inline" | "dialog";
/**
 * Where a confirmed write stands, when the page can see it: `working` while
 * it runs, `done` once the page's data shows it landed, `failed` when the
 * page knows it did not.
 *
 * @kitFeature page-writes
 */
export type ConfirmStatus = "working" | "done" | "failed";
/**
 * One row of what the answer will do: "To" and "ana@example.com", "Amount"
 * and "$40.00".
 *
 * @kitFeature page-writes
 */
export interface ConfirmDetail {
    label: string;
    /** Shown as written; mask anything private before it gets here. */
    value: string;
}
/**
 * A rare third button beside the confirm and Cancel, such as "Save and leave".
 * A question has two buttons; add this only when the flow cannot work without
 * a third answer. It takes the same pill as Cancel.
 *
 * @kitFeature page-writes
 */
export interface ConfirmSecondary {
    label: string;
    /** Runs like `onConfirm`: a returned promise keeps the question open until it settles. */
    onSelect: () => void | Promise<unknown>;
}
/**
 * A tick box under the question that lets the reader skip it next time.
 *
 * @kitFeature page-writes
 */
export interface ConfirmDontAskAgain {
    /**
     * True once the reader confirmed with the box ticked. A `ConfirmButton`
     * then runs `onConfirm` on the press without asking. Keep it in the page's
     * state, and give the reader a way to turn it back off.
     */
    checked: boolean;
    /** Called with `true` when the reader confirms with the box ticked. */
    onChange: (checked: boolean) => void;
    /** "Don't ask again" when absent. */
    label?: string;
}
export interface ConfirmProps {
    /** Shown while true. Open it from what asked, such as a changed choice that makes a write. */
    open: boolean;
    /** Called when it should close: Cancel, Escape, a press outside a dialog, or once the answer went through. */
    onClose: () => void;
    /** The question: "Move 3 tasks to Done?" */
    title: string;
    /** What the answer changes and whether it can be undone, in one sentence. */
    description?: string;
    /** Rows that spell out the write: the recipient, the amount, a tool's arguments. */
    details?: readonly ConfirmDetail[];
    /** `primary` by default. */
    intent?: ConfirmIntent;
    /** The words on the confirm, a verb: "Leave", "Send", "Allow". */
    confirmLabel: string;
    /** "Cancel" by default: "Keep editing" for a discard, "Not now" for a consent. */
    cancelLabel?: string;
    /** Leave it out: two buttons are the rule. Only for a flow that needs a third answer. */
    secondary?: ConfirmSecondary;
    dontAskAgain?: ConfirmDontAskAgain;
    /**
     * The answer itself. Return a promise to keep the question open, its
     * confirm busy, until it settles. A rejection keeps it open with
     * `failedText` so the reader can try again or cancel.
     */
    onConfirm: () => void | Promise<unknown>;
    /** The line when the answer fails: what went wrong and what is unchanged. */
    failedText?: string;
    /** `inline` by default. */
    presentation?: ConfirmPresentation;
}
/** A `Confirm`'s props, without `open` and `onClose` and with `title` and `confirmLabel` optional, plus the button's own. */
export interface ConfirmButtonProps {
    /**
     * The action as a verb and its object, with the count: "Send 3 invites",
     * "Delete 40 emails". The button says it and, by default, so do the
     * question and the confirm.
     */
    label: string;
    /** The question; `label` with a question mark when absent. */
    title?: string;
    description?: string;
    details?: readonly ConfirmDetail[];
    /** `primary` by default. */
    intent?: ConfirmIntent;
    /** The words on the confirm; `label` when absent. */
    confirmLabel?: string;
    cancelLabel?: string;
    /** Leave it out: two buttons are the rule. Only for a flow that needs a third answer. */
    secondary?: ConfirmSecondary;
    dontAskAgain?: ConfirmDontAskAgain;
    onConfirm: () => void | Promise<unknown>;
    /**
     * Set only from what the page can see, such as the data the write fills,
     * never from the press alone: the app can still ask in a bar of its own,
     * and the person can decline there. Unset, the button puts itself back
     * once the answer goes through.
     */
    status?: ConfirmStatus;
    /** The line once the write is done, in the past tense: "Sent 3 invites". */
    doneText?: string;
    failedText?: string;
    /** `inline` by default. */
    presentation?: ConfirmPresentation;
}
/**
 * A question before an action, opened by the page: Move 3 tasks to Done? Send
 * the summary to the team? It shows the question, what the answer changes,
 * optional detail rows, and two buttons, the confirm beside Cancel, with an
 * optional "don't ask again" box. `intent` sets how much it weighs.
 * Escape, Cancel, or a press outside the dialog closes it. A confirm that
 * returns a promise stays busy until it settles and shows `failedText` if it
 * fails. On a phone the buttons stack full width with the confirm on top.
 *
 * @example
 * ```tsx
 * <Confirm
 *   open={moving !== null}
 *   onClose={() => setMoving(null)}
 *   title="Move 3 tasks to Done?"
 *   description="Ana and Raj get a notification for each task."
 *   confirmLabel="Move 3 tasks"
 *   onConfirm={() => moveTasks(moving)}
 * />
 * ```
 *
 * @kitFeature page-writes Listed only for an author whose page buttons can write.
 */
export declare function Confirm(props: ConfirmProps): JSX.Element | null;
/**
 * A button that asks before it acts. The press opens the question, in place
 * of the button by default or as a dialog over the page, with the same
 * answers as a `Confirm`; `label` is the button, the question, and the
 * confirm unless `title` and `confirmLabel` say otherwise. Once the reader
 * ticked `dontAskAgain`, the press acts without asking, except for a
 * `destructive` intent, which always asks. `status` then shows the write in
 * the button's place: the button busy, a line once it landed, or what failed
 * with Try again, which repeats the write the reader confirmed without asking
 * again.
 *
 * @example
 * ```tsx
 * <ConfirmButton
 *   label="Send 3 invites"
 *   description="Ana, Raj, and Mei get an email with a link to this Page."
 *   details={[{ label: "To", value: "ana@example.com, raj@example.com, mei@example.com" }]}
 *   onConfirm={sendInvites}
 * />
 * ```
 *
 * @kitFeature page-writes Listed only for an author whose page buttons can write.
 */
export declare function ConfirmButton({ label, title, confirmLabel, status, doneText, description, details, intent, cancelLabel, secondary, dontAskAgain, onConfirm, failedText, presentation, }: ConfirmButtonProps): JSX.Element | null;


---

# Helper file: sdk/consumer-page.d.ts

import { type JSX, type ReactNode } from "react";
export interface PageMetaProps {
    /** What the page holds and when, in a few words: `"4 picks · Oct 26"`. */
    children: string;
}
/**
 * The line under a consumer page's title that says what it holds and when,
 * such as "4 picks · Oct 26", in the quiet ink. It takes the place of the
 * summary paragraph, so the page under it opens on its first item.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function PageMeta(props: PageMetaProps): JSX.Element;
export interface FootnoteProps {
    /** Who found this and when, and what may change: `"Found by Grok Bot for Emerson on Oct 26. Prices can change."`. */
    children: string;
}
/**
 * The closing line of a consumer page: a centred line in the quietest ink
 * that says who found what is on it and when, and what may have changed since.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function Footnote(props: FootnoteProps): JSX.Element;


---

# Helper file: sdk/controls.d.ts

import { type CSSProperties, type FocusEvent, type JSX } from "react";
import { type GrokTheme } from "./hooks.js";
export interface InputProps {
    /** Quiet label over the field. */
    label?: string;
    /** The text in the field; keep it in `useState`. */
    value: string;
    onChange: (value: string) => void;
    placeholder?: string;
    /** `number` brings up the figure keyboard on a phone; the value stays text. */
    type?: "text" | "number";
}
/** A one-line text field, its label above. It fills its block; a `Grid` puts two or three on a row. */
export declare function Input({ label, value, onChange, placeholder, type, }: InputProps): JSX.Element;
/**
 * `primary` is the filled button: ink fill, paper label, for the one action
 * the reader is meant to press. `quiet` is the neutral tint, for the rest.
 */
export type ButtonVariant = "primary" | "quiet";
export interface ButtonProps {
    /** A short action verb, one to three words: "Refresh", "Recalculate", "Reset". Never a source, slot or routine id. */
    label: string;
    onClick: () => void;
    /**
     * `primary` fills the button in ink with a paper label, for the one action
     * a row leads with (Apply, Recalculate); `quiet`, the default, is the
     * neutral tint, for the rest (Reset). At most one `primary` per row.
     */
    variant?: ButtonVariant;
    /** Dimmed and inert: no press, no hover, no focus. */
    disabled?: boolean;
    /**
     * A glyph before the label: `refresh`, the arrow, on a button whose press
     * calls `refreshSources`.
     *
     * @kitUnlisted Taught with live sources, the one place a button refreshes.
     */
    icon?: "refresh";
    /**
     * Where the button reports a refresh that failed. `tooltip`, the default,
     * says so in the button's tooltip, which shows as the failure lands.
     * `dialog` opens one over the page, to stop the reader.
     *
     * @kitUnlisted Taught with live sources, the one place a button refreshes.
     */
    failure?: "tooltip" | "dialog";
}
/**
 * A pressable as wide as its label. On a heading line, pass it as the
 * `Section`'s `actions`. One with no words draws nothing.
 *
 * A press whose `onClick` runs a routine holds the button down, busy and
 * refusing presses, until a slot that press named updates or the hold times
 * out, so a second press cannot start a second run.
 *
 * A press whose `onClick` calls `refreshSources` shows the read on the
 * button. A ring leads the label and the button takes no press while the
 * read runs, and a press made too soon after the last is held and sent
 * when the shell will take it. A tick shows for a moment once the read
 * lands. When it fails the button says `Try again`, and `failure` picks
 * whether its tooltip or a dialog says so. When the reader is not allowed
 * the read, the button locks.
 *
 * The tooltip of a button that refreshes says how current its reads are,
 * under the reason when they failed or are not allowed. It shows under the
 * pointer, on keyboard focus, and when a finger rests on the button. Until
 * its first press a button knows its reads only when it has the refresh
 * `icon` and the page declares one source.
 *
 * @kitNote `variant="primary"` fills the one action a row leads with; the rest stay on the quiet default.
 */
export declare function Button({ label, onClick, variant, disabled, icon, failure, }: ButtonProps): JSX.Element | null;
/** An option whose shown label differs from the value kept in state. */
export interface SelectOption<T extends string = string> {
    value: T;
    label: string;
}
/**
 * `T` is the option value type, inferred from `options`, `value`, and
 * `onChange` together, so a pick kept in a `useState<"a" | "b">` and a
 * handler typed on that union type-check without a cast.
 */
export interface SelectProps<T extends string = string> {
    /** Quiet label over the pick, as on an `Input`. */
    label?: string;
    /** The choices, as short labels or `{ value, label }` pairs when the label shown differs from the value kept in state. */
    options: readonly (T | SelectOption<T>)[];
    /** The chosen value; keep it in `useState`. */
    value: T;
    onChange: (value: T) => void;
    /** What the pick reads before a choice, or when `value` matches no option. */
    placeholder?: string;
    /** A faded pick that cannot be opened. */
    disabled?: boolean;
}
/**
 * A pick from a list, for a filter row: a 28 px tinted pill with the
 * choice and a chevron, opening the platform's own menu. It is as wide as
 * its longest option. Six or more choices, or choices that would not fit a
 * `Segmented`, are a `Select`.
 *
 * @example
 * ```tsx
 * const [region, setRegion] = useState("All");
 * <Select options={["All", "EMEA", "APAC"]} value={region} onChange={setRegion} />
 * ```
 */
export declare function Select<T extends string = string>({ label, options, value, onChange, placeholder, disabled, }: SelectProps<T>): JSX.Element;
export interface ToggleProps {
    /** The words after the switch, e.g. "Show inactive". */
    label?: string;
    /** On or off; keep it in `useState`. */
    value: boolean;
    onChange: (value: boolean) => void;
    /** A faded switch that cannot be flipped. */
    disabled?: boolean;
}
/**
 * An on/off switch with its label after it, for a filter row or a what-if
 * card: a 28 × 16 px track that fills with ink when on and carries a paper
 * knob. A view with two named states is a `Segmented`; a yes/no is a
 * `Toggle`.
 *
 * @example
 * ```tsx
 * const [inactive, setInactive] = useState(false);
 * <Toggle label="Show inactive" value={inactive} onChange={setInactive} />
 * ```
 */
export declare function Toggle({ label, value, onChange, disabled }: ToggleProps): JSX.Element;
export interface CheckboxProps {
    /** The words after the box, e.g. "Include refunds". */
    label?: string;
    /** The recorded status: ticked or not. */
    value: boolean;
    /** A faded box: a status that does not apply as recorded. */
    disabled?: boolean;
}
/**
 * A tick box with its label after it, showing a recorded status: an 18 px
 * box, inked with a check when ticked, outlined when not. It is read-only on
 * the page: a Page is a document only its author updates, so the status
 * changes when the author edits the page, through the conversation or a
 * routine, never from a click. A list of items with a status each is a
 * `Checklist`; a setting the reader may flip to change the view is a
 * `Toggle`.
 *
 * @example
 * ```tsx
 * <Checkbox label="Refunds included" value />
 * ```
 *
 * @kitNote Shows recorded status; the viewer cannot tick it. Phrase copy as status ("as of…"), and edit the page when it changes.
 */
export declare function Checkbox({ label, value, disabled }: CheckboxProps): JSX.Element;
export interface StepperProps {
    /** The step in view, counting from 1. */
    step: number;
    /** How many steps there are. */
    count: number;
    /** Called with the step to show next: one back or one on. */
    onChange: (step: number) => void;
    /** What each step is called in the count, `Step` by default: "Step 3 of 12". */
    noun?: string;
}
/**
 * Moves through a sequence one step at a time: the count ("Step 3 of 12")
 * at the start of the row, and the back and next chevrons side by side at
 * its end, the back one inert on the first step and the next one on the
 * last. The inert end keeps focus, so a keyboard stays in the row. Holds no
 * state: keep the step in `useState`.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function Stepper({ step, count, onChange, noun, }: StepperProps): JSX.Element | null;
export {};


---

# Helper file: sdk/dag.d.ts

/**
 * Layout math for a flow, dependency, or org diagram: positions for the
 * nodes, anchor points for the edges, a bounding box per rank. Drawing is
 * the page's: boxes and lines in inline SVG colored from `useGrokTheme()`
 * (`fill.secondary` or a hairline for a node, `border.strong` for an edge,
 * `dataviz` only for a highlighted path). Cycles are tolerated; a back edge
 * is flagged so it can be drawn dashed.
 *
 * The types are declared here because the kit's declarations are staged on
 * their own and may only reference siblings.
 */
export interface DAGLayoutOptions {
    /** Nodes to lay out. Only `id` is required. */
    nodes: Array<{
        id: string;
    }>;
    /** Directed edges. */
    edges: Array<{
        from: string;
        to: string;
    }>;
    /** Flow direction. Default `"vertical"` (top to bottom). */
    direction?: "vertical" | "horizontal";
    /** Node box width in px. Default 160. */
    nodeWidth?: number;
    /** Node box height in px. Default 40. */
    nodeHeight?: number;
    /** Gap between ranks (layers) in px. Default 64. */
    rankGap?: number;
    /** Gap between sibling nodes in the same rank in px. Default 48. */
    nodeGap?: number;
    /** Padding around the bounding box in px. Default 24. */
    padding?: number;
}
export interface DAGLayoutNode {
    id: string;
    /** Left edge of the node box. */
    x: number;
    /** Top edge of the node box. */
    y: number;
    /** Layer index (0 = root). */
    rank: number;
    /** Position within the rank (0-indexed). */
    order: number;
}
export interface DAGLayoutEdge {
    from: string;
    to: string;
    /** Suggested source anchor point (center of the outgoing side). */
    sourceX: number;
    sourceY: number;
    /** Suggested target anchor point (center of the incoming side). */
    targetX: number;
    targetY: number;
    /** True when this edge was identified as a back edge (part of a cycle). */
    isBackEdge: boolean;
}
export interface DAGLayoutRank {
    /** Rank index (0 = root). */
    rank: number;
    /** Left edge of the rank bounding box. */
    x: number;
    /** Top edge of the rank bounding box. */
    y: number;
    /** Width of the rank bounding box. */
    width: number;
    /** Height of the rank bounding box. */
    height: number;
    /** Node ids in this rank, in order. */
    nodeIds: string[];
}
export interface DAGLayoutResult {
    nodes: DAGLayoutNode[];
    edges: DAGLayoutEdge[];
    /** Bounding box per rank, for drawing layer bands. */
    ranks: DAGLayoutRank[];
    /** The direction used for this layout. */
    direction: "vertical" | "horizontal";
    /** Total width of the bounding box. */
    width: number;
    /** Total height of the bounding box. */
    height: number;
}
/**
 * Compute a hierarchical layout for a directed graph. Returns node
 * positions, edge anchor points, rank bounding boxes, and back-edge flags;
 * the page draws them.
 *
 * @example
 * ```tsx
 * const layout = computeDAGLayout({
 *   nodes: [{ id: "a" }, { id: "b" }, { id: "c" }],
 *   edges: [{ from: "a", to: "b" }, { from: "b", to: "c" }],
 * });
 * <svg width="100%" viewBox={`0 0 ${layout.width} ${layout.height}`}>
 *   {layout.edges.map((e) => <line key={e.from + e.to} x1={e.sourceX} y1={e.sourceY} x2={e.targetX} y2={e.targetY} stroke={theme.border.strong} strokeDasharray={e.isBackEdge ? "4 3" : undefined} />)}
 *   {layout.nodes.map((n) => <rect key={n.id} x={n.x} y={n.y} width={160} height={40} rx={8} fill={theme.fill.secondary} />)}
 * </svg>
 * ```
 */
export declare function computeDAGLayout(options: DAGLayoutOptions): DAGLayoutResult;


---

# Helper file: sdk/diagram-model.d.ts

/**
 * The model behind a `Diagram`: the node and edge props, the design's
 * measurements for node chrome and lines, and the measurement of a node
 * from its text. Pure, no React.
 */
/** The shape of a node. */
export type DiagramNodeKind = "box" | "decision" | "terminal" | "person";
export interface DiagramNode {
    /** Unique id, the one edges name in `from` and `to`. */
    id: string;
    /** The node's name; a person's name on a `person`. Wraps onto more lines when it runs past the node's widest. */
    label: string;
    /** A line under the label: a role on a `person`, a note on a `box`. A `box` with one draws as a card with an accent bar. Wraps like the label. */
    detail?: string;
    /** `box` (default): a card or a step. `decision`: a diamond. `terminal`: a pill for a start or end. `person`: an initials tile beside the name and role. */
    kind?: DiagramNodeKind;
    /** Initials in a `person`'s tile. Derived from the label when absent. */
    avatar?: string;
    /** Accent hue of a `box` card, as a series index into `dataviz.categorical` (0 blue, 1 yellow, 2 cyan); past three, and when absent, the gray `other`. */
    series?: number;
}
export interface DiagramEdge {
    /** Id of the node the line leaves. */
    from: string;
    /** Id of the node the line points to. */
    to: string;
    /** A short label beside the line: "Yes", "reports to", "owns". */
    label?: string;
    /** A second, fainter line under the label. */
    detail?: string;
    /** Draw the line dashed: a soft, optional, or planned relationship. */
    dashed?: boolean;
}
export interface DiagramProps {
    /** The nodes. Duplicate ids keep the first; an empty list draws nothing. */
    nodes: DiagramNode[];
    /** Directed edges between the nodes. One naming an unknown id, or a node itself, is skipped; two in opposite directions merge into one line with a head at each end, unless an end is a `decision`, where the way back draws as a loop; a cycle is tolerated. */
    edges: DiagramEdge[];
    /** Which way the ranks run. Default `"vertical"`, top to bottom; `"horizontal"` runs them left to right. */
    direction?: "horizontal" | "vertical";
}


---

# Helper file: sdk/diagram.d.ts

import { type JSX } from "react";
import { type DiagramGeometry } from "./diagram-layout.js";
import { type DiagramProps } from "./diagram-model.js";
/**
 * A diagram of nodes and the lines between them: a relationship or
 * dependency diagram, a flowchart with a decision and a loop, an org chart
 * or tree. The ranks, the order within a rank, and the back edges come from
 * `computeDAGLayout`; this block measures each node, spaces the ranks to
 * the nodes' real sizes, and draws the cards, lines, arrowheads, and labels
 * the Grok Bot PD System draws, in a chart card.
 *
 * A node is a bordered card on the page's paper. A `box` with a `detail`
 * (or a `series`) carries a colored accent bar and two lines of text, left
 * aligned; a `box` with a label alone is a step, its label centered. A
 * `terminal` is a pill, a `decision` a diamond, a `person` an initials tile
 * beside a name and a role. Lines are the tertiary ink at 1.5 px with open
 * chevron heads and an 8 px clearance from each face; a tree of plain,
 * unlabeled edges draws as an org chart's bus connectors instead, with no
 * heads. A back edge (one that closes a cycle) leaves the side of its node
 * and turns into the face of its target, the way a "No" loop does. Edge
 * labels sit 8 px off the line in the small label type.
 *
 * On a block narrower than the drawing, a horizontal diagram turns vertical
 * when that drawing is the narrower one, and a vertical drawing with a rank
 * wider than the block stacks its nodes in one column, the lines between
 * nodes that are not neighbours in it running in lanes beside it, when the
 * column fits or scrolls far less; past that, the diagram keeps its natural
 * size and scrolls sideways, as a wide table does, opening on its nodes,
 * fading at the edge with more beyond it and keeping a lane for the
 * scrollbar. It is never scaled down.
 */
export type { DiagramEdge, DiagramNode, DiagramNodeKind, DiagramProps } from "./diagram-model.js";
export declare function Diagram(props: DiagramProps): JSX.Element | null;


---

# Helper file: sdk/diagrams-simple.d.ts

import type { JSX } from "react";
export interface MatrixAxes {
    /** The horizontal axis's two ends, low then high, e.g. `["Low effort", "High effort"]`; the high end gets an arrow. */
    x: readonly [string, string];
    /** The vertical axis's two ends, low (bottom) then high (top), e.g. `["Low impact", "High impact"]`; set along the left edge, with an arrow on the high end. Omit to name only the horizontal axis. */
    y?: readonly [string, string];
}
export interface MatrixPoint {
    /** The item's name, printed beside its dot. */
    label: string;
    /** Position along the horizontal axis, 0 (left) to 1 (right). */
    x: number;
    /** Position along the vertical axis, 0 (bottom) to 1 (top). */
    y: number;
}
export interface Matrix2x2Props {
    /** The two axes' end labels. */
    axes: MatrixAxes;
    /** The four quadrants' names, top-left, top-right, bottom-left, bottom-right, e.g. `["Quick wins", "Big bets", "Fill-ins", "Money pits"]`. */
    quadrants?: readonly [string, string, string, string];
    /** The items to plot, each with a label and its 0–1 position on both axes. */
    points: readonly MatrixPoint[];
}
/**
 * A 2×2 matrix: a plot split into four quadrants by dashed dividers, with
 * the quadrants named in their outer corners, the axes named along the
 * plot's edges, and each item a dot with its label. Items are placed by two
 * 0–1 coordinates; out-of-range values are kept to the edge. Every dot is
 * the single-series blue. Draws its own chart card.
 *
 * @example
 * ```tsx
 * <Matrix2x2
 *   axes={{ x: ["Low effort", "High effort"], y: ["Low impact", "High impact"] }}
 *   quadrants={["Quick wins", "Big bets", "Fill-ins", "Money pits"]}
 *   points={[
 *     { label: "Address autofill", x: 0.15, y: 0.82 },
 *     { label: "Rebuild the cart", x: 0.77, y: 0.85 },
 *   ]}
 * />
 * ```
 */
export declare function Matrix2x2(props: Matrix2x2Props): JSX.Element;
export interface VennSet {
    /** The set's name, beside its circle. */
    label: string;
    /** The set's size, under its name, as it should read ("41,200") or as a number the kit formats. */
    count?: number | string;
    /** A few members of the set, one per line under the name. */
    items?: readonly string[];
}
export interface VennProps {
    /** Two or three sets, in palette order (blue, yellow, cyan); a fourth and beyond are not drawn. */
    sets: readonly VennSet[];
    /** What the sets share, printed in the middle where every circle overlaps, e.g. the count of members in all of them. */
    overlap?: number | string;
}
/**
 * A Venn diagram of two or three sets: overlapping circles, each filled with
 * its series hue at the area tint and outlined by it, with each set named
 * beside its circle and, in the middle, what every set shares. Sets take the
 * palette in order. With one set it draws that circle alone; with none it
 * draws nothing. Draws its own chart card.
 *
 * @example
 * ```tsx
 * <Venn
 *   sets={[
 *     { label: "Opened email", count: 41200 },
 *     { label: "Visited site", count: 23900 },
 *     { label: "Bought", count: 3800 },
 *   ]}
 *   overlap={1240}
 * />
 * ```
 */
export declare function Venn(props: VennProps): JSX.Element | null;


---

# Helper file: sdk/divider.d.ts

import type { JSX } from "react";
/** The rule has no settings; the props type exists so the kit lists it as a block. */
export interface DividerProps {
}
/**
 * A hairline rule across the column that closes one part of the page before
 * the next begins, e.g. under the opening part's last figure, ahead of the
 * next section. Sparingly: headings already separate sections.
 */
export declare function Divider(props: DividerProps): JSX.Element;


---

# Helper file: sdk/equation.d.ts

import { type JSX, type ReactNode } from "react";
export interface EquationProps {
    /**
     * The equation's number at the end of its line, `"(1)"`, only when the
     * text refers back to it by that number; most equations have none, and
     * none takes a word or a name.
     */
    label?: string;
    /**
     * The terms in reading order: strings for operands and operators (`"lift
     * ="`, `"≈ 16.2%"`, Unicode for symbols and simple scripts), and `Frac`,
     * `Pow`, `Sqrt`, `Sum`, or `Paren` for a layout a string cannot hold.
     */
    children?: ReactNode;
}
/**
 * One equation on its own centered line, its terms 10 px apart in body text,
 * with 16 px above and below. On a narrow column the terms wrap onto
 * centered lines. One with no terms draws nothing.
 *
 * @kitNote Display math only; a formula inside a sentence stays Unicode in `Text`. `label` is an equation number such as `"(1)"`, only when the text cites it; never a name. `Paren` around a fraction, root, or sum; plain `(` `)` in a string otherwise.
 * @example
 * ```tsx
 * <Equation label="(1)">
 *   lift = <Frac num="p₁ − p₀" den="p₀" /> ≈ 16.2%
 * </Equation>
 * ```
 */
export declare function Equation(props: EquationProps): JSX.Element | null;
export interface FracProps {
    /** Above the bar. */
    num: ReactNode;
    /** Below the bar. */
    den: ReactNode;
}
/** A fraction: numerator over a 1 px bar over denominator, centered on the bar, all at the surrounding size. */
export declare function Frac({ num, den }: FracProps): JSX.Element;
export interface PowProps {
    /** The term that carries the exponent. */
    base: ReactNode;
    /** The exponent, raised at 75% size. */
    exp: ReactNode;
}
/**
 * A base with its exponent raised beside it at 75% size: `(1 + r)` to the
 * `n`. Beside a one-line base the exponent sits in the top of the line; beside
 * a tall base (a fraction, a root, a sum, a `Paren` around one) its baseline
 * sits on the base's top edge, and the term's box grows by the lift above and
 * below, so the base stays centered on its line and the raised run never
 * leaves the box to meet the line above or the edge of a scrolling line.
 */
export declare function Pow({ base, exp }: PowProps): JSX.Element;
export interface ParenProps {
    /** The opening delimiter; `(` unless given. `(`, `)`, `[`, `]`, and `|` stretch; another character is set at body size. */
    open?: string;
    /** The closing delimiter; `)` unless given. */
    close?: string;
    /** The enclosed terms. */
    children?: ReactNode;
}
/**
 * Delimiters around a term, as tall as the term: around a fraction, a root,
 * or a sum each delimiter is a 1 px stroke in the text's ink that spans the
 * whole height; around one line of text each is the plain glyph, so
 * `<Paren>a + b</Paren>` reads exactly as the string `(a + b)`.
 */
export declare function Paren({ open, close, children }: ParenProps): JSX.Element;
export interface SqrtProps {
    /** The term under the root. */
    children?: ReactNode;
}
/**
 * A square root: the root sign, then its term under a 1 px rule. Around one
 * line of text the sign is the glyph; around a tall term (a fraction, a sum,
 * another root) it is a 1 px stroke as tall as the term that rises to meet
 * the rule.
 */
export declare function Sqrt({ children }: SqrtProps): JSX.Element;
export interface SumProps {
    /** The lower limit, under the sign at 75% size: `"t = 1"`. */
    from?: ReactNode;
    /** The upper limit, over the sign at 75% size: `"n"`. */
    to?: ReactNode;
    /** The sign itself; `∑` unless the sum is a product (`∏`) or an integral (`∫`). */
    sign?: string;
}
/** A sum sign with its limits stacked over and under it at 75% size; the summand follows as the next term. */
export declare function Sum({ from, to, sign }: SumProps): JSX.Element;


---

# Helper file: sdk/floating.d.ts

import { type JSX, type ReactNode } from "react";
export type FloatingEdge = "top" | "bottom";
export type FloatingAlign = "start" | "center" | "end";
export interface FloatingProps {
    /**
     * The edge of the screen it keeps to: `bottom`, the default, for a
     * `BackToTop` or an action; `top` for a row of filters that must stay in
     * reach while the page scrolls under it.
     */
    edge?: FloatingEdge;
    /** Where along that edge: `end`, the default, is the trailing corner; `center`; `start`. */
    align?: FloatingAlign;
    /**
     * Draws the row as a bar on the page's raised surface, for a row of
     * several controls; off, the default, for one control that is its own
     * surface, such as a `Button`.
     */
    bar?: boolean;
    /** The controls that float: a `BackToTop`, a `Button`, a `Segmented`. */
    children?: ReactNode;
}
/**
 * Controls that stay on screen while the page scrolls, pinned to one edge of
 * the part of the screen the viewer can see, where the page is read: a
 * published Page, the web viewer, the desktop app, and the phone, where the
 * page's frame is as tall as its content and the app around it scrolls. It
 * stands outside the page's flow, so put it last in the `Page`, after the
 * sections. One `Floating` per edge. Only use `bar` with a control that is
 * always shown: a `BackToTop` alone is hidden at the top of the page, which
 * would leave an empty bar.
 *
 * @kitNote Last in the `Page`. Pins to the visible screen where the page is read, including the phone, where a hand-written `position: fixed` or `sticky` does not reach the screen. `bar` only with controls that are always shown.
 */
export declare function Floating({ edge, align, bar, children, }: FloatingProps): JSX.Element;
export interface BackToTopProps {
    /** The words on the button; "Back to top" when absent. */
    label?: string;
}
/**
 * A button that returns the viewer to the top of the page, shown once they
 * have scrolled a screen or so down and hidden at the top. Put it in a
 * `Floating` at the bottom edge, where it stays within reach.
 */
export declare function BackToTop({ label }: BackToTopProps): JSX.Element | null;


---

# Helper file: sdk/gallery.d.ts

import { type JSX } from "react";
/** @kitUnlisted Only a host whose prompt lays out consumer pages teaches it. */
export interface GalleryPhoto {
    /** The photo: the `asset:<name>` the upload returned. */
    src: string;
    /** What the photo shows, in a sentence. */
    alt?: string;
}
export interface GalleryProps {
    /** The photos in order, the one to lead with first; up to eight. */
    photos: readonly GalleryPhoto[];
    /** The photos' height in px; every photo shares the crop. 360 by default. */
    height?: number;
}
/**
 * A product's or a place's photos as one swipeable hero: a photo across the
 * column at a time, snapping to each, with a dot per photo over its foot that
 * marks the one in view and jumps to another. One photo shows alone, with no
 * dots; no photos draws nothing.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function Gallery(props: GalleryProps): JSX.Element | null;


---

# Helper file: sdk/heatmap.d.ts

import { type JSX } from "react";
export interface HeatmapProps {
    /** Row labels, top to bottom, e.g. the days of the week. */
    rows: readonly string[];
    /** Column labels, left to right, e.g. the hours of the day. */
    columns: readonly string[];
    /** One array per row, one number per column: `values[r][c]`. A missing, NaN, zero or negative entry is the gray "nothing" cell. */
    values: readonly number[][];
    /** The value the strongest step stands for; by default the largest value in the data. */
    max?: number;
}
/**
 * A matrix heatmap in a chart card: row labels down the left, column labels
 * across the top, and one 27 px cell per row and column, colored on the
 * blue ramp against the largest value. A scale above the plot reads the
 * ramp from "Fewer" to "More". Cells share the block's width up to 54 px
 * each; on a block too narrow to give each one 12 px the matrix keeps that
 * width and scrolls sideways within its block, fading at the edge with more
 * beyond it. Labels never take a data color.
 *
 * @example
 * ```tsx
 * <Heatmap
 *   rows={["Mon", "Tue", "Wed"]}
 *   columns={["6a", "8a", "10a", "12p"]}
 *   values={[
 *     [3, 12, 18, 9],
 *     [4, 15, 21, 11],
 *     [0, 8, 14, 6],
 *   ]}
 * />
 * ```
 *
 * @kitNote `Heatmap` is a matrix; a row of day squares across a year is `CalendarHeatmap`.
 */
export declare function Heatmap(props: HeatmapProps): JSX.Element | null;
export interface CalendarDay {
    /** The day as `YYYY-MM-DD`; anything else is skipped. Two entries on one day add up. */
    date: string;
    /** NaN, zero or negative is the gray "nothing" square. */
    value: number;
}
export interface CalendarHeatmapProps {
    /** One entry per day with a value; days in the range without one are gray. */
    days: readonly CalendarDay[];
    /** First day drawn, `YYYY-MM-DD`; by default the earliest day in `days`. */
    from?: string;
    /** Last day drawn, `YYYY-MM-DD`; by default the latest day in `days`. */
    to?: string;
    /** The value the strongest step stands for; by default the largest value in the data. */
    max?: number;
    /** A line under the plot, e.g. "212 days with a shipped change", left of the scale. */
    note?: string;
}
/**
 * A calendar heatmap in a chart card: one 12 px square per day, a column
 * per week from Monday down to Sunday, colored on the blue ramp against the
 * largest value, gray where a day has nothing. Month labels sit over the
 * week each month starts in, "Mon", "Wed" and "Fri" down the left. Under the
 * plot, a note on the left and the scale from "Less" to "More" on the right.
 * On a block too narrow for every week the calendar wraps into strips of
 * the weeks that fit, one under another. Labels never take a data color.
 *
 * @example
 * ```tsx
 * <CalendarHeatmap
 *   days={[
 *     { date: "2024-01-02", value: 3 },
 *     { date: "2024-01-03", value: 1 },
 *   ]}
 *   from="2024-01-01"
 *   to="2024-12-31"
 *   note="212 days with a shipped change"
 * />
 * ```
 *
 * @kitNote Pass `from` and `to` to draw a whole year; without them the calendar spans the days given.
 */
export declare function CalendarHeatmap(props: CalendarHeatmapProps): JSX.Element | null;
export {};


---

# Helper file: sdk/hero.d.ts

import { type JSX, type ReactElement, type ReactNode } from "react";
export interface PageHeroProps {
    /** The photo the page opens with: a `Gallery`, or one `Image`. */
    children: ReactNode;
    /** The few words over the title, such as the store a product is sold at. */
    eyebrow?: string;
    /** The eyebrow's own small mark, such as the store's icon, as `asset:<name>`. */
    eyebrowMark?: string;
}
/**
 * The photo a product or place page opens with, and the eyebrow under it.
 * As the first block of a `Page` it stands above the page's title, so the
 * page reads photo, eyebrow, title; anywhere else it is a photo with a line
 * under it.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function PageHero(props: PageHeroProps): JSX.Element;


---

# Helper file: sdk/hooks.d.ts

import { type Context } from "react";
import { type GrokDataViz, type GrokPalette, type GrokTextStyle, type GrokWeightScale } from "./tokens.js";
export type { GrokDataViz, GrokPalette, GrokTextStyle, GrokWeightScale } from "./tokens.js";
/**
 * Grok page tokens for custom styling. Always the Grok look, whatever app
 * shows the canvas: `kind` follows the viewer's light/dark mode, and the page
 * paper (`bg.base`) follows the surface the host paints around the canvas, so
 * the page sits flush in its sheet or stage. Ink, accents, and type never
 * change.
 */
export interface GrokTheme extends GrokPalette {
    /** Viewer polarity. High-contrast modes fold into `light` / `dark`. */
    readonly kind: "light" | "dark";
    readonly font: {
        /** Sans stack: XVF when the host embeds it, else the system face. */
        readonly family: string;
        readonly mono: string;
        /** Page title, 30/36, bold. */
        readonly heading1: GrokTextStyle;
        /** Section heading, 24/30, bold. */
        readonly heading2: GrokTextStyle;
        /** Sub-section heading, 20/26, semibold. */
        readonly heading3: GrokTextStyle;
        /** Body, 16/24. */
        readonly body1: GrokTextStyle;
        /** Labels, notes, captions, table headers, 14/20. */
        readonly subtext: GrokTextStyle;
        /** Table cells, 15/22. */
        readonly table: GrokTextStyle;
        /** A headline figure, 24/30, medium. */
        readonly metric: GrokTextStyle;
        /** Data in charts, 13/18. */
        readonly body2: GrokTextStyle;
        /** Legends, ticks, meta, 12/16. */
        readonly label: GrokTextStyle;
        /** 11/16. */
        readonly caption: GrokTextStyle;
        /** Monospace 13/20. */
        readonly code: GrokTextStyle;
    };
    /** 400 / 500 / 600; the brand face's regular is 425 on a Mac, as in the chat around the page. */
    readonly weight: GrokWeightScale;
    /** Corner radii in px: 4 / 8 / 12 / 16, and `full` for a pill. */
    readonly radius: {
        readonly sm: 4;
        readonly md: 8;
        readonly lg: 12;
        readonly xl: 16;
        readonly full: 9999;
    };
    /**
     * The one step every kit control takes into its hover or pressed state:
     * `hover` is the duration, `easing` the curve. A custom visual that
     * reacts to the pointer uses the same two, so it moves with the kit's
     * blocks, and skips the transition when the viewer asks for reduced motion.
     */
    readonly motion: {
        readonly hover: string;
        readonly easing: string;
    };
    /**
     * Grok Bot brand colors for data marks (bars, lines, points, areas, slices,
     * swatches), for the viewer's polarity. Series `i` takes `categorical[i]`;
     * a single series is `categorical[0]` with its de-emphasized marks in
     * `singleSeriesRest`; comparisons and "Other" are `other`. Never color text
     * with these: labels, values, and ticks stay on `text`.
     */
    readonly dataviz: GrokDataViz;
    /**
     * Ink shades, darkest first: `text.primary`, `text.tertiary`, a fainter
     * tertiary, and the `fill.secondary` tint.
     *
     * @deprecated Color data marks from `dataviz` instead. Kept so existing
     * canvases still render; the built-in charts no longer use it.
     */
    readonly chart: readonly [string, string, string, string];
}
/**
 * Returns the Grok theme for the viewer's current light/dark mode. Call it in
 * each component that needs colors; prefer the built-in components first.
 * Under a `Page` with a `palette`, `dataviz.categorical` holds the page's
 * own series colors.
 *
 * @example
 * ```tsx
 * function Note() {
 *   const theme = useGrokTheme();
 *   return <div style={{ color: theme.text.secondary }}>Heads up</div>;
 * }
 * ```
 */
export declare function useGrokTheme(): GrokTheme;


---

# Helper file: sdk/image.d.ts

import { type Context, type JSX } from "react";
export interface ImageProps {
    /**
     * `asset:<name>`: a picture uploaded beside the page (the asset tool
     * returns this exact string). A `data:image/...` URL paints too, for a
     * tiny icon. Any other URL, a web address included, is never fetched and
     * shows the `alt` text in its place.
     */
    src: string;
    /** What the picture shows, in a sentence: read aloud, and shown in the picture's place until it loads or when it is missing. */
    alt: string;
    /** A line under the picture, in the subtext style. */
    caption?: string;
    /**
     * How the picture fills a box of a set `height`: `contain` keeps all of it
     * (default), `cover` fills the box and crops. On a phone page, unset or
     * `cover` fills the box with the picture as it reads best: a product shot
     * on a plain backdrop is kept whole on that backdrop, and a photo crops.
     */
    fit?: "contain" | "cover";
    /** The picture's width: a CSS width (`320`, `"50%"`). Unset, it spans the column and never exceeds it. */
    width?: number | string;
    /** A fixed height in px; unset, the picture keeps its own proportions. */
    height?: number;
    /**
     * The picture's own proportions, as `width / height` (`1.5`, `"1200/800"`,
     * `"16 / 9"`), so its box is the right shape before it loads and the page
     * does not shift when it does. Unneeded for an uploaded asset the host has
     * measured; the measurement wins when both are present.
     */
    ratio?: number | string;
}
/**
 * A picture on the page: an uploaded asset named `asset:<name>`, with an
 * optional caption under it. It paints once the host hands the frame the
 * picture's bytes. Until then its box is already the picture's shape when
 * the host knows the picture's size, so nothing below moves when it lands,
 * and a blurred few-pixel stand-in, when the host has one, breathes in the
 * box; otherwise the `alt` text waits on a quiet tinted box, so a viewer
 * always learns what the picture shows. Bytes that fail to decode leave the
 * alt text up, marked broken, until the host hands over others. Never a web
 * address: the frame fetches nothing from the internet, so a web picture
 * must be downloaded and uploaded as an asset first.
 *
 * @kitFeature page-assets Listed only for an author whose turn can upload an asset.
 */
export declare function Image(props: ImageProps): JSX.Element;


---

# Helper file: sdk/index.d.ts

/**
 * Public API for authoring `.canvas.tsx` files via `grok/canvas`.
 *
 * A canvas built with this kit is a Grok Bot page: a title, a short summary,
 * and sections of paragraphs, callouts, lists, tables, and charts. The blocks
 * are the default vocabulary, not the ceiling: `Grid` sets blocks side by
 * side, `Segmented` switches views, `LineChart` (`lines`) and `ColumnSeries`
 * carry several series with a legend and a hover detail, `Scatter` puts two
 * measures per item in a cloud of dots, `Heatmap` and `CalendarHeatmap` color
 * a matrix or a year of days on the sequential ramp, `Diagram` draws a
 * flowchart or an org chart, `Sequence` draws the messages between actors
 * down their lifelines, and any richer visual (timeline) is inline SVG
 * or divs colored from
 * `useGrokTheme()` (`dataviz` for data marks, neutral `text` for every label,
 * type scale). A page has one width, set on the `Page`: the reading column
 * for a write-up, `wide` or `full` for a dashboard, a wide table, a board, or
 * a diagram, and every block shares it. It always looks like Grok and
 * follows the viewer's light/dark mode. A page is a document only its author
 * updates: a `Checklist` or `Checkbox` shows recorded status and takes no
 * input from the viewer, while `Segmented`, `Toggle`, `Select`, `Input`, and
 * `Button` are view controls the reader may operate to change what is shown,
 * never what is recorded. Wrap the canvas in one `Page`, take colors and
 * fonts from the theme, and give the `Page` a `palette` when the person asks
 * for their own series colors.
 */
/**
 * React authoring utilities re-exported so canvases need one public import:
 * the hooks and the event, node, and style types a page's handlers and
 * helpers are typed with. A name missing here fails the canvas type check,
 * so the list covers what authors reach for, not only what the blocks use.
 */
export type { ChangeEvent, CSSProperties, FocusEvent, FormEvent, KeyboardEvent, MouseEvent, PointerEvent, ReactNode, RefObject, SyntheticEvent, } from "react";
export { Fragment, useCallback, useEffect, useMemo, useReducer, useRef, useState } from "react";
/** People: one initials tile, and a stack of them with a `+N` overflow. */
export type { AvatarPerson, AvatarProps, AvatarSize, AvatarStackProps } from "./avatar.js";
export { Avatar, AvatarStack } from "./avatar.js";
/** Calendar: a day of events, one of them `selected`, with held slots and one marked moment; a week of them in a column per day, with today and `now`. */
export type { DayEvent, DayViewProps } from "./calendar.js";
export { DayView } from "./calendar.js";
export type { WeekEvent, WeekViewProps } from "./calendar-week.js";
export { WeekView } from "./calendar-week.js";
/** Calendar: a month of day cells, Monday first, with today and an event chip per event. */
export type { MonthEvent, MonthViewProps } from "./calendar-month.js";
export { MonthView } from "./calendar-month.js";
/** Charts. */
export type { Bar, BarsProps, ColumnPoint, ColumnsProps, LineAnnotation, LineChartProps, LinePoint, LineSeries, PiePart, PieProps, StackedBar, StackedBarsProps, } from "./charts.js";
export { Bars, Columns, LineChart, Pie, StackedBars } from "./charts.js";
/** Several series as columns, and the legend a custom visual can share. */
export type { ColumnSeriesEntry, ColumnSeriesProps, LegendProps, ReferenceLine, } from "./charts-series.js";
export { ColumnSeries, Legend } from "./charts-series.js";
/** Two measures per item as dots, sized by a third, with a dashed trend. */
export type { ScatterAxis, ScatterMeasure, ScatterPoint, ScatterProps } from "./scatter.js";
export { Scatter } from "./scatter.js";
/** Heatmaps: a matrix of rows by columns, and a calendar of one square per day. */
export type { CalendarDay, CalendarHeatmapProps, HeatmapProps } from "./heatmap.js";
export { CalendarHeatmap, Heatmap } from "./heatmap.js";
/** A 2×2 matrix and a Venn of two or three sets. */
export type { Matrix2x2Props, MatrixAxes, MatrixPoint, VennProps, VennSet, } from "./diagrams-simple.js";
export { Matrix2x2, Venn } from "./diagrams-simple.js";
/** Layout math for a flow or dependency diagram the page draws itself. */
export type { DAGLayoutEdge, DAGLayoutNode, DAGLayoutOptions, DAGLayoutRank, DAGLayoutResult, } from "./dag.js";
export { computeDAGLayout } from "./dag.js";
/** A drawn diagram on that layout: node cards, lines, arrowheads, labels, for a relationship diagram, a flowchart, an org chart. */
export type { DiagramEdge, DiagramNode, DiagramNodeKind, DiagramProps } from "./diagram.js";
export { Diagram } from "./diagram.js";
/** A sequence diagram: actors as columns with lifelines, messages as arrows down them, self-calls as loops, replies dashed, notes between. */
export type { SequenceActor, SequenceMessage, SequenceNote, SequenceProps, SequenceRow, } from "./sequence.js";
export { Sequence } from "./sequence.js";
/** Page shell, text, callout, checklist, rows, table. */
export type { CalloutProps, CalloutTone, ChecklistItem, ChecklistProps, PageProps, Row, RowsProps, SectionProps, TableCell, TableProps, TextProps, Tone, } from "./components.js";
export { Callout, Checklist, Page, Rows, Section, Table, Text } from "./components.js";
/** Lists and steps. */
export type { BulletListProps, ListItem, ListMarker, ListProps, Step, StepsProps, } from "./lists.js";
export { BulletList, NumberedList, Steps } from "./lists.js";
/** Links that leave the page. */
export type { Link, LinkCardsProps } from "./link-cards.js";
export { LinkCards } from "./link-cards.js";
/** The facts about a thing as key–value rows. */
export type { PropertiesProps, PropertyItem } from "./properties.js";
export { Properties } from "./properties.js";
/** A pros and cons pair as two cards. */
export type { ProsConsProps } from "./pros-cons.js";
export { ProsCons } from "./pros-cons.js";
/** A state as an inline pill: a dot and a word on a tint. */
export type { StatusProps, StatusTone } from "./status.js";
export { Status } from "./status.js";
/** The page's outline: in-page links to its section headings. */
export type { TableOfContentsItem, TableOfContentsProps } from "./toc.js";
export { TableOfContents } from "./toc.js";
/** Someone else's words, and the rule between two parts of a page. */
export type { QuoteProps } from "./quote.js";
export { Quote } from "./quote.js";
export type { DividerProps } from "./divider.js";
export { Divider } from "./divider.js";
/** A snippet the reader takes away (code, a command, a config, a prompt), with a Copy button. */
export type { CodeBlockProps } from "./code-block.js";
export { CodeBlock } from "./code-block.js";
/** A picture uploaded beside the page (`asset:<name>`), with an optional caption; never a web address. */
export type { ImageProps } from "./image.js";
export { Image } from "./image.js";
/** A clip or a sound uploaded beside the page (`asset:<name>`): the clip silent and looping on its own by default, the sound waiting for play; never a web address. */
export type { AudioProps, VideoProps } from "./media.js";
export { Audio, Video } from "./media.js";
/** Layout, view switching, and headline figures. */
export type { GridColumns, GridProps, Metric, MetricsProps, SegmentedOption, SegmentedProps, } from "./layout.js";
export { Grid, Metrics, Segmented } from "./layout.js";
/** A field and a pressable for a tool page (the pressable is `quiet` (tinted) or `primary` (filled), one `primary` per row), the pick and switch of a filter row, and the tick, which shows a recorded status and is read-only on the page. */
export type { ButtonProps, ButtonVariant, CheckboxProps, InputProps, SelectOption, SelectProps, StepperProps, ToggleProps, } from "./controls.js";
export { Button, Checkbox, Input, Select, Stepper, Toggle } from "./controls.js";
/** A question before an action, inline or as a dialog: a button that asks, or one the page opens. */
export type { ConfirmButtonProps, ConfirmDetail, ConfirmDontAskAgain, ConfirmIntent, ConfirmPresentation, ConfirmProps, ConfirmSecondary, ConfirmStatus, } from "./confirm.js";
export { Confirm, ConfirmButton } from "./confirm.js";
/** An arrow inside a drawing of your own, from the point that moves to where it lands. */
export type { SvgArrowProps } from "./svg-arrow.js";
export { SvgArrow } from "./svg-arrow.js";
/** Controls that stay on screen while the page scrolls, on every surface: a row pinned to the top or bottom edge, and the button that returns to the top. */
export type { BackToTopProps, FloatingAlign, FloatingEdge, FloatingProps } from "./floating.js";
export { BackToTop, Floating } from "./floating.js";
/** NOT AVAILABLE unless your instructions name it: a reply option that renders disabled on the desktop and phone apps, which deliver no replies, and that `WriteCanvas` refuses there. Offer the ask as text, or as a `Button` whose `onClick` runs an action your instructions teach. */
export type { ReplyButtonProps } from "./reply-button.js";
export { ReplyButton } from "./reply-button.js";
/** Products and places for a consumer page: one as a raised card led by its photo, several as rows with a thumbnail each. */
export type { ProductCardProps, ProductItem, ProductRowsProps } from "./product-card.js";
export { ProductCard, ProductRows } from "./product-card.js";
/** A consumer page's count-and-date line under its title, and its closing line. */
export type { FootnoteProps, PageMetaProps } from "./consumer-page.js";
export { Footnote, PageMeta } from "./consumer-page.js";
/** A consumer page's photos: one swipeable hero gallery, or a strip of tiles that scrolls sideways. */
export type { GalleryPhoto, GalleryProps } from "./gallery.js";
export { Gallery } from "./gallery.js";
export type { PhotoStripItem, PhotoStripProps } from "./photo-strip.js";
export { PhotoStrip } from "./photo-strip.js";
/** The photo a product or place page opens with, above its eyebrow and title. */
export type { PageHeroProps } from "./hero.js";
export { PageHero } from "./hero.js";
/** A consumer page's links out: a labeled pill or words with an arrow, and linked words inside a line. */
export type { LinkButtonProps, LinkButtonVariant, TextLinkProps } from "./link.js";
export { LinkButton, TextLink } from "./link.js";
/** A consumer page's reviews headline: the score, its stars and the count. */
export type { RatingSummaryProps } from "./rating.js";
export { RatingSummary } from "./rating.js";
/** NOT AVAILABLE unless your instructions name it: a consumer page's offer to watch something, answered through a reply, so it renders disabled on the desktop and phone apps and `WriteCanvas` refuses it there. Make the offer in a `Callout` instead. */
export type { WatchCardProps } from "./watch-card.js";
export { WatchCard } from "./watch-card.js";
/** NOT AVAILABLE unless your instructions name it: a consumer page's closing next steps, each answered through a reply, so it renders disabled on the desktop and phone apps and `WriteCanvas` refuses it there. */
export type { Suggestion, SuggestionIcon, SuggestionsProps } from "./suggestions.js";
export { Suggestions } from "./suggestions.js";
/** A consumer page's card layouts: a handful of rich cards to swipe through, or many compact ones in a grid. */
export type { CardCarouselProps, CardGridProps } from "./card-layout.js";
export { CardCarousel, CardGrid } from "./card-layout.js";
/** Display math: a centered equation line and the fraction, exponent, root, sum, and delimiters it is built from. */
export type { EquationProps, FracProps, ParenProps, PowProps, SqrtProps, SumProps, } from "./equation.js";
export { Equation, Frac, Paren, Pow, Sqrt, Sum } from "./equation.js";
/** Live sources: the value of a connector read or routine slot the page declares in its `cursor-canvas-sources` block, the caption saying how current it is, and the ask for a fresh read. */
export type { LiveSource, SourceJson, SourceStampProps } from "./live-sources.js";
export { SourceStamp, refreshSources, useSource } from "./live-sources.js";
/** Page width. */
export type { PageWidth } from "./width.js";
/** Tokens. */
export type { GrokDataViz, GrokPalette, GrokTextStyle, GrokTheme, GrokWeightScale, } from "./hooks.js";
export { useGrokTheme } from "./hooks.js";
//# sourceMappingURL=index.d.ts.map


---

# Helper file: sdk/layout.d.ts

import { type JSX, type ReactNode } from "react";
import type { Tone } from "./components.js";
/** Most cells a `Grid` puts on a row. */
export type GridColumns = 2 | 3 | 4 | 5 | 6 | 7;
export interface GridProps {
    /** Most cells per row, two by default. Cells wrap to fewer when the page is narrow; four fit a `wide` or `full` page, five to seven a `full` page on a laptop. */
    columns?: GridColumns;
    /**
     * One outline with hairlines between the cells instead of a card per cell;
     * a last cell short of a row then spans the rest of it.
     */
    joined?: boolean;
    /** No outline at all: the cells sit side by side with the gap between them, for small multiples that are already framed or need no frame. */
    plain?: boolean;
    /** The cells: blocks, custom visuals, or whole `Section`s. */
    children?: ReactNode;
}
/**
 * Two to seven blocks side by side: small multiples, a chart next to its
 * breakdown, a before and after, the tiles of a dashboard. Each cell is a
 * card like a chart's own, and a chart in it draws no second card; `joined`
 * draws one outline with dividers instead. The cards on a row stand equally
 * tall, each as tall as the tallest, its title at the top and its blocks
 * right under it, so a short card's floor lines up with its neighbour's;
 * when the cells stack on a narrow page each card is as tall as what it
 * holds. Put it inside a `Section` to share one heading, or directly in
 * the `Page` with a `Section` per cell. On a `wide` or `full` page the cells
 * get the room of a column each. With no cells it draws nothing.
 *
 * @example
 * ```tsx
 * <Grid>
 *   <Section heading="Revenue by region"><Bars bars={regions} /></Section>
 *   <Section heading="Share of orders"><Pie parts={channels} /></Section>
 * </Grid>
 * ```
 */
export declare function Grid(props: GridProps): JSX.Element | null;
/** An option whose shown label differs from the value kept in state. */
export interface SegmentedOption<T extends string = string> {
    value: T;
    label: string;
    /** A count after the label in quiet tabular figures, e.g. how many rows the filter keeps. */
    count?: number;
}
/**
 * `T` is the option value type, inferred from `options`, `value`, and
 * `onChange` together, so a selection kept in a `useState<"a" | "b">` and a
 * handler typed on that union type-check without a cast.
 */
export interface SegmentedProps<T extends string = string> {
    /**
     * Two to five short labels, or `{ value, label }` pairs when the label
     * shown differs from the value kept in state.
     */
    options: readonly (T | SegmentedOption<T>)[];
    /** The selected value. */
    value: T;
    onChange: (value: T) => void;
}
export declare function Segmented<T extends string = string>({ options: allOptions, value, onChange, }: SegmentedProps<T>): JSX.Element;
export interface Metric {
    /** The figure as it should read, e.g. "1.9%" or "$1.2M". */
    value: string;
    label: string;
    /** Quiet note under the label, e.g. "+12% vs Q2". */
    detail?: string;
    /** Colors `detail` when it is good or bad news. */
    tone?: Tone;
}
export interface MetricsProps {
    /**
     * The page's headline figures, all in this one block. Up to four share a
     * row; more take further rows on the same columns, so a second row sits
     * under the first. Past four or five, that many numbers read better in
     * `Rows` or a `Table`.
     */
    metrics: readonly Metric[];
}
/**
 * A strip of headline figures on the page, no cards. It is the template
 * answer, so use it only when these few numbers are the point of the page;
 * otherwise put them in `Rows` or a `Table` next to what explains them. Put
 * every figure in the one block: it is one grid of up to four equal columns,
 * so values and labels line up across rows, and a fifth or seventh figure
 * starts a row under the first's columns (four and three) rather than a row
 * on columns of its own. Figures that do not fit take even rows (four and
 * four, not seven and one), and on a phone four figures sit two by two. A
 * long figure widens every cell rather than breaking mid-number.
 */
export declare function Metrics(props: MetricsProps): JSX.Element;


---

# Helper file: sdk/link-cards.d.ts

import { type JSX } from "react";
export interface Link {
    title: string;
    /** Where it lives, e.g. "Slack · #design-review" or "Figma". */
    site?: string;
    date?: string;
    href: string;
    /** The site's own small mark (its favicon), as `asset:<name>`; the tile shows it in place of the link glyph. */
    mark?: string;
}
export interface LinkCardsProps {
    links: readonly Link[];
    /** Number the cards so findings can cite them; the index takes the tile. */
    numbered?: boolean;
}
/**
 * References to documents and pages, which leave the page: one bordered
 * card, and a group of links is one card with a divider between its rows.
 * Each row leads with a tile for the cited site's mark: its `mark` when the
 * link has one, the `link` glyph otherwise, or the row's number when
 * `numbered`. No links draws nothing, not an empty card.
 */
export declare function LinkCards(props: LinkCardsProps): JSX.Element | null;


---

# Helper file: sdk/link.d.ts

import type { CSSProperties, JSX } from "react";
import { type GrokTheme } from "./hooks.js";
/** @kitUnlisted Only a host whose prompt lays out consumer pages teaches it. */
export type LinkButtonVariant = "button" | "text";
export interface LinkButtonProps {
    /** One or two words, as the design writes them: `"View"`, `"Manage"`, `"Read more"`, `"See all"`. */
    label: string;
    /** Where it goes; it opens in a new tab. */
    href: string;
    /**
     * `button`, the default, is a full-width quiet pill, for "View" under a
     * product or two side by side in a `Grid`; `text` is the words in the
     * link color, for "Read more" under a paragraph or "See all" at a
     * section's foot.
     */
    variant?: LinkButtonVariant;
    /** The site's own small mark (its favicon) before the words, as `asset:<name>`. */
    mark?: string;
}
/**
 * A link to the store's, the site's or the booking's own page, its words
 * ending in an arrow, after the site's mark when it has one: a quiet pill,
 * or the words alone in the link color. Opens in a new tab. No label or no
 * address draws nothing.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function LinkButton(props: LinkButtonProps): JSX.Element | null;
export interface TextLinkProps {
    /** The linked words, short: `"The Oblist"`, `"Add bags"`. */
    children: string;
    /** Where it goes; it opens in a new tab. */
    href: string;
    /** The site's own small mark (its favicon) before the words, as `asset:<name>`. */
    mark?: string;
}
/**
 * Linked words inside a line, in the link color and ending in an arrow,
 * such as a `Properties` value ("Sold by" The Oblist) or a line under a
 * hero. Opens in a new tab. Without an address it is the words alone.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function TextLink({ children, href, mark }: TextLinkProps): JSX.Element;


---

# Helper file: sdk/lists.d.ts

import { type JSX, type ReactNode } from "react";
/**
 * One item of a `BulletList` or `NumberedList`: a sentence, or an object
 * with the sentence and the items nested one level in under it.
 */
export type ListItem = string | {
    /** The item's own line. */
    text: ReactNode;
    /** Items nested under this one: hollow bullets under a bullet, `a.`, `b.` under a number. */
    items?: readonly ListItem[];
    /** In a `NumberedList`, mark the nested `items` with bullets instead of `a.`, `b.`. */
    bullets?: boolean;
};
export interface ListProps {
    /** One plain sentence per item, or `{ text, items }` for an item with items nested under it. */
    items: readonly ListItem[];
}
/** The mark before every item of a pros list (`pro`, a green plus) or a cons list (`con`, a red minus). */
export type ListMarker = "pro" | "con";
export interface BulletListProps extends ListProps {
    /** Replace the dots: `pro` draws a green plus before each item, `con` a red minus, for a pros and cons pair. */
    marker?: ListMarker;
}
/**
 * Bulleted list: a filled dot in the text's ink, and under an item with
 * `items` of its own, hollow bullets 24 px in. With `marker="pro"` or
 * `"con"` each item takes a green plus or a red minus in a tinted tile
 * instead of the dot; `ProsCons` draws the pair of them as two cards.
 */
export declare function BulletList(props: BulletListProps): JSX.Element;
/**
 * Numbered list for ranked items or a procedure of one-liners: `1.`, `2.`
 * in secondary ink, and under an item with `items` of its own, `a.`, `b.`
 * 24 px in (or bullets, when the item says `bullets`). A procedure whose
 * steps have a title and a line of detail is `Steps`.
 */
export declare function NumberedList(props: ListProps): JSX.Element;
export interface Step {
    /** The step in a few words, set bold. */
    title: ReactNode;
    /** One quiet line under the title: the how, the value, or the check. */
    detail?: ReactNode;
}
export interface StepsProps {
    /** The steps in order; each takes the next circled number. */
    steps: readonly Step[];
}
/**
 * A procedure: each step a circled number on a rail, a bold title, and an
 * optional quiet line of detail. Steps follow each other without hairlines;
 * a thin line joins each circle to the next. One with no steps draws
 * nothing. A list of one-liners is a `NumberedList` instead.
 */
export declare function Steps(props: StepsProps): JSX.Element | null;


---

# Helper file: sdk/live-sources.d.ts

import { type JSX } from "react";
import { type ReadNote } from "./refresh-press.js";
/**
 * Live sources on a page. A page declares the connector reads it depends on
 * in a `cursor-canvas-sources` block at the top of its source; the compiler
 * embeds each source's authoring snapshot in the bundle, and the page shell
 * swaps fresher values in over the frame's host state when a viewer opens
 * the page. `useSource(id)` reads whichever is current, so the first paint
 * shows the snapshot and a refresh re-renders only what changed.
 */
/**
 * A JSON value as a connector returned it.
 *
 * @kitFeature live-sources Listed only for an author whose host teaches the declaration block.
 */
export type SourceJson = string | number | boolean | null | readonly SourceJson[] | {
    readonly [key: string]: SourceJson;
};
/**
 * What `useSource` returns: the current value and where it came from.
 * `fresh` is false while the page shows the authoring snapshot and true once
 * a refresh replaced it; `asOf` stamps the value either way; `error` is a
 * short reason the snapshot stayed: the last refresh failed, or the host
 * does not refresh this source and nothing failed. `SourceStamp` adds no
 * note for that second case, but `error` is set in both, so a page cannot
 * tell the two apart from `error` alone;
 * `updating` is true while the shell is reading a newer value, so the page
 * can show that beside the value it still has.
 *
 * @kitFeature live-sources Listed only for an author whose host teaches the declaration block.
 */
export interface LiveSource<T = SourceJson> {
    readonly value: T;
    readonly asOf: string;
    readonly fresh: boolean;
    readonly updating?: boolean;
    readonly error?: string;
}
/**
 * The current value of a declared source. Pass the id as a string literal:
 * the compiler checks it against the page's `cursor-canvas-sources` block
 * and refuses a page that reads a source it does not declare. The type
 * argument is the author's promise about the value's shape, the same one
 * the block's `shape` note records; it is not checked at runtime.
 *
 * @example
 * ```tsx
 * const bugs = useSource<Issue[]>("openBugs");
 * <Table rows={bugs.value.map(...)} />
 * <SourceStamp source={bugs} />
 * ```
 *
 * @kitFeature live-sources Listed only for an author whose host teaches the declaration block.
 */
export declare function useSource<T = SourceJson>(id: string): LiveSource<T>;
/**
 * Asks the page shell to read the named sources again now. Pass the ids of
 * declared sources (a routine slot a button is bound to, most often); ids
 * the page does not declare are dropped. The shell decides whether to
 * answer: a press from a focused page refreshes, a page cannot refresh on
 * its own schedule, and the values arrive through `useSource`, which
 * reports `updating` meanwhile. A no-op outside a page frame.
 *
 * Call it from a `Button`'s `onClick` and the button shows the read: busy
 * while it runs, a check when it lands, `Try again` when it fails, and
 * locked when the reader is not allowed it. Its tooltip says how current
 * its reads are, and why when one failed or is not allowed. A press made
 * too soon after the last is held and sent, not dropped.
 *
 * @example
 * ```tsx
 * <Button label="Refresh" icon="refresh" onClick={() => refreshSources(["incidents"])} />
 * ```
 *
 * @kitFeature live-sources Listed only for an author whose host teaches the declaration block.
 */
export declare function refreshSources(ids: readonly string[]): void;
export interface SourceStampProps {
    /** The source whose stamp to show, as `useSource` returned it. */
    source: LiveSource<unknown>;
    /**
     * Shows the line. Left out, the stamp draws nothing: the refresh
     * button's tooltip already says how current its reads are. Set it only
     * when the person asks to see the time on the page.
     */
    visible?: boolean;
}
/**
 * One quiet caption line saying how current a source's value is, shown
 * only with `visible`: `Updated 12 s ago` once a refresh landed, `As of
 * Oct 19, 2026, 3:04 PM` while the page shows its authoring snapshot.
 * While a read runs it says `Updating…`. After a refresh that failed it
 * leads with `Couldn't update` and keeps the age of the value still shown,
 * and for an app the reader has to connect it leads with which one. It is
 * plain text. It ticks so the relative age stays true while the page is
 * open, and its tooltip is always the exact time of the read. Put it under
 * the block that shows the value.
 *
 * @kitFeature live-sources Listed only for an author whose host teaches the declaration block.
 */
export declare function SourceStamp({ source, visible }: SourceStampProps): JSX.Element | null;


---

# Helper file: sdk/media.d.ts

import { type JSX } from "react";
export interface VideoProps {
    /**
     * `asset:<name>`: a clip uploaded beside the page (the asset tool returns
     * this exact string); MP4 or WebM. Any other URL, a web address included,
     * is never fetched and shows the `alt` text in its place.
     */
    src: string;
    /** What the clip shows, in a sentence: read aloud, and shown in the clip's place until it loads or when it is missing. */
    alt: string;
    /**
     * A still shown before the clip plays: `asset:<name>` of a picture
     * uploaded beside the page. It also stands in for the clip while the
     * clip's bytes are awaited, and its own proportions shape the box.
     */
    poster?: string;
    /** A line under the clip, in the subtext style. */
    caption?: string;
    /**
     * Start playing on its own, silent, as soon as the clip arrives (default
     * `true`); `false` waits for the viewer to press play. Sound is never
     * automatic: a clip that should be heard is `autoplay={false}`, and the
     * viewer unmutes or presses play.
     */
    autoplay?: boolean;
    /** Start over when the clip ends. Defaults to `autoplay`: a silent loop for a motion, one pass for a clip the viewer starts. */
    loop?: boolean;
    /** Show the browser's play, seek and volume controls (default `true`). */
    controls?: boolean;
    /** How the clip fills a box of a set `height`: `contain` keeps all of it (default), `cover` fills the box and crops. */
    fit?: "contain" | "cover";
    /** The clip's width: a CSS width (`320`, `"50%"`). Unset, it spans the column and never exceeds it. */
    width?: number | string;
    /** A fixed height in px; unset, the clip keeps its own proportions. */
    height?: number;
    /**
     * The clip's own proportions, as `width / height` (`1.5`, `"1200/800"`,
     * `"16 / 9"`), so its box is the right shape before it loads and the page
     * does not shift when it does. Unneeded with a `poster` the host has
     * measured; the poster's shape wins when both are present. Without
     * either, the box is 16:9 until the clip arrives.
     */
    ratio?: number | string;
}
/**
 * A clip on the page: an uploaded asset named `asset:<name>`, playing inline
 * with the browser's controls and an optional caption under it. It plays
 * once the host hands the frame the clip's bytes. Until then its box is
 * already the clip's shape (a `poster`'s measured size, the `ratio`, or
 * 16:9), so nothing below moves when it lands, and the poster, when there
 * is one, stands in the box as a picture would (blurred first, then sharp);
 * otherwise the `alt` text waits on a quiet tinted box, as it does when the
 * clip is missing or the host cannot provide it. By default it starts on its
 * own, muted and looping, the way a short motion should; sound is the
 * viewer's to turn on. Never a web address: the frame fetches nothing from
 * the internet, so a web clip must be downloaded and uploaded as an asset
 * first.
 *
 * @kitFeature page-video Listed only for an author whose upload also takes a clip.
 */
export declare function Video(props: VideoProps): JSX.Element;
export interface AudioProps {
    /**
     * `asset:<name>`: a sound uploaded beside the page (the asset tool returns
     * this exact string); MP3, M4A or Ogg. Any other URL, a web address
     * included, is never fetched and shows the `alt` text in its place.
     */
    src: string;
    /** What the sound is, in a sentence: read aloud, and shown in the player's place until it loads or when it is missing. */
    alt: string;
    /** A line under the player, in the subtext style. */
    caption?: string;
    /** Start over when the sound ends (default `false`). */
    loop?: boolean;
    /** The player's width: a CSS width (`320`, `"50%"`). Unset, it spans the column and never exceeds it. */
    width?: number | string;
}
/**
 * A sound on the page: an uploaded asset named `asset:<name>`, as the
 * browser's own player with an optional caption under it. It never starts
 * on its own; the viewer presses play. Until the host hands the frame the
 * sound's bytes, and when it cannot, the `alt` text stands in its place.
 * Never a web address: the frame fetches nothing from the internet.
 *
 * @kitFeature page-video Listed only for an author whose upload also takes a sound.
 */
export declare function Audio(props: AudioProps): JSX.Element;


---

# Helper file: sdk/photo-strip.d.ts

import type { JSX } from "react";
/** @kitUnlisted Only a host whose prompt lays out consumer pages teaches it. */
export interface PhotoStripItem {
    /** Its photo: the `asset:<name>` the upload returned. */
    image: string;
    /** What the photo shows, in a sentence; the title when unset. */
    alt?: string;
    /** Its name; left out, the tile is the photo alone. */
    title?: string;
    /** Its price as listed. */
    price?: string;
    /** One to three words on what sets it apart. */
    note?: string;
    /** Where it is sold or listed. */
    store?: string;
    /** The store's own small mark, as `asset:<name>`. */
    storeMark?: string;
    /** Its rating out of 5, as the store lists it. */
    rating?: number;
    /** How many ratings that score is from. */
    reviews?: number | string;
    /** The item's own page or the photo's source; the tile opens it in a new tab. */
    href?: string;
}
export interface PhotoStripProps {
    /** The tiles in order. */
    items: readonly PhotoStripItem[];
    /** Each tile's width in px. 150 by default. */
    tileWidth?: number;
    /** Each photo's height in px; every tile shares the crop. The tile's width by default. */
    imageHeight?: number;
}
/**
 * A row of photo tiles that scrolls sideways, fading at the edge with more
 * beyond: products as raised cards with a name, price, note and store line
 * under each photo, or a place's photos alone when the tiles have no title.
 * A product tile with `href` ends in a View pill, named for the item, that
 * opens its page in a new tab; a photo tile with `href` opens it on a tap. No tiles draws
 * nothing.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function PhotoStrip(props: PhotoStripProps): JSX.Element | null;


---

# Helper file: sdk/product-card.d.ts

import { type CSSProperties, type JSX, type ReactNode } from "react";
import { type GalleryPhoto } from "./gallery.js";
import { type GrokTheme } from "./hooks.js";
import { type PropertyItem } from "./properties.js";
import { type GrokRenderLimits } from "./render-limits.js";
/**
 * One product or place as a card or a row shows it.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export interface ProductItem {
    /** Its name as the store or site lists it. */
    title: string;
    /** Its price as listed: `"$5,388"`, or a band for a place such as `"$$$"`. */
    price?: string;
    /** One short line on what sets it apart: `"Hand-turned kauri, made to order"`, `"Best value"`. */
    note?: string;
    /** Where it is sold or listed: `"The Oblist"`, `"Resy"`. */
    store?: string;
    /** The store's own small mark beside its name, as `asset:<name>`; its initial is drawn when unset. */
    storeMark?: string;
    /** Its rating out of 5, as the store lists it: `4.8`. */
    rating?: number;
    /** How many ratings that score is from: `212` or `"1.2k"`. */
    reviews?: number | string;
    /** Its photo: the `asset:<name>` the upload returned. Left out, the item shows no picture. */
    image?: string;
    /** What the photo shows, in a sentence; the title when unset. */
    alt?: string;
    /** One to three words that mark the one item the page recommends, such as `"My pick"`. */
    badge?: string;
    /** The item's own page at the store or site; the whole card or row opens it in a new tab. */
    href?: string;
}
export interface ProductCardProps extends ProductItem {
    /** The photo's height in px: give every card in a row the same one so their photos match. 240 by default; on a phone page a lone photo with none takes its own shape. */
    imageHeight?: number;
    /**
     * Several photos of the item, swiped through in the card in place of
     * `image`; one photo is shown as `image` is.
     */
    photos?: readonly GalleryPhoto[];
    /**
     * The item's own facts, one row each under its store line: its colors,
     * where else it is sold, an alternative to it. Facts that set items
     * against each other belong in a table after the items.
     */
    details?: readonly PropertyItem[];
    /** The words on the card's link to `href`; `View` by default, named `View <title>` to a screen reader and in its tooltip. */
    viewLabel?: string;
    /**
     * A half-width card for a `CardGrid`, treated as a strip tile: the photo
     * at the top, then one line each for the name beside the badge, the price
     * and note, and the store with its score. The whole card opens `href`, so
     * it draws neither `details` nor a choice.
     */
    compact?: boolean;
    /** The item's own choice, such as a `ReplyButton` that picks it, set beside its View link. */
    children?: ReactNode;
}
export interface ProductRowsProps {
    /** The items in order, one row each with a square thumbnail. */
    items: readonly ProductItem[];
}
/**
 * One product or place as a raised card, led by its photo, or by several to
 * swipe through: the photos across the top, then its name with an optional
 * badge, its price and a short note, the store it is sold at with its stars
 * and score, and its own facts. It ends in the item's own choice beside a
 * quiet View pill, named for the item, that opens `href` in a new tab. Cards that
 * share an `imageHeight` share one crop.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function ProductCard(props: ProductCardProps): JSX.Element;
/**
 * Products or places as a list in one raised card: a square thumbnail per
 * row, the name with an optional badge, the price and a note, and the store
 * with its stars and score. A row with `href` opens the item's page in a new
 * tab and ends in a chevron. Every thumbnail shares one crop. No items draws
 * nothing.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function ProductRows(props: ProductRowsProps): JSX.Element | null;


---

# Helper file: sdk/properties.d.ts

import type { JSX, ReactNode } from "react";
export interface PropertyItem {
    /** The key, a word or two: `Owner`, `Due`, `Source`. */
    label: string;
    /** The value: a short string, or a node such as a figure, a date, or a state as `<Status tone="success">On track</Status>`. */
    value: ReactNode;
}
export interface PropertiesProps {
    /** The key–value pairs in order, one row each. */
    items: readonly PropertyItem[];
}
/**
 * The facts about a thing as key–value rows: a quiet label column of one
 * width, the value beside it, a hairline between rows and no box. Each row
 * is 20 px of subtext with 12 px above and below the rule to the next, so a
 * value that wraps on a phone still reads as its own row; it keeps its label
 * on its first line. Fits a `Grid` cell and the phone column as it is. A
 * value that is a state is a `Status` pill, not an italic or colored word.
 * One with no items draws nothing.
 *
 * @example
 * ```tsx
 * <Properties
 *   items={[
 *     { label: "Owner", value: "Peng Zheng" },
 *     { label: "Status", value: <Status tone="success">On track</Status> },
 *     { label: "Due", value: "Oct 27, 2026" },
 *   ]}
 * />
 * ```
 */
export declare function Properties(props: PropertiesProps): JSX.Element | null;


---

# Helper file: sdk/pros-cons.d.ts

import type { JSX } from "react";
import { type ListItem } from "./lists.js";
export interface ProsConsProps {
    /** The upsides, one per item; each takes the green plus. */
    pros: readonly ListItem[];
    /** The downsides, one per item; each takes the red minus. */
    cons: readonly ListItem[];
    /** The first card's title, `Pros` by default. */
    prosHeading?: string;
    /** The second card's title, `Cons` by default. */
    consHeading?: string;
}
/**
 * A pros and cons pair: two cards side by side, `Pros` with a green plus
 * before each item and `Cons` with a red minus, side by side as tall as the
 * longer list. The cards are tighter than a `Grid` cell (a 12 px radius,
 * 12/16/16 of padding, the list 8 px under the title) and 16 px apart; on
 * the phone column they stack. A side with no items draws no card, and a
 * pair with neither draws nothing.
 *
 * @example
 * ```tsx
 * <ProsCons
 *   pros={["One page, fewer taps", "Easier to A/B test"]}
 *   cons={["Long page on small phones"]}
 * />
 * ```
 */
export declare function ProsCons(props: ProsConsProps): JSX.Element | null;


---

# Helper file: sdk/quote.d.ts

import { type JSX, type ReactNode } from "react";
export interface QuoteProps {
    /** The quoted words, as said, in body text. */
    children?: ReactNode;
    /** Who said it or where it is from, one line under the words. */
    cite?: string;
}
/**
 * Someone else's words: a quiet bar beside body text, with an optional `cite`
 * line under it naming who said it or where it is from. For a quotation from
 * a customer, a message, a review, or a source; the page's own point is a
 * `Callout`. One with nothing to say draws nothing.
 */
export declare function Quote(props: QuoteProps): JSX.Element | null;


---

# Helper file: sdk/rating.d.ts

import type { JSX } from "react";
export interface RatingSummaryProps {
    /** The score out of 5, as the store or site lists it: `4.8`. */
    rating: number;
    /** How many ratings it is from: `212` or `"1.2k"`. */
    reviews?: number | string;
}
/**
 * The reviews' headline: the score large, then five stars filled to it over
 * the count of ratings. A score that is not a number draws nothing.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function RatingSummary(props: RatingSummaryProps): JSX.Element | null;


---

# Helper file: sdk/reference.md

# grok/canvas kit reference (generated from the served declarations)
Import everything from `grok/canvas`. Components are listed as `<Name> { props }`; `?` marks an optional prop. A note after `—` is a rule for using that component. Shared types follow the components that use them.
React re-exports: types ChangeEvent, CSSProperties, FocusEvent, FormEvent, KeyboardEvent, MouseEvent, PointerEvent, ReactNode, RefObject, SyntheticEvent; Fragment, useCallback, useEffect, useMemo, useReducer, useRef, useState.

## Page, text, lists, table, links
<Callout> { lead?: string; tone?: CalloutTone; children?: ReactNode }
<Checklist> { items: ChecklistItem[] } — Shows recorded status (`done`), as of when the page was written; the viewer cannot tick an item. Say so in copy ("status as of…"), and update the page when a status changes.
<Page> { title: string; summary?: string; sources?: string[]; width?: PageWidth; lang?: string; palette?: string[]; children?: ReactNode } — A page in Japanese, Chinese or Korean sets `lang` (`ja`, `zh-Hans`, `zh-Hant`, `ko`) so its Han characters take that language's shapes.
<Rows> { rows: Row[] }
<Section> { heading?: string; id?: string; caption?: string; actions?: ReactNode; collapsible?: boolean; defaultOpen?: boolean; children?: ReactNode }
<Table> { columns: string[]; rows: (TableCell[])[]; emphasis?: number; align?: ("auto" | "start" | "end")[] }
<Text> { children?: ReactNode }
<TableOfContents> { items: TableOfContentsItem[]; title?: string }
CalloutTone = "info" | Tone
ChecklistItem { text: string; done?: boolean; meta?: string }
Row { lead?: string; title: string; detail?: string; meta?: string; status?: { label: string; tone?: Tone } }
TableCell = string | { text: string; tone?: Tone } | ReactNode
Tone = "success" | "warning" | "danger"
TableOfContentsItem { label: string; id?: string; depth?: number }
PageWidth = "column" | "wide" | "full"

## Quote, divider, code block, properties, pros and cons, status
<Quote> { children?: ReactNode; cite?: string }
<Divider> {}
<CodeBlock> { children: string; maxHeight?: number }
<Properties> { items: PropertyItem[] }
<ProsCons> { pros: ListItem[]; cons: ListItem[]; prosHeading?: string; consHeading?: string }
<Status> { tone?: StatusTone; children: ReactNode }
PropertyItem { label: string; value: ReactNode }
StatusTone = "success" | "warning" | "danger" | "accent" | "neutral"

## People
<Avatar> { name: string; size?: AvatarSize; neutral?: boolean } — Alone on a card or in a cell; several people are an `AvatarStack`.
<AvatarStack> { people: AvatarPerson[]; max?: number; size?: AvatarSize; label?: string } — Also a `Table` cell; one person is an `Avatar`.
AvatarPerson { name: string }
AvatarSize = 24 | 28 | 32

## Layout, view switching, headline figures
<Grid> { columns?: GridColumns; joined?: boolean; plain?: boolean; children?: ReactNode }
<Metrics> { metrics: Metric[] }
<Segmented<T extends string = string>> { options: (T | SegmentedOption<T>)[]; value: T; onChange: (value: T) => void }
GridColumns = 2 | 3 | 4 | 5 | 6 | 7
Metric { value: string; label: string; detail?: string; tone?: Tone }
SegmentedOption<T extends string = string> { value: T; label: string; count?: number }

## Controls
<Button> { label: string; onClick: () => void; variant?: ButtonVariant; disabled?: boolean } — `variant="primary"` fills the one action a row leads with; the rest stay on the quiet default.
<Checkbox> { label?: string; value: boolean; disabled?: boolean } — Shows recorded status; the viewer cannot tick it. Phrase copy as status ("as of…"), and edit the page when it changes.
<Input> { label?: string; value: string; onChange: (value: string) => void; placeholder?: string; type?: "text" | "number" }
<Select<T extends string = string>> { label?: string; options: (T | SelectOption<T>)[]; value: T; onChange: (value: T) => void; placeholder?: string; disabled?: boolean }
<Toggle> { label?: string; value: boolean; onChange: (value: boolean) => void; disabled?: boolean }
ButtonVariant = "primary" | "quiet"
SelectOption<T extends string = string> { value: T; label: string }

## Controls that stay on screen
<BackToTop> { label?: string }
<Floating> { edge?: FloatingEdge; align?: FloatingAlign; bar?: boolean; children?: ReactNode } — Last in the `Page`. Pins to the visible screen where the page is read, including the phone, where a hand-written `position: fixed` or `sticky` does not reach the screen. `bar` only with controls that are always shown.
FloatingAlign = "start" | "center" | "end"
FloatingEdge = "top" | "bottom"

## Charts
<Bars> { bars: Bar[]; emphasis?: number | "none" }
<Columns> { points: ColumnPoint[]; emphasis?: number | "none" }
<LineChart> { points: LinePoint[]; ceiling: number; floor?: number; unit?: string; format?: (value: number) => string; lines?: LineSeries[]; secondary?: { label: string; values: number[] }; labels?: [string, string?]; annotations?: LineAnnotation[]; legend?: boolean } — Draws its own legend from `labels` and `lines`; add no `Legend` to it (`legend={false}` turns it off).
<Pie> { parts: PiePart[]; total?: boolean | number | string; label?: string }
<StackedBars> { series: string[]; bars: StackedBar[] }
<CalendarHeatmap> { days: CalendarDay[]; from?: string; to?: string; max?: number; note?: string } — Pass `from` and `to` to draw a whole year; without them the calendar spans the days given.
<Heatmap> { rows: string[]; columns: string[]; values: number[][]; max?: number } — `Heatmap` is a matrix; a row of day squares across a year is `CalendarHeatmap`.
Bar { label: string; value: number; display: string; meta?: string }
ColumnPoint { label: string; value: number; display?: string }
LineAnnotation { at: number | "zero"; label: string; line?: number; value?: number }
LinePoint { label: string; value: number }
LineSeries { label: string; values: number[] }
PiePart { label: string; value: number; display?: string }
StackedBar { label: string; values: number[]; display?: string }
CalendarDay { date: string; value: number }

## Series charts and legend
<ColumnSeries> { labels: string[]; series: ColumnSeriesEntry[]; stacked?: boolean; ceiling?: number; unit?: string; format?: (value: number) => string; reference?: ReferenceLine; legend?: boolean } — Draws its own legend; add no `Legend` to it (`legend={false}` turns it off).
<Legend> { names: string[]; comparison?: number[]; dots?: boolean } — Only above a custom visual; `ColumnSeries`, `LineChart`, and `Pie` draw their own.
ColumnSeriesEntry { name: string; values: number[] }
ReferenceLine { value: number; label: string }

## Scatter
<Scatter> { points: ScatterPoint[]; x?: ScatterAxis; y?: ScatterAxis; size?: ScatterMeasure; trend?: boolean; legend?: boolean } — Draws its own legend from the dots' `series`; add no `Legend` to it (`legend={false}` turns it off).
ScatterAxis extends ScatterMeasure { floor?: number; ceiling?: number }
ScatterMeasure { name?: string; unit?: string; format?: (value: number) => string }
ScatterPoint { x: number; y: number; label?: string; size?: number; series?: string }

## Calendar
<DayView> { start: number; end: number; events: DayEvent[]; mark?: { at: number; label: string } }
<MonthView> { month: string; events: MonthEvent[]; today?: string }
DayEvent { start: number; end: number; title: string; flag?: boolean; free?: boolean; selected?: boolean }
MonthEvent { date: string; title: string }

## Diagram, sequence, matrix, Venn, and flow / dependency layout
<Diagram> { nodes: DiagramNode[]; edges: DiagramEdge[]; direction?: "horizontal" | "vertical" }
<Sequence> { actors: SequenceActor[]; messages: SequenceRow[] }
<Matrix2x2> { axes: MatrixAxes; quadrants?: [string, string, string, string]; points: MatrixPoint[] }
<Venn> { sets: VennSet[]; overlap?: number | string }
computeDAGLayout(options: DAGLayoutOptions): DAGLayoutResult
DiagramEdge { from: string; to: string; label?: string; detail?: string; dashed?: boolean }
DiagramNode { id: string; label: string; detail?: string; kind?: DiagramNodeKind; avatar?: string; series?: number }
DiagramNodeKind = "box" | "decision" | "terminal" | "person"
SequenceActor { id: string; label: string; detail?: string }
SequenceMessage { from: string; to: string; label?: string; reply?: boolean }
SequenceNote { note: string; over?: string }
SequenceRow = SequenceMessage | SequenceNote
MatrixAxes { x: [string, string]; y?: [string, string] }
MatrixPoint { label: string; x: number; y: number }
VennSet { label: string; count?: number | string; items?: string[] }
DAGLayoutEdge { from: string; to: string; sourceX: number; sourceY: number; targetX: number; targetY: number; isBackEdge: boolean }
DAGLayoutNode { id: string; x: number; y: number; rank: number; order: number }
DAGLayoutOptions { nodes: Array<{ id: string }>; edges: Array<{ from: string; to: string }>; direction?: "vertical" | "horizontal"; nodeWidth?: number; nodeHeight?: number; rankGap?: number; nodeGap?: number; padding?: number }
DAGLayoutRank { rank: number; x: number; y: number; width: number; height: number; nodeIds: string[] }
DAGLayoutResult { nodes: DAGLayoutNode[]; edges: DAGLayoutEdge[]; ranks: DAGLayoutRank[]; direction: "vertical" | "horizontal"; width: number; height: number }

## Display math
<Equation> { label?: string; children?: ReactNode } — Display math only; a formula inside a sentence stays Unicode in `Text`. `label` is an equation number such as `"(1)"`, only when the text cites it; never a name. `Paren` around a fraction, root, or sum; plain `(` `)` in a string otherwise.
<Frac> { num: ReactNode; den: ReactNode }
<Paren> { open?: string; close?: string; children?: ReactNode }
<Pow> { base: ReactNode; exp: ReactNode }
<Sqrt> { children?: ReactNode }
<Sum> { from?: ReactNode; to?: ReactNode; sign?: string }

## Theme
useGrokTheme(): GrokTheme
GrokDataViz { categorical: string[]; other: string; negative: string; singleSeriesRest: string; areaAlpha: string; bandAlpha: string; blueTint: string; blue5: string; sequential: string[]; diverging: string[] }
GrokPalette { bg: { base: string; subtle: string; elevated: string }; text: { primary: string; secondary: string; tertiary: string; onColor: string; onPrimary: string; accent: string; success: string; warning: string; danger: string; accentDeep: string; successDeep: string; warningDeep: string; dangerDeep: string }; fill: { primary: string; primaryHover: string; secondary: string; secondaryHover: string; hover: string; pressed: string; accent: string; controlChecked: string; accentSubtle: string; successSubtle: string; warningSubtle: string; dangerSubtle: string }; border: { subtle: string; weak: string; default: string; strong: string; focus: string } }
GrokTextStyle { fontSize: string; lineHeight: string; letterSpacing: string; fontVariationSettings?: string }
GrokTheme extends GrokPalette { kind: "light" | "dark"; font: { family: string; mono: string; heading1: GrokTextStyle; heading2: GrokTextStyle; heading3: GrokTextStyle; body1: GrokTextStyle; subtext: GrokTextStyle; table: GrokTextStyle; metric: GrokTextStyle; body2: GrokTextStyle; label: GrokTextStyle; caption: GrokTextStyle; code: GrokTextStyle }; weight: GrokWeightScale; radius: { sm: 4; md: 8; lg: 12; xl: 16; full: 9999 }; motion: { hover: string; easing: string }; dataviz: GrokDataViz; chart: [string, string, string, string] }
GrokWeightScale = { regular: 400 | 425; medium: 500; semibold: 600 }

## calendar-week
<WeekView> { week: string; start: number; end: number; events: WeekEvent[]; today?: string; now?: number }
WeekEvent extends DayEvent { date: string }

## link-cards
<LinkCards> { links: Link[]; numbered?: boolean }
Link { title: string; site?: string; date?: string; href: string; mark?: string }

## lists
<BulletList> { marker?: ListMarker }
<NumberedList> { items: ListItem[] }
<Steps> { steps: Step[] }
ListItem = string | { text: ReactNode; items?: ListItem[]; bullets?: boolean }
ListMarker = "pro" | "con"
Step { title: ReactNode; detail?: ReactNode }


---

# Helper file: sdk/reply-button.d.ts

import type { JSX } from "react";
import { type ButtonVariant } from "./controls.js";
export interface ReplyButtonProps {
    /** The option as the button shows it; also the reply when `reply` is absent or blank. */
    label: string;
    /** The text the reply is filled in with, when it should say more than the label. */
    reply?: string;
    /** Same as `Button`'s: `primary` for the one option a row leads with. */
    variant?: ButtonVariant;
}
/**
 * NOT AVAILABLE unless your instructions name `ReplyButton`. It works only
 * on a host that delivers replies, and the desktop and phone apps do not:
 * there it renders disabled, its label read but nothing happening when it is
 * pressed, and `WriteCanvas` refuses a page that imports it. To offer the
 * viewer something to ask for, write it as text (a `Callout` such as "Ask me
 * for your morning brief"); where your instructions teach routine or
 * connector action buttons, use a `Button` whose `onClick` runs that action.
 *
 * Where it is available: pressing it opens the viewer's messenger with the
 * reply filled in, for the viewer to send. It shows disabled when the text it
 * would send runs past 300 characters.
 *
 * @kitUnlisted Only a host that delivers replies teaches it, in its own prompt.
 */
export declare function ReplyButton({ label, reply, variant }: ReplyButtonProps): JSX.Element | null;


---

# Helper file: sdk/scatter.d.ts

import { type JSX } from "react";
export interface ScatterPoint {
    /** Where the dot sits along the bottom axis, e.g. a load time. */
    x: number;
    /** Where the dot sits along the left axis, e.g. a conversion rate. */
    y: number;
    /** Names the dot in the hover detail, e.g. a store or a region; nothing prints on the plot. */
    label?: string;
    /** A third measure drawn as the dot's area, e.g. traffic; a chart with none draws every dot the same size. */
    size?: number;
    /** The series the dot belongs to; the legend names each series in order of first appearance, in `dataviz.categorical`. */
    series?: string;
}
/** How one measure reads in ticks and in the detail. */
export interface ScatterMeasure {
    /** What the measure is, as the detail names it, e.g. "Load time"; the axes default to "x" and "y", the size to "Size". */
    name?: string;
    /** Unit after each tick and detail figure, e.g. "s". Ignored when `format` is set. */
    unit?: string;
    /** How a tick and a detail figure read, e.g. `(v) => v + "%"`. */
    format?: (value: number) => string;
}
export interface ScatterAxis extends ScatterMeasure {
    /** Bottom of the axis; defaults to a round number under the data, which a lower reading still lowers. */
    floor?: number;
    /** Top of the axis; defaults to a round number over the data, which a higher reading still raises. */
    ceiling?: number;
}
export interface ScatterProps {
    /** The dots. One whose `x` or `y` is not a finite number is left out. */
    points: readonly ScatterPoint[];
    /** The bottom axis: its name, unit or format, and bounds. */
    x?: ScatterAxis;
    /** The left axis: its name, unit or format, and bounds. */
    y?: ScatterAxis;
    /** What a dot's `size` measures, as the detail names and formats it. */
    size?: ScatterMeasure;
    /** A dashed least-squares line through the dots, for the direction of the relationship. */
    trend?: boolean;
    /**
     * Whether the chart prints its own legend above the plot when dots carry a
     * `series` (the default). Set `false` only when one `Legend` placed by the
     * author names the series for this and a neighboring chart.
     */
    legend?: boolean;
}
/**
 * A dot per item at two measures, a third measure as the dot's area, and a
 * dashed trend, with a legend when the dots carry a `series` and a detail
 * for the dot under the pointer. Both axes zoom to the data on round steps.
 *
 * @kitNote Draws its own legend from the dots' `series`; add no `Legend` to it (`legend={false}` turns it off).
 *
 * @example
 * ```tsx
 * <Scatter
 *   points={stores.map((s) => ({ x: s.loadSeconds, y: s.conversion, size: s.visits, label: s.name, series: s.device }))}
 *   x={{ name: "Load time", unit: "s" }}
 *   y={{ name: "Conversion", format: (v) => v.toFixed(1) + "%" }}
 *   size={{ name: "Visits" }}
 *   trend
 * />
 * ```
 */
export declare function Scatter(props: ScatterProps): JSX.Element | null;
export {};


---

# Helper file: sdk/sequence-layout.d.ts

import { type Point, type TextWidth } from "./diagram-model.js";
/**
 * The model and layout behind a `Sequence`: the actor and message props and
 * where each header, lifeline, arrow, label, and note sits for a block of a
 * given width. Pure, no React.
 */
export interface SequenceActor {
    /** Unique id, the one messages name in `from`, `to`, and `over`. */
    id: string;
    /** The actor's name in its header box. Wraps to two lines, then ends in an ellipsis. */
    label: string;
    /** A second, smaller line under the label: a role, a service, a host. One line, cut with an ellipsis. */
    detail?: string;
}
export interface SequenceMessage {
    /** Id of the actor the arrow leaves. */
    from: string;
    /** Id of the actor the arrow points to; the same as `from` draws a self-call loop with its label to the right. */
    to: string;
    /** Short text above the arrow: a call, an event, a status. Wraps to two lines, then ends in an ellipsis. */
    label?: string;
    /** A return: drawn dashed in the gray `other` instead of solid in the first data color. */
    reply?: boolean;
}
export interface SequenceNote {
    /** The note's text, in a tinted box on its own row. Wraps to three lines, then ends in an ellipsis. */
    note: string;
    /** Id of the actor the note sits over. Absent, it spans every actor; an unknown id skips the note. */
    over?: string;
}
/** A row of a `Sequence`, top to bottom: a message arrow or a note. */
export type SequenceRow = SequenceMessage | SequenceNote;
export interface SequenceProps {
    /** The actors, one column each, left to right. Duplicate ids keep the first; an empty list draws nothing. */
    actors: SequenceActor[];
    /** The rows, top to bottom. A message naming an unknown actor id is skipped; an empty list draws the actors and their lifelines alone. */
    messages: SequenceRow[];
}


---

# Helper file: sdk/sequence.d.ts

import { type JSX } from "react";
import { type SequenceProps } from "./sequence-layout.js";
export type { SequenceActor, SequenceMessage, SequenceNote, SequenceProps, SequenceRow, } from "./sequence-layout.js";
/**
 * A sequence diagram: actors as columns, each a header box over a dashed
 * lifeline, and messages as rows down them, top to bottom. A message is a
 * solid arrow in the first data color; a `reply` is a dashed arrow in the
 * gray `other`; a message from an actor to itself loops out to the right
 * and back, its label beside the loop. Labels sit above their arrows in the
 * small neutral type, wrapping to two lines between the lifelines. A `note`
 * row is a tinted box over one actor or across them all. Draws its own
 * chart card.
 *
 * The columns share the block's width; on a block too narrow for every
 * column at its least width, the diagram keeps that width and scrolls
 * sideways, fading at the edge with more beyond it, as a `Diagram` does.
 * It is never scaled down.
 *
 * @example
 * ```tsx
 * <Sequence
 *   actors={[{ id: "app", label: "App" }, { id: "api", label: "API" }]}
 *   messages={[
 *     { from: "app", to: "api", label: "GET /orders" },
 *     { from: "api", to: "api", label: "check token" },
 *     { from: "api", to: "app", label: "200 OK", reply: true },
 *   ]}
 * />
 * ```
 */
export declare function Sequence(props: SequenceProps): JSX.Element | null;


---

# Helper file: sdk/status.d.ts

import type { JSX, ReactNode } from "react";
/** The color of a status pill: a tone for a state, `neutral` for one that is neither good nor bad. */
export type StatusTone = "success" | "warning" | "danger" | "accent" | "neutral";
export interface StatusProps {
    /** `success` (on track, done), `warning` (at risk), `danger` (blocked), `accent` (in progress), or `neutral`, the default. */
    tone?: StatusTone;
    /** The state in a word or two: `On track`, `At risk`, `Blocked`. */
    children: ReactNode;
}
/**
 * A state as a pill: a 6 px dot and a label in 12/16 medium, both in the
 * tone's ink, on the tone's tint, 20 px tall with 8 px of side padding and
 * fully rounded. It sits inline in a line of text, so a `Properties` value
 * or a table cell can carry one; it is not a block of its own. The pill
 * never grows past its line: a label too long for it ends in an ellipsis,
 * and the whole label is in the pill's tooltip.
 *
 * @example
 * ```tsx
 * <Properties items={[{ label: "Status", value: <Status tone="success">On track</Status> }]} />
 * ```
 */
export declare function Status({ tone, children }: StatusProps): JSX.Element;


---

# Helper file: sdk/suggestions.d.ts

import type { JSX } from "react";
/**
 * What a suggestion does, drawn as its icon: `watch` a price or a table,
 * `refresh` a page when what it covers changes, a date (`calendar`), a
 * message (`mail`) or saved items (`bookmarks`), `refine` to their taste,
 * `compare`, `search` further, or a plain `reply`.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export type SuggestionIcon = "watch" | "refresh" | "calendar" | "mail" | "bookmarks" | "refine" | "compare" | "search" | "reply";
/** @kitUnlisted Only a host whose prompt lays out consumer pages teaches it. */
export interface Suggestion {
    /** The next step in their words, a short sentence: `"Watch these four and text me when one drops"`. */
    label: string;
    /** The text a tap fills their reply with, when it should say more than the label; the label when absent or blank. */
    reply?: string;
    /** Its icon; `reply` by default. */
    icon?: SuggestionIcon;
}
/** @kitUnlisted Only a host whose prompt lays out consumer pages teaches it. */
export interface SuggestionsProps {
    /** Three to five next steps, the one that matters most first. */
    items: readonly Suggestion[];
    /** What the list is, for a screen reader; `"Suggestions"` by default. */
    label?: string;
}
/**
 * NOT AVAILABLE unless your instructions name `Suggestions`. Each row is a
 * reply, which works only on a host that delivers replies; elsewhere the
 * rows render disabled.
 *
 * Where it is available: the page's last word, a quiet list of next steps,
 * each a row with its icon and a short sentence that fills the reader's
 * reply on a tap. A row fills under the pointer and its icon takes the
 * accent; the first row's icon carries the accent at rest, as the one to
 * lead with.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function Suggestions(props: SuggestionsProps): JSX.Element | null;


---

# Helper file: sdk/svg-arrow.d.ts

import type { JSX } from "react";
export interface SvgArrowProps {
    /** Where the arrow starts, in the enclosing `<svg>`'s viewBox units: the point that moves. */
    from: readonly [number, number];
    /** Where the head lands: where that point ends up. */
    to: readonly [number, number];
    /**
     * How far the line bows, as a share of its length: `0` is straight, `0.35`
     * (the default) a gentle arc, and a negative value bows to the other side.
     */
    bend?: number;
    /** Stroke color; the accent by default. */
    color?: string;
    /** Stroke width in viewBox units; 2 by default. */
    strokeWidth?: number;
}
/**
 * An arrow inside a drawing of your own: put it in an `<svg>` and give it the
 * two points; it draws the arc and a head that always points along the line's
 * end, so a move from one point to another reads at a glance.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function SvgArrow({ from, to, bend, color, strokeWidth, }: SvgArrowProps): JSX.Element;


---

# Helper file: sdk/toc.d.ts

import { type JSX } from "react";
export interface TableOfContentsItem {
    /** The entry's words: the section's heading as written. */
    label: string;
    /**
     * The section it opens. Left out, it is the `label`'s own anchor (the
     * heading's words, lower case and hyphenated, numbered past a repeat), the
     * same id a `Section` with that heading gets; set it only for a `Section`
     * whose `id` was set by hand.
     */
    id?: string;
    /** 0 for a section (the default), 1 for a sub-section; each step indents the entry 16 px. */
    depth?: number;
}
export interface TableOfContentsProps {
    /** The page's sections in order, one entry per heading; nothing draws with no entries. */
    items: readonly TableOfContentsItem[];
    /** The quiet line above the entries. "On this page" by default. */
    title?: string;
}
/**
 * The page's own outline: its section headings as an indented list of
 * in-page links in a quiet bordered box, with the entry of the section the
 * reader is in set in medium weight. Each entry scrolls its `Section` into
 * view inside the page without leaving it. Put one after the summary of a
 * long page; a page of two or three sections needs none.
 *
 * @example
 * ```tsx
 * <TableOfContents
 *   items={[
 *     { label: "What changed" },
 *     { label: "One page instead of three", depth: 1 },
 *     { label: "Why Safari shoppers left" },
 *   ]}
 * />
 * ```
 */
export declare function TableOfContents(props: TableOfContentsProps): JSX.Element | null;


---

# Helper file: sdk/tokens.d.ts

/**
 * Grok Bot page tokens, pinned from the Grok Bot PD System Figma variables
 * (`Semantic Colors` for ink and surfaces, `Data Colors` for marks, each in
 * its light and dark mode) and the page type styles. Alpha-hex entries are
 * ink at the design's percent so they composite over any surface. The values
 * are exact copies of the design's; when the design tokens change, re-derive
 * these, they do not update automatically. The page design draws no pointer
 * states, so the `fill.hover`, `fill.pressed` and `fill.secondaryHover` steps
 * and the `grokMotion` durations are the kit's own, taken from the hover
 * steps of the chat around the page.
 */
/** One text style from the page type scale (Figma text styles on the system font). */
export interface GrokTextStyle {
    readonly fontSize: string;
    readonly lineHeight: string;
    readonly letterSpacing: string;
    /**
     * A pinned variation-axis setting, where the design locks one: a face with
     * an `opsz` axis otherwise picks its optical size from the font size.
     */
    readonly fontVariationSettings?: string;
}
/** Ink and surface colors for one polarity. */
export interface GrokPalette {
    readonly bg: {
        /** Page background. */
        readonly base: string;
        /** A soft surface a step off the page: a held slot on the calendar. */
        readonly subtle: string;
        /** A surface that sits above the page: a chip in a chart, a popover. */
        readonly elevated: string;
    };
    readonly text: {
        readonly primary: string;
        /** Ink at 60%: summaries, table label column, details. */
        readonly secondary: string;
        /** Ink at 40%: captions, markers, axes, the rest of a chart. */
        readonly tertiary: string;
        /** Text on a checked control. */
        readonly onColor: string;
        /** Text on `fill.primary`: a filled button's label. */
        readonly onPrimary: string;
        readonly accent: string;
        readonly success: string;
        /** Only a genuinely bad status word; neutral states stay in neutral ink. */
        readonly warning: string;
        readonly danger: string;
        /**
         * Deep step of each tone's hue (`data/blue/5`, `data/green/5`,
         * `data/yellow/5`, `data/red/5`): body text inside a box tinted with the
         * matching `fill.*Subtle`, under a title in `accent` / `success` /
         * `warning` / `danger`. The ramp flips in dark so the step stays legible.
         */
        readonly accentDeep: string;
        readonly successDeep: string;
        readonly warningDeep: string;
        readonly dangerDeep: string;
    };
    readonly fill: {
        /** Solid ink fill. */
        readonly primary: string;
        /** `primary` under the pointer. */
        readonly primaryHover: string;
        /** Neutral 9% (light) / 17% (dark) tint: callouts, chart tracks, the box of a field, a pick or a quiet button. */
        readonly secondary: string;
        /** `secondary` under the pointer: neutral 15% (light) / 28% (dark). */
        readonly secondaryHover: string;
        /**
         * Ink at 6% (light) / 8% (dark): the wash under the pointer on an
         * interactive block that paints nothing at rest, such as a row of link
         * cards or an entry in the table of contents.
         */
        readonly hover: string;
        /** `hover` while the block is pressed: ink at 9% (light) / 12% (dark). */
        readonly pressed: string;
        readonly accent: string;
        readonly controlChecked: string;
        /**
         * Each tone's hue at the same 9% (light) / 17% (dark) as `secondary`
         * (`fill/accent-subtle`, `fill/success-subtle`, `fill/warning-subtle`,
         * `fill/danger-subtle`): the box of a toned callout or a tinted mark.
         */
        readonly accentSubtle: string;
        readonly successSubtle: string;
        readonly warningSubtle: string;
        readonly dangerSubtle: string;
    };
    readonly border: {
        /** 5%: hairline rows. */
        readonly subtle: string;
        /** 10%: calendar hour lines. */
        readonly weak: string;
        /** 15%: link cards. */
        readonly default: string;
        /** 30%: unchecked checkbox. */
        readonly strong: string;
        /** 40%: the ring on a focused control. */
        readonly focus: string;
    };
}
/**
 * Grok Bot data colors for data marks only: bars, columns, lines, points,
 * areas, slices, funnel bands, and legend swatches. Text never takes these;
 * labels, values, ticks, and legend names stay on the neutral `text` tokens.
 * The one exception the design draws is the title on a tinted calendar
 * event, which takes `blue5`.
 *
 * Three series hues and a gray tail, step 3 of the design's `Data Colors`
 * ramps, the same in light and dark. A single series uses the blue ramp: the
 * marks that matter at step 3, the rest at step 1, and the ramp flips in dark
 * so step 1 stays the quiet one. Red is never a series color; it means danger.
 *
 * The document renderer keeps its own copy of these values.
 */
export interface GrokDataViz {
    /**
     * Series colors in order: blue, yellow, cyan. Series 0 is the default data
     * color. Past three series, fold the tail into `other` and label it
     * directly; never cycle.
     */
    readonly categorical: readonly string[];
    /** Gray for "Other", the rest, comparison baselines, and de-emphasized marks. */
    readonly other: string;
    /** Red, reserved for negative values and danger; not in the rotation. */
    readonly negative: string;
    /** The non-emphasized marks of a single series: step 1 of the blue ramp. */
    readonly singleSeriesRest: string;
    /** Alpha hex suffix for an area under a line: `${color}${areaAlpha}`, the design's data tint (16% light, 24% dark). */
    readonly areaAlpha: string;
    /** Alpha hex suffix (25%) for a funnel's previous-step band: `${color}${bandAlpha}`. */
    readonly bandAlpha: string;
    /**
     * The design's `data/blue/tint`: step 3 of the blue ramp at the data tint
     * (16% light, 24% dark), the fill of a calendar event. Equal to
     * `${categorical[0]}${areaAlpha}`, pinned here under its own name.
     */
    readonly blueTint: string;
    /** The design's `data/blue/5`, the strong end of the blue ramp: the label on a tinted calendar event. */
    readonly blue5: string;
    /** Blue ramp, quiet to strong, for ordered values (heatmaps, choropleths). */
    readonly sequential: readonly string[];
    /** Red, neutral, blue: below and above a midpoint. */
    readonly diverging: readonly string[];
}
/** The page's weights; `regular` is 425 only for the brand variable face on a Mac. */
export type GrokWeightScale = {
    readonly regular: 400 | 425;
    readonly medium: 500;
    readonly semibold: 600;
};


---

# Helper file: sdk/watch-card.d.ts

import type { JSX } from "react";
export interface WatchCardProps {
    /** The offer, in the bot's voice: `"Not ready? I can watch these."`. */
    title: string;
    /** What watching does, in a line: `"I'll text you when one drops in price."`. */
    detail?: string;
    /** The button's word. `"Watch"` by default. */
    label?: string;
    /** The text the button fills the reply with: `"Watch these four lamps and text me when one drops"`. */
    reply: string;
}
/**
 * NOT AVAILABLE unless your instructions name `WatchCard`. Its button is a
 * `ReplyButton`, which works only on a host that delivers replies; the
 * desktop and phone apps do not, so there the button renders disabled and
 * `WriteCanvas` refuses a page that imports it. Make the offer in text
 * instead (a `Callout` such as "Want me to keep an eye on these? Just ask.").
 *
 * Where it is available: the offer to keep an eye on something for the
 * reader, as a raised card with a bell, the offer and what watching does,
 * and a Watch button that opens the reader's messenger with `reply` filled
 * in, for them to send.
 *
 * @kitUnlisted Only a host whose prompt lays out consumer pages teaches it.
 */
export declare function WatchCard(props: WatchCardProps): JSX.Element;


---

# Helper file: sdk/width.d.ts

import type { CSSProperties } from "react";
/**
 * A page has one width, chosen on the `Page` and shared by every block in it.
 * `column` is the reading measure for a report or memo; `wide` grows with the
 * window up to a cap, for a dashboard, a wide table, a board, or a diagram;
 * `full` spans the page. On a phone every width is the one column.
 */
export type PageWidth = "column" | "wide" | "full";
