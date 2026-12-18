# Pixel wipe

Proper names: block (mosaic) transition, pixel dissolve wipe, grid reveal.

When the picture changes, the new one arrives column by column in coarse squares. The front is ragged, the middle rows lead and the top and bottom catch up, and the whole thing takes about a second and a half.

- **Why it works:** a change you would normally fade becomes something you watch for a moment, and the squares match a technical, digital voice.
- **Seen on:** ethiack.com, "Measured impact, real customers" (and the use-cases page): pick a customer and its photo changes.
- **Demo:** [../demos/pixel-wipe.html](../demos/pixel-wipe.html)

## Use when

- Switching between a few pictures on request: customer cases, product colours, before and after, team members.
- The site already uses square or pixel motifs.

## Avoid when

- Pictures change by themselves in a slideshow: a 1.5 s wipe every few seconds is tiring.
- The pictures are detailed photos people compare closely: the squares get in the way.

## How it works

Split the frame into a grid of squares: 20 columns (36 on narrow screens), rows to match the shape. Each square gets its own moment, between 0 and 1, to switch:

```
lag   = (v - 0.5)² * 4 * (1 - p)²                      // top and bottom wait, less and less
when  = (column + 1) / columns * 0.8 + random(square) * 0.2 + lag
show the new picture in this square when p >= when
```

`p` runs from 0 to 1 over 1.5 s through a strong ease, `cubic-bezier(0.6, 0, 0, 1)`: slow start, quick middle, long soft end. The random part is fixed per square (a hash of its position), so the front is ragged but steady.

Draw the old picture, then the new picture's squares on top. In WebGL that is one comparison per pixel; in Canvas 2D it is at most a few hundred `drawImage` calls per frame.

| Setting | Value | Why |
|---|---|---|
| Columns | 20; 36 below about 760 px | Squares stay small on phones |
| Jitter | 20% of the timeline | Ragged, not noisy |
| Bow | middle rows lead by up to (0.5)² x 4 = 1 | The front curves, then straightens |
| Duration | 1.5 s | |

The original also fades the text out and types the new figures in with a cursor. The demo just swaps the text.

## Requirements

- **Keyboard:** the switches are real tabs or buttons; arrow keys between tabs.
- **Screen readers:** give each picture its own description, updated with the picture; announce the new case's title politely.
- **Reduced motion:** swap at once.
- **Performance:** draw only during the wipe. Pictures must be loaded (and same-origin or CORS-enabled for WebGL) before starting.
