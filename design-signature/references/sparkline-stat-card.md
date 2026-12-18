# Sparkline stat card

Proper names: KPI card, stat tile with background sparkline (spark-area), bento metric grid.

The card leads with its number. Behind it, filling the lower part of the card, is the same measure over time as a tone-on-tone sparkline. Now and then a soft light passes through the sparkline, one card at a time, and the end dot rings once: that card has refreshed.

- **Why it works:** the number answers "how much"; the shape behind it answers "is that normal" without a second chart. Tone-on-tone keeps the line in the background, where it never fights the figure.
- **Seen on:** no single source. A common SaaS and analytics pattern; this version adds the light and treats it as a refresh signal.
- **Demo:** [../demos/sparkline-stat-card.html](../demos/sparkline-stat-card.html)

## Use when

- A row or grid of headline figures, each with a meaningful history: takings, sign-ups, stock left, waiting time.
- The cards refresh on their own, so a passing light can honestly say "just checked".

## Avoid when

- The history is too short or too noisy to have a shape (under about 7 points).
- The card is a call to action or sits in a form. Keep it a plain number.
- Exact comparison over time matters. Then it deserves a real chart with axes.

## How it works

1. **Figure first.** Label, then the figure (large, the same sans as the page, proportional digits), then one line of context. A small time in the corner says when it was updated.
2. **The sparkline lives in the bottom 38% of the card** (50% on the large card) and never rises into the text. Scale it to that band, not to the card.
3. **Draw it tone-on-tone.** The area is the card colour mixed with ink (`color-mix`) at about 30% opacity; the line is a darker mix at 2 px. No axes: the card is a summary.
4. **Pick the form that suits the measure:** area for an amount, columns for counts per period, a step line for stock that only goes down, a line with a shaded band for a typical range.
5. **The light** is a soft white gradient inside the clipped area (or each column in turn), driven by CSS. One card at a time, in order, only cards on screen. When it reaches the end, the end dot rings once.
6. **Read on demand.** Pointer, touch or arrow keys move a marker along the sparkline; the context line swaps to that moment's value and date. Leaving restores it.

All of it is HTML and CSS: the area is a `clip-path: polygon()` in percentages, the line an SVG polyline with `vector-effect: non-scaling-stroke`, so it resizes without script.

| Setting | Value | Why |
|---|---|---|
| Light crossing | 2.4 s | |
| Rest between cards | 1.6 s | |
| Light | white, up to 67%, 30% of the card wide | Visible on any mid-tone card, invisible on text |
| Sparkline band | 38% of the card, 50% on the large card | Clears the figure and its context line |
| Area and line | card colour with 38% to 70% ink | Contrast against the card without ever matching the text |

**Where the motion means something:**

| Meaning | How the card shows it |
|---|---|
| Fresh | The light passes when the card refreshes, and only then |
| Stale | A card whose feed stops gets no turn. It turns grey and hatched, and says "No reading since 17:20" with an icon |
| A real change | Looks different from the loop: the figure changes, a bar underlines it once, a small "+1" floats up and is gone. It never repeats |

## Requirements

- **Contrast:** the text is near-black on mid-tone cards, which keeps it above 4.5:1 whatever passes behind it. Check each card colour.
- **Reduced motion:** no light, no floating "+1". Changes still update the figure.
- **Pause:** one control for the whole board. Stop on a hidden tab and for cards off screen.
- **Screen readers:** the sparkline is `aria-hidden`. Each card is focusable with a label giving the title and figure; changes are announced in one polite status line.
- **Keyboard and touch:** arrows and Home and End read the history; touch reads by dragging and still scrolls.
- **Performance:** CSS animations of transform and opacity only, no script per frame. Twenty cards cost the same as one, because only one is lit.
