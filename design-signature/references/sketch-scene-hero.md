# Sketch scene hero

Proper names: living illustration, ambient illustration loop, hand-drawn hero with idle animation.

A portfolio hero in a hand-made style: headline words on torn paper scraps, washi tape, stickers, pencil doodles that draw themselves when they scroll into view, and a drawn "photo" of a figure on a cliff above the sea at sunset. The photo keeps living: two birds fly in from beyond its left edge along a curve into the sun, shrinking and fading as they go, and every pass is a little different; the lines on the water drift slowly to the right, nearer ones faster; the sun's glint on the water shimmers; one cloud crosses. The photo tilts towards the pointer when it comes near.

- **Why it works:** hand-made looks usually fail because they sit still, like a printed page. Continuous, quiet motion in the picture (nothing that demands attention, nothing that repeats exactly) makes the same drawing feel alive and observed.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/sketch-scene-hero.html](../demos/sketch-scene-hero.html)

**Easy to get wrong:** exact loops. A bird pair on a fixed path every 12 seconds is noticed by the second pass and becomes a GIF. Each flight here draws fresh values: entry height, curve, duration (10.5 to 13.5 s), the gap before the next pass (1.5 to 4 s), how far the second bird trails, each bird's wingbeat rate and when it glides.

## Use when

- An illustrator's, children's brand or craft-studio site whose voice really is hand-made.
- There is one picture worth watching, in a frame (a photo, a window, a postcard) that bounds the motion.

## Avoid when

- The aim is this catalogue's main direction: simulated matter, crisp and technical. Paper, tape and stickers read as twee there; see "Avoid" in [SKILL.md](../SKILL.md).
- The picture is busy: ambient motion needs a few clear elements (birds, water lines, a cloud).
- The brand is serious or corporate.

## How it works

1. **Torn paper:** each scrap gets a jagged `clip-path` polygon from a fixed seed, rebuilt on resize. The drop shadow sits on a wrapper so the clip does not cut it off.
2. **Doodles draw on** with `stroke-dasharray` and `stroke-dashoffset`, started once by an `IntersectionObserver`; arrowheads wait 0.9 s for their shaft.
3. **Birds:** a quadratic curve from off the left edge to the sun at (194, 147) in the 300-unit picture. Progress is eased so they slow as they recede; scale goes from 1.35 to 0.15 and opacity fades over the last third. Each bird is one path with two quadratic wings whose tips move with the wingbeat; the beat's amplitude dips now and then for a glide.
4. **Waves:** nine short lines, each sliding right at `2.2 + (y - 170) x 0.07` units per second and wrapping while hidden past the edge, with a slight bob and opacity breathing.
5. **Shimmer and cloud:** three glint lines scale about the sun's x; one cloud drifts at 1.6 units per second and wraps off the picture.
6. **Polaroid tilt:** a spring towards the pointer, with a fall-off so it only reacts when the pointer is near. The gloss sweep moves by `transform`, not background position, so the photo never repaints.

| Setting | Value | Why |
|---|---|---|
| Flight duration | 10.5 to 13.5 s | Slow enough to be ambient |
| Gap between flights | 1.2 s plus 1.5 to 4 s | The sky is sometimes empty |
| Second bird lag | 0.45 to 0.85 s | A pair, not a copy |
| Wingbeat | 2.4 to 2.9 Hz and 2.9 to 3.4 Hz | Two birds never in step |
| Wave speed | 2.2 + 0.07 per unit below the horizon | Nearer water moves faster |
| Wave bob | ±0.7 units | Swell, not jitter |
| Tilt spring | 0.09 pull, 0.78 damping per frame | A soft, slightly floaty tilt |
| Tilt range | 14° x, 16° y | Noticeable, not a flip |

## Requirements

- **Pause:** the picture moves on its own indefinitely, so there is a Pause motion button (`aria-pressed`), which also stops the stickers' wobble.
- **Reduced motion:** a still drawing with birds and waves in place; doodles appear already drawn; no tilt; the Pause button is hidden.
- **Text stays text:** the headline is one screen-reader sentence; the scraps are `aria-hidden`. The picture has `role="img"` and a description.
- **Performance:** the loop runs only while the photo is on screen, the tab is visible and motion is not paused; sticker animations stop when the hero leaves the screen.

## Performance

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. What makes that possible: a dozen SVG attribute writes a frame inside a small fixed-size picture, layout measured once per resize instead of on every pointer move, card parallax from cached positions so scrolling only writes transforms, and loops that stop when nothing is visible. As a safety net, if slow frames (over 24 ms) outnumber fast ones by 20, the shimmer and cloud stop for the rest of the visit; birds and waves continue. Untested: Safari, Firefox, phones, high-DPI screens and real screen readers.
