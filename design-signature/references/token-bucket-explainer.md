# Token bucket explainer

Proper names: rate-limit meter, token bucket visualisation, live mechanism diagram, explorable explanation.

A rate-limit settings page where the limit is shown as what it really is: a bucket holding 30 dots, one per token. Buttons send test requests: one, a burst of ten, or a steady stream of six a second. Each allowed request lifts a dot out of the bucket; a rejected one flashes a red ring where the next token would be. The empty slot at the top refills as a pie that closes at the refill rate, then pops into a full dot. A log lists each request with its 200 or 429 and the tokens left, and rejected rows count down their `retry-after`. Hover or focus the bucket and the formula appears with the live numbers in it.

- **Why it works:** a limit described in words ("30 burst, 3 per second") is abstract; a bucket you can drain teaches the mechanism in ten seconds, including the subtle part, that a burst is fine and a sustained rate is not. Making a mechanism visible and playable is one of the strongest draws in product and docs UI.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/token-bucket-explainer.html](../demos/token-bucket-explainer.html)

**Easy to get wrong:** every number on the page (the token count, the status, the log, the formula, the dots) must come from one source at one moment, or the picture and the text disagree and the explanation fails. The demo stores tokens only at the last request and derives them for any time: `tokens(t) = min(capacity, tokens₀ + rate x Δt)`. Nothing ticks a counter.

## Use when

- Settings, docs or onboarding for a mechanism people get wrong: rate limits, quotas, retries with back-off, queues, caches, billing meters.
- The real parameters are known and few (two or three numbers).
- The visitor can safely try it: test requests, a sandbox, a simulation.

## Avoid when

- The value is just a reading (use [restless-gauge](restless-gauge.md) or [sparkline-stat-card](sparkline-stat-card.md)).
- The mechanism has many interacting parameters; a picture of one bucket then misleads.
- It would fire real production requests.

## How it works

1. **State:** `tok` and `t0`. A request first settles (`tok = tokens(now)`, `t0 = now`), then spends one token if at least one is whole, otherwise it is rejected with `retry-after = (1 - tokens) / rate`.
2. **Draw** on a canvas: 30 slots in 6 columns by 5 rows, filled from the bottom. Whole tokens are ink dots; the next slot shows the fraction as a pie. The bucket walls, capacity ticks and the "+3.0 tokens/s" tap are painted once per resize to an offscreen canvas and copied in each frame.
3. **Transients:** a spent token rises and shrinks over 420 ms; a rejection ring fades over 600 ms; a completed token pops (grows 35% and settles) over 220 ms.
4. **Text:** the count with two decimals, the status ("Healthy · 12 tokens available" or "Throttled · next token in 0.3s"), the request rate over the last 5 s, and the formula overlay, all from `tokens(now)`.

| Setting | Value | Why |
|---|---|---|
| Capacity | 30 | Matches the plan copy below the meter |
| Refill | 3 tokens/s | 180 a minute sustained |
| Stream | 6 requests/s | Twice the refill: drains in about 10 s, then every other request fails |
| Burst | 10 at once | Visibly fine while the bucket is full |
| Keys | 1, 2, 3 | Fire without reaching for the mouse |
| Log | last 9 rows | Enough to see the pattern |

## Requirements

- **Buttons and log are real HTML:** the stream toggle uses `aria-pressed`; the log is a table with roles; the canvas is `aria-hidden` and the token count is text beside it.
- **The formula is reachable by keyboard:** the bucket is focusable and shows the formula on `:focus-visible`, linked with `aria-describedby`.
- **Live regions:** the token count is an `output` with `aria-live="off"`, because it changes every frame during refill. The status line is a `role="status"`; while throttled its countdown changes every tenth of a second, so on a real product announce only the change between Healthy and Throttled.
- **Reduced motion:** no flying tokens, flashes or pops; the dots and numbers still update, because they are the information.

## Performance

Static drawing is cached; new log rows go into a fragment and are written once per frame, so a burst of ten costs one layout; text nodes are written only when their value changes. The loop runs only while something is changing and stops when the bucket is full and idle. After 20 frames over 24 ms the canvas drops to a pixel ratio of 1, once.

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. Not tested: Safari, Firefox, phones, high-DPI screens, real screen readers. Related: [balance-pricing](balance-pricing.md) uses the same idea of a physical model that carries real numbers.
