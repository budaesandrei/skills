# Section console

Proper names: live log panel, activity feed, developer-console side panel, typewriter code panel.

A narrow panel beside the page, styled as a code editor with line numbers, that types new lines as things happen: the page loads, a section comes into view, a button is pressed, a field is checked. It can be opened and closed from the top bar, and the page narrows to make room.

- **Why it works:** it gives the page a second voice that speaks the visitor's own actions back, and it tells a technical audience "we are like you" without saying it.
- **Seen on:** ethiack.com, "Console.log" on the right of every page.
- **Demo:** [../demos/section-console.html](../demos/section-console.html), together with [code-labels](code-labels.md) in its top bar.

**What the original really does:** every section carries a short snippet of pseudo-code that summarises it (`while (you.talk()) { threat.moves_fast(); }`). When the section's top reaches the middle of the screen, the panel types it at about 110 characters a second. Nothing in it reflects real events. It is open by default on wide screens on the home page, closes below a large breakpoint, and toggles with **Ctrl+C** when no text is selected, which takes over a shortcut people expect to copy with.

## Make it honest

Pseudo-code that only looks like activity is decoration, and readers who know code can tell. Two ways to make the panel earn its space:

1. **Real events.** Print what actually happened on this page: load timings from the Performance API, the section reached and how far down, buttons pressed, a field checked as valid or not, copy, resize, tab hidden. In a product, print the real thing: a build that ran, a request and its status, a price recalculated.
2. **Clearly illustrative.** If a line is a sketch, label it (`// sketch, not live`). Never show invented scans, IP addresses, threats or "hacking" text as if they were happening.

Never log anything personal: not what someone typed, only whether it passed.

## Use when

- The audience reads code or logs: developer tools, infrastructure, data, security, APIs.
- The product itself produces events worth showing, and the panel can preview it.

## Avoid when

- The audience does not read code. It looks like an error.
- Content is long reading: the panel costs a quarter of the width. Keep it closed by default there.
- You have nothing real to print and would only be decorating.

## How it works

| Part | Value | Why |
|---|---|---|
| Trigger line | a zero-height line across the middle of the screen (`rootMargin: -50% 0 -50% 0`) | Exactly one section is "current" at a time |
| Typing speed | 700 characters a second in the demo; about 110 on the original | Fast enough never to fall behind events |
| Queue | one line at a time, later lines wait | Lines never interleave |
| Width | 380 px; the page narrows rather than being covered | Nothing hides under it |
| Narrow screens | a bottom sheet, closed by default | |
| Scrolling | follow the end only if the reader is already at the end | Reading back is not interrupted |

Colour the syntax with a few spans after escaping the text, so nothing from the page is ever inserted as HTML.

## Requirements

- **Screen readers:** a labelled region with `role="log"` and `aria-live="off"`, so it can be read on request without announcing every scroll. The toggle has `aria-expanded` and `aria-controls`.
- **Keyboard:** the toggle is a real button; the log is focusable for scrolling. Do not take over Ctrl+C or other common shortcuts.
- **Reduced motion:** lines appear whole, with no blinking cursor and no slide.
- **Performance:** typing is a short loop per line and stops when the queue is empty. Cap the number of lines (300 in the demo).
- **Privacy:** log events, never values typed by the visitor.
