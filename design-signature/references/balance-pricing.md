# Balance pricing

Proper names: hanging-scale pricing table, beam-balance plan picker, spring-mounted cards.

Three pricing cards hang on springs from a brass beam with a pivot in the middle. A slider asks how many seats you need. As the team grows the weight shifts: the beam tips towards the plan that fits, that plan's spring stretches so the card sinks, and it turns green with a "Best fit for 24" badge. The cards sway a little as the beam moves, like signs on hooks; brushing past one with the mouse nudges it.

- **Why it works:** "which plan is right for me" becomes a weighing, and the answer is the card that sinks. Totals update as you drag, so the physics carries real information, not decoration.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/balance-pricing.html](../demos/balance-pricing.html)

## Use when

- A pricing section with two to four plans ordered by size, where one input (seats, usage, projects) picks the plan.
- A brand with a tactile, crafted voice: brass, paper, workshop.

## Avoid when

- Plans differ by features rather than size, so there is no "heavier" direction.
- More than four plans, or prices that depend on several inputs.
- The pricing must be compared side by side precisely; moving cards make that slightly harder (they settle, but still).

## The middle-plan problem

A plain beam on a centre pivot cannot pick the middle plan: the middle card hangs at the pivot, which only rotates, so tipping the beam lowers one end and never the centre. The demo solves it by letting each plan's spring do the pointing. The best-fit plan's spring stretches (52 px, 34 px on narrow screens) and its card sinks; the others' springs stay short. The beam tips only for the end plans, and for the middle plan it rocks by a fraction of a degree as the slider moves through its range. So "the card that sinks is the answer" holds for every plan, and the beam adds the sense of weight.

## How it works

The rig is an SVG (rod, beam, pivot, hooks, coil springs) behind HTML cards placed with `transform` only.

1. **Pick the plan** from the seat count (Starter 1 to 10, Team 11 to 50, Business 51 and up) and how far into its range the count is, `frac` from 0 to 1.
2. **Targets.** Beam angle `(plan - 1) x (0.042 + 0.022 frac)` radians (2.4° to 3.7° each way), plus `(frac - 0.5) x 0.016` for the middle plan. Spring stretch `drop x (0.78 + 0.22 frac)` for the best fit, 0 for the others. A bigger team leans further and sinks deeper.
3. **Springs.** The beam angle and each spring stretch move with damped springs. Each card is a pendulum driven by its hook's sideways acceleration, so a tipping beam sets the cards swinging.
4. **Draw.** Hooks sit on the rotated beam; each coil is a zigzag polyline from hook to the card's eyelet, with 3 to 9 turns depending on length, so a stretched spring opens up.
5. **Stop** the loop when the total motion falls below a small threshold.

| Setting | Value | Why |
|---|---|---|
| Beam spring | stiffness 26, damping ratio 0.22 | A slow, heavy tip with one or two rocks |
| Card spring | stiffness 70, damping ratio 0.28 | Quicker, with a bounce |
| Pendulum | g = 2200 px/s², friction 1.1, length = spring + half the card | Swings at a believable rate for the card size |
| Card tilt limit | ±0.055 rad (about 3°) | Text stays readable |
| Brush nudge | 0.0024 rad/s per px of mouse movement | A touch, not a shove |
| Time step | two half steps per frame, capped at 1/30 s | Stable on slow frames |

On narrow screens the cards shrink to three short columns (name, price, total, button) and the feature list of the best fit moves into one panel underneath.

## Requirements

- **Keyboard and screen readers:** the slider is a native range input with a label; the seat count is an `output` with `aria-live`; totals, badges and features are real text. The rig SVG is `aria-hidden`.
- **Reduced motion:** cards and beam jump to their targets; no swing, no arrival rock.
- **Never motion alone:** the best fit also has a badge, a green border and a filled button.
- **Performance:** cards move by `transform` only; the loop runs only while something is moving. Cheap enough for any device.
