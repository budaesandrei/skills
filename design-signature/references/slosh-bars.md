# Slosh bars

Proper names: liquid-fill bar chart, test-tube bars, sloshing level, wave-equation fill.

A bar chart drawn as glass tubes filled with liquid, each in its own colour with a pale head on top. When the data changes (a new period, a refresh), the levels rise or fall to the new values and the liquid sloshes once, then goes still exactly on the value. Hover a tube and its surface tilts towards the pointer like a glass in your hand; leave and it levels again. After the data settles, one soft light runs along the surfaces from left to right, once.

- **Why it works:** a change of data is felt as weight moving, and the end of the slosh is a clear "this is the new number". At rest the chart is completely still and exact, so it stays trustworthy.
- **Origin:** designed for this catalogue. Follows the rules in [ambient-data-motion](ambient-data-motion.md).
- **Demo:** [../demos/slosh-bars.html](../demos/slosh-bars.html)

**Easy to get wrong:** the wave must never carry the value. The level is its own spring; the wave is a separate layer whose average is forced to zero every step, and the value is read on the tube's centre line. Pause at any moment after settling and every level is exact.

## Use when

- A handful of categories (3 to 8) whose amounts are liquids or volumes, or a brand with a playful, physical voice: drinks, water, energy, fuel, fundraising.
- Values change on request (period switch, filter) or on a slow refresh.

## Avoid when

- Many bars, or small differences people must compare closely: the meniscus and round bottoms cost precision.
- Values update every second. Constant sloshing breaks the rule that only real change moves, and becomes noise.
- Negative values: liquid does not hang downwards.

## Following the ambient-motion rules

| Rule | Here |
|---|---|
| The still frame is the chart | Level springs settle and then snap to the exact target; the loop stops |
| Real change looks different | Slosh only when values actually change; re-picking the current period does nothing |
| One thing moves at a time | The light waits until every tube is still, then passes tube to tube once (0.18 s apart, 1.1 s each) |
| The reader wins | Hover tilts the surface towards the pointer; the average level does not move |

## How it works

Each tube has a level `L` and a surface of 15 points, simulated at 240 steps a second.

1. **Level.** `L` follows the value with a spring: acceleration `80 (target - L) - 11 v`. That is a damping ratio of about 0.6: a small overshoot, settled in under a second.
2. **Surface.** Each surface point obeys a damped wave equation: tension 1100 towards its neighbours, a weak pull (6) towards the tilt line, damping 2.6. The level's acceleration also pushes the surface (a sharp rise sloshes harder).
3. **Kick on change.** When the data changes, give the surface an impulse in its first three standing waves (cosine shapes across the tube), sized by the change and capped at 80, alternating direction tube to tube so neighbours slosh opposite ways.
4. **Keep the volume.** Clamp each point to ±30% of the tube width, then subtract the mean height. The wave can never add or remove liquid.
5. **Settle.** When the level, tilt and every point are within a few hundredths of a pixel of rest, snap them exactly to rest and stop simulating that tube. When all are still, the loop ends. The visible slosh is over in about two seconds; the last invisible ripples take about five.
6. **Draw** on a canvas: tube outline with a round bottom, liquid with a side-to-side shade, a 3.2 px head line along the surface, a meniscus that climbs 3.2 px at the glass, and two vertical glass highlights.

| Setting | Value | Why |
|---|---|---|
| Surface points | 15 | Smooth enough with linear interpolation over 24 drawn segments |
| Steps | 240 per second, frame time capped at 50 ms | Stable wave equation |
| Tilt on hover | up to 17% of the tube width | Responsive but never reads as a value |
| Axis | nice steps of 1, 2, 2.5, 5, 10, four lines | Honest gridlines behind the glass |

## Requirements

- **Text stays text:** each value is printed under its tube; a hidden table lists names and values; the canvas has a short label pointing to them. Totals above are text.
- **Keyboard:** the period switch is a group of buttons with `aria-pressed`.
- **Reduced motion:** levels jump to the new values; no slosh, no tilt, no light.
- **Performance:** six tubes cost little. The simulation and drawing run only while a tube moves and stop on hidden tabs; at rest the page does no work. Pixel ratio capped at 2.
