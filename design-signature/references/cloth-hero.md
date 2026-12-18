# Cloth hero

Proper names: cloth simulation, Verlet cloth, position-based dynamics, hanging banner.

A sheet of printed fabric hangs from a rod at the top of the hero, with the headline printed on it. On load a gust lifts it off the wall and lets it settle; after that a faint draught keeps it breathing. Grab any point and the cloth comes with you, pinched and lifted towards you; fling it and it swings, folds and drops back. Brushing across it without pressing pushes it back against the wall. Its shadow on the wall softens as the fabric lifts away.

- **Why it works:** the name is not decoration on top of an effect, it is the effect. Visitors grab it at once because it looks like it will give, and it does: weight, drape and a believable settle. It is simulated matter, drawn crisply, with nothing handmade about it.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/cloth-hero.html](../demos/cloth-hero.html)

**Easy to get wrong:** cloth without shear springs and with soft bending drapes like woven fabric; add diagonal springs or stiff bending and it creases like paper. Also, the pinched point must be pinned to the pointer inside every solver pass, not once per frame, or it lags behind the hand and the sheet feels rubbery.

## Use when

- A portfolio or studio hero where the name or one short line is the whole message.
- The brand is about craft, materials, physical products or motion.
- There is room for a wide band (the sheet is half as tall as it is wide) with copy below it.

## Avoid when

- The headline must be selectable or change often: it is painted into a texture.
- The hero needs several lines of copy, buttons and a picture. The cloth should be the only thing up there.
- The page already has another large moment such as [magnetic-filings](magnetic-filings.md) or [liquid-ink-scenes](liquid-ink-scenes.md).

## How it works

1. **Print the fabric.** A 2048 px wide 2D canvas holds the design: mono small print, the headline in a serif (fitted word by word so italics can mix in), a stitched hem, then a 256 px weave tile multiplied over it so the ink sits in the threads. It is uploaded once with mipmaps and 8x anisotropic filtering.
2. **Build the mesh.** A grid of 40 columns (22 under 640 px) and as many rows as the aspect needs. The top row has zero inverse mass, so it hangs from the rod. Springs join each point to its right and lower neighbours (stiffness 1) and to the point two along (bending, stiffness 0.4). No diagonals.
3. **Step** (Verlet): each point keeps its last position; velocity is the difference, damped by 0.99 and rescaled when frame times change. Gravity is 1500 px/s². Wind pushes only in depth, more on lower rows, along two moving sines.
4. **Solve** the springs 8 times per frame, top to bottom so the pins spread fast. Bending springs run only on every other pass.
5. **Pointer.** Grab picks the nearest point, takes every point within 2.6 grid cells with a squared fall-off, and lifts the pinch 70 px towards the viewer. Brushing (no button, pointer speed over 20 px/s) pushes points within 110 px (70 px narrow) back towards the wall in proportion to speed. The pointer is followed with a lag of 0.5 per frame.
6. **Draw** with WebGL2: normals from neighbouring points, a wrap-around light with a faint sheen and darker folds. The mesh is drawn twice: first flattened onto the wall as the shadow (offset by its depth, with an edge that blurs as it lifts), then as cloth. The back face shows plain fabric colour. A simple perspective (focal length 2200 px) makes near folds larger.
7. **Wall.** Points cannot pass 3 px in front of the wall (depth -90); touching it halves their sideways speed, which reads as friction.

| Setting | Value | Why |
|---|---|---|
| Grid | 40 columns, 22 narrow | Smooth folds at a cost the CPU can carry |
| Sheet | up to 1000 px wide, height 0.5 x width (0.95 narrow) | A banner, not a curtain |
| Gust on load | 3600 px/s², decaying to a quarter each second | Shows it is cloth within a second |
| Draught | 12 px/s², fades out over 3 s after 25 s without input | Alive, then still |
| Wind scale | x min(1, width / 900) | A narrow sheet catches less air |
| Grab | radius 2.6 cells, lifted 70 px | A pinch, not a single pulled thread |
| Iterations | 8, then 6, then 4 under load | Stiffness against cost |

## Requirements

- **Text stays text:** the headline is a real `h1` (visually hidden) and the canvas is `aria-hidden`. The texture repeats it for sighted visitors only.
- **No WebGL2:** the same words show as a plain printed HTML panel in the sheet's place.
- **Reduced motion:** run 150 steps with half the gust off screen and draw one gently draped frame. Input is ignored.
- **Motion on its own:** the loop stops once nothing has touched the cloth for 29 s and it has settled, so no Pause control is needed. If you keep the draught running, add one.
- **Touch:** the grab layer uses `touch-action: none` only over the sheet, so the page still scrolls around it.

## Performance

The hot loops read typed arrays through local variables, and the spring solver is one small function kept monomorphic so the engine optimises it. Only positions and normals are re-uploaded each frame (one `bufferSubData`); UVs and indices are static. The loop stops when the hero is off screen, the tab is hidden, or the cloth has settled. Quality steps down, never up: in windows of 60 frames, more than 8 frames over 21 ms drops one level (8 iterations at pixel ratio 2, then 6 at 1.5, then 4 at 1).

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. Not tested: Safari, Firefox, phones, high-DPI screens, real screen readers.
