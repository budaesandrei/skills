# Magnetic filings

Proper names: iron-filings field, vector field visualisation, dipole cursor, compass-needle grid.

A hero covered in thousands of short dashes, like iron filings on paper. Near the main button they all point at it, as if the button were a magnet. Move the pointer through the hero and it becomes a small bar magnet: the filings swing to trace its field lines, then settle back with a slight wobble. A click sends a ring outwards that knocks them flat as it passes.

- **Why it works:** the whole background quietly points at the one thing you want people to do, and the pointer gets something physical to comb through. It is simulated matter you can push, but every dash stays in place, so the page never looks messy.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/magnetic-filings.html](../demos/magnetic-filings.html)

**Easy to get wrong:** filings only rotate. They never move, so the text above them stays readable and the effect costs one angle per dash. Let them drift and it turns into a particle swarm.

## Use when

- A landing-page hero with one main call to action, especially for products about routing, matching, focus or attraction.
- The surface is calm and light (paper, off-white): fine dark dashes need a quiet ground.
- You want the pointer to feel noticed without a cursor-follower.

## Avoid when

- The hero has several competing buttons: the field can only point at one.
- Text sits over most of the hero. The demo dims filings behind the headline, but a text-heavy hero leaves too little field.
- Phones are the main audience and nothing else in the hero moves: on touch there is no hover, only taps.

## How it works

A canvas behind the hero holds a jittered grid of filings: one every 17 px (14 px below 600 px wide), each nudged by up to a quarter of the gap with a fixed hash so it reads as dust, not print. At 1280 x 800 that is about 3,500 filings.

Each frame, every filing adds up the field at its position, then turns towards that direction:

```
field = drift + button + pointer + pulses
drift   = 0.14 along a slow angle:  1.4 sin(0.0042x + 0.036t) + 1.1 cos(0.0051y - 0.028t) + 0.6 sin(0.002(x+y) + 0.016t)
button  = unit vector to the button x 1.25 / (1 + (d / 230)²)              // a single pole
pointer = (3(m·r)r - m) x 2.6s / (1 + (d / 150)³)                           // a dipole; m = pointer heading, r = unit vector from pointer
pulse   = outward x 3.2 x (1 - |d - 950·age| / 70) x (1 - age / 1.4)        // a ring 70 px wide at 950 px/s
```

The pointer's heading `m` follows its movement with a lag (12% per move event), so the magnet turns like a held object. Its strength `s` eases in and out at 4 per second when the pointer enters or leaves.

**Turning.** A filing has no head or tail, so the angle error is wrapped to ±90°. It turns with a spring whose stiffness grows with field strength (`30 + 160 x strength`) at a damping ratio of 0.32: strong fields snap, weak ones drift, and every swing ends in a small wobble.

**Drawing.** Length and opacity follow field strength, so strong regions look denser and brighter. Opacity is sorted into 5 steps in two colours (ink, and the brand colour within 140 px of the button) so the canvas changes fill colour only 10 times a frame. At full quality each filing is one `setTransform` and one `fillRect`, which is light on the GPU; under load the same rotated rectangles are drawn as one path of quads per colour (see Performance).

| Setting | Value | Why |
|---|---|---|
| Spacing | 17 px; 14 px under 600 px | Dense enough to read field lines |
| Length | 6.4 to 15.2 px, by strength | Strong field reads as longer, brighter dashes |
| Width | 1.4 px; 1.25 px on narrow screens | Fine as pencil |
| Button reach | 230 px; 150 px narrow | The halo around the button |
| Pointer reach | 150 px; 110 px narrow, cubic fall-off | A local magnet, not a page-wide one |
| Opacity behind headline | 16%, rising over 90 px (x) and 70 px (y) | Text stays readable |
| Halo around button | up to 75% within an ellipse of 120 px | Where the field leads |
| Under nav items | at most 12% | Keeps the menu clean |
| Damping ratio | 0.32 | A visible settle wobble |

## Requirements

- **Text stays text:** headline, copy and buttons are real HTML above the canvas; the canvas is `aria-hidden`.
- **Touch:** a tap sends a pulse and does not leave a magnet lying on the page.
- **Reduced motion:** run 120 steps off screen and draw the settled field once. All filings point at the button; nothing moves.
- **Motion on its own:** the demo drifts for 5 s after load or the last pointer move, then stops. Nothing loops by itself, so no Pause control is needed. If you keep the drift running, add one.
- **Performance:** cap pixel ratio at 2; stop the loop when the hero is off screen or the tab is hidden; rebuild the grid on resize (debounced) and after fonts load, since the dimming follows the text boxes. The cost grows with area divided by spacing squared: about 3,600 filings at 1280 x 820, 5,900 at 1920 x 1080.

## Performance

**Cheap inner loop.** The button never moves, so its pull on each filing is computed once at layout. The drift turns at about 0.04 rad/s, so each frame refreshes only a quarter of the filings' drift (three sines and a cosine and sine each). The pointer's dipole is skipped beyond five radii, where it adds under 1%. Everything lives in typed arrays.

**Adaptive quality.** Every frame's time is checked; a frame over 25 ms is slow. Frames are judged in windows of 60 (after a 20-frame warm-up at start and after each change):

- more than half the window slow: step down at once;
- 2 or more slow frames in two windows in a row: step down (a single hiccup never does).

Steps only go down during a page view, so the field never flips back and forth.

| Level | Spacing | Pixel ratio cap | Drawing |
|---|---|---|---|
| 0 | 17 px | 2 | one `setTransform` + `fillRect` per filing (light on the GPU, heavy on the CPU) |
| 1 | 17 px | 2 | the same rectangles as one path of quads per colour: about a third of the CPU time, a bit more GPU work. Looks identical |
| 2 | 19.6 px | 1.5 | path |
| 3 | 22.1 px | 1.5 | path |
| 4 | 25.5 px | 1 | path |
| 5 | 29.8 px | 1 | path |

Filings grow by the square root of the spacing step so sparser levels still read as dense filings.

**Measured** in a visible Chromium window, pointer moving continuously, frame times after 10 to 14 s (the display ran at about 57 Hz, so 17.6 ms is one frame):

| | Before: median / 95th | After: median / 95th | Level reached |
|---|---|---|---|
| 1280 x 820, full speed | 17.6 / 18.1 ms | 17.6 / 18.1 ms | 0 (unchanged look) |
| 1280 x 820, CPU 4x slower | 17.7 to 18 / 35.3 to 35.9 ms | 17.6 / 18.1 ms | 0 or 1 |
| 1920 x 1080, full speed | 17.6 / 18.2 ms | 17.6 / 18.1 ms | 0 (unchanged look) |
| 1920 x 1080, CPU 4x slower | 35.3 to 35.5 / 53.1 to 53.8 ms | 17.6 / 18.1 ms | 1 or 2 |

Rebuilding the grid at a step resets filing angles, so the field re-forms around the button once; on a slow device that happens in the first seconds of use. Below level 5 the next step is a WebGL shader running the same field.
