---
name: design-signature
description: A design direction and catalogue of interactive web effects - simulated matter the pointer can push, one object carried through the page as a story, a confident code-like voice - each with a build note and a working demo. Use when designing, building or restyling a website, landing page, portfolio, SaaS or app interface that should feel crafted rather than templated, when choosing motion or interaction, when making charts or dashboards feel alive, when designing chat or agent interfaces, or when someone shares sites they like and wants that taste captured.
---

# Design signature

A direction for interfaces that feel built by hand, not generated: physical, responsive, story-led and fast. The principles come first; the catalogue below holds tested ways to carry them out.

**It is a menu, not a checklist.** The brief, the brand and the visitor's task come first. Using none of the patterns is a valid result; breaking the principles is not.

## Principles

1. **Smooth or nothing.** Performance is a pass/fail gate, not one factor among many. A beautiful effect that stutters makes the page worse than having no effect at all. Hold 60 fps on an ordinary laptop, load fast, scale the work down when frames run slow, and cut the effect if it still lags.
2. **Simulated matter, drawn crisply.** Things behave like a physical system: fields, particles, fluids, cloth, springs, weight, friction. Fluid and cloth that answer the hand are among the strongest moments available. It should look like a precise simulation, not a craft object: paper, tape, collage, rubber stamps and hourglasses that sit still read as twee. A hand-drawn look can work, but only if it keeps living (see [sketch-scene-hero](references/sketch-scene-hero.md)).
3. **The pointer is a force.** It pushes, bends and pulls at a local spot, with a little lag, rather than just triggering a hover state.
4. **One thing carries the story.** A single object or substance travels through the page and turns into each next section: particles regrouping, an object carried across every screen, a dive through the picture. No cuts and no plain fades between sections.
5. **Space as navigation.** Where it suits, pages are places: rooms, doors, a desktop, a city, a stack, a depth to travel into. Go all the way: entering the space beats tilting a picture of it.
6. **A confident technical voice.** Code references, mono type, console output, build logs, file-like labels and tilted 45° isometric grids fit well. The point is technical confidence, not nostalgia: retro copied literally (an old desktop, as it was) only gets a smile. Retro rebuilt with fidelity old hardware never had, such as pixel art lit with modern glow, rain and smooth motion, is the target (see [neo-pixel-scene](references/neo-pixel-scene.md)).
7. **Spectacle may stand alone.** An effect does not have to depict the subject. Matching the subject is a bonus; quality and smoothness matter more. A field of small glowing cells that the pointer disturbs is enough on its own; no clever rule is needed behind it.
8. **Show the mechanism.** When a page explains how something works (a rate limiter, permissions, an agent's plan, a conversation's branches), make the mechanism visible and let people operate it. Things that can be grabbed, such as graph nodes, should be.

## Where it applies

- **Marketing sites, portfolios, launches and brand stories:** the place for one large moment and the principles at full strength.
- **Product UI, SaaS apps and dashboards:** usability wins. An effect earns its place only when it explains something: a beam that tips with the seat count, liquid that settles on the value, a deleted row you can watch go and come back. Decoration that only charms (a stamp, a glowing caret) does not. For any chart, read [ambient-data-motion](references/ambient-data-motion.md) first: motion on data must carry meaning and never fake a change.
- **Chat and agent interfaces:** read [chat-interfaces](references/chat-interfaces.md). Get the baseline right, then make the chat distinctive through its structure (a visible plan, branches, agents at work), never by animating the text being read.

## Avoid

- Frosted glass cards on drifting gradient blobs. Polished, but it now reads as generated, in chat interfaces too.
- The standard chat layout every assistant shares, with nothing of its own. Correct, but forgettable.
- Motion on text someone is reading (words blooming, ink settling). It pulls the eye from the content.
- Blur as a transition or depth effect.
- Fade-and-slide-up reveals as the only motion idea. Acceptable as a baseline; never the signature.
- Styles that are everywhere right now: generic 3D characters, conventional SaaS heroes, a CV with a cursor glow.
- Handmade or editorial looks (collage, paper, tape, hanging posters) that sit still.
- Anything heavy: large video or 3D loads, unthrottled particle counts, filters re-rendered every frame.

