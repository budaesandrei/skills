# Lagging spotlight

Proper names: cursor-follow light, eased (lerped) spotlight, thermal or false-colour image with a mosaic (pixelation) layer.

A large picture is reduced to a few tones in a "thermal" palette, with a faint layer of coarse blocks on top. A soft pool of light trails the pointer, a moment late, and lifts what it passes towards white. A second, weaker pool wanders around the first. Hovering a label on the picture widens the light and dims everything else.

- **Why it works:** the lag makes the light feel physical, like a torch being carried, and the reduced picture gives it something to reveal.
- **Seen on:** ethiack.com, the home hero (a night city seen from above).
- **Demo:** [../demos/lagging-spotlight.html](../demos/lagging-spotlight.html)

**Easy to get wrong:** the light is not drawn on top of the picture. It brightens the picture *before* the palette is applied, so highlights take the palette's hot colours instead of turning grey. The coarse blocks also sample the light, which gives the pool its stepped edge.

## Use when

- A hero picture with lots of small detail to find: a city, a crowd, a map, a circuit board, a shelf of products, a dark interior.
- The brand already uses a limited, strong palette that the picture can be mapped to.
- A few labels on the picture point at real things (places, product parts, team members).

## Avoid when

- The picture must be seen as it is: people, food, products for sale.
- Touch is the main input: there is no pointer to follow. The demo jumps the light to the finger; that is a fallback, not the effect.
- The copy sits on the busy part of the picture.

## How it works

Everything is one formula per pixel: `heat = mix(lit(fine), lit(block), 0.25)`, then `colour = ramp(heat)`.

1. **Brightness.** Keep the picture as grey values. The original uses a looping video drawn to WebGL; the demo draws a skyline in code.
2. **Block layer.** Sample the picture at the centre of each block (48 rows), snap to a few greys, and blend 25% of it over the fine picture.
3. **Light.** `lit(b) = b + (1 - b) * strength * mask`, where `mask` is a soft circle: `1 - smoothstep(radius - falloff, radius + falloff, distance)`, measured in screen heights so it stays round.
4. **Lag.** Each frame the light moves a fixed share of the way to the pointer.
5. **Palette.** Map heat through seven colours, dark to hot.

| Setting | Value | Why |
|---|---|---|
| Follow | 8% of the remaining distance per 60 Hz frame | About 0.2 s to catch up; scale it by frame time |
| Radius, falloff | 0.05 and 0.1 of the screen height | Soft pool about a third of the height across |
| Strength | 0.5 | Lifts, never blows out |
| Echo | half strength, offset by up to 2% | Feels like a beam, not a disc |
| Label hover | radius 0.1, picture dimmed from 0.55 to 0.35 over 0.4 s | Says "this is the thing" |
| Blocks | 48 rows, 25% | Texture, not a mosaic |

## Requirements

- **Screen readers:** the canvas is `role="img"` with a description of the picture. Labels are real buttons or links.
- **Keyboard:** move the light to a focused label (the demo does).
- **Reduced motion:** no lag and no echo; the light sits under the pointer.
- **Performance:** the original runs every effect on the site through one WebGL canvas with scissored viewports and drops to 30 frames a second when the page is still. Canvas 2D at one pixel per 4 to 8 CSS px is enough: draw the unlit picture once, then redraw only the pixels the light can reach. The demo stops drawing as soon as the light settles, and coarsens its pixels when frames run slow.
- **Images:** a picture from another site needs CORS headers before its pixels can be read.

Pairs well with [crt-roll-bar](crt-roll-bar.md) on the same picture, and with [ascii-image](ascii-image.md) as another way to reduce a photo to a texture. Pick one reduction per page.
