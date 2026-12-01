---
name: consumer-pages
description: "Layouts and starter pages for a page a person reads for their own life: a trip, a road trip, a day out, a date night, an event or party, a recipe, a how-to guide, a packing list, a gift guide or a weekly plan. Read it after the canvas skill, before your first WriteCanvas of such a page; where the two differ on how the page looks, this one wins for that page. Not for work pages such as reports, dashboards or status pages."
---

# Consumer pages

A consumer page is one a person reads for their own life: a trip, a party, a recipe. It is read on a phone as often as on a screen, it is used on the day as much as it is read once, and its photos are part of the answer. The canvas skill still holds for everything else: when to write a Page, the file rules, the kit reference, what a page never is, and how you reply. This skill adds a layout and a starter page per genre, and changes how the page looks, for that page only. A work page (a report, a dashboard, a status page, research for a decision at work) is not a consumer page: build it from the canvas skill alone.

## Pick a genre

- **Trip or itinerary**: a trip based in one place, a weekend away or a city break, with times across several days.
- **Road trip or multi-city trip**: a trip that moves on each day: a road trip, a rail trip or a tour of several cities.
- **Day trip**: one day out and back, from home or from where they are staying.
- **Restaurant or date night**: an evening out built around one restaurant.
- **Event or party plan**: a party, a wedding, a dinner, a trip with friends: one occasion and who does what.
- **Recipe**: a dish to cook or bake, with ingredients and a method.
- **Step-by-step guide**: how to do, make or fix something by hand that is not cooking, with steps they follow along with.
- **Packing list**: what to pack or bring for a trip or an occasion.
- **Gift guide**: gift ideas for one person or an occasion, when they asked for a Page or the ideas are kinds of things. Specific products to buy go in the chat as product cards, as the canvas skill says.
- **Weekly plan**: a week of something repeated, such as workouts, meals or study, day by day.

Read the genre's layout below, then Read its starter page before your first `WriteCanvas` and keep its order. Build each page from its starter, never by copying an earlier page in this chat, which may follow an older layout. Every value in a starter is a stand-in for its own made-up example: replace each with this page's, never carry a name, a time, an amount or a sentence from a starter onto a page, and leave out any value or section you have nothing for (never an empty one or a placeholder). An ask that fits no genre here is built from the canvas skill alone.

**Write the page first.** Your first `WriteCanvas` comes from what you already know and what they told you. A web search, a map or a site's own page may fill a value the look leaves open, but a lookup is optional and never holds up the page: write the page first with that value marked to confirm, never wait or retry before writing, and update the page when a lookup comes back.

**Wording you may reuse.** These phrases are the skill's own, so use them as they are: `Date not set`, `Dates not set`, `As of <date>`, `Nothing bought yet, as of <date>`, `Ticked: packed as of <date>`, `Confirm before you go`, `Not booked yet`, `Not bought yet`, `Not checked yet`, `Check times the day before`, `Check the last train back before you go`, `Book ahead`, `Order ahead`, `Running late`, `When to stop`, `Don’t forget`, `What it’s known for`, `Getting there`, `Where to stay`, `Before the night`, `The evening`, `The day`. The closing line's caveats: `Times and prices can change.`, `Train times and prices can change.`, `Drive times are without stops and can change with traffic.`, `Menus and hours can change.`, `Prices can change.`, `Typical weather for the month; it changes fast.`, `A starting plan, not medical advice.` Everything else on a page is written for that page.

## The look

