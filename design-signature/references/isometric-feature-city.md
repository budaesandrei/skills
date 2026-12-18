# Isometric feature city

Proper names: isometric map navigation, feature districts, scroll-driven camera tour, 2.5D product map.

A product's features laid out as districts of one small isometric city on a drafting-grid ground. Each district is built from the feature's own data: a cache is a yard of artifact blocks around a dark index, runners are rows of identical towers, test shards are eight rows of equal length, a trace is a flame chart whose block heights are self time. Scrolling moves the camera from district to district while the copy for each sits in a card beside it. Hovering a block lifts it on a spring and shows a label with its name and a fact.

- **Why it works:** the page becomes one place you travel through instead of a list of feature sections. Every block means something, so the picture explains the product rather than decorating it, and the orange "hot" blocks show at a glance what matters (cache hits, busy runners, the critical path).
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/isometric-feature-city.html](../demos/isometric-feature-city.html)

**Easy to get wrong:** a camera that moves for every pixel of scroll never lets anyone read. The camera holds still at each district for the first and last 22% of the scroll between two sections and travels only in the middle, with a slight zoom-out mid-flight so you see where you are going.

## Use when

- A developer or infrastructure product with four to six features that each have a natural shape as data (lists, queues, grids, timelines).
- A long landing page that should feel like one continuous place, in the technical voice of [code-labels](code-labels.md).

## Avoid when

- Features are abstract (security, "AI") and would end up as generic buildings: the effect only works when the blocks are real data.
- More than about seven stops; the city gets too big to read from the overview.
- The page already has another large scroll moment such as [scroll-dive-transition](scroll-dive-transition.md) or the [exploded-stack](exploded-stack.md).

## How it works

1. **Data to blocks.** Each district adds groups of unit cells with a height and a colour (white, dim, ink, hot). A seeded random fills in artifact sizes and branch names so the city is identical on every load; about 90 low filler blocks join the districts into one city.
2. **One draw call.** All faces (top, +x, +y), district plates, shadow footprints and the ground grid go into one static WebGL 1 buffer. The vertex shader does the isometric projection, `x' = (x - y) * U`, `y' = (x + y) * U/2 - z * HZ`, and writes depth from `x + y + z`, so the depth buffer handles occlusion and nothing is re-sorted.
3. **Camera.** One stop per section: the whole city first and last, each district centred in between. Position is interpolated linearly, zoom on a log scale with a 16% dip in the middle. The camera follows the scroll target with an exponential lag.
4. **Hover.** On pointer move, each block's six-point silhouette is tested from front to back on the CPU. The hit group's lift goes to 0.55 height units on a spring; the shader adds the lift to up to four group ids passed as uniforms, so lifting never touches the buffer.
5. **District names** are HTML spans laid flat on the ground with a CSS `matrix()`, set at twice the size and scaled down so they stay sharp.

| Setting | Value | Why |
|---|---|---|
| `U` | 30 px per cell at zoom 1 | Cell size on screen |
| `HZ` | 27 px per height unit (`U * 0.9`) | Block heights read clearly |
| Block inset | 0.09 cell between different groups | Separate blocks read as separate |
| Hold at each district | first and last 22% of the scroll between sections | Copy can be read while the camera is still |
| Zoom dip mid-travel | 16% | You see where you are going |
| Camera lag | rate 7 per second | Smooth, slightly weighty follow |
| Hover lift | 0.55 units, stiffness 170, damping 15 | A quick pop with a small bounce |
| Groups moving at once | 4 | Fits in two `vec4` uniforms |
| District zoom | 0.9 to 1.45 by width, 0.85 for wide districts | Fits each district beside the card |

On phones the camera centres the focus in the top third and the copy cards sit at the bottom.

## Requirements

- **Content is HTML:** every feature's copy, stats and code are real text in the cards. The canvas has `role="img"` and a label; hover labels are extras, not the only place a fact lives.
- **Reduced motion:** the camera jumps from one stop to the next at the halfway point of the scroll, with no lag; hover lifts snap.
- **Performance:** the loop runs only while the camera or a spring moves. Cap pixel ratio at 2.

## Performance

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. What makes that possible: one static buffer and three draw calls a frame, the projection and lift done in the vertex shader, hit-testing only on pointer move or while the camera moves, and an idle loop that stops. As a safety net, slow frames (over 24 ms apart, or over 12 ms of script) outnumber fast ones by 10, the pixel-ratio cap drops by 0.5 down to 1, then to 0.75; it never steps back up. Untested: Safari, Firefox, phones, high-DPI screens and real screen readers.