## Choosing

1. Settle the design direction first, with the project's brand and any other design skill in use. This catalogue adds touches; it does not set the palette, type or layout.
2. Scan the table for patterns that fit what the page is for. Read the full note for each candidate, above all its "Avoid when".
3. Pick a few at most: normally **one** large moment per site, plus one or two small ones. Choose ones that belong together.
4. Say which you chose, where, and why, in a line or two.
5. Build from the note and its demo. Restyle to the project's own type, colour and words; never ship the demo's look.
6. Measure frame times on the real page before calling it done.

The "Requirements" in each note (reduced motion, keyboard, screen readers, touch, performance) are part of the pattern, not extras.

## Catalogue

| Pattern | What it is | Size | Use when |
|---|---|---|---|
| [magnetic-filings](references/magnetic-filings.md) | A field of iron-filing dashes that align to the pointer like a magnet, while the main button pulls them towards itself | Large | A hero that should lead the eye to one call to action |
| [balance-pricing](references/balance-pricing.md) | Plans hang from a beam on springs; the seat count adds weight and the best-fit plan drops into place | Medium | Per-seat pricing with three or so plans |
| [slosh-bars](references/slosh-bars.md) | Bars as tubes of liquid that slosh to a new level on a real data change, then settle exactly | Medium | A small bar chart with a few filters, on a brand that suits liquid |
| [shredder-delete](references/shredder-delete.md) | Deleted rows are shredded into strips that pile up; Undo flies them back together | Small | Lists where deletion is common and undo matters |
| [peel-toasts](references/peel-toasts.md) | Notifications as notes that slap down, curl at the corner and peel off when dismissed | Small | App notifications on a brand with some play |
| [slot-text-hover](references/slot-text-hover.md) | Button letters roll like a slot machine on hover | Small | Main call to action, short labels |
| [concentric-text-lens](references/concentric-text-lens.md) | Counter-rotating rings of text; letters near the pointer become dots; a press sends a ripple | Large | One hero or closing section with room to be the artwork |
| [scroll-dive-transition](references/scroll-dive-transition.md) | Scrolling takes the art full screen, then flies through its centre into the next section | Large | Once per site, hero into first section, art with a natural centre |
| [ascii-receipt](references/ascii-receipt.md) | Plain-text receipt prints line by line on scroll while the total counts up | Medium | A real list that adds up, 10 to 40 short rows |
| [glyph-seam](references/glyph-seam.md) | Ragged, shifting wave of characters where a light section meets a dark one | Medium | Two flat, contrasting sections on a page with mono or technical detail |
| [ascii-image](references/ascii-image.md) | Pictures made of characters: a live flickering field, or a still thumbnail that reveals the original | Medium to large | One strong subject on dark, or mixed thumbnails needing one look |
| [liquid-ink-scenes](references/liquid-ink-scenes.md) | Two-colour ink objects that turn to the pointer and can be pulled apart; each scene floods out of the last; headline edges roughen under the pointer | Large | A story told in a few full-screen scenes, one strong object each |
| [particle-form-morph](references/particle-form-morph.md) | One set of glowing dots becomes a burst, a head, a pulse line and a word; a lens pushes dots aside | Large | Dark hero or brand story told as a few shapes |
| [liquid-toggle](references/liquid-toggle.md) | A real radio group whose highlight moves as a sprung drop, with labels flipping colour under the ink | Small | Two to four short options: billing period, units, view |
| [physics-letters](references/physics-letters.md) | A word drops into a pile with gravity; the pointer pushes letters into each other, touch drags them | Medium | Closing band, 404 or launch screen, a short name or a set of badges |
| [lagging-spotlight](references/lagging-spotlight.md) | A picture in a few "thermal" colours; a soft light trails the pointer and widens on labelled spots | Large | A hero picture full of things to find, with a few labels |
| [section-console](references/section-console.md) | A code-editor side panel that prints lines as real things happen on the page | Medium | Developer audiences, with real events worth printing |
| [code-labels](references/code-labels.md) | Interface labels written as files: `Index.page`, `Pricing.section` | Small | Developer audiences, few short labels |
| [pixel-swirl-hover](references/pixel-swirl-hover.md) | Hover wakes a deliberately coarse pixel spiral behind a card, with one ring rolling out | Small | A grid of 3 to 9 linked cards, technical voice |
| [crt-roll-bar](references/crt-roll-bar.md) | Every few seconds a band rolls down a picture, nudging it sideways like an old TV | Small to medium | Brands about screens, signals or broadcast |
| [pixel-wipe](references/pixel-wipe.md) | The next picture arrives column by column in coarse squares, middle rows first | Medium | Switching between a few pictures on request: cases, before and after |
| [live-line-chart](references/live-line-chart.md) | Line with a fading area; one light travels the line while the feed is live, and becomes a reading cursor on hover | Medium | One live measure over time is the hero of the view |
| [sparkline-stat-card](references/sparkline-stat-card.md) | The figure leads, with a tone-on-tone sparkline in the card's lower part that lights once per refresh | Small | A grid of headline figures that each have a history |
| [restless-gauge](references/restless-gauge.md) | A dial whose needle wobbles by the recent spread of readings, never across a limit | Small | One live reading against known limits |
| [reactive-form-characters](references/reactive-form-characters.md) | Characters beside a form follow the cursor, look away when the password is shown, and react to errors and success | Medium | Sign-up or sign-in for a playful consumer brand |
| [cloth-hero](references/cloth-hero.md) | A name printed on a sheet of cloth hanging from a rod; drag it, fling it, let it settle in a draught | Large | A personal or brand hero with one short name |
| [fluid-smoke-hero](references/fluid-smoke-hero.md) | Real-time smoke behind the page, stirred by the pointer, bursting on click | Large | A dark hero where motion itself is the message |
| [neon-cell-field](references/neon-cell-field.md) | A field of small glowing cells (Game of Life, spiral waves or a plain twinkle) that the pointer seeds and disturbs | Large | A dark hero or full-page texture with a technical voice |
| [neo-pixel-scene](references/neo-pixel-scene.md) | A pixel-art night scene lit with modern neon glow, rain and reflections; the signs are the menu | Large | Portfolios and games-adjacent brands wanting retro without nostalgia |
| [sketch-scene-hero](references/sketch-scene-hero.md) | A hand-drawn illustration that draws itself, then keeps living: birds loop, water drifts | Medium | Illustrators and warm brands, where a sketch suits the voice |
| [isometric-feature-city](references/isometric-feature-city.md) | Product features as districts of a 45° isometric city; scroll moves the camera between them | Large | A feature tour with four to eight areas |
| [exploded-stack](references/exploded-stack.md) | The product's architecture as an isometric stack whose layers separate as you scroll | Large | Explaining layers: platform, API, data, infrastructure |
| [floorplan-walkthrough](references/floorplan-walkthrough.md) | A floor plan as the menu; a room click flies down into a 3D card-model room to look around | Large | Architecture, interiors, venues, or any site with a few "rooms" |
| [terminal-render-hero](references/terminal-render-hero.md) | The page assembles itself from a build log | Medium | Developer tools and engineering portfolios |
| [single-thread-story](references/single-thread-story.md) | One line travels down the page and becomes a chart, then the page's outline | Medium | A long read or story page that should keep the reader in a flow |
| [token-bucket-explainer](references/token-bucket-explainer.md) | A rate limiter as a live bucket of tokens; fire requests and watch it drain and refill | Medium | Docs or product pages explaining limits, quotas or queues |
| [force-graph-settings](references/force-graph-settings.md) | Roles and permissions as a spring graph you can toggle and tug | Medium | Access settings with a few roles and many permissions |
| [agent-cursors](references/agent-cursors.md) | Named, coloured agent cursors drag marquee boxes that render into the page as each section scrolls in | Large | Agent, automation or AI-services sites |
| [chat-interfaces](references/chat-interfaces.md) | The baseline every chat must get right, and how to make one distinctive | Rule | Any chat or assistant interface |
| [agent-plan-rail](references/agent-plan-rail.md) | The agent's plan pinned above the composer as a live checklist; done work folds into a line threaded to its result | Medium | Agents that run multi-step tasks |
| [branch-graph-chat](references/branch-graph-chat.md) | Edits create branches, shown as a draggable spring graph; drop a node in the ring to switch | Medium | Assistants where people explore alternatives |
| [fluid-voice-chat](references/fluid-voice-chat.md) | Voice mode where a fluid reacts to both speakers, with captions and cards flowing into a transcript | Medium | Voice assistants |
| [ambient-data-motion](references/ambient-data-motion.md) | The rule behind the charts above, with ideas for bars, donuts, maps, tables, heatmaps and scatter plots | Rule | Any chart or dashboard that should feel alive |

