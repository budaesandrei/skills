# Restless gauge

Proper names: analogue gauge (dial or meter) with needle jitter, live needle, spring-damped needle.

A dial gauge whose needle never sits dead still. It wobbles very slightly around the reading, like a needle on a real machine. The size of the wobble is set by how much the reading has actually been moving, so a calm needle means calm data and a restless one means restless data.

- **Why it works:** a perfectly still needle looks like a picture of a gauge. A tiny wobble makes it a working instrument, and costs almost nothing in clarity.
- **Seen on:** no single source; real pressure gauges, tachometers and VU meters.
- **Demo:** [../demos/restless-gauge.html](../demos/restless-gauge.html)

**Easy to get wrong:** a fixed decorative wobble. It looks alive, but it tells a lie on calm data and hides the truth on rough data. Tie it to the data.

## Use when

- One reading against known limits matters at a glance: pressure, temperature, speed, load, a score against target.
- The reading is live or near live.
- A skeuomorphic or instrument-like look suits the product (machines, vehicles, studios, energy).

## Avoid when

- The value is a finished total or a percentage of a plan. Use a number or a bar.
- Several gauges would compare values. Bars compare far better.
- The page is a report people print or screenshot to argue over. Wobble then reads as uncertainty you did not mean.

## How it works

1. **Two motions, kept apart.** A spring moves the needle to each new reading (real change, with a small overshoot). The wobble is added on top, around that position.
2. **Wobble = how restless the data is.** Take the standard deviation of the latest 10 readings, times 1.5, in degrees. Below the floor, use the floor; above the ceiling, the ceiling.
3. **Smooth, not jittery.** Sum three sines with mixed periods (2.3 s, 3.7 s, 1.15 s, weights 0.55, 0.3, 0.15) and a random phase per gauge, so neighbours never wobble in step and the loop never visibly repeats.
4. **Show the range.** A grey arc just inside the rim spans the lowest to highest reading of the last minute. The caption says it in words.
5. **The printed number moves only when the reading does,** rounded to display precision.
6. **Tap the glass.** Pressing the dial knocks the needle; it springs back to the same reading. A small joke borrowed from barometers, and a way to show the needle is live.

| Setting | Value | Why |
|---|---|---|
| Floor | 0.35 degrees | Under half the smallest tick: alive, but never a misreading |
| Ceiling | 7 degrees | Beyond this, a needle is no longer the right chart |
| Restlessness window | last 10 readings | |
| Range arc | last 60 readings, one a second | |
| Spring | stiffness 60, damping 9 (per second) | One small overshoot on a real change |
| Sweep | 270 degrees | |

**Where the motion means something:**

| Meaning | How the needle shows it |
|---|---|
| Volatility | Wobble size, from the data; the range arc confirms it |
| Live signal | Any wobble at all. When the signal is lost, the needle freezes, fades, and the dial says "No signal" |
| Real change | A spring swing with overshoot, much larger and not looping |

## Requirements

- **Never cross a line the data did not cross.** If the wobble would carry the needle over a limit mark that the reading has not reached, clamp it.
- **Reduced motion:** no wobble; the needle jumps to each reading.
- **Pause:** one control stops all needles (it runs longer than 5 seconds). Stop off screen and on hidden tabs.
- **Screen readers:** the SVG is `aria-hidden`; the dial is a button whose label gives the name, the reading, the recent range, and what pressing does.
- **Colour:** limit zones carry their meaning by position and the caption, not by green and red alone.
- **Performance:** one `requestAnimationFrame` for all gauges, two transforms each. It stops when nothing is moving.
