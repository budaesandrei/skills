# Single thread story

Proper names: scroll-drawn line, SVG path drawing on scroll, stroke-dashoffset storytelling, connected narrative line.

One ink line draws the whole page as you scroll. It starts by drawing the logo (a strike and four tally strokes), runs down beside the headline and underlines its last words, travels down the gutter into the chart and becomes the revenue line, notes popping up as it passes January, June and December, then runs on to trace the outline of the product screenshot, which fades in once its frame is nearly closed. Finally it drops to the founder's letter and writes the signature. A small accent dot marks the pen's tip. Scroll back up and the line undraws.

- **Why it works:** the reader follows one thing all the way down, so sections never feel like separate slides. Each section is reached by the line rather than by a cut, and the chart line is the same line that drew the logo, which makes the data feel like part of the story. It is the plainest form of the "one thing carries the story" principle.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/single-thread-story.html](../demos/single-thread-story.html)

**Easy to get wrong:** the connectors must run down the side gutters, never across the copy; a line crossing a paragraph is noise. And the drawing must be tied to where each element sits in the viewport, not to an even share of total scroll, or the chart draws while it is still off screen.

## Use when

- A product or brand page of four to six sections that tell one argument in order: who we are, the proof, the product, a personal close.
- A real line already belongs in the story: a chart, a route, a signature, a timeline.
- A light, editorial page with clear gutters on both sides.

## Avoid when

- The page is a grid of equal cards with no order.
- The layout is dense or full-bleed and has no gutters for the line to travel down.
- Another "carries the story" pattern is on the page ([particle-form-morph](particle-form-morph.md), [scroll-dive-transition](scroll-dive-transition.md)): two stories compete.

## How it works

1. **Measure** the elements the line visits (logo box, the underlined words, chart, product frame, signature box, plus the headline for the right gutter) in page coordinates.
2. **Build one path** from pieces, each continuing from the last end point: the logo strokes, gutter connectors (vertical-tangent cubic curves), the underline, the chart series as a Catmull-Rom curve through the 12 data points, a rounded rectangle round the frame starting at its title-bar rule, and the signature scaled from a 360 x 120 drawing.
3. **Split it** into one SVG `path` per drawing command, each with its own dash, so a frame only re-dashes the short piece under the pen.
4. **Map scroll to length** with anchors. The logo draws over the first 32% of a viewport of scroll. Each drawn piece runs while its element's middle passes from 72% to 42% of the viewport height (the frame from its top at 75% to its bottom at 95%; the underline over 12% of a viewport). Connectors fill the scroll between.
5. **Ease:** the shown length chases the scroll target with `1 - exp(-10 dt)`, so fast flicks still draw, just with a short lag.
6. **Side effects** read the shown length: the pen dot sits on a precomputed table of points every 6 px; chart notes switch on when the line passes them; the product screenshot fades in between 55% and 90% of its frame piece.

| Setting | Value | Why |
|---|---|---|
| Stroke | 2 px, round caps and joins, ink colour | A pen line, not a chart line |
| Pen dot | 4.5 px, accent colour, hidden when done | Shows where the line is heading |
| Draw window | element middle from 72% to 42% of viewport | The piece is drawn while it is in view |
| Easing | rate 10 per second | Smooth without feeling late |
| Point table | every 6 px of length | No `getPointAtLength` per frame |

## Requirements

- **Meaning never depends on the line:** the chart has HTML gridlines, months and notes; the logo and signature are `role="img"` with labels; the line's SVG is `aria-hidden`.
- **Reduced motion:** the whole line is drawn at once and the pen dot is hidden.
- **Resize and font loading:** a `ResizeObserver` on the body rebuilds the path (debounced 60 ms), so the line keeps meeting the elements after reflow.
- **Scroll stays native:** no scroll hijacking or pinning; the line only follows.

## Performance

Only the pieces whose length changed are touched each frame; finished pieces drop their dash entirely. The loop runs only while the shown length is catching up with the scroll. If frames keep running over 24 ms (more than 10 times), easing switches off and the line jumps straight to the scroll position, for good.

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. Not tested: Safari, Firefox, phones (the full-page SVG overlay is the risk on very long pages), high-DPI screens, real screen readers.
