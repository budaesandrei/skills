# Liquid ink scenes

Proper names: metaballs (implicit surface, thresholded density field), ink flood or colour-wipe transition, two-colour XOR composition; for the type, ink bleed or worn-edge text.

The object on screen, here a head, is one flat shape of liquid ink. It turns towards the pointer, stretches and drops bits of itself where the pointer drags through it, and specks float inside it. When you scroll, the object swells and the next scene's background colour floods out from it, then the next object gathers out of a blob. Ground and object swap colours every scene. Large headline letters roughen under the pointer, as if the ink were worn.

- **Why it works:** two colours and one material make every scene feel like part of the same substance. The transition is no longer a cut: the old object turns into the new page.
- **Seen on:** plastichuman.org (blue `#1f3cff` and white, a head, a bottle, a heart, a brain, a planet; "Plastic Human" title on the first screen).
- **Demo:** [../demos/liquid-ink-scenes.html](../demos/liquid-ink-scenes.html)

**Where the original differs from a first look:**

- The "goo" is not a 3D liquid. It is a cloud of 9,000 points from a scanned model, splatted at half resolution, blurred and cut at a threshold. It looks flat because it is flat: one colour, no shading.
- Moving the pointer through the object tears small patches off (a CPU loop over every point), and a 128-cell water simulation ripples everything a little.
- The "abrasive" letter edges are the same trick applied to type: blurred letters cut at a threshold that drops and gets grainy where the pointer has been. The roughness fades as the trail evaporates.
- On the dose slide the head literally gets more or fewer holes (specks) as you change the answer.

## Use when

- A story told in a few full-screen scenes, each with one strong object: a product, an organ, a symbol, a face.
- A brand that can live with two flat colours for a while.
- One large moment per site. It owns the page while it runs.

## Avoid when

- People come for facts they need fast. The original hides its numbers inside a long pinned scroll.
- The object needs photographic detail or colour. A flat silhouette must be recognisable from its outline alone.
- The brand has three or more colours that all must appear here.

## How it works

The demo is a cheaper rebuild: no point cloud, no blur passes, no fluid. One full-screen shader pass.

1. **Shape = a sum of soft ellipsoids.** A head is about 14 of them (cranium, brow, nose, lips, chin, jaw, ears, neck). Each is turned in 3D on the CPU and projected to a 2D Gaussian, which the shader sums and cuts at 0.5. The shape turns and morphs by changing a few dozen numbers.
2. **Only shade where the object is.** Pixels outside the object's bounding box skip the loop. The edge width is taken outside that branch, or a seam shows at the box.
3. **Goo.** Blobs near a moving pointer are pushed along its velocity and spring home (stiffness 26, damping 7). A fast stroke inside the ink breaks off small round drops that fly, slow down and fall back; while near, they merge with the body and show a neck.
4. **Specks** are small circles subtracted inside the body. Change their number per scene to show "how much" of something.
5. **Flood.** During a transition a circle of the next ground colour grows from the old object's centre, with a noisy edge. Because objects always take the other colour, the old object and the new ground are the same colour: the object appears to explode into the page.
6. **Type** is drawn once into a texture: crisp letters in red, blurred letters in green. The shader picks between them and the threshold drops along a fading pointer trail (16 points), with pixel grain and coarse noise mixed in. The result is XORed with what is underneath, so it reads over both colours.

| Setting | Demo | Original | Why |
|---|---|---|---|
| Transition length | 110vh of scroll, holds of 70vh | about 110vh, holds 35 to 180vh | Long enough to watch, short enough not to feel stuck |
| Old object melts | 5% to 50% of the transition | 15% to 50% | It must be gone before the new one gathers |
| Flood radius | eases the covered area (square root) | same | Easing the radius makes the last corners flash |
| New object | dense core at 50%, full at 95% | 50% to 90% | Arriving as a core reads as forming, not fading |
| Head turn | 0.35 rad at the screen edge, 0.12 rad sway | same idea: 0.35 rad, sway 0.15 | Alive without wobbling |
| Type trail | 70 px, fades at 1.4/s | similar, tuned per screen | Wear follows the hand and heals |

**Performance, measured.** The original runs a point splat, an ink trail, two blur passes, a fluid solve (12 pressure steps) and a CPU loop over 9,000 points while the pointer moves, at up to 2x pixel ratio. On an Intel UHD laptop at 1920 px wide (canvas 2400 x 1138) the browser tab stopped answering for over 45 seconds on the "Your dose" slide. The demo's single pass ran at 60 frames a second (median 16.7 ms, 95th percentile 18.8 ms) at 1440 x 800 on the same machine, while dragging through the head and scrolling through transitions. Practical limits: about 30 blobs and 16 specks per object; cap pixel ratio at 1.5; the demo also drops its render scale when frames run over 24 ms for two seconds, and stops drawing when nothing moves.

## Requirements

- **Real text:** the headline is real HTML, transparent, and the canvas draws it from that element's own layout, so it stays selectable and readable. Hide the canvas from screen readers.
- **Reduced motion:** no sway, no goo, no droplets, no head turn; scenes still change, but only as fast as the reader scrolls (the original does the same).
- **Pause** for the idle sway and edge wobble.
- **Contrast:** two colours only, so check the pair at small sizes. Small copy sits away from the object or uses the scene's object colour.
- **Touch:** the canvas keeps `touch-action: pan-y`, so vertical drags scroll; taps and sideways drags still reach the goo.
- **Narrow screens:** the object sits in the lower half, cut by the screen edge at the neck, and all text sits above it.
- **Stop when hidden:** an IntersectionObserver stops the loop once the scenes have scrolled away.
