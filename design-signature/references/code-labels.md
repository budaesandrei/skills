# Code labels

Proper names: code-styled UI copy, filename navigation, developer-voice microcopy.

Interface labels written as if they were code: the home tab is `Index.page`, sections are `Work.section` and `Pricing.section`, the side panel is `Console.log`, an article's tags are `Article.tags`. Set in a monospace face, with the "extension" dimmed.

- **Why it works:** a single, cheap choice of wording makes the whole interface sound like the product's world. No animation needed.
- **Seen on:** ethiack.com, the top bar of every page (`Index.page`, `Issue.section`, `Hackian.section`, and so on), with `Console.log` on the right.
- **Demo:** the top bar of [../demos/section-console.html](../demos/section-console.html).

Kept separate from [section-console](section-console.md) because each works without the other: the labels need no panel, and the panel can sit under plain labels.

## Use when

- The audience writes code or works with files: developer tools, data, security, studios that build software.
- The labels are few and short, and the plain word is still readable inside them (`Pricing.section`, not `prcSec`).

## Avoid when

- Anyone outside that audience must find their way: shops, public services, health, anything with older or non-technical visitors.
- The labels would need explaining. Navigation must be understood at a glance.

## How it works

- Write the label as `Name` + dimmed `.kind`: `.page` for the current page, `.section` for parts of it, `.log`, `.tags`, `.json` for panels and lists. Pick one convention and keep it.
- Mono type, small size, generous horizontal padding; mark the current item with colour and an underline.
- The current section follows the scroll: one IntersectionObserver with a line across the middle of the screen, setting `aria-current` on the matching link.
- On narrow screens the bar scrolls sideways rather than wrapping.

| Setting | Value | Why |
|---|---|---|
| Type | 12 px monospace | Reads as code, takes little room |
| Extension | 55% opacity | The word stays the label; the extension is flavour |
| Active marker | accent colour + 2 px underline | Not colour alone |

## Requirements

- **Screen readers:** the extension is read aloud ("Pricing dot section"). If that grates, put the extension in an `aria-hidden` span and keep the plain word.
- **Keyboard:** they are ordinary links and buttons; nothing special.
- **Translation:** keep the code part out of translated strings, or translate the name and keep the extension.
