# Glyph seam

Proper names: ASCII section divider, glyph dither transition, noise-edge (dissolve) boundary.

Where a light section meets a dark one, the straight line becomes a ragged wave of characters. Near the edge, letters sit on inverted tiles; further out they scatter and fade. The wave moves as you scroll, and a few letters change all the time.

- **Why it works:** the page dissolves from light to dark instead of being cut, using the same letters it is written with.
- **Seen on:** contentarchitecture.dev, at every change between light and dark.
- **Demo:** [../demos/glyph-seam.html](../demos/glyph-seam.html)

**Easy to get wrong:** the wave itself moves with scrolling, in small steps. Only the letter changes run on their own.

## Use when

- Two flat, strongly different section colours meet, and the page already uses mono or technical details.
- You want one repeated device that ties a long page together.

## Avoid when

- The colours are close, or either side is a photo or gradient.
- Every section is a different colour. Two to four seams a page is plenty.
- Nothing else on the site is typographic. It will look borrowed.

## How it works

One Canvas 2D strip on a character grid, sitting across the boundary.

1. **The edge** is a height per column: three layers of smooth noise added together, large and slow to small and quick. It is snapped to whole cells.
2. **Near the edge**, a cell may become a tile in the opposite colour. The chance falls away exponentially with distance.
3. **Further out**, a cell may hold a loose letter, which also fades with distance.
4. **The letters** are read from a real sentence, offset on each row, so fragments of words appear.

| Setting | Value | Why |
|---|---|---|
| Height | 360 px on phones, 520 px on desktop | Needs room for the scatter; a thin strip looks like a glitch |
| Cell | 14 px high, 0.55 wide, about 10 px type | Small enough to be texture, large enough to read |
| Noise layers (frequency, height) | 0.045 / 9%, 0.12 / 5%, 0.33 / 2.5% | One broad wave with rough detail (tuned by eye) |
| Scatter falloff | about 8.5% (tiles) and 10% (letters) of the height (tuned by eye) | Dense edge, then a few strays |
| Random changes | 12 cells every 120 ms | Alive, not busy |

Move the wave in **whole cells** as the page scrolls. Sub-pixel movement looks like a blurry image sliding by. Take both colours from the neighbouring sections, so a colour change never leaves a visible strip.

## Requirements

- **Screen readers:** decoration, `aria-hidden`.
- **Keep text clear:** reserve space for the strip as padding. Letters must never run behind copy.
- **Pause:** the letter changes never stop, so a Pause control must cover them (WCAG 2.2.2). A single control for the whole page is enough.
- **Reduced motion:** one still frame. It looks nearly as good.
- **Touch:** nothing to do. It depends on scrolling only.
- **Performance:** redraw only when the step or a random cell changes, and only on screen. Canvas 2D is enough.
