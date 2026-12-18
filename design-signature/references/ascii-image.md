# ASCII image

Proper names: ASCII art rendering, glyph halftone, luminance-to-character mapping; with movement, a live text field.

A picture made of characters in shades of grey. There are two versions with different jobs: a large **live field** that flickers and reacts, and a still **thumbnail** that turns into the real picture on hover.

- **Why it works:** the picture has two readings, an image from afar and text up close, and the odd looping character keeps it alive.
- **Seen on:** contentarchitecture.dev. Live field behind the features section; thumbnails in the showcase.
- **Demo:** [../demos/ascii-image.html](../demos/ascii-image.html)

**Easy to get wrong:** only the large features picture flickers on the original. Its showcase thumbnails are still.

## Use when

- **Live field:** one strong subject with a clear outline on a dark section: a face, hand, statue, planet, product.
- **Thumbnails:** a set of mixed screenshots or photos that needs one common look, where hover shows the original.

## Avoid when

- The detail matters: product photos to choose from, diagrams, text in images, people who must be recognised.
- The picture is low contrast or busy. It turns to noise.
- The famous picture is not clearly in the public domain.

## How it works

Both start the same way: shrink the picture to one pixel per character, take its brightness and stretch the contrast to the full range. Allow for characters being about half as wide as they are high, or everything looks squashed.

**Live field.** Each cell shows the next letter of a real sentence; brightness sets only its **opacity**. You can read the picture up close.

| Setting | Value | Why |
|---|---|---|
| Cell | about 14 px high | Larger loses the picture, smaller loses the letters |
| Opacity | brightness ^ 0.6, never below 0.01 before the curve | Lifts mid-tones; the whole section stays faintly written on |
| Flicker | 8% of cells at a time, 2.5 changes per second | Each cell takes a short turn, then returns to its own letter |
| Pointer | Wipes out cells in a soft circle | Same lens as [the text rings](concentric-text-lens.md) |
| Click | A 1.8 s wave of scrambled letters | |

Start each row at a different point in the sentence, or repeated words line up in stripes. Keep the picture still (sticky) while the text beside it scrolls.

**Thumbnail.** About 120 characters across. Brightness picks a character from `.:-=+*#%@` **and** sets its opacity (0.12 to 1). Using both gives far smoother tones than either alone. Draw once; cross-fade to the original over 500 ms on hover.

On a light background, reverse the ramp and use dark ink.

## Requirements

- **Screen readers:** `role="img"` with a description of the picture, or `aria-hidden` if it is only mood. Never expose thousands of letters as text.
- **Keyboard and touch:** show the original on focus too. Touch has no hover, so show it on the page the thumbnail links to. The demo covers hover and focus.
- **Pause and reduced motion:** Pause for the flicker (WCAG 2.2.2). With reduced motion: no flicker, lens or wave.
- **Flashing:** keep changes small and scattered. Never flash the whole field. On data, looping flicker must mean something; see [ambient-data-motion](ambient-data-motion.md).
- **Copy on top:** keep the picture away from text, and check contrast against the faint background letters.
- **Performance:** repaint only cells that changed; idle at 15 frames a second. A full-field wave is the heavy moment: it ran at about 17 frames a second on a busy machine at 1905 px wide, so use WebGL for full-screen fields.
- **Images:** same origin or with CORS headers, or the browser blocks reading the pixels.
