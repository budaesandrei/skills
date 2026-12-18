# Concentric text with a dot lens

Proper names: concentric kinetic typography, counter-rotating text rings, cursor lens (proximity dissolve), radial ripple.

About thirty rings of text share one centre, and each turns against its neighbours. Near the pointer, letters shrink to dots. A press sends a wave through the rings.

- **Why it works:** sentences run in opposite directions, and the lens takes letters out one by one, so the artwork seems to feel the pointer.
- **Seen on:** contentarchitecture.dev, right half of the hero, and again in the footer.
- **Demo:** [../demos/concentric-text-lens.html](../demos/concentric-text-lens.html)

**Easy to get wrong:** letters under the lens become small dots; they do not just fade. The original repeats one phrase in every ring; the demo uses three sentences for variety. The ripple does not come from moving the mouse: it plays on arrival and when a long press is released.

## Use when

- One hero, cover or closing section that has room to be the artwork.
- The brand has a short phrase worth repeating. It also pairs with the [scroll dive](scroll-dive-transition.md).

## Avoid when

- The text in the rings has to be read. It is texture; say anything important in normal copy.
- Pages for a quick task, or more than one on a page.

## How it works

Draw every letter as a small textured square in one instanced WebGL2 call (the demo does, without a library). The script only turns thirty angles; the graphics card places the letters. Canvas 2D took 10 to 25 ms per frame for the same 5,000 letters, so it only suits small versions.

| Setting | Value (1 = half the longer side) | Why |
|---|---|---|
| Rings | 28 to 30, radius 0.06 to 1.45 | The disc must bleed off the edges |
| Letter size | 14 px inside to 30 px outside, at 1080 px | Gives depth before anything moves |
| Speed | 0.035 rad/s inside to 0.006 outside, alternating direction | Slow. You notice it, you do not watch it |
| Text per ring | One arc of text, dots on the rest, ragged ends | The gaps create the swirl; full rings look like a target |
| Lens | radius 0.35, strength 2.5 | Solid centre, stippled edge |
| Lens movement | follow 14/s, fade 6/s | Slight lag makes it feel physical |
| Ripple | 1.8 s, letters swell 1.5 times, rings kick round | A wave through the text, not a circle drawn on top |

**The lens trick:** give each letter a fixed random number. It becomes a dot when `closeness × strength` passes that number. Letters drop out individually and return in the same order. Fading or scaling them all loses the effect. A sibling lens pushes the marks aside and sweeps them round the pointer instead; see [particle-form-morph](particle-form-morph.md).

**The press:** while held, rings slow and draw in by 12%; release sends the ripple. The original asks for a 0.9 s hold and says so in a label beside the cursor. The demo also answers a plain click, with a smaller wave, because few people find a long press.

## Requirements

- **Screen readers:** the canvas is decoration, `aria-hidden`. The message lives in the heading and copy.
- **Pause:** it moves for longer than five seconds, so give it a visible Pause button (WCAG 2.2.2). I found none on the original.
- **Reduced motion:** one still frame, no lens, no ripple.
- **Touch:** nothing may depend on hover. Keep page scrolling working over the canvas. On phones, stack it under the copy.
- **Performance:** stop when off screen or the tab is hidden; cap pixel ratio at 2; set a background colour behind the canvas in case WebGL is missing.
