# Neo-pixel scene

Proper names: neo-pixel, HD pixel art, high-fidelity pixel art, retro-futurism. The look old hardware promised but could not deliver.

A full-screen night street drawn as pixel art, small and scaled up with crisp, nearest-neighbour pixels, then lit with things no old machine could do: neon signs that bloom softly into the air, rain in three depths, wet pavement that reflects the street with ripples, smooth parallax between four layers, and the pointer as a warm lantern that lights what it passes and parts the rain around it. The neon signs are the menu: hover makes one glow brighter, a click flies the camera along the street to its building, and each sign stutters on like a real tube when its section arrives.

- **Why it works:** the pixels say "made by hand, with constraints", the light says "now". Retro copied literally, such as an old desktop with grey windows, reads as merely nice. Retro rebuilt with fidelity old hardware could not reach (thousands of colours, smooth sub-pixel motion, real bloom and reflections) reads as new.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/neo-pixel-scene.html](../demos/neo-pixel-scene.html)

**Easy to get wrong:** pixel scale and motion. The art must be scaled by a whole number (the demo uses `P = max(2, floor(screenHeight / 200))`) so every art pixel is the same size, yet the camera must glide, not step a whole art pixel at a time. The `sharp()` shader function does both: it samples texels crisply but antialiases the one screen pixel at each texel edge, so the art can sit at any sub-pixel offset without shimmering.

## Use when

- A portfolio, game studio, music or event site with one immersive hero or a whole-page scene.
- The brand can carry night, neon and a little melancholy; the scene reads as a place to walk through, in the spirit of "space as navigation".

## Avoid when

- The brand is calm, bright or corporate: neon rain will fight it.
- The visitor needs to read long text over the scene; cards need solid backgrounds here.
- The page already uses [lagging-spotlight](lagging-spotlight.md), [crt-roll-bar](crt-roll-bar.md) or [pixel-swirl-hover](pixel-swirl-hover.md): those copy the old screen, this one surpasses it. Pick one stance.

## How it works

1. **Art generated in code**, with a seeded random: far skyline, mid towers with an elevated train track, near street with shops, lamps and five landmark buildings. Each layer is two textures: albedo, and emission whose alpha also marks a window as steady, slowly blinking or quickly blinking. Signs and characters (walkers with umbrellas, a cat, a train, flying cars) share one sprite atlas, drawn as instanced quads.
2. **Sky** is drawn by a shader at art-pixel resolution into a small buffer (gradient, clouds, stars, a shaded moon), quantised to 48 levels with a 4x4 Bayer dither, then upscaled crisply. Smooth extras on top (moon halo, two sweeping searchlights) are deliberately not pixelated.
3. **Bloom without blur passes:** each layer adds its own emission texture sampled at blurred mipmap levels (about 2.4 and 4.6), and the final pass adds the whole scene's mipmap 4.5.
4. **Final pass:** wet reflection below the kerb with noise-shaped puddles and ripples; the lantern, which brightens dark colours more than light ones; three layers of rain streaks computed per pixel and pushed aside within 8 to 24 art pixels of the pointer; splashes on the pavement; a vignette.
5. **Camera:** scroll moves it between landmarks, holding until 42% of a section before easing on. A sign click flies there in 0.7 to 1.5 s with a small rise mid-flight; wheel, touch or keys cancel a flight. Each layer also shifts slightly with the pointer.

| Setting | Value | Why |
|---|---|---|
| `SH` | 200 art pixels tall | Sets the pixel size: about 4 to 5 px per art pixel on a laptop |
| Layer parallax | far 0.16, mid 0.42, near 1 | Depth without a 3D engine |
| Lantern radius | 34 art pixels | A pool of light, not a spotlight |
| Rain parting | shield 8 to 24 art px, hole 7 to 8.5 | Rain bends around the lantern |
| Sign level | idle 0.9, active 1.12, hover 1.55 | The menu reads at a glance |
| Sign boot stutter | 0.55 s | A tube flickering on |
| Hue drift | ±0.045 over minutes | Neon that is never quite still |
| Flight | 1.1 ms per art pixel, 700 to 1500 ms | Scaled by distance |

## Requirements

- **Keyboard:** the header nav holds real links; in-scene sign buttons are pointer extras (`tabindex=-1`, `aria-hidden`). Section headings take focus after a jump.
- **Motion on its own:** rain loops, so there is a Pause button; paused, the loop stops once the camera settles. Reduced motion starts paused on a fixed frame.
- **No WebGL 2:** a CSS gradient and the HTML content remain, and navigation still scrolls.

## Performance

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. What makes that possible: no image files and no per-frame texture uploads, the sky shaded at art-pixel resolution, one instanced draw per sprite group, bloom from mipmaps instead of blur passes, and a single full-screen final pass. As a safety net, frames are judged in windows of 90; two slow windows in a row (median over 20 ms or 95th percentile over 25 ms) drop a tier, never back up: tier 1 renders at pixel ratio 1 with two rain layers, tier 2 also stops building scene mipmaps, which removes the scene bloom and the reflection haze. Untested: Safari, Firefox, phones, high-DPI screens and real screen readers.
