# Fluid smoke hero

Proper names: stable fluids, GPU Navier-Stokes, Jos Stam solver, ink or smoke simulation, splat field.

A dark landing-page hero filled with slow, curling smoke. On load a single stroke of amber smoke crosses the page. Moving the pointer stirs it: the smoke follows a slightly lagging hand, trails amber behind it and curls into eddies. A click throws a burst of blue smoke outwards in a ring. The headline, copy and buttons sit on top as ordinary HTML, and the smoke dims behind them so they stay readable.

- **Why it works:** fluid is the most convincing "live matter" a browser can draw. Every gesture leaves a different, permanent-looking mark that keeps moving after the hand stops, so people stay and play. It looks like a precise simulation, not a gradient.
- **Origin:** designed for this catalogue; the solver is the standard GPU stable-fluids method.
- **Demo:** [../demos/fluid-smoke-hero.html](../demos/fluid-smoke-hero.html)

**Easy to get wrong:** plain additive colour reads as a glow, not smoke. The demo shades the smoke from its own density gradient (a light from the top left) and tone-maps with `1 - exp(-d)`, so thick smoke saturates instead of clipping, and adds a one-step dither so the dark gradients never band.

## Use when

- A product or developer landing page on a dark ground, especially about compute, simulation, flow, data streams or audio.
- One headline and one or two buttons, with space around them for the smoke.
- You want the pointer to be a force without anything that looks like a cursor effect.

## Avoid when

- The ground must be light: smoke on white turns muddy.
- The page has another large moment ([magnetic-filings](magnetic-filings.md), [particle-form-morph](particle-form-morph.md), [liquid-ink-scenes](liquid-ink-scenes.md)). Pick one.
- WebGL2 with float render targets cannot be counted on and an empty dark hero would be a loss.

## How it works

All state lives in half-float textures (two channels for velocity, two for dye, one for pressure). Each frame runs these full-screen passes:

1. **Splats** queued by input add a Gaussian blob of velocity and dye.
2. **Curl** of the velocity, then **vorticity confinement** (strength 12) adds back the small swirls the grid loses.
3. **Divergence**, then **pressure** by Jacobi iteration (20 passes), warm-started from 80% of the last frame's pressure.
4. **Project:** subtract the pressure gradient so the flow has no sources or sinks.
5. **Advect** velocity (dissipation 0.55) and dye (dissipation 0.16) along the velocity.
6. **Display:** two dye colours (amber `1, .5, .2` from the pointer, blue `.32, .46, 1` from clicks), shaded and tone-mapped over a near-black ground, dimmed by 55% inside the copy's box with a soft edge.

The simulation grid is coarse (144 cells on the short side) and the dye is finer (720), which is what keeps it cheap: the eye reads detail from the dye, not the velocity.

| Setting | Value | Why |
|---|---|---|
| Pointer splat | radius 0.0009, dye up to 0.16, velocity = pointer speed x 1.1 | Thin trails that curl rather than blobs |
| Pointer lag | 0.55 per frame | The smoke follows a hand, not a mouse |
| Click | one blue splat (1.3, radius 0.0014) plus a ring of 10 outward pushes | A burst, not a blob |
| Intro | 16 splats along a curve, one every 45 ms | The hero never starts empty |
| Copy mask | 55% dimmer inside the copy box, 0.08 feather | Text stays readable |
| Sleep | 12 s after the last input | The smoke has faded to near still |

## Requirements

- **Text stays text:** everything readable is HTML; the canvas is `aria-hidden`.
- **No WebGL2 or float targets:** the script returns early and the copy sits on the plain dark ground. Design the hero so that is acceptable.
- **Reduced motion:** run the intro stroke and 90 steps off screen, then draw one still frame. Input is ignored.
- **Motion on its own:** the loop stops 12 s after the last input, so no Pause control is needed.
- **Resize:** the old state is scaled into the new textures, so the smoke survives a window resize.

## Performance

One shared vertex shader draws a single triangle per pass (no buffers). Uniform locations are looked up once per program. The loop stops when the hero is off screen, the tab is hidden, or 12 s after input. Quality steps down, never up: in windows of 60 frames, more than 8 frames over 21 ms drops one level.

| Level | Sim | Dye | Pressure passes | Pixel ratio cap |
|---|---|---|---|---|
| 0 | 144 | 720 | 20 | 1.5 |
| 1 | 112 | 512 | 14 | 1.25 |
| 2 | 88 | 384 | 10 | 1 |
| 3 | 64 | 256 | 6 | 0.75 |

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. Not tested: Safari, Firefox, phones (float render targets and GPU fill rate are the risks there), high-DPI screens, real screen readers.
