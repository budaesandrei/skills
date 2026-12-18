# Pixel swirl hover

Proper names: low-resolution shader hover, pixelated (mosaic) spiral, card hover pulse.

Hovering a card wakes a spiral of coarse, square pixels behind its content. The spiral turns slowly, pulls back a little, and on each entry one brighter ring rolls outward over two seconds. It looks deliberately cheap, like a picture on an old display.

- **Why it works:** a grid of quiet cards gets a lively, slightly odd reaction that no stock component has, and the low resolution keeps it from feeling slick.
- **Seen on:** ethiack.com, the "how organizations work with Ethiack" product cards on the home page.
- **Demo:** [../demos/pixel-swirl-hover.html](../demos/pixel-swirl-hover.html)

**Differs from the description:** it reads as a ripple, but the shape is a spiral. The "ripple" is a bright ring that travels outward once per hover through the spiral's arms. The "low quality" is intended: the whole pattern is drawn at about 20 pixel rows per card.

## Use when

- A grid of 3 to 9 cards that link somewhere: services, products, case studies.
- The site already has a technical or retro-screen voice.

## Avoid when

- Cards are dense with text or prices: the pattern sits behind words.
- Touch-first audiences: there is no hover, so it is never seen. The original turns it off on touch.
- The page already has a large animated moment nearby.

## How it works

Draw a tiny canvas per card, a few dozen pixels wide, and stretch it with `image-rendering: pixelated`. The pixel grid *is* the effect, and it costs almost nothing.

For each pixel, in coordinates centred on a point slightly off the card centre:

1. `r` = distance from the centre. Rotate the point by `r * 6π - time * 1.4`: arms that twist more towards the edge, turning slowly.
2. **Arm:** high where the rotated x is near zero (`smoothstep` on both sides, width 0.3).
3. **Ring:** `|1 / (sin(r² * 2 - t * 0.91) * 6)| * 0.4`, which spikes where the sine crosses zero, so bright rings travel outward. Multiply by `sin(π * t / 2)` so it swells and fades within two seconds of entering.
4. **Brightness** = `arm * (0.15 + ring * 2.5)`, snapped to 7 levels, then mapped from the card colour to the accent.

| Setting | Value | Why |
|---|---|---|
| Resolution | 20 rows across the card height | Coarse on purpose |
| Pulse | 2 s, once per entry | Reacts, then calms |
| Zoom | from 0.1 to 0.3 over 5 s, easing out | Slow pull-back while you stay |
| Strength | at most half way to the accent (demo) | Text on top stays readable |

## Requirements

- **Keyboard:** run the same on focus.
- **Touch:** nothing happens; make sure the card is complete without it (the demo shows the descriptions on touch screens).
- **Reduced motion:** one still frame of the spiral, no turning and no ring.
- **Screen readers:** the canvas is `aria-hidden`.
- **Contrast:** check text against the brightest pixel, not the card background.
- **Performance:** draw only the hovered card, and stop a moment after the pointer leaves. A 26 x 20 canvas is about 500 pixels a frame.

Pairs well with [lagging-spotlight](lagging-spotlight.md) and [crt-roll-bar](crt-roll-bar.md): the same "old screen" family. One of them is usually enough on a page that is not about screens.
