# Peel toasts

Proper names: sticky-note notifications, page-curl dismiss, dog-ear toast.

Notifications arrive as sticky notes slapped onto the corner of the screen, stacked a little crooked. Each has a small dog-ear. Bring the pointer near a note's corner and the corner lifts towards it; drag it and the note peels back; let go far enough, or click, and it peels off and flies away. The notes underneath shift up and twitch when a new one lands on them.

- **Why it works:** a dull system message gets a physical, slightly playful gesture, and dismissing is satisfying rather than a chore. The lifted corner hints that it can be pulled.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/peel-toasts.html](../demos/peel-toasts.html)

## Use when

- Products with a warm, crafted voice: tools for makers, writers, small teams.
- A few notifications at a time that people read and dismiss.

## Avoid when

- Many notifications a minute, or ones that must be scanned fast (monitoring, trading): the charm turns to clutter.
- The product voice is strictly formal.

## How it works

**The fold.** The corner folds along the line `x + y = c`, where `c = width + height - d` and `d` is how far the fold has travelled. The note is clipped to the part below the line; the part beyond it is reflected across the line, `(x, y) -> (c - y, c - x)`, and drawn as the paper's back.

**Only cheap properties per frame.** Each frame changes only `clip-path`, `transform` and `opacity`:

- The paper's back is a square layer with a fixed gradient (crease shadow, a highlight on the roll, then the back colour, darkening slowly towards the tip). The crease sits on a fixed diagonal of the square; sliding the square along the diagonal (`translate(k, k)`) puts it on the fold. Its clip-path is the reflected corner.
- Shadows are pre-drawn: a box-shadow layer under the note, clipped to the note's kept shape grown by 30 px; a solid, faint layer behind the back, clipped to the same shape moved 1.5 px outward (a contact shadow); and a high, soft shadow for landing whose opacity hands over to the resting one.

Do not use `filter: drop-shadow` on the note: a filter over a shape that changes every frame is re-rendered every frame. Measured with four notes stacked while one peels and another arrives (4x CPU slowdown), the pre-drawn layers cut GPU raster work per frame by about two thirds against the filter version.

| Setting | Value | Why |
|---|---|---|
| Resting dog-ear | 7 px | Says "peel me" quietly |
| Hover lift | 19 px plus up to 34 px as the pointer nears the corner (within 130 px) | The corner reaches for the pointer |
| Drag | fold follows 1.15 x drag distance; the note shifts 14% of the drag | Paper resists a little |
| Dismiss on release | a click (under 6 px), past 70 px, or faster than 0.6 px/ms | Otherwise it springs back |
| Peel off | 560 ms: fold runs to the far corner; from 35% the note lifts away (34 px left, 40 px up, -9°); fades from 60% | |
| Arrival | 380 ms: drops from 26 px above at 116% size and 5°, overshoots to 96.5%, settles | The slap |
| Stack | 17 px down and 2.5% smaller per note, ±3.2° and ±6 px random | Hand-placed look |
| Limits | 4 visible, 6 kept | Older ones peel off by themselves |

## Requirements

- **Keyboard:** each note has a real close button; Escape dismisses the newest; focus moves to the next note's close button, or back to the page.
- **Screen readers:** the stack is a labelled region; messages are announced in a polite live region, errors in `role="alert"`. Notes beyond the fourth are `inert`.
- **Timing:** non-error notes leave after 7 s, but not while hovered, focused or held. Errors stay until dismissed.
- **Touch:** drag to peel and tap to dismiss work; the hover lift is mouse only.
- **Reduced motion:** notes fade in and out in 150 ms; no fold, no slap.
- **Performance:** the animation loop runs only while a note moves. With four notes stacked while one peels and another lands, frames stayed at a median of 16.7 ms and a 95th percentile of 16.8 ms under 4x CPU slowdown.
