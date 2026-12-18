# Terminal-render hero

Proper names: build-log page load, self-assembling page, terminal boot sequence, scaffold-then-render reveal.

On the first visit a small terminal appears at the bottom of the page and types a build command. Its log then lists the parts of the page ("✓ compiled nav 6ms", "✓ rendered stack.svg 9ms"), and as each line prints, an orange scaffold box with a label like `<section.hero> 1116×412` draws itself over that part of the page, and the real content renders into it in a few stepped frames. When the log ends ("ready built 8 parts in 54ms") the terminal shrinks into a small pill in the corner with a Replay button.

- **Why it works:** for a developer product the page load becomes a demonstration of the product's own world: builds, logs, fast feedback. The log is the reveal, so the motion carries the technical voice instead of a generic fade.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/terminal-render-hero.html](../demos/terminal-render-hero.html)

**Easy to get wrong:** making people sit through it. The sequence runs once per browser session (and again on an explicit reload), takes about 5 seconds, and Skip or Esc finishes it at once. The decision is made in a tiny script in the `head`, before first paint, so returning visitors never see the content flash hidden and back.

## Use when

- Developer tools, CLIs, build and deploy products, where a build log is familiar and pleasing.
- The page splits naturally into six to ten parts with honest labels.

## Avoid when

- The audience is not technical: a log reads as noise.
- The page is long and the first screen does not show most parts; scaffolds for parts below the fold are built where nobody sees them. Keep it to what is on or near the first screen, or build the rest on scroll.
- The page has its own large intro moment.

## How it works

1. **Mark the parts** with `data-part` and a `data-label` (`<header.nav>`, `stack.svg`, `halyard.toml`). While the `boot` class is on `<html>`, every part is hidden with `clip-path: inset(0 0 100% 0)` and nudged down 12 px.
2. **Type the command** with slightly uneven key timing, then print the log one line at a time; each line's delay is `150 + ms x 14` ms, so "slower" parts take visibly longer.
3. **Each line builds its part:** a scaffold box is measured from the part's bounding box, grows left to right in 0.17 s, the part reveals 150 ms later (clip opens in 7 steps over 0.26 s, a small springy rise), and the scaffold blinks off at 520 ms.
4. **Dock:** the terminal's rectangle is transformed onto the pill's rectangle (a FLIP move) while its contents fade, then the pill appears.

| Setting | Value | Why |
|---|---|---|
| First line delay | 260 ms | Reads as a terminal opening |
| Key interval | 24 ms plus 0 to 36 ms | Typed, not pasted |
| Line spacing | `150 + ms x 14` ms | The log's own timings set the rhythm |
| Scaffold grow | 0.17 s | Quick, like a selection box |
| Content reveal | `steps(7)` over 0.26 s, rise of 12 px with overshoot | Rendered, not faded |
| Scaffold off | 520 ms after its line | Long enough to read the label |
| Dock | 0.44 s | The terminal lands on the pill |
| Whole sequence | about 5 s | Short enough to watch once |

The log's numbers should add up (the demo's eight timings sum to the 54 ms in the last line); a wrong total is the kind of detail this audience notices.

## Requirements

- **Skippable:** Skip button and Esc at any time; a Replay button afterwards.
- **Once:** `sessionStorage` records that it ran; only a reload replays it automatically.
- **Reduced motion:** the page shows at once; Replay opens the finished log to read, with no movement, and its button closes it.
- **Screen readers:** the terminal and scaffolds are `aria-hidden`; the content is ordinary HTML throughout. `clip-path` hides parts visually only, so reading order is never affected.
- **If the script fails** the `boot` class would leave parts hidden; keep the head script and the main script together, or add a timeout that removes `boot`.

## Performance

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. What makes that possible: no animation loop at all, only timers and CSS transitions on `clip-path`, `transform` and `opacity`; each part's box is measured once, when its line prints. Untested: Safari, Firefox, phones, high-DPI screens and real screen readers.

Related: [section-console](section-console.md) (a console that keeps printing real events after load), [code-labels](code-labels.md), [ascii-receipt](ascii-receipt.md).