Each note links to a self-contained demo in `demos/`. Open it in a browser to see the effect; settings are at the top of its script.

**Goes together:** concentric-text-lens with scroll-dive-transition counts as one large moment, because the rings are the art you fly through. magnetic-filings, liquid-ink-scenes, particle-form-morph and scroll-dive-transition are each a site's one large moment: never two of them on a page. liquid-ink-scenes and liquid-toggle share one look (two flat colours, the same ink). lagging-spotlight, pixel-swirl-hover and crt-roll-bar share an old-screen look: one or two per page, and lagging-spotlight with crt-roll-bar on the same picture pairs well. cloth-hero, fluid-smoke-hero, neon-cell-field, neo-pixel-scene, isometric-feature-city, floorplan-walkthrough and agent-cursors are also each a site's one large moment. exploded-stack and isometric-feature-city share the 45° grid and can sit on one site if only one leads. agent-plan-rail and branch-graph-chat fit in one chat. The glyph-based patterns share a technical, editorial voice; on a warm, plain or traditional brand they can look borrowed.

## Sites that show the direction

Visit these for the feel; never copy them. Live sites change, so check before citing one.

- [wodniack.dev](https://wodniack.dev/): a field of lines dented by the pointer, giant type on scroll
- [itomdev.com](https://itomdev.com/): a 3D space where doors are pages, and it stays smooth
- [posthog.com](https://posthog.com/): a SaaS site presented as a desktop of windows
- [animejs.com](https://animejs.com/): motion, colour and code syntax as one voice
- [onegrain.world](https://onegrain.world/): particles regroup into each step of a story
- [drinkhumo.it](https://drinkhumo.it/): a smooth 3D product with fluid interaction throughout
- [chetwoods.com](https://www.chetwoods.com/): a particle sphere hero driven by scroll
- [plastichuman.org](https://plastichuman.org/) and [insert.gr](https://insert.gr/): strong ideas, but study what makes them heavy (see liquid-ink-scenes and particle-form-morph)

## Adding to the catalogue

1. Open the site in a real browser and find out how the effect really works. Where it differs from how it was described to you, say so in the note.
2. Extend an existing pattern if it is the same technique. Otherwise add `references/<slug>.md` and `demos/<slug>.html`, following the existing notes, and a row above.
3. Add a pattern only if it serves the principles. If someone's taste disagrees with them, test before changing them: work out what their examples share, propose a few new things the idea predicts they will like and one or two it predicts they won't, and let the answers correct the principles.
4. This repository is public. Write original demos, with no code, copy, images or fonts taken from the site, and no client or private details.
