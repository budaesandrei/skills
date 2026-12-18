# CRT roll bar

Proper names: CRT hum bar, rolling scan distortion, VHS tracking band.

Every few seconds a band slides down the picture and pushes it sideways as it passes: sharp at the leading (lower) edge, fading behind. Fine vertical lines cover the picture all the time. Together they read as an old television.

- **Why it works:** a slow, regular disturbance makes a still picture feel like a live signal, without asking for attention.
- **Seen on:** ethiack.com, on every WebGL picture of the site (hero, section backgrounds, cards).
- **Demo:** [../demos/crt-roll-bar.html](../demos/crt-roll-bar.html), with a CSS-only variant for ordinary content.

**Differs from the description:** the "bar" is not drawn as a light stripe. It is a sideways *displacement* of up to about 2% of the width; you see it because edges in the picture jog. It affects only pictures drawn through the site's shader, never the text. A gentle sideways wobble of up to about 0.2% of the width runs everywhere too.

## Use when

- The brand plays on screens, signals, broadcast, surveillance or retro technology.
- There is a large picture or video with strong vertical edges for the band to bend.

## Avoid when

- Product or people photos must look right.
- The picture is soft or empty: the band is invisible on smooth gradients.
- Anyone might read it as a fault: checkout, dashboards, health.

## How it works

For each row, at height `y` (0 at the bottom, as in a shader) and time `t` in seconds:

```
phase  = y * 2 + t
amount = clamp(cos(phase), 0, 1) * clamp(cos(phase + 4) * 10, 0, 1)
shift  = 0.025 * amount * width
```

The second factor switches on sharply, the first fades out slowly, so the band has a hard front edge and a soft tail. It is about 0.43 of the screen tall, crosses in about 2 s, and comes round every 2π s (6.3 s).

| Setting | Value | Why |
|---|---|---|
| Period | 6.3 s | Often enough to notice, rarely enough to ignore |
| Push | 2.5% of the width at most (about 1.9% in practice) | A jog, not a tear |
| Phosphor lines | 1 dark px every 3 px, about 16% (demo, CSS); the original uses a moving 10% sine | Texture all the time, nearly free |
| Glow | 0 on the original; 6% in the demo | Optional: makes the band visible on calm pictures |

**WebGL:** offset `uv.x` by `shift` before sampling. **Canvas 2D** (the demo): redraw the picture, then redraw each 3-pixel row inside the band shifted, and stretch the edge column into the gap. **CSS only:** a soft gradient bar moving with `transform` on the same period. It cannot bend what is underneath, so it reads as light.

## Requirements

- **Pause:** it never stops on its own, so it needs a Pause control (WCAG 2.2.2). One for the page is enough.
- **Reduced motion:** no band; the lines can stay.
- **Flashing:** keep it slow and small. Never flash the whole screen.
- **Text:** keep words out of the distortion.
- **Performance:** do nothing while the band is off screen (two thirds of each cycle in the demo), and nothing when the picture is off screen. With the always-on wobble you redraw every frame; leave it out unless the picture is already being redrawn.

Pairs well with [lagging-spotlight](lagging-spotlight.md) on the same picture, and with [glyph-seam](glyph-seam.md) on a technical page.
