# Ambient data motion

Proper names: ambient animation, idle animation, semantic or meaningful motion, motion encoding, "data-honest" animation.

The rule behind [live-line-chart](live-line-chart.md), [sparkline-stat-card](sparkline-stat-card.md) and [restless-gauge](restless-gauge.md), for any other chart: let a chart move on its own only in ways that cannot be mistaken for the data changing, and whenever you can, make the motion itself say something true.

- **Why it works:** a little motion makes a dashboard feel alive and draws the eye. When that motion is also information (fresh, live, rising, volatile), it earns its place instead of competing with the numbers.
- **Seen on:** no single source; distilled from live-data products and instrument panels.
- **Demo:** [../demos/ambient-data-motion.html](../demos/ambient-data-motion.html) shows a live map, bars and a grid of tiles.

## The rules

1. **The still frame is the chart.** Pause at any moment and every length, position, colour and number must be correct. Motion is a layer on top: light, texture, small marks. Never the marks that carry the values.
2. **Give the motion a job.** Pick from the table below. If no job fits, use a single slow light, or nothing.
3. **One thing moves at a time.** One travelling light per page, handed from chart to chart. Ambient motion fills no more than about a third of the time; the page is still the rest.
4. **Real change looks different.** A value that changes animates once, larger and with a clear end. Loops are small, soft and endless. Nobody should confuse the two.
5. **Stale means still.** When data stops arriving, its motion stops, and words say since when.
6. **The reader wins.** On hover or focus, loops stop and the motion becomes the reader's cursor.

## Motion that means something

| Meaning | Motion | Example |
|---|---|---|
| Freshness | A glow on arrival that fades as the reading ages | Tiles light when a sensor reports; a card's light passes when it refreshes |
| Live or lost | Something runs only while data arrives | The line chart's light; a gauge needle that freezes on lost signal |
| Direction | Texture drifting the way the value heads | Chevrons inside a bar drift right if rising, left if falling, still if flat |
| Rate or flow | Spacing or speed of moving marks equals a real rate | Dots on a route, one per vehicle; particles per order |
| Volatility | Amplitude equals measured spread | The gauge needle's wobble; lightning that crackles where the line jumped |
| Uncertainty | Marks drift within the real interval | A forecast line that sways inside its confidence band, never beyond it |
| Events | One brief mark per real event | A ring at a station when a bike docks |
| Attention | One light that tours, then rests | A slow sweep across the most important chart |

## Worked ideas for other charts

- **Bars:** chevrons or a sheen inside each bar drift by direction and speed of change (demo). Or a light that steps bar to bar in rank order, once per refresh.
- **Donut or pie:** a sweep that lights each segment in turn, once per refresh, with its name and share in the centre while lit. Or a small spark that flies into a segment for each real new item, one spark per item.
- **Progress bar:** stripes move only while work is happening, at the real rate; they stop when stalled, and words say so.
- **Map:** one dot per real moving thing at its real position (demo); pulses at places where events happen, sized by count.
- **Table:** a row glows when it changes and fades over a minute; rows silent for too long get a hatched cell and a note.
- **Heatmap:** the newest column or row shimmers once on arrival; older cells are still.
- **Scatter:** points whose values are uncertain jitter within their error bars, all others still. Use sparingly and label it.
- **KPI tile:** see [sparkline-stat-card](sparkline-stat-card.md).
- **Gauge or meter:** see [restless-gauge](restless-gauge.md).
- **Status grid:** freshness glow per tile (demo); a quiet tile is itself a signal.

## Use when

- Dashboards and status pages with live or regularly refreshed data.
- A hero chart that should feel alive on a marketing page about a data product.

## Avoid when

- Static reports, finished periods, anything printed or exported.
- Dense analytical views where people compare small differences. Movement nearby makes that harder.
- The data has no time dimension, no refresh and no uncertainty. Then motion has no true job.

## How the demo works

| Chart | Motion | Settings |
|---|---|---|
| Map | One red dot per trip, at its place along a curved route; a ring when it docks; the count above is the number of dots | 0.55 new trips a second, trips 14 to 30 s (compressed time) |
| Bars | A white chevron strip inside each bar, drifting by direction | 2.6 s per 12 px step for a small change to 0.7 s at 30%; under 3% is flat and still |
| Dock tiles | Outline and wash at full strength on a report, fading over 20 s to a faint floor; silent for 5 minutes becomes hatched with a "?" | Reports every 20 to 70 s per dock |

## Requirements

- **Reduced motion:** keep the meaning, drop the movement. Chevrons stay as static arrows (direction still shows); map dots jump every 2 s; tiles show a stepped glow without fades.
- **Pause:** one control for the page whenever anything loops longer than 5 seconds (WCAG 2.2.2). Pausing stops movement, not data: numbers in text keep updating. A view that is itself a picture of now (the map) freezes and says "Paused snapshot".
- **Never colour alone:** direction also has ▲ ▼ and words; stale also has hatching and a "?".
- **Text stays text:** values, names and changes are real HTML, readable without the motion. Canvases and decorative SVG are hidden from screen readers; a map that carries data gets a text summary and the live count.
- **Flashing:** no more than three flashes a second, and only over small areas.
- **Performance:** animate transform and opacity; use CSS animation where possible; stop everything off screen and on hidden tabs; one light per page means cost does not grow with the number of charts.
