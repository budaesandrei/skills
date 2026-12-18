# Particle form morph

Proper names: particle morphing (point-cloud shape interpolation), particle text, gravitational or repulsion lens (pointer displacement field).

Thousands of glowing dots move between forms as you scroll: a pulsing point of light, a human head that turns and watches the pointer, a heartbeat line, then a word. Wherever the pointer goes, the dots are thrown aside and swept round it, leaving a dark hole ringed with light, like a black hole bending the stars behind it.

- **Why it works:** every form is made of the same dots, so the page feels like one thing changing shape rather than a set of slides.
- **Seen on:** insert.gr, home page. Dot, explosion into a head, head turning on scroll, a pulse line between scenes, the word "insert" in dots.
- **Demo:** [../demos/particle-form-morph.html](../demos/particle-form-morph.html)

**Where the original differs from a first look:**

- The "warp" over the head and the word is one effect: dots inside a circle are pushed out and swept round, so a hole with a bright rim follows the pointer.
- The bar cursor is just a CSS cursor: a 3 x 26 px rounded bar as an SVG image, the shape of a text caret.
- Each scroll step snaps to the next scene (one wheel notch, one scene).
- Resting the pointer on the head for a while turns it into a play button for the studio's video. That is an extra, not part of this pattern.

## Use when

- A hero or brand story where the brand can be told as a few shapes: a logo, a symbol, a face, a word.
- Dark pages. Additive light dots need a dark ground.

## Avoid when

- Light, calm or practical brands. Glowing particles on navy read as "tech" whatever the subject.
- The form must be recognised in a split second. Dot forms take a moment to resolve.
- The page has to work on low-end phones as its main audience.

## How it works

1. **Make every form once, at load,** as one position per particle:
   - **Head:** a union of soft ellipsoids (the same head as [liquid ink scenes](liquid-ink-scenes.md)). For each height, march in from outside to the surface around the vertical axis, then space dots evenly along these rings. The rings give the "scanned" look.
   - **Word:** draw it once on a small canvas and sample filled pixels.
   - **Line:** spread along x; the heartbeat (a few Gaussian bumps) is computed in the shader so it travels.
   - **Dot:** a tiny pulsing sphere, also in the shader.
2. **Upload all forms once.** Each frame sends only about 14 numbers: stage, time, pointer, head angle.
3. **Morph in the vertex shader.** Stage 1.4 means "40% of the way from form 1 to form 2". Each particle starts at its own moment (a random delay of up to 35%), so the change flows. Add a burst along a random direction that peaks halfway: large for the first explosion, small afterwards.
4. **Lens in screen pixels.** For dots within radius R of the pointer: push out by R x 0.45 x k² and sweep sideways by R x 0.3 x k², where k = 1 − distance / R. Brighten and enlarge them by k so the rim glows.

| Setting | Demo | Why |
|---|---|---|
| Particles | 9,000; 5,000 under 700 px | Enough to read a face; fewer on phones |
| Lens radius | 120 px | Bigger than a fingertip, smaller than a letter |
| Release | 1.8 s | Long enough to see the burst, short enough not to wait |
| Head turn on scroll | about 250 degrees over the head's hold | It looks round, then away |
| Morph | 100vh of scroll; holds of 60vh | |

**Performance, measured.** The original moves 7,734 points on the CPU and re-uploads all of them every frame (about 13 to 15 MB a second of buffer uploads, measured). It held 60 frames a second at 1440 x 800 on an Intel UHD laptop, even with fast pointer movement, but froze for 150 to 250 ms at each scene change. The scroll-down stutter the description mentions is those stalls, not the head itself. The demo keeps every form on the GPU and ran at a median of 16.7 ms, 95th percentile 18 ms, on the same machine. Practical limits: blending cost grows with particle count times dot size, so the demo draws fewer particles if frames run over 24 ms for two seconds; cap pixel ratio at 1.5.

## Requirements

- **Real text:** every form is also said in a caption; the word is in the caption as screen-reader text. The canvas is `aria-hidden`.
- **Keyboard:** "Release the dot" is a real button over the dot. Scrolling also releases it, so nobody is stuck.
- **Reduced motion:** no burst, no lens, no drift; forms still change with scroll, at scroll speed.
- **Pause** for the pulse, drift and heartbeat.
- **Touch:** the lens follows touch where the browser reports it; vertical drags scroll (`touch-action: pan-y`).
- **Stop when hidden,** and when paused with nothing moving.
- **Cursor:** a custom bar cursor must keep a hotspot in its middle and a fallback keyword (`text`).
