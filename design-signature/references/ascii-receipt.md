# ASCII receipt

Proper names: scroll-driven receipt, line-printer (teletype) reveal, monospace ledger with dot leaders.

A breakdown is set like a till receipt in plain text: `+----+` rules, `|` sides and dots between label and number. It prints line by line as you scroll, while a large total counts up beside it.

- **Why it works:** honest, plain-text detail with a little theatre. The reader watches the total being earned.
- **Seen on:** contentarchitecture.dev, second section, adding up hours lost per project.
- **Demo:** [../demos/ascii-receipt.html](../demos/ascii-receipt.html)

**Easy to get wrong:** it is not a Markdown table. It is a printed receipt, and the scrolling print head and running total are most of its charm.

## Use when

- You have a real list that adds up: hours, costs, what is included, what a delay costs.
- 10 to 40 short rows, one number each, in a few groups.

## Avoid when

- People need to compare columns, sort or filter. Use a proper table.
- It is a real invoice or checkout. Show the total at once.
- The numbers are invented. A receipt claims to be exact.

## How it works

1. **Markup first:** headings for groups, a list for rows, text for label and number. Build all of it up front.
2. **Draw the rest with CSS:** borders and dot leaders are generated content in `aria-hidden` elements that stretch and clip. The receipt then fits any width with no counting of characters.
3. **Print on scroll:** pin the section. Scroll position gives the number of printed rows. The paper is clipped at a fixed print head and moves up one whole row at a time.
4. **Count the total** from the rows already printed, so number and paper always agree.

| Setting | Value | Why |
|---|---|---|
| Pace | 3 row heights of scroll per row | Slower drags, faster blurs |
| Already printed | 5 rows on arrival | The section is never empty |
| Newest row | Inverted: light on dark | Shows where to look |
| Print head | A bar with a small block sweeping side to side | Makes it a machine, not a fade-in |
| Total | Very large; digits roll in about 700 ms | The answer at a glance |

Move in **whole rows**. A smooth slide looks like any scrolling list; the step is what says "printer". Use tabular figures so numbers do not jitter.

## Requirements

- **Screen readers:** the whole list and the final total are available from the start. Hide the changing counter, and do not make it a live region.
- **Reduced motion, or no script:** show the finished receipt and final total, with no pinning.
- **Phones and short windows:** do not pin. The paper stays put and the head travels down it. Below 901 px wide or 700 px high in the demo.
- **Contrast:** dots and borders can be pale; labels and numbers cannot.
- **Performance:** one clip and one transform per step. Work only while the section is on screen.
