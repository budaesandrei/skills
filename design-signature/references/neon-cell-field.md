# Neon cell field

Proper names: cellular automaton background, Game of Life hero, cyclic cellular automaton, glow grid, bloom.

A hero (or a whole page) covered in a fine grid of small square cells, 5 px with a 1 px gap. Cells light up in neon colours, glow into their neighbours and leave an afterglow as they fade. A rule decides which cells light; the pointer seeds or stirs cells as it passes, and a click drops a small cluster. A readout in the corner reports what the field is doing, next to a Pause button.

Three demos share one renderer and differ only in the rule:

- **[Life](../demos/neon-cell-life.html):** Conway's Game of Life with one added rule. Whenever an isolated beehive (the six-cell still life) appears, one cell is planted in its centre. That shape grows into a honey farm of four beehives in 16 generations, so the field keeps renewing itself instead of dying out. Planted beehives flash magenta.
- **[Spirals](../demos/neon-cell-spirals.html):** a cyclic automaton with 14 states. Random noise organises itself into square spiral waves that travel across the field.
- **[Twinkle](../demos/neon-cell-twinkle.html):** no rule at all. Cells light at random for a few ticks and fade, with colour drifting in slow bands.

- **Why it works:** the appeal is the texture of a field of tiny glowing cells with afterglow, and the pointer leaving a mark in it, not the rule. All three versions land about equally well. So choose the rule for what it says: Life for "self-healing" or "never stops", spirals for "in sync" or "signals", twinkle for pure texture behind something else.
- **Origin:** designed for this catalogue.

**Easy to get wrong:** running the rule at 60 steps a second turns it into static. The demos step 12 to 15 times a second and blend between the last two generations at display rate, so every cell fades in and out smoothly while the pattern still reads as steps.

## Use when

- A dark hero for infrastructure, networking, security, data or developer tools, with a short headline.
- A technical voice already sits on the page (mono labels, console text). It pairs with [ascii-image](ascii-image.md), which shares the "field of small changing marks" feel.

## Avoid when

- The ground must be light: glow needs dark.
- Another large moment is on the page, such as [magnetic-filings](magnetic-filings.md) or [particle-form-morph](particle-form-morph.md).
- The copy is long. The field dims to 13% behind the copy box, but a text-heavy hero leaves too little field.

## How it works

**Simulation in a worker.** The rule lives in one `<script id="sim">` block. The page turns that text into a Blob worker, so a slow generation never blocks a frame. The worker sends each generation as a byte pair per cell (brightness, palette position) in a transferable buffer; two buffers ping-pong, so nothing is allocated per step. The page keeps one generation requested ahead; if the worker is late the field holds its last frame.

**Afterglow** is part of the state, not the renderer. A cell that dies drops to brightness 170 and shifts its colour towards blue, then loses 42% of its brightness each step until it goes dark.

**Renderer** (WebGL2, four kinds of pass at grid resolution, then one at screen resolution):

1. **Emit:** look up both generations in a six-stop palette (mint, cyan, electric blue, violet, magenta, amber), blend them by the time since the last step (smoothstep), add a slow colour drift, and dim cells behind the copy.
2. **Bloom:** two separable 9-tap blurs of that image, a tight one at grid size and a wide one at a third of grid size.
3. **Composite:** draw each cell as a crisp square with anti-aliased edges (`texelFetch` of the cell it falls in), add a white-hot core to the brightest cells, add the tight glow x1.25 and wide glow x1.6, tone-map with `1 - exp(-1.15c)`, and fade towards the top and bottom.

Because bloom runs on the cell grid (about 214 x 130 cells for a 1280 x 780 hero), not on screen pixels, it costs almost nothing.

**Keeping it alive.** Life reseeds a random patch (radius 9, 38% full) when fewer than 0.8% of cells are alive or the board hash has repeated for 150 steps. Spirals stirs in a noise patch when under 0.2% of cells move for 8 steps or one cycle repeats for 400. Twinkle cannot die.

| Setting | Life | Spirals | Twinkle |
|---|---|---|---|
| Steps per second | 12 | 15 | 12 |
| Start | 9% random soup | every cell a random state | 12 steps of twinkle |
| Pointer (moving) | seeds up to 5 cells near a lagging cursor, amber | random states | lights cells, brightens fading ones |
| Click | 26 cells within 4.5 cells | 78 random states | a bright cluster |

The pointer follows with a lag of 0.22 per frame and pokes every 0.6 cells of travel.

## Requirements

- **Text stays text:** the canvas is `aria-hidden`; the readout is an `output` with `aria-live="off"` so it does not chatter.
- **Pause:** the field moves on its own forever, so a visible Pause button (`aria-pressed`) is required.
- **Reduced motion:** start paused on a pre-run board (40 generations for Life, 90 for Spirals); Play still works. It also follows the setting if it changes while the page is open.
- **No WebGL2:** a static radial gradient stands in.
- **Test the rule:** add `?debug` to the Life demo to run a self-test that an isolated beehive, either way up, gets its centre cell.

## Performance

The loop stops when the hero is off screen, the tab is hidden or the field is paused. Quality steps down, never up: in windows of 90 frames, a median over 21 ms or 90th percentile over 34 ms twice in a row drops a level. Resize restarts the simulation at the new size (fine for a hero).

| Level | Pixel ratio cap | Cell pitch |
|---|---|---|
| 0 to 2 | 2, 1.5, 1 | 6 px |
| 3 | 1 | 7 px |
| 4 | 1 | 8 px |

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. Not tested: Safari, Firefox, phones, high-DPI screens, real screen readers.
