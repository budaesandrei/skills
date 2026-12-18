# Liquid toggle

Proper names: segmented control or radio group with a gooey (metaball) thumb; smooth-minimum blend.

A pill switch whose highlight moves like a drop of ink: it leans ahead, leaves a trailing drop that stretches a neck behind it, then snaps back into one capsule. Labels turn the opposite colour exactly where the ink covers them.

- **Why it works:** a small, frequent control gets weight and personality without slowing anyone down. The motion is under half a second.
- **Seen on:** plastichuman.org, "Your dose" slide (bottled or tap water). The same drop pours into the footer buttons on hover.
- **Demo:** [../demos/liquid-toggle.html](../demos/liquid-toggle.html)

**Where the original differs from a first look:** on the original, just hovering a side selects it; no click is needed, and the numbers change as the drop passes. The demo lets the drop follow the pointer as a preview, but a click or key press decides. Changing a value by hover surprises people and does not work on touch.

## Use when

- Two to four short options: billing period, units, view, light or dark.
- A brand with some play in it, on marketing pages or settings.

## Avoid when

- Long labels or more than four options.
- Dense dashboards with many toggles side by side: the motion adds up.
- The choice is serious or slow to undo. Keep its look calm.

## How it works

1. **A real radio group** (`fieldset`, `legend`, native `input type="radio"` inside each label). Arrow keys, focus and screen readers come for free.
2. **Two shapes behind the labels:** the knob and a trailing drop, both rounded rectangles in one SVG group.
3. **The neck:** an SVG filter blurs the group, then a colour matrix makes the alpha sharp again (`0 0 0 24 -11`). Where the two shapes come close their blurs add up and join. The original does the same with a smooth-minimum of two capsule distance fields in its shader.
4. **Motion:** the knob is a spring to the chosen option (or the pointer). The tail eases after it. The further apart they are, the thinner both get.
5. **Inverted labels:** a copy of the labels in the background colour, hidden from screen readers, clipped every frame to the two capsules with `clip-path: path()`. That is the XOR without a shader.

| Setting | Value | Why |
|---|---|---|
| Knob spring | stiffness 260/s², damping 20/s (same as the original) | Leads quickly, overshoots a hair |
| Tail | eases at 8/s | Long enough to see a neck, short enough to rejoin in ~0.4 s |
| Thinning | knob −22% height, tail −35% when fully stretched | Stretching liquid gets thinner |
| Goo filter | blur 5 px, alpha × 24 − 11 | Scale with the control's height (about 1/9) |

## Requirements

- **Keyboard and screen readers:** native radios; visible focus ring on the label. The decorative SVG and label copy are `aria-hidden`.
- **Touch:** no hover preview; a tap selects. Labels at least 44 px high.
- **Reduced motion:** the knob jumps; no tail.
- **Contrast:** check the label colours both on the ground and on the knob.
- **Performance:** the filter covers one small element and the loop stops when the knob rests. Avoid the filter on large areas.
