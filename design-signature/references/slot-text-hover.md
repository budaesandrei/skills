# Slot text hover

Proper names: text roll, slot-machine or odometer hover, staggered letter swap.

On hover, each letter of a button label spins upward through a few random characters and stops on the same letter. The letters start one after another, left to right.

- **Why it works:** a small, mechanical reward on something people were about to click anyway.
- **Seen on:** contentarchitecture.dev, on its buttons, set in small uppercase mono.
- **Demo:** [../demos/slot-text-hover.html](../demos/slot-text-hover.html)

## Use when

- The main call to action and a few short labels (about 4 to 20 characters).
- The site already has a technical, editorial or playful voice.

## Avoid when

- Long labels, body links, dense menus, tables or toolbars. If everything rolls, nothing does.
- Destructive or error actions, where the label must be readable at every moment.
- Scripts whose letters join or combine, such as Arabic or Devanagari. Splitting breaks them.

## How it works

1. Keep the real label once, visually hidden. Put the animated copy beside it with `aria-hidden`.
2. Each letter is a window one line high with `overflow: hidden`. Inside is a vertical strip: the letter, four random characters, the same letter again.
3. On hover, the strip moves up five lines. It lands on an identical letter, so the label never changes and no reset is needed.
4. An invisible copy of the letter sets the width of the window, so the button never changes size.

| Setting | Value | Why |
|---|---|---|
| Duration | 520 ms | Long enough to see the reel, short enough not to wait for |
| Easing | `cubic-bezier(.23, 1, .32, 1)` | Fast start, soft stop, like a reel braking |
| Stagger | 28 ms per letter | Reads as a wave; above about 45 ms it feels slow |
| Steps | 5 | Four random characters passing by |

These are the original's values. Two details matter:

- **Stagger only on the way in.** Multiply the delay by the hover state (0 or 1), so all letters return together when the pointer leaves.
- **Choose the random characters from a hash**, not `Math.random()`, so server and browser render the same markup.

Mono type suits it best. With proportional type, wide random letters are clipped by narrow windows.

## Requirements

- **Screen readers:** one clean label, never letters read one by one. The accessible name must match the visible text.
- **Keyboard:** also roll on `:focus-visible`, with a normal focus ring. The original rolls on hover only; the demo adds focus.
- **Reduced motion:** no roll. Keep a plain colour change.
- **Touch:** wrap the hover rule in `@media (hover: hover)`, or it sticks after a tap.
- **Performance:** transforms only, no script after setup. Keep word spaces as real spaces so labels can still wrap.