- **What they need first.** The page opens with its title, then a `PageMeta` line of the when, where and how many they told you, such as `3 nights · Fri, Apr 10 to Mon, Apr 13 · 2 travelers`, in place of the summary paragraph. Leave `summary` off the `Page`.
- **Only what they told you.** A date, a price, an address, opening hours, a timetable time (a train, a boat, a last entry), a dress code, a deadline or a forecast appears only when they gave it or a tool returned it this turn. Otherwise look it up when a search works, or show it as something to confirm (`Date not set`, `Confirm before you go`); never fill it from memory or choose one to fill the slot. A time you suggest for their plan is fine, and so is what you know in general (a recipe's oven, how long a walk or a drive takes, the typical weather for a month).
- **A photo of where it goes.** A trip, an event or a guide may open on a photo of the place, the venue or the finished thing: a `PageHero` holding a `Gallery`, first in the `Page`, with the place as its `eyebrow`; the title and `PageMeta` follow it. Usually one: a second hides behind a swipe. Only photos of the real place or thing, never a stock or generated picture.
- **Times lead.** Anything that happens at a time is a `Rows` row with the time as its `lead`, one `Section` per day headed by the weekday and date when they gave dates (`Saturday, Apr 11`), else by its number (`Day 2`). With no start time, count from what anchors the day (`2 hr before`, `Arrival`). Every time is local to the place it happens. A procedure is `Steps`.
- **Facts as Properties.** Where, when, what to bring: one `Properties`, label and value, never a paragraph. An address is a `TextLink` to its map. It draws a hairline between its rows and spaces them itself, so never add a `Divider` or margins between them.
- **Only what they booked is booked.** A flight, a booking reference or a `Booked` status appears only when they gave it to you or a connector returned it. For a trip that is only planned, leave out flights and booking lines, suggest where to stay only when they asked (an area or a place and why), and say what to book ahead in the row's `detail`.
- **One thing not to miss.** The single thing that goes wrong if they miss it is one `Callout` with a `lead` in a few words; at most two on a page.
- **Warnings first.** A warning they must read before they start (a safety risk, a case where they should not go ahead or need another method) is a `Callout` before the steps, never after them or in the `Footnote`.
- **Checklists record status.** A `Checklist` shows what is done as of writing, and the reader cannot tick it: a `caption` says as of when (`As of <date>`), on its `Section` or on the first of several lists of one kind, and the page never tells them to tap or tick. A list with nothing to track is a `BulletList`. A shopping list is one product per line, its amount as `meta`.
- **Links at the end.** Tickets, maps, menus and timetables go in `LinkCards` at the end. A booking's or a venue's own page is a `LinkButton` with `variant="text"` under its `Properties`. Never write a raw `<a>`.
- **A closing line.** End the page with a `Footnote` of up to three short sentences: first `Made by Grok Bot on <today's date>.`, written `Found by Grok Bot on <today's date>.` instead when a search or a connector this turn returned something on the page; then a credit for the photos and for any recipe or guide you followed, then one caveat on what may change, such as `Times and prices can change.` A caveat that changes what they do is a `Callout` instead.
- **A phone first.** Keep the default `column` width, no `TableOfContents`, and at most about six sections. Days do not count toward the six; a trip longer than five days groups its days by place.
- **Vertical by default.** The page reads top to bottom, one block under the next. Say each fact once, except the two or three they will look up on the day, which `Metrics` repeats from their rows.
- **Numbers set alike.** Within a page, prices all show cents or none do: `$45` beside `$120`, never beside `$120.00`. Write counts as numerals (`3 nights`, `9 guests`), and a space between a number and its unit (`250 g`, `12 km`, `40 min`).
- **Typeset text.** Write curly quotes and apostrophes (`“ ”`, `’`), the ellipsis character `…`, and an en dash for a range (`Mar 12–15`, `$200–600`).

### Where this differs from the canvas skill

These relax the canvas skill's Look, Shape and Copy rules for a consumer page only; every other rule there still holds.

1. The canvas skill opens a page with its title and a summary paragraph. Here the page may open with a `PageHero` above the title, `PageMeta` takes the summary's place, and `Footnote` closes the page.
2. The canvas skill keeps `Image` for what the kit cannot draw. Here photos of the place, the venue or the finished thing are part of the answer.
3. The canvas skill allows a generated image or any picture from the web. Here every photo is of the real place, product or dish, from its own page, its shop's or maker's page, or Wikimedia Commons; never a stock or generated picture, and none when no such photo exists.
4. The canvas skill says never to resize or compress a picture yourself. Here, only after an upload answers `too_large`, shrink that photo once as Photos and site marks says.
5. The canvas skill wants every row to wrap, never to scroll sideways. Here a `Gallery` and a photo-only `PhotoStrip` swipe through photos; they are the only rows that may.
6. The canvas skill keeps `Metrics` from opening a section. Here a page may show up to three facts they look up on the day in `Metrics` right under its `PageMeta`.
7. The canvas skill writes a source's web address in the sentence that names it. Here no web address appears in a sentence, a `Callout`, a row or the `Footnote`: name the source in words and put its link in `LinkCards`.
8. The canvas skill bans logos. Here a site's own small mark may lead a `LinkButton`, `TextLink` or `LinkCards` link to that site (`mark`); no logo anywhere else.

Still never: cards, badges or pills of your own, emojis, gradients, a color of your own, countdown or urgency copy, a Buy or Pay button, or a field for a card or payment.

## Photos and site marks

For each photo, download it with curl in `Shell` and upload it with `WriteCanvasAsset`, then pass the `asset:<name>` it returns. A place's photos come from its own page or Wikimedia Commons; a product's from its shop's or maker's own product page; a dish's from the recipe's own source or Wikimedia Commons. A page holds twenty uploads in all, photos and site marks together, and drops any past that. When something has no photo of its own, leave its photo out.

Every link out shows its site's own mark, for up to six sites. Download it with `curl -fL` from the site's own `https://<domain>/favicon.ico` first, with the site's own domain such as `apple.com`; when that download fails or the upload refuses it (an `.ico` file is not a picture type it takes), download it with `curl -f "https://www.google.com/s2/favicons?domain=<domain>&sz=64"` instead, keeping the quotes, and when that fails too leave that site's mark out. Upload it once per site, and pass that one `asset:<name>` as the `mark` of every `LinkButton`, `TextLink` and `LinkCards` link to that site.

- **Sharp at full width.** A photo that spans the page needs a source at least 1600 px wide; a thumbnail a search result or a listing shows is too small and reads blurred on a phone. Take the largest the source offers.
- **Wikimedia Commons.** For a photo from Wikimedia Commons, download its 1920 px thumbnail (`https://upload.wikimedia.org/wikipedia/commons/thumb/<a>/<ab>/<File>/1920px-<File>`), or the original file (`…/commons/<a>/<ab>/<File>`) when it is smaller than that, never a 2xx to 500 px thumbnail, and credit its author and licence in the caption or the `Footnote`.
- **Landscape on top.** A `Gallery` crops its photos to 360 px tall unless you set `height`; in the `PageHero` a page opens with, set `height` to 220 to 240 so the title still shows on a phone, and pick a landscape photo.
- **Beside what it shows.** Put a photo next to the text about its place: set apart, photos read as decoration and it is hard to tell what each one shows. A day's photo is usually an `Image` near where the day mentions the place: `<Image src="asset:<name>" alt="…" caption="Gull Island" />`. Give it a `caption` naming what it shows, unless it sits right under the line that names it. Use each photo once. Leave `height` off so it shows whole: a set height crops or shrinks it into a thin band. A `PhotoStrip` or a `Gallery` fits photos of no one day or section, or several good photos of one place.
- **Uploads, never inlined.** Pass a photo only as the `asset:<name>` its upload returns. Never paste a photo into the source as base64 or a `data:` URL; that is only for an icon under 64 px.
- **Too large.** Upload a photo as you downloaded it. Only when an upload answers `too_large` (over 5 MB), shrink that photo to 2560 px on its long edge at JPEG quality 85 in `Shell` and upload that.

## The consumer page blocks

`PageHero`, `Gallery`, `PhotoStrip`, `LinkButton`, `TextLink`, `PageMeta` and `Footnote` import from `grok/canvas` like any block. They are not in the kit reference, so their props are here.

- `PageHero` holds the photos a page opens with, and draws them above the page's title when it is the `Page`'s first block: `<PageHero eyebrow="Saltmere"><Gallery photos={[…]} /></PageHero>`. Optional `eyebrow` (the place or venue).
- `Gallery` swipes through one item's photos, one at a time with a dot each: `photos={[{ src, alt }]}`, `src` an `asset:<name>`, up to eight; optional `height` (px, 360 by default). One photo shows alone.
- `PhotoStrip` is a row of photos that scrolls sideways: `items={[{ image, alt }]}`, `image` an `asset:<name>`. On these pages it holds photos only, never a `title`, price or store. Optional `tileWidth` (px, 150 by default). Its `Section`'s `caption` names the photos in order.
- `LinkButton` is a link out whose words end in an arrow: `label` (`"See rooms"`, `"Book a table"`), `href`, and always `variant="text"`, which draws the words alone in the link color.
- `TextLink` is linked words inside a `Properties` value, with the arrow: `<TextLink href="…">Map of the old town</TextLink>`.
- `PageMeta` is the when, where and how-many line right under the title: `<PageMeta>3 nights · 2 travelers · Dates not set</PageMeta>`. Put it first in the `Page`, or right after a `PageHero`.
- `Footnote` is the closing line, centered and quiet: `<Footnote>Made by Grok Bot on Mar 28. Times and prices can change.</Footnote>`. Put it last in the `Page`. A `LinkButton`, a `TextLink` and a `LinkCards` link also take `mark`, the site's mark as `asset:<name>`.

## Genres

### Trip or itinerary

Open on a photo of where it goes, usually one. A photo of a place on the way goes near where its day mentions the place; not every day needs one. Every place on the page is one you know is real; never list a place you are unsure exists. A `PageMeta` of what they told you of nights, dates and travelers. Up to three `Metrics` only for facts they will check on the day that they gave or a tool returned, such as the forecast for their dates; otherwise none. The one thing they must do before they go is a `Callout` with a `lead`, above the days. Each day is a `Section` headed by its weekday and date when they gave dates, else `Day 1`, `Day 2` with what the day is about, holding `Rows` whose `lead` is the time (`9:30 AM`, or `Morning` when there is none), `title` what happens and `detail` how to get there or what to know, such as `book ahead`. A leg with several moves (the airport to the hotel, a day trip's trains) is `Steps` under that day's rows. Where to stay appears only when they asked: a `Properties` of the area or the place and why, with a text `LinkButton` to places to stay. When cost matters to them, give a rough range per day and say it is an estimate. Tickets, maps and timetables go in `LinkCards` at the end.

Starter: `~/agent-data/managed-skills/skills/consumer-pages/templates/travel-itinerary.canvas.tsx`

### Road trip or multi-city trip

Open on a photo of the road, usually one. A photo of a stop goes near where its day mentions the stop; not every day needs one. Every stop and every place they sleep is one you know is real. Up to three `Metrics` give the totals (distance, hours driving, the longest day), and the road or rail warning that can change the route is the `Callout`, above the days. Each day is a `Section` headed by its date, or its day number when they gave no dates, and its leg (`Day 2 · Fallowby to Tarn Head`), holding a `Properties` of the drive and the town they sleep in, then `Rows` of the stops with the time as `lead`. Road conditions and booking pages go in `LinkCards` at the end.

Starter: `~/agent-data/managed-skills/skills/consumer-pages/templates/road-trip.canvas.tsx`

### Day trip

Open on one photo of the place. One day is one timeline: no day headings. Up to two `Metrics` only for figures they gave or a tool returned this turn, such as the journey each way from a timetable; otherwise none. Getting there is a `Properties` of out, back and the ticket; a departure, a last train or a fare comes only from them or a timetable a tool returned this turn, else the value says to check it (`Check the last train back before you go`), never a time from memory. The day is one `Rows` with the time as `lead`. What to bring is a `BulletList`, a reason after a comma where it is not obvious.

Starter: `~/agent-data/managed-skills/skills/consumer-pages/templates/day-trip.canvas.tsx`

### Restaurant or date night

Open on a photo of the room. The restaurant is one you know is real. Its street address, hours, prices and how it takes bookings come only from them or a tool this turn, such as a search of its own site; without one, that `Properties` row says what to confirm (`Confirm before you go`). A `PageMeta` gives the day and who it is for, as they told you. The table is a `Properties` (where, how to book, getting there) with the booking page as a text `LinkButton` under it; when they told you their booking, its time and reference go there and the dinner's row says `Booked`. The evening is `Rows` with the time as `lead`. What to order is a short `BulletList` of what it is known for, with no prices unless a tool returned its menu this turn. What happens if they run late is the `Callout`.

Starter: `~/agent-data/managed-skills/skills/consumer-pages/templates/date-night.canvas.tsx`

### Event or party plan

A `PageMeta` gives the date, the time and the guest count they told you; a date or a time they did not give is `Date not set`, never one you chose. Where, and the menu when there is one, are `Properties` right under it; a dress code, an RSVP date or who brings what appears only when they raised it. A plan for the one thing that could go wrong (rain, an allergy, a late arrival) is a `Callout` with a `lead`. The run of the night is `Rows` with the time as `lead`; with no start time, count from the guests' arrival (`3 hr before`, `Arrival`, `+30 min`). What to buy is a `Checklist`, one product per line with its amount as `meta`, grouped by where they buy it when the list is long. What to do before the night is a `Checklist` with when as `meta`, make-ahead jobs first. Menus, a gift list or the venue's page go in `LinkCards` at the end.

Starter: `~/agent-data/managed-skills/skills/consumer-pages/templates/event-plan.canvas.tsx`

### Recipe

Open on a photo of the finished dish when the recipe's own source has one, or Wikimedia Commons has one of that dish. A `PageMeta` gives the yield, the total time and how hard it is, and up to three `Metrics` what they check while cooking (hands-on time, the oven, the bake), each a figure, never a word such as `Medium`. The ingredients are a `BulletList` in a “You’ll need” `Section`, each with its amount, so they shop and weigh from one list; a dish in parts (a sauce, a topping) takes one list per part. The method is `Steps`: a few words of title and one line of how, each step one action, in the order they do them. One tip that saves the dish is a `Callout` after the steps.

Starter: `~/agent-data/managed-skills/skills/consumer-pages/templates/recipe.canvas.tsx`

### Step-by-step guide

Open on a photo of the finished result when you have one. A `PageMeta` gives the time it takes, how hard it is and when to do it. What to have within reach is a `BulletList` in a “You’ll need” `Section`. A safety warning, a case where they should not go ahead, or one that needs another method (a cracked battery, a hybrid car) is a `Callout` before the steps, so they read it first; with none, the one mistake that undoes the job goes there. The method is `Steps`, each step one action in the order their hands do them. When it may not work, what to do next is a short `Section` after the steps. A step-by-step guide whose steps are hard to picture from words alone (folding origami, tying a knot, assembling furniture, a technique) shows one step at a time, in this order: a `Stepper`, which draws "Step 3 of 12" with the back and next chevrons side by side; then that step's drawing; then its title and one or two lines on how. The stepper leads so it stays put while the steps below it change length; draw every step in one `<svg>` with the same `viewBox` and `width="100%"`, so the drawing keeps its size from step to step. Draw each step so what changed from the last one stands out, and show each move with an `SvgArrow` inside the `<svg>` from the point that moves to where it lands (`<SvgArrow from={[250, 80]} to={[180, 180]} />`, `bend` for which way it arcs, `0` for straight). Never draw an arrow or an arrowhead yourself, or a `<marker>`. Keep the step in `App` itself, never in a helper component, so every `Section` stays the `Page`'s own child; steps count from 1: `const [step, setStep] = useState(1);` and `<Stepper step={step} count={12} onChange={setStep} />`. Stroke the drawing in `theme.text.primary` from `useGrokTheme()`, never `black`; `SvgArrow` colors itself. What to have ready (materials, time, a tip) comes before the stepper, and every step listed as `Steps` after the drawing and its words, so the whole procedure can be read at a glance. A guide of a few steps that read clearly as words stays a `Steps` list.

Starter: `~/agent-data/managed-skills/skills/consumer-pages/templates/guide.canvas.tsx`

### Packing list

A list to work through, so no photos. Up to three `Metrics` give the typical conditions that decide what goes in (temperatures, daylight, rain), only when they named the place and the month; otherwise none. The one thing they cannot buy there is the `Callout`. Each group (clothes, gear, documents) is a `Section` holding a `Checklist`, a count or a reason as `meta`, anything they told you they have already packed ticked and the first group's caption saying as of when.

Starter: `~/agent-data/managed-skills/skills/consumer-pages/templates/packing-list.canvas.tsx`

### Gift guide

The gifts' photos, each from its shop's or maker's own product page, are one photo-only `PhotoStrip` under the `PageMeta`. Every gift is a kind of thing you know real shops sell. The `PageMeta` says who it is for, the budget and the date. Each budget is a `Section` of `Rows` headed by its range: the gift as `title` and why it suits this person as `detail`, with its price as `meta` only when a tool returned it this turn; never cards or badges here. The last day to order for delivery in time is the `Callout`. Where to buy goes in `LinkCards` at the end, because a Page has no Buy.

Starter: `~/agent-data/managed-skills/skills/consumer-pages/templates/gift-guide.canvas.tsx`

### Weekly plan

The `PageMeta` gives the week's dates and who it suits. Up to three `Metrics` give the totals. The whole week is a two-column `Table`, one row per day, rest days saying so. When to stop or swap is the `Callout`, after the week and before the sessions, so they read it first. Each session or meal that repeats is a `Section` named for when it happens, holding `Rows` with the amount as `lead` (`3 × 8`, `200 g`), the thing as `title` and one cue as `detail`. What is done so far is a `Checklist` whose caption says as of when.

Starter: `~/agent-data/managed-skills/skills/consumer-pages/templates/weekly-plan.canvas.tsx`

---

# Helper file: templates/date-night.canvas.tsx

import { BulletList, Footnote, Gallery, LinkButton, Page, PageHero, PageMeta, Properties, Rows, Section } from "grok/canvas";

// An example for a made-up restaurant: every name and figure here is invented for it. Never copy one onto a page.
// Why these blocks:
// - Properties for the table: where it is, how to book it and how to get there. Its street address, hours and prices come only from them or a tool this turn; with neither, a row says what to confirm.
// - LinkButton under it: the restaurant's own page in one tap; a booking they made would add its reference here.
// - Rows with times: the evening around the table, before and after, as a suggested plan.
// - BulletList: what it is known for, so they don't read the menu at the table. No prices: none came from a tool.

export default function App() {
  return (
    <Page title="Friday at Marrow & Vine">
      <PageHero eyebrow="Eastbank">
        <Gallery height={220} photos={[{ src: "asset:dining-room.jpg", alt: "A bright dining room with a long bar and pale brick walls" }]} />
      </PageHero>
      <PageMeta>Friday · 2 people · Eastbank</PageMeta>
      <Properties
        items={[
          { label: "Where", value: "Marrow & Vine, Eastbank" },
          { label: "Book", value: "Not booked yet" },
          { label: "Hours", value: "Confirm before you go" },
          { label: "Getting there", value: "The river bus to Eastbank pier" },
        ]}
      />
      <LinkButton label="Marrow & Vine’s site" href="https://www.example.com/marrow-and-vine" variant="text" mark="asset:example-restaurant.png" />
      <Section heading="The evening">
        <Rows
          rows={[
            { lead: "7:20 PM", title: "A drink on the pier" },
            { lead: "8:05 PM", title: "Dinner at Marrow & Vine" },
            { lead: "10:15 PM", title: "Walk the river path home", detail: "Lit all the way" },
          ]}
        />
      </Section>
      <Section heading="What it’s known for">
        <BulletList
          items={[
            "Bone marrow on toast to start",
            "Slow-cooked lamb shoulder",
            "A cheese plate instead of pudding",
          ]}
        />
      </Section>
      <Footnote>Made by Grok Bot on May 18. Photo by Ana Example, CC BY-SA. Menus and hours can change.</Footnote>
    </Page>
  );
}


---

# Helper file: templates/day-trip.canvas.tsx

import { BulletList, Footnote, Gallery, LinkCards, Page, PageHero, PageMeta, Properties, Rows, Section } from "grok/canvas";

// An example for a made-up city: every place, time and figure here is invented for it. Never copy one onto a page.
// Why these blocks:
// - Properties for getting there: out, back and the ticket, each written once, saying what to check. The journey time, a departure or a last train is a timetable fact, so with no timetable from a tool this turn none is here; no Metrics either.
// - Rows with times: one day, so one timeline and no day headings. The times are a suggested plan.
// - BulletList: what to bring. Nothing on it tracks a status, so it is not a Checklist.

export default function App() {
  return (
    <Page title="A day in Kelbridge">
      <PageHero eyebrow="Kelbridge">
        <Gallery height={220} photos={[{ src: "asset:kelbridge-terrace.jpg", alt: "A curved stone terrace above a lawn on a sunny day" }]} />
      </PageHero>
      <PageMeta>Saturday · from Harlow Central · 2 people</PageMeta>
      <Section heading="Getting there">
        <Properties
          items={[
            { label: "Out", value: "Harlow Central to Kelbridge · Check times the day before" },
            { label: "Back", value: "Check the last train back before you go" },
            { label: "Tickets", value: "Not bought yet" },
          ]}
        />
      </Section>
      <Section heading="The day">
        <Rows
          rows={[
            { lead: "10:15 AM", title: "The old baths", detail: "Book ahead" },
            { lead: "12:45 PM", title: "Lunch in the market hall", detail: "Two minutes from the abbey" },
            { lead: "2:20 PM", title: "The crescent and the gardens", detail: "Uphill from the market hall" },
            { lead: "4:10 PM", title: "The rooftop pool", detail: "Book ahead" },
          ]}
        />
      </Section>
      <Section heading="Bring">
        <BulletList
          items={[
            "Swimsuit, for the rooftop pool",
          ]}
        />
      </Section>
      <Section heading="Links">
        <LinkCards
          links={[
            { title: "Train times", site: "Example Rail", href: "https://www.example.com/rail", mark: "asset:example-rail.png" },
            { title: "Old baths tickets", site: "Kelbridge Baths", href: "https://www.example.com/kelbridge-baths", mark: "asset:example-baths.png" },
          ]}
        />
      </Section>
      <Footnote>Made by Grok Bot on Jun 1. Photo by Ana Example, CC BY-SA. Train times and prices can change.</Footnote>
    </Page>
  );
}


---

# Helper file: templates/event-plan.canvas.tsx

import { Checklist, Footnote, LinkCards, Page, PageMeta, Properties, Rows, Section } from "grok/canvas";

// An example: every name and figure here is invented for it. Never copy one onto a page.
// Why these blocks:
// - PageMeta: only what they told you. They gave the guest count and the place, not a date or a time, so the meta says the date is not set and the night's times count back from when guests arrive.
// - Properties: where and the menu they chose. No dress code, RSVP date or who-brings-what: they did not raise them.
// - Rows, time as the lead: the run of the night.
// - Checklist to buy: one product per line, its amount for this menu and this many guests as the meta. The caption says as of when, because the reader cannot tick a box.
// - Checklist to do: what the host does before the night, make-ahead first, with when as the meta.

export default function App() {
  return (
    <Page title="Ren’s farewell dinner">
      <PageMeta>Date not set · 9 guests</PageMeta>
      <Properties
        items={[
          { label: "Where", value: "At home" },
          { label: "Menu", value: "Saffron fish stew, warm flatbreads, rhubarb fool" },
        ]}
      />
      <Section heading="The evening">
        <Rows
          rows={[
            { lead: "4 hr before", title: "Make the fool" },
            { lead: "90 min before", title: "Start the broth", detail: "Saffron, fennel and tomatoes" },
            { lead: "Arrival", title: "Guests arrive", detail: "Flatbreads in the oven as the doorbell goes" },
            { lead: "+20 min", title: "Fish into the broth", detail: "Six minutes, then straight to the table" },
            { lead: "+1 hr 10 min", title: "Rhubarb fool", detail: "Straight from the fridge" },
          ]}
        />
      </Section>
      <Section heading="Shopping" caption="Nothing bought yet, as of Apr 20">
        <Checklist
          items={[
            { text: "Firm white fish fillets", meta: "1.6 kg" },
            { text: "Fennel bulbs", meta: "3" },
            { text: "Saffron", meta: "1 pinch" },
            { text: "Forced rhubarb", meta: "700 g" },
            { text: "Double cream", meta: "600 ml" },
            { text: "Flatbreads", meta: "12" },
          ]}
        />
      </Section>
      <Section heading="Before the night" caption="As of Apr 20">
        <Checklist
          items={[
            { text: "Poach the rhubarb", meta: "Two days before" },
            { text: "Order the fish", meta: "Three days before" },
            { text: "Ask about allergies", meta: "This week" },
          ]}
        />
      </Section>
      <Section heading="Links">
        <LinkCards
          links={[{ title: "Rhubarb fool recipe", site: "Example Kitchen", href: "https://www.example.com/rhubarb-fool", mark: "asset:example-kitchen.png" }]}
        />
      </Section>
      <Footnote>Made by Grok Bot on Apr 20.</Footnote>
    </Page>
  );
}


---

# Helper file: templates/gift-guide.canvas.tsx

import { Callout, Footnote, LinkCards, Page, PageMeta, PhotoStrip, Rows, Section } from "grok/canvas";

// An example: every name and shop here is invented for it. Never copy one onto a page.
// Why these blocks:
// - PageMeta: who it's for, the budget and the date, the three things that shape the list.
// - PhotoStrip: the gifts at a glance, photo only, each from its shop's own product page.
// - Rows per budget: the gift as the title and why it suits them as the detail. A price is meta only when a tool returned it this turn; none did here, so the budget heading carries the range.
// - Callout: when to order for delivery in time.
// - LinkCards: where to buy each one, at the end.

export default function App() {
  return (
    <Page title="Gifts for Dad, who loves to cook">
      <PageMeta>6 ideas · $25 to $150 · His birthday, Sat, Sep 12</PageMeta>
      <PhotoStrip
        tileWidth={160}
        items={[
          { image: "asset:steel-pan.jpg", alt: "A dark steel frying pan on a wooden board" },
          { image: "asset:salt-box.jpg", alt: "A small wooden salt box with a swivel lid" },
          { image: "asset:knife-roll.jpg", alt: "A canvas knife roll laid open with four knives" },
        ]}
      />
      <Section heading="Under $50">
        <Rows
          rows={[
            { title: "A wooden salt box", detail: "For the salt he pinches by hand at the stove" },
            { title: "A cookbook on technique", detail: "One that explains why, not only how" },
            { title: "A fine rasp grater", detail: "Lemon zest and hard cheese in seconds" },
          ]}
        />
      </Section>
      <Section heading="$50 to $150">
        <Rows
          rows={[
            { title: "A carbon steel pan, 10 inch", detail: "Sears like cast iron at half the weight" },
            { title: "A waxed canvas knife roll", detail: "For the knives he takes to every family dinner" },
            { title: "A pasta-making class for two", detail: "An evening out, and he keeps the recipes" },
          ]}
        />
      </Section>
      <Callout lead="Order ahead">Delivery dates not checked yet.</Callout>
      <Section heading="Where to buy">
        <LinkCards
          links={[
            { title: "Carbon steel pan", site: "Hearth Supply", href: "https://www.example.com/hearth-pan", mark: "asset:example-hearth.png" },
            { title: "Waxed canvas knife roll", site: "Copper & Ash", href: "https://www.example.com/knife-roll", mark: "asset:example-copper.png" },
          ]}
        />
      </Section>
      <Footnote>Made by Grok Bot on Sep 1. Photos from the shops’ own pages. Prices can change.</Footnote>
    </Page>
  );
}


---

# Helper file: templates/guide.canvas.tsx

import { BulletList, Callout, Footnote, Gallery, Page, PageHero, PageMeta, Section, Steps } from "grok/canvas";

// An example: every name and figure here is invented for it. Never copy one onto a page.
// Why these blocks:
// - PageMeta: how long it takes and how hard it is, before they start.
// - BulletList: what to have within reach, gathered before step one.
// - Callout before the steps: the one mistake that undoes the job, read before they start. A safety warning always goes here, never after the steps or in the Footnote.
// - Steps: one action each, in the order their hands do them.

export default function App() {
  return (
    <Page title="Repot a monstera">
      <PageHero>
        <Gallery height={220} photos={[{ src: "asset:monstera.jpg", alt: "A monstera with split leaves in a terracotta pot" }]} />
      </PageHero>
      <PageMeta>20 min · Easy · Best in spring</PageMeta>
      <Section heading="You’ll need">
        <BulletList
          items={[
            "A pot 5 cm wider than the old one, with a drainage hole",
            "Chunky aroid mix: potting soil, bark and perlite in equal parts",
            "A moss pole or stake, if it leans",
            "Clean scissors and a sheet of newspaper",
          ]}
        />
      </Section>
      <Callout lead="Don’t go too big">A pot much wider than the roots stays wet and rots them; one size up is enough.</Callout>
      <Section heading="Steps">
        <Steps
          steps={[
            { title: "Water the day before", detail: "Damp roots slide free in one piece." },
            { title: "Ease it out", detail: "Tip the pot on its side and squeeze it; never pull the stems." },
            { title: "Loosen the roots", detail: "Tease the outer roots free and snip any that are brown and soft." },
            { title: "Set the depth", detail: "Add mix until the top of the root ball sits 2 cm under the rim." },
            { title: "Fill and firm", detail: "Fill around the sides and press lightly; leave the stem uncovered." },
            { title: "Water through", detail: "Water until it runs out of the hole, then let it drain." },
          ]}
        />
      </Section>
      <Footnote>Made by Grok Bot on Apr 20. Photo by Ana Example, CC BY-SA.</Footnote>
    </Page>
  );
}


---

# Helper file: templates/packing-list.canvas.tsx

import { Callout, Checklist, Footnote, Metrics, Page, PageMeta, Section } from "grok/canvas";

// An example for a made-up island: every place, figure and item here is invented for it. Never copy one onto a page.
// Why these blocks:
// - Metrics: the typical conditions for the place and month they gave, which decide what goes in. With no place or month, no weather.
// - Callout: the one item they can't buy there.
// - A Checklist per group: what is packed as of writing, which the reader cannot tick; the caption says as of when, and meta holds the count.
// - No photos: a list to work through, not a place to see.

export default function App() {
  return (
    <Page title="Skerra in March">
      <PageMeta>5 days · Island loop by car · 1 checked bag each</PageMeta>
      <Metrics
        metrics={[
          { value: "About 3°C", label: "Typical high" },
          { value: "10 hr", label: "Daylight" },
          { value: "Gales", label: "Most weeks" },
        ]}
      />
      <Callout lead="Don’t forget">The Skerra ferry pass; the port office won’t reissue it.</Callout>
      <Section heading="Clothes" caption="Ticked: packed as of Mar 1">
        <Checklist
          items={[
            { text: "Waterproof shell jacket and trousers", done: true },
            { text: "Thermal base layers", meta: "3 sets" },
            { text: "Fleece or down mid-layer" },
            { text: "Wool socks", meta: "5 pairs" },
            { text: "Hat and gloves" },
          ]}
        />
      </Section>
      <Section heading="Gear">
        <Checklist
          items={[
            { text: "Waterproof walking boots", done: true },
            { text: "Swimsuit and quick-dry towel", meta: "For the sea pools" },
            { text: "Head torch" },
            { text: "Car phone mount and charger" },
          ]}
        />
      </Section>
      <Section heading="Documents">
        <Checklist
          items={[
            { text: "Passports", done: true },
            { text: "Car rental confirmation" },
            { text: "Travel insurance details" },
          ]}
        />
      </Section>
      <Footnote>Made by Grok Bot on Mar 1. Typical weather for the month; it changes fast.</Footnote>
    </Page>
  );
}


---

# Helper file: templates/recipe.canvas.tsx

import { BulletList, Callout, Footnote, Gallery, Metrics, Page, PageHero, PageMeta, Section, Steps } from "grok/canvas";

// An example: every name and figure here is invented for it. Never copy one onto a page.
// Why these blocks:
// - Metrics: the hands-on time, the oven and the bake, figures they glance at with floury hands; never a word such as "Medium".
// - BulletList: every ingredient with its amount, so they can shop and weigh from one list.
// - Steps: one action each, numbered, so they find their place again after each pause.
// - Callout after the steps: the one thing that saves the result, where they need it.

export default function App() {
  return (
    <Page title="Custard tarts at home">
      <PageHero>
        <Gallery height={220} photos={[{ src: "asset:custard-tarts.jpg", alt: "A tray of custard tarts with blistered tops" }]} />
      </PageHero>
      <PageMeta>12 tarts · 55 min · Medium</PageMeta>
      <Metrics
        metrics={[
          { value: "25 min", label: "Hands on" },
          { value: "290°C", label: "Oven" },
          { value: "10–12 min", label: "In the oven" },
        ]}
      />
      <Section heading="You’ll need">
        <BulletList
          items={[
            "1 sheet of all-butter puff pastry, 320 g",
            "250 ml whole milk and 3 egg yolks",
            "150 g sugar, 20 g flour, a cinnamon stick and a strip of lemon peel",
            "A 12-hole muffin tin",
          ]}
        />
      </Section>
      <Section heading="Method">
        <Steps
          steps={[
            { title: "Heat the oven", detail: "As hot as it goes, 290°C if it reaches it, with the tin inside." },
            { title: "Roll the pastry", detail: "Roll it into a tight log and cut 12 rounds, 2 cm thick." },
            { title: "Line the tin", detail: "Press each round up the sides with a wet thumb, thinner at the top." },
            { title: "Make the syrup", detail: "Boil the sugar with 80 ml water, the cinnamon and the peel for 3 min." },
            { title: "Make the custard", detail: "Whisk milk, flour and yolks; add the syrup while whisking." },
            { title: "Bake", detail: "Fill each case three-quarters full and bake 10–12 min, until the tops blister." },
          ]}
        />
      </Section>
      <Callout lead="Tip">The tops blacken in spots at full heat; that is the look you want, not a burn.</Callout>
      <Footnote>Made by Grok Bot on Apr 20. Photo by Ana Example, CC BY-SA.</Footnote>
    </Page>
  );
}


---

# Helper file: templates/road-trip.canvas.tsx

import { Callout, Footnote, Gallery, Image, LinkCards, Metrics, Page, PageHero, PageMeta, Properties, Rows, Section } from "grok/canvas";

// An example for a made-up coast: every place, time and figure here is invented for it. Never copy one onto a page.
// Why these blocks:
// - PageMeta: only what they told you; they gave nights and travelers, not dates, so each day is numbered.
// - Metrics: the totals that shape the trip, distance and time at the wheel.
// - A Section per day, headed by the day and the leg, so each day reads as from-to.
// - Properties per day: the drive and where they sleep, the facts they check at a stop.
// - Rows per day, time as the lead: the stops in order, as a suggested plan. An opening or last-entry time is a fact, so it says to check it.
// - Image at the end of a day: a stop on that day's leg, shown where they read about it. Only day 2 has a photo of its own.
// - Callout above the days: the road condition that can change the route.

export default function App() {
  return (
    <Page title="Corran to Port Ellis">
      <PageHero eyebrow="The Westerly Coast">
        <Gallery height={240} photos={[{ src: "asset:cliff-road.jpg", alt: "The coast road winding along high cliffs" }]} />
      </PageHero>
      <PageMeta>3 nights · 2 travelers · Dates not set</PageMeta>
      <Metrics
        metrics={[
          { value: "410 mi", label: "In all" },
          { value: "9 hr", label: "Driving" },
          { value: "175 mi", label: "Longest day" },
        ]}
      />
      <Callout lead="Cliff road closures">The cliff section closes after storms; Westerly Roads posts closures and the inland detour.</Callout>
      <Section heading="Day 1 · Corran to Fallowby">
        <Properties
          items={[
            { label: "Drive", value: "130 mi" },
            { label: "Sleep", value: "Fallowby, by the harbour" },
          ]}
        />
        <Rows
          rows={[
            { lead: "8:40 AM", title: "Leave Corran", detail: "The coast road south through the dunes" },
            { lead: "11:50 AM", title: "Wrenmouth", detail: "Lunch by the lifeboat station" },
            { lead: "3:20 PM", title: "Fallowby sea caves", detail: "Check tide times; the caves flood at high water" },
          ]}
        />
      </Section>
      <Section heading="Day 2 · Fallowby to Tarn Head">
        <Properties
          items={[
            { label: "Drive", value: "105 mi" },
            { label: "Sleep", value: "Tarn Head" },
          ]}
        />
        <Rows
          rows={[
            { lead: "9:10 AM", title: "The arch bridge", detail: "Pull in on the north side" },
            { lead: "Midday", title: "The high cliffs", detail: "Last fuel is at Fallowby" },
            { lead: "2:30 PM", title: "Seal beach", detail: "Free viewpoint off the road" },
          ]}
        />
        <Image src="asset:arch-bridge.jpg" alt="A stone arch bridge over a gorge above the sea" caption="The arch bridge" />
      </Section>
      <Section heading="Day 3 · Tarn Head to Port Ellis">
        <Properties
          items={[
            { label: "Drive", value: "175 mi" },
            { label: "Sleep", value: "Port Ellis" },
          ]}
        />
        <Rows
          rows={[
            { lead: "10:30 AM", title: "Tarn Head lighthouse", detail: "Check the tour times on its site" },
            { lead: "2:50 PM", title: "Merrow old town", detail: "Walk the high street to the pier" },
            { lead: "Evening", title: "Arrive in Port Ellis" },
          ]}
        />
      </Section>
      <Section heading="Links">
        <LinkCards
          links={[
            { title: "Coast road closures", site: "Westerly Roads", href: "https://www.example.com/westerly-roads", mark: "asset:example-roads.png" },
            { title: "Lighthouse tours", site: "Tarn Head Lighthouse", href: "https://www.example.com/tarn-head", mark: "asset:example-lighthouse.png" },
          ]}
        />
      </Section>
      <Footnote>Made by Grok Bot on May 20. Photos by Ana Example, CC BY-SA. Drive times are without stops and can change with traffic.</Footnote>
    </Page>
  );
}


---

# Helper file: templates/travel-itinerary.canvas.tsx

import { Callout, Footnote, Gallery, Image, LinkButton, LinkCards, Page, PageHero, PageMeta, Properties, Rows, Section, Steps } from "grok/canvas";

// An example for a made-up town: every name, time and figure here is invented for the example. Never copy one onto a page, even for a town that sounds alike.
// Why these blocks:
// - PageMeta: only what they told you. They gave three days and two people, not dates, so the days are numbered and no date appears anywhere.
// - Callout above the days: the one ticket that sells out if they wait.
// - Rows per day, time as the lead: they scan down the left edge for "what's next". The times are a suggested plan; a sailing, a bus or a closing time is a fact, so it says to check it.
// - Steps under day 3's rows: a leg with several moves, one move per step.
// - Image at the end of a day: the place that day goes to, shown where they read about it. Day 1 has no photo of its own, so it has none.
// - Properties for the stay: they asked where to stay, so an area and why. No hotel's address or nightly price unless a tool returned it.
// - LinkCards at the end: tickets and timetables, out of the way of the plan.

export default function App() {
  return (
    <Page title="Three days in Saltmere">
      <PageHero eyebrow="Saltmere">
        <Gallery height={240} photos={[{ src: "asset:harbour.jpg", alt: "Fishing boats moored below a row of painted houses" }]} />
      </PageHero>
      <PageMeta>3 days · 2 travelers · Dates not set</PageMeta>
      <Callout lead="Book before you go">The Gull Island boat is small and sells out a few days ahead in summer.</Callout>
      <Section heading="Day 1 · The old town">
        <Rows
          rows={[
            { lead: "Morning", title: "Arrive at Saltmere station", detail: "Harbour, 10 min walk" },
            { lead: "Afternoon", title: "The harbour walls and the fish market", detail: "Market hours: Confirm before you go" },
            { lead: "Evening", title: "Dinner on Quay Street" },
          ]}
        />
      </Section>
      <Section heading="Day 2 · Out on the water">
        <Rows
          rows={[
            { lead: "Morning", title: "Boat to Gull Island", detail: "Check times the day before" },
            { lead: "1:15 PM", title: "Lunch back in town", detail: "Anywhere on the front" },
            { lead: "4:40 PM", title: "Castle Hill", detail: "The ruined keep above the bay" },
          ]}
        />
        <Image src="asset:gull-island.jpg" alt: "A low green island with a white lighthouse" caption="Gull Island" />
      </Section>
      <Section heading="Day 3 · Inland">
        <Rows
          rows={[
            { lead: "10:20 AM", title: "Day trip to Hollin Falls" },
            { lead: "5:10 PM", title: "Back in Saltmere", detail: "Sunset from the end of the harbour wall" },
          ]}
        />
        <Steps
          steps={[
            { title: "Take the valley bus from the station", detail: "Check times the day before" },
            { title: "Get off at Hollin village" },
            { title: "Follow the river path upstream", detail: "Signed from the village green" },
          ]}
        />
        <Image src="asset:hollin-falls.jpg" alt="A waterfall dropping into a wooded pool" caption="Hollin Falls" />
      </Section>
      <Section heading="Where to stay">
        <Properties
          items={[
            { label: "Area", value: "The old town, by the harbour" },
            { label: "Why", value: "Everything on days 1 and 2 is on foot from there" },
          ]}
        />
        <LinkButton label="Places to stay in the old town" href="https://www.example.com/saltmere-stays" variant="text" mark="asset:example-stays.png" />
      </Section>
      <Section heading="Links">
        <LinkCards
          links={[
            { title: "Gull Island boat tickets", site: "Saltmere Boats", href: "https://www.example.com/saltmere-boats", mark: "asset:example-boats.png" },
            { title: "Valley bus timetable", site: "Saltmere Buses", href: "https://www.example.com/saltmere-buses", mark: "asset:example-buses.png" },
          ]}
        />
      </Section>
      <Footnote>Made by Grok Bot on Mar 28. Photos by Ana Example, CC BY-SA. Times and prices can change.</Footnote>
    </Page>
  );
}


---

# Helper file: templates/weekly-plan.canvas.tsx

import { Callout, Checklist, Footnote, Metrics, Page, PageMeta, Rows, Section, Table } from "grok/canvas";

// An example: every date and figure here is invented for it. Never copy one onto a page.
// Why these blocks:
// - PageMeta: the week they gave and who it suits.
// - Metrics: the shape of the week in three numbers.
// - Table: the whole week at a glance, one row per day, rest days saying so.
// - Callout before the sessions: when to stop, read before they start.
// - A Section per session, Rows with the sets as the lead: what to do once they're in the gym.
// - Checklist: the sessions done as of writing, which the reader cannot tick; the caption says as of when.

export default function App() {
  return (
    <Page title="Beginner strength, week 1">
      <PageMeta>Mon, Jun 1 to Sun, Jun 7 · Beginner · Dumbbells and a bench</PageMeta>
      <Metrics
        metrics={[
          { value: "3", label: "Sessions" },
          { value: "40 min", label: "Each" },
          { value: "4", label: "Rest days" },
        ]}
      />
      <Section heading="The week">
        <Table
          columns={["", "Session"]}
          rows={[
            ["Mon", "Session A"],
            ["Tue", "Rest, or a 25-minute walk"],
            ["Wed", "Session B"],
            ["Thu", "Rest"],
            ["Fri", "Session A"],
            ["Sat", "Rest, or a 25-minute walk"],
            ["Sun", "Rest"],
          ]}
        />
      </Section>
      <Callout lead="When to stop">Stop a movement that causes sharp pain; a dull burn in the working muscle is normal.</Callout>
      <Section heading="Session A · Mon and Fri">
        <Rows
          rows={[
            { lead: "3 × 6", title: "Goblet squat", detail: "Elbows inside the knees, chest up" },
            { lead: "3 × 7", title: "Dumbbell bench press", detail: "Lower for two counts" },
            { lead: "3 × 9", title: "One-arm row", detail: "Pull to the hip, not the chest" },
          ]}
        />
      </Section>
      <Section heading="Session B · Wednesday">
        <Rows
          rows={[
            { lead: "3 × 7", title: "Romanian deadlift", detail: "Push the hips back, soft knees" },
            { lead: "3 × 6", title: "Overhead press", detail: "Squeeze the glutes, no arch" },
            { lead: "3 × 25 s", title: "Plank", detail: "One straight line, head to heels" },
          ]}
        />
      </Section>
      <Section heading="Done this week" caption="As of Mon, Jun 1">
        <Checklist
          items={[
            { text: "Session A", meta: "Mon", done: true },
            { text: "Session B", meta: "Wed" },
            { text: "Session A", meta: "Fri" },
          ]}
        />
      </Section>
      <Footnote>Made by Grok Bot on May 31. A starting plan, not medical advice.</Footnote>
    </Page>
  );
}
