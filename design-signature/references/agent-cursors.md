# Agent cursors

Proper names: multiplayer cursors, agent presence, marquee build-in, drag-to-render reveal.

A page that is built in front of the visitor. Ten coloured cursors, each with a name tag (`planner`, `researcher`, `writer`, `qa`...), wait at the page edges. As a section scrolls into view, the agents assigned to it fly to their parts, press, drag a dashed selection box across the space where the part belongs, and release. On release the box snaps to the part's true bounds, a scan line sweeps it, and the real element renders top to bottom in stepped frames. Several agents work at once and finish at different moments, so the page assembles in a staggered, busy way. A pill in the corner counts parts built and agents working, with a Rebuild button.

- **Why it works:** for anyone selling agents, automation or teamwork, the page shows the claim instead of stating it: many named workers, each doing its own job, in parallel, and the result is real content, not a progress bar. The marquee drag is a gesture everyone knows from the desktop and from design tools, so it reads instantly as "someone is placing this".
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/agent-cursors.html](../demos/agent-cursors.html)

**Easy to get wrong:** the parts must keep their space while unbuilt (`visibility: hidden`, never `display: none`), or the page jumps on every release and the selections land in the wrong place. And the cursors must look like people moving a mouse: curved, eased paths with overshoot and hesitation. Straight linear moves read as a screensaver.

## Use when

- A portfolio, agency or product page about agents, automation, collaboration or "a team behind you".
- A first visit where the build-in is the one large moment, and the content is ordinary sections of cards, text and figures.
- The audience is on desktop. Touch visitors still get the build, but not the cursors stepping out of their way.

## Avoid when

- Repeat visitors or task-focused pages: making someone wait for content they came to read is a cost. Keep it to the landing page, and finish everything at once on keyboard use (the demo does).
- The page is long and dense: build only the larger parts; leave paragraphs and small labels already rendered.
- The brand has nothing to do with agents or teams. The metaphor is the point; without it the cursors are noise.

## How it works

Every buildable element has `data-b` (which agent builds it) and `data-l` (the label shown on that agent's tag, like `h1` or `svg.chart`). The demo has 37 parts across ten sections. A script in the `<head>` adds a `pending` class before first paint so unbuilt parts are hidden from the first frame.

1. **Queue by scroll.** An IntersectionObserver per section (`rootMargin: 0px 0px -4% 0px`; the last section uses a plain observer, since it may never cross that line) pushes each part onto its agent's queue, staggered by `55 ms x index + random 0 to 240 ms`. The nav is queued at start.
2. **Plan a drag.** Each task becomes a list of timed actions: travel to a corner on a curved quadratic path (bend ±0.28), overshoot by up to 16 px and settle, wait, press, drag to the far corner, release. 62% of drags go top-left to bottom-right, 20% top-right to bottom-left, the rest bottom-right to top-left. A third of drags hesitate partway; all overshoot the far corner by 6 to 22 px and pull back; 40% correct a second time.
3. **Release.** The DOM selection box snaps to the element's bounds, flashes the agent's colour in 4 steps, a 2 px scan line sweeps down in 7 steps over 230 ms, and the element is revealed with `clip-path: inset(0 0 100% 0)` to `inset(0)` on the same 7 steps. The tag reads `writer ✓`, then the agent drifts back to its parking spot beside the content column.
4. **Off-screen work is finished silently.** A part more than 0.6 viewport above or 1.6 below the view is built instantly, so effort goes where the visitor is looking.
5. **Politeness.** When a mouse comes within 110 px of an idle or travelling agent, it eases up to 72 px out of the way. A small `you` tag follows the visitor's own pointer, making them one of the team.

| Setting | Value | Why |
|---|---|---|
| Agents | 10, one colour and name each | Enough to feel like a crowd, few enough to follow |
| Speed per agent | random 0.85 to 1.2; x 0.7 when more than 2 tasks are queued | Agents have their own tempo; a backlog hurries them |
| Travel time | 220 ms + 0.42 ms/px, clamped 260 to 820 ms | Long moves take longer, never sluggish |
| Drag time | 280 ms + 0.45 ms/px of diagonal, clamped 340 to 950 ms | Big parts feel heavier |
| Reveal | 230 ms, `steps(7)` | Reads as rendering, not as a fade |
| Parking | gutter outside the 1,140 px column, 5 slots per side, slow sine drift of 5 to 6 px | Agents stay present but out of the content |
| Pointer avoidance | radius 110 px, push up to 72 px, 90 ms ease | Never under the visitor's hand |

## Performance and practical limits

Measured at 4x CPU slowdown in Chromium at 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms per frame, after these changes:

- **Live marquees on one canvas.** Dragged boxes, dashed borders and the `w x h` size labels are drawn on one fixed full-viewport canvas (pixel ratio capped at 1.5). Resizing dashed DOM borders every frame cost about 5% slow frames at 4x CPU. The DOM box is used only for the release flash, where its size is set once.
- **Measure once.** Parts never change layout while building (visibility only), so all bounds are read once per resize into a map, never during the loop.
- **Transforms only.** Cursors move with `translate3d`, written only when the string changes.
- **Sleep.** The loop stops 1.2 s after the last agent arrives and wakes on scroll, pointer move or a new queue.
- **Adaptive quality.** Busy frames are judged in windows of 90 against the best median seen. More than 7 frames over 1.5 x that median steps down for good: first the size labels go, then only 5 agents may work at once.

Untested: Safari, Firefox, phones, high-DPI screens beyond the 1.5 cap, and real screen readers.

## Accessibility

- **Reduced motion:** the page is complete from the start; agents are drawn parked at the edges, nothing moves, Rebuild is hidden.
- **Keyboard:** the first Tab or Escape builds every remaining part at once, so focus never lands on a hidden element.
- **Screen readers:** the agents layer and canvas are `aria-hidden`. Hidden parts use `visibility: hidden`, so they are skipped until built, then read normally. No-JS visitors get the finished page.
- **Content first:** every part is real HTML; the cursors only decide when it appears.

## Requirements

- One layout pass before building: parts must keep their final size and position while hidden.
- An agent count and names that mean something on the page (roles, teams, tools), not random labels.
- A way to skip: keyboard build-all, the reduced-motion path, and building anything far from the view instantly.
