# Exploded stack

Proper names: exploded-view architecture diagram, isometric layer stack, scroll-driven exploded view.

A product's architecture as a stack of isometric slabs, one per layer (edge, API, queue, database, storage). Scrolling first pulls the slabs apart, with dashed wires between neighbours labelled with what flows between them. Then each layer in turn slides forward out of the stack and flattens into a readable panel beside it, while the others dim; it slides home as the next one comes out. At the end the stack closes up again. A side index jumps straight to any layer.

- **Why it works:** "one platform with five parts" is shown as one object you take apart and put back, so the parts never feel like separate products. The slab you read is the same element you saw in the stack, so there is no cut between the diagram and the detail.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/exploded-stack.html](../demos/exploded-stack.html)

**Easy to get wrong:** jumps from the index. Scrolling the page to the chosen layer makes every skipped layer slide out and back on the way, which looks broken. The demo instead blends the current picture straight into the target picture: the leaving layer slides home over the first 62% of the jump, the chosen one comes out over the last 62%, and the page scroll moves instantly underneath so ordinary scrolling carries on from there. The jump takes 0.9 s plus 0.125 s per layer of distance, capped at 1.4 s. Faster than that feels cheap; slower feels stuck.

## Use when

- A platform, stack or pipeline with three to six layers in a real order (top to bottom, request to storage).
- Each layer has a short headline, a fact or two and a line of code or config.

## Avoid when

- The parts are not layered (a set of peer tools): stacking them invents a hierarchy.
- More than six layers: the scroll gets long and the slabs get thin.
- The page already has a large scroll moment, such as [isometric-feature-city](isometric-feature-city.md) or [scroll-dive-transition](scroll-dive-transition.md).

## How it works

The layers are real HTML `article`s (text stays selectable and readable by screen readers) placed with CSS 3D transforms inside a sticky stage 820vh tall.

1. **Timeline in units.** Explode 0.6, then 1.2 per layer, then rejoin 0.6. Scroll position maps to a unit value `u`.
2. **A picture is numbers.** `state(u)` returns the explode amount, each layer's "out" amount, the dim amount, and the hero and outro copy visibility. Within a layer's segment it ramps out over the first 28%, holds, and goes back over the last 28%, eased.
3. **Render.** In the stack a slab is `rotateX(60deg) rotateZ(-45deg)` at the iso scale. Coming out, it first slides forward (down and left, towards the viewer), then rotates flat and scales to panel size. Fully out, it drops the rotations and rounds its position to whole pixels so the text is crisp.
4. **Wires** are SVG dashed lines at the three outer corners of neighbouring slabs, with a flow label ("enqueue · 1.2k/s"). Hovering a slab lifts it 10 px and animates the dashes on its wires.
5. **Jumps** blend two `state()` results as described above; everything else follows the scroll with a lag.
6. **Writes only on change:** a small memo writes a style or attribute only if its value changed.

| Setting | Value | Why |
|---|---|---|
| `U_EXPLODE`, `U_LAYER` | 0.6, 1.2 units | Each layer gets twice the scroll of the explode |
| Scene height | 820vh | About a screen and a half of scroll per layer |
| Out ramp | 28% of the segment at each end | A long hold for reading |
| Slab gap when exploded | `max(70, 10% of height)` px; 52 on phones | Room for wires and labels |
| Scroll follow | rate 9 per second | Smooth without lagging behind |
| Hover lift | 10 px at rate 14 | A nudge, not a jump |
| Jump duration | `900 + 125 x min(4, layers)` ms | 0.9 to 1.4 s, scaled by distance |
| Jump overlap | leaving layer 0 to 62%, arriving 38 to 100% | Never two layers fully out at once |
| Dim of other layers | to 38% opacity | The panel stands alone |

## Requirements

- **Keyboard:** the index is a list of real buttons with `aria-current`. On phones the index is hidden and scrolling alone moves through the layers.
- **Reduced motion:** every ramp snaps at its midpoint, jumps are instant, hover does not lift.
- **Performance:** transforms and opacity only; the loop runs only while something moves.

## Performance

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. What makes that possible: five composited elements moved by `transform`, no layout reads during scroll, memoised style writes, and a loop that stops when settled. As a safety net, if slow frames (over 24 ms) outnumber fast ones by 10, the page drops the slab side faces and the dash animation for the rest of the visit. Untested: Safari, Firefox, phones, high-DPI screens and real screen readers.
