# Scroll dive transition

Proper names: scroll-scrubbed zoom-through, portal or iris transition, pinned (sticky) scroll scene.

As you scroll, the artwork on the right widens to fill the screen. The camera then pushes into its centre, a round hole opens there, and you pass through it into the next section.

- **Why it works:** scrolling becomes a journey through the picture rather than a page going up.
- **Seen on:** contentarchitecture.dev, hero into second section.
- **Demo:** [../demos/scroll-dive-transition.html](../demos/scroll-dive-transition.html)

## Use when

- Once per site, from the hero into the first real section.
- The artwork has a natural centre to aim at: rings, a lens, a tunnel, a doorway, an eye.

## Avoid when

- Visitors come to do a task, or return often.
- The next section holds the price, form or phone number and people should reach it at once.
- The page already has another pinned scene.

## How it works

1. **Pin.** The hero is `position: sticky` inside a track that adds 200svh of scrolling.
2. **Lay the next section underneath.** It is real HTML, pulled up behind the hero with a negative margin and pinned for the last 120svh. Nothing is duplicated or swapped.
3. **Drive everything from one number**, scroll progress 0 to 1:

| Progress | What happens |
|---|---|
| 0.02 to 0.30 | Art widens to full screen (`clip-path`); the copy slides 96 px left and fades 1.5 times faster |
| 0 to 0.94 | Zoom to 6 times, growing exponentially (`6 ^ (p ^ 1.3)`), with a turn of about -70 degrees |
| 0.40 to 0.94 | The hole opens to half the screen diagonal, slow first (power 1.6) |
| 0.40 to 0.94 | The next section grows from half size to full size inside the hole |
| 0.94 to 1 | Short rest before normal scrolling resumes |

What makes it feel right:

- **Zoom exponentially.** A linear zoom seems to slow down the closer you get.
- **Open the hole only when the next section is already there.** That moment is `(travel - hold) / travel`, here 0.40. Change one length and you must change the other.
- **Scale the next section too.** Without it you see a mask; with it you see distance.
- **Smooth the progress** (about 12/s) so a notched wheel does not step. Do not take over the scroll itself.

The hole is one CSS radial-gradient mask on the artwork, so this works with any picture, canvas or video.

## Requirements

- **Reduced motion and narrow screens:** no dive. Two ordinary stacked sections, from the same HTML. The original does this below 64rem; the demo below 901 px.
- **Screen readers and keyboard:** normal document order. Hide the hero copy (`visibility: hidden`) once the hole is open, so nobody tabs to an invisible button. Check that links under the hero scroll into view when focused.
- **No traps:** it must run backwards, and anchor links past it must work.
- **Say that it is there:** a small "scroll" cue. The original's cue plays the dive by itself over 2.8 s when clicked.
- **Performance:** animate only transform, clip-path, mask and the canvas. Use `svh` units so phone toolbars do not cause jumps.
