# Physics letters

Proper names: physics typography, falling letters, 2D rigid-body text (usually built with Matter.js).

A line of large type that, once touched, drops into a pile at the bottom of its band. The letters bounce, tip and come to rest on their real shapes. Sweep the pointer through the pile and you kick them into each other; on touch you drag one.

- **Why it works:** a name stops being a logo and becomes a toy. People play with it, and they stay at the bottom of the page a little longer.
- **Seen on:** fineacts.co, the big wordmark in the footer.
- **Demo:** [../demos/physics-letters.html](../demos/physics-letters.html), with three presets: wordmark, product name, badges.

**Easy to get wrong:** on the original the letters do not fall when the page loads. They sit in a line until the pointer first enters the band (on touch screens: 1 s after the band is 60% in view). The pointer does not drag on desktop: it only pushes, along the path it travelled.

## Use when

- The closing band of a site, a 404 page, a launch or "thank you" screen: places with room and nothing urgent to do.
- A short word with character carries the brand: a studio or shop name, a product name ("Bramble 2"), a campaign word ("Sale", "Open").
- A set of short labels people can pick up: product badges (New, Vegan, -20%), skills on a portfolio, menu tags, event topics. Pills behave especially well.
- A playful or crafted brand: toys, food, events, creative studios, schools' open days.

## Avoid when

- The text must stay readable to do its job: navigation, prices, legal names, anything people copy.
- The band holds links or a form. Falling letters cover them, or hide them in a pile.
- Long words or many letters: past about 30 pieces it is a heap, not a word, and the cost rises with every pair.
- Serious, regulated or grief-related brands.

## How it works

1. **Measure, then let go.** Lay the word out as normal HTML, split into one span per letter (or per badge). Read each span's position, then measure the glyph's *ink box* with canvas `measureText` (`actualBoundingBox*`). Letters must rest on their ink, not on their line box, or they float above the floor.
2. **Give each piece a body.** Matter.js rectangles on the original. The demo writes its own small engine instead: each letter is a few circles around the edge of its ink box (a rounded box that tips over and then lies still), each badge a row of circles (an exact capsule).
3. **Floor, walls, ceiling** are static bodies around the band. The original's floor follows its footer layout: a step, higher on the left over the menus, lower on the right.
4. **Start the fall** with a nudge towards the middle plus a little random spin, so the word does not drop as one stiff block.
5. **Draw with transforms.** Each frame, set `translate() rotate()` on the spans. The text stays real text, crisp at any zoom.

| Setting | Original | Demo | Why |
|---|---|---|---|
| Gravity | 0.8 (Matter units) | 2600 px/s² | Quick, heavy fall |
| Bounce (restitution) | 0.65; floor 0.9 | 0.45, none on resting contact | Lively first bounce, then it settles |
| Friction / air | 0.1 / 0.003 | 0.35 / 18% a second | |
| Top speed | 30 px a step | 1800 px/s | Stops a fast swipe throwing letters through each other |
| Pointer push | 24 px wide path, 60% of pointer speed, spin 0.5 | same | Letters near the path are kicked along it, and spun if hit off centre |
| Touch drag | spring, stiffness 0.1, grabs within 60 px | same idea | Fingers cannot "sweep" without scrolling |

## Requirements

- **Screen readers:** the word is one element with an `aria-label`; the letter spans are `aria-hidden`. The fall changes nothing in the reading order.
- **Keyboard:** offer Drop, Shake and Reset buttons, or leave the word as decoration that does not need operating.
- **Reduced motion:** do not drop by itself. The demo still lets people press Drop, since they asked for it.
- **Touch:** grabbing a letter must stop the page scrolling only while held (`touch-action: none` during the drag, `pan-y` otherwise).
- **Stop work:** sleep when nothing moves, and when the band is off screen. The original keeps its loop running for ever once triggered; the demo stops after about a second of stillness and wakes on the next touch.
- **Resizing:** rebuild from the HTML layout. Do not try to scale a pile.
- **Performance:** 10 letters is trivial; 30 is still fine; every extra piece adds pairs to check. Use transforms only, never `top`/`left`.
- **Fonts:** wait for `document.fonts.ready` before measuring, or bodies fit the fallback font.

Pairs well with [slot-text-hover](slot-text-hover.md) on the buttons above it: the same idea of letters that move, kept small.
