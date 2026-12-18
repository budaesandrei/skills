# Live line chart

Proper names: area chart with gradient fill, travelling highlight (comet, scan or pulse), linked crosshair across small multiples.

A line chart whose area fades out towards the baseline. A small light runs along the line from left to right, lights up the ground beneath it as it passes, and rings once when it reaches the latest reading. Point at the chart and the light leaves its loop and becomes your reading cursor.

- **Why it works:** the light draws the eye along the time axis the way you read it, and lands on "now". It makes a plain line feel live without moving a single data point.
- **Seen on:** no single source. A common touch on energy, trading and monitoring dashboards; this version gives the light jobs.
- **Demo:** [../demos/live-line-chart.html](../demos/live-line-chart.html)

**Easy to get wrong:** the light must never be the line. The true line is always drawn, crisp and still; the light is a separate layer on top. Take the layer away and the chart is unchanged.

## Use when

- One continuous measure over time is the hero of the view: demand, traffic, price, signups.
- The data really is live, or refreshes on a schedule. The light can then mean "this feed is alive".
- A dashboard has a few related line charts that benefit from a shared crosshair.

## Avoid when

- The data is a static report or a closed period. A light that says "live" would be false.
- Many charts share a page and each would want its own light. Use one light for the page (below) or none.
- Lines cross or overlap a lot. The light then picks one series out and implies it matters more.

## How it works

Two layers per chart: an SVG with the axes, the gradient area and the 2 px line; and a canvas on top for the light only. Nothing on the canvas is data.

1. **Run along time, not along the curve.** The head moves at an even speed in x and reads its y from the line. Even x-speed keeps it honest about time; a steep stretch is not "faster".
2. **Light the ground.** Clip a radial gradient to the area shape, centred on the head. This is what makes it eye-catching, and it cannot distort anything.
3. **Arrive.** When the head reaches the newest reading, it rings once and fades out. Then the chart rests.
4. **One light for the page.** With several charts, the light visits them in turn, never two at once. It skips charts that are off screen.
5. **Hand it to the reader.** On pointer or keyboard focus the loop stops, and the light parks on the nearest reading on every linked chart, with a crosshair and the values. When the pointer leaves, it runs on from there.
6. **Compare.** A click, Space or the "Compare from here" button pins a moment; the readout then gives the change since it.

| Setting | Value | Why |
|---|---|---|
| Crossing time | 5.2 s large, 2.8 s small | Slow enough to follow; never faster than about 300 px a second |
| Rest between turns | 1.8 s | The page should be still more than it moves |
| Tail | 120 px, at most 14% of the plot width | Longer tails read as a second line |
| Lantern radius | 150 px large, 90 px small | |
| Area fill | series colour, 34% at the top to 0 at the baseline | A wash that fades out, never a block |
| Lightning jitter | 3.5 px on flat stretches to 11 px on the steepest | The bolt crackles where the data jumped |
| New bolt shape | every 80 ms | Flicker below 3 flashes a second over a small area |

**Pulse or lightning.** Pulse is a soft head with a fading tail. Lightning draws two or three jagged white strands pinned to the line at both ends of the tail, regenerated every 80 ms, with a fork only where the data jumped. Pulse suits all-day dashboards; lightning suits one hero chart, energy or alerting.

**Where the motion means something:**

| Meaning | How the light shows it |
|---|---|
| The feed is alive | It runs only while readings arrive. Cut the feed and it stops; the end dot goes hollow and a line of text says when the last reading came |
| Where "now" is | Every run ends with a ring on the latest reading |
| Volatility | The lightning strays further from the line where the data moved most |

## Requirements

- **The still frame is the chart.** A screenshot at any moment must read correctly.
- **Reduced motion:** no running light. The reading cursor still works, jumping rather than gliding.
- **Pause:** a "Pause light" control, as the loop runs longer than 5 seconds (WCAG 2.2.2). Stop when the tab is hidden or the chart is off screen.
- **Keyboard:** each chart is a focusable slider. Arrows move a reading, Page Up and Down an hour, Home and End the ends, Space pins, Escape releases. Same readout as hover.
- **Touch:** dragging across the chart reads it; vertical scrolling still works (`touch-action: pan-y`).
- **Table view and real text:** a table of every reading, and axis labels in the SVG. The canvas is `aria-hidden`.
- **Light on a light page:** glow disappears on white. Use a saturated head, a darker tail and a stronger lantern, not white.
- **Performance:** clear and redraw only the strip around the light, cap pixel ratio at 2, and drop to 1 if frames average over 26 ms. With one light on the page, cost does not grow with the number of charts.
