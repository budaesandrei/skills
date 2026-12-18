# Agent plan rail

Proper names: live todo list, plan-and-execute UI, agent progress rail, task checklist above the composer.

An agent's plan sits pinned above the message box while it runs: a short checklist of steps, each with a status glyph, a plain status line that says what is really happening (`Copying rows · 1.42M / 2.30M`, `Waiting on venue replies · 2 / 3`), a progress bar, and three controls: show output, pause or hold, and edit. A segmented bar and a clock sit in the header. When the run ends the whole rail folds down into the thread as one quiet line (`✓ Ran 6 steps · 1m 54s · snapshot → diff → dry-run → copy → verify → switch reads`), the agent writes a short summary, and a result card appears. A thin thread is drawn from the folded line's dot down and across to the card; hovering either lights both.

- **Why it works:** an agent run is a process, not a conversation, and a chat log hides that. The rail makes the process the progress indicator, at the place where the person's attention already is (the composer), and lets them steer one step without stopping the run. Folding it to one line keeps the thread short, and the drawn thread keeps the link between "what was done" and "what came out" visible after the fact.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/agent-plan-rail.html](../demos/agent-plan-rail.html)

**Easy to get wrong:** the status text must be specific and true. "Thinking…" on every step throws away the whole benefit. Each step owns a status function that reports its real counter, and a paused or held step says who paused it ("Paused by you", "Held by you").

## Use when

- Agents that run multi-step work with side effects: migrations, bookings, rotations, reports.
- Steps take seconds to minutes, so watching and steering is worth it.
- The person may want to stop before a risky step (a traffic switch, a payment): hold-before-step is the key control.

## Avoid when

- Replies are a single model call. A plan of one step is theatre.
- The agent cannot really pause or edit a step. A control that does nothing is worse than none.
- More than about eight steps: group them, or the rail pushes the conversation off screen.

## How it works

- **Rail.** Opens above the composer with a `grid-template-rows: 0fr → 1fr` transition (0.45 s). Header: task title, `done / total`, a run clock, and on phones a Current / All toggle that shows only the running step.
- **Step states:** queued, held, running, paused, done, stopped, skipped (shown as "Not run"). Each has its own glyph: track ring, spinning arc, drawn tick, pause bars on a dashed ring, or a square.
- **Controls per step.** Show output reveals the step's log lines as they arrive. Pause toggles a running step; on a queued step it sets a hold, so the run stops before that step and waits for "Start". Edit swaps the text for an input; saving a running or paused step restarts it with an `↻ restarted after edit` log line and an `edited` tag that also appears in the folded history.
- **Loop.** One `requestAnimationFrame` loop advances the running step by real elapsed time (capped at 100 ms a frame). When the current step is paused or held the loop sleeps entirely, and any control wakes it.
- **Fold.** A ghost rectangle animates from the rail's box to the folded line's box (520 ms, `cubic-bezier(.65,0,.35,1)`) while the rail collapses. The line expands to the full step list with each step's time.
- **Thread.** An SVG path from the line's dot down and across to the card's top edge, with a 12 px rounded corner, drawn by animating `stroke-dashoffset` over 0.9 s. On hover or focus it turns the accent colour and a dot travels along it using `offset-path`. In the demo the card's first button expands the line, scrolls to it and lights the pair (a real product would give that its own "Show run" control); the second fills the composer with a follow-up.
- **Stop.** Send becomes Stop while busy; Escape also stops. The current step becomes "Stopped", the rest "Not run", and the agent says plainly which steps finished and were not undone.

| Setting | Value | Why |
|---|---|---|
| Status writes | about 10 Hz; bars glide between writes on a 0.1 s linear transition | Smooth bars, few DOM writes |
| Step durations (demo) | 1.2 to 5.2 s | Long enough to try every control |
| Stream speed | 0.11 characters per ms, after a 520 ms "Planning" wait | Readable, like a fast typist |
| Fold | 520 ms ghost move | Reads as the rail settling into the thread |
| Scroll stick | within 80 px of the bottom | Scrolling up stops follow and shows Jump to latest |
| Reply anchor | never scroll the start of the current reply above the top | The reader starts at the beginning |

## Performance and practical limits

Measured at 4x CPU slowdown in Chromium at 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. What makes that possible, from the code:

- Status text sits in fixed-size boxes with `contain: strict` (the clock, the counter, each step's status), so a changing number relayouts only its own box.
- Progress bars and segments move with `transform: scaleX`, never width.
- The spinner rotates an HTML wrapper around the SVG, which the compositor can animate; rotating the SVG itself cannot be.
- The dot grid is on the static stage, not the scrolling log, so scrolling and streaming never repaint it; the log has `contain: strict`.
- Streaming appends to one text node per paragraph instead of rebuilding HTML.
- The loop stops while nothing runs.

Untested: Safari, Firefox, phones, high-DPI screens and real screen readers. The plans and timings are scripted; a real agent must stream genuine step events.

## Accessibility

- Messages are `article`s with a hidden heading ("You said" / "Halyard said"); a skip link goes to the message box.
- One polite live region, placed once, announces finished replies and stops; step status boxes are `aria-live="off"` so ticking counters are never read out.
- Every icon button has a label that names the step and the action ("Hold before step 5", "Resume step 3"), and `aria-pressed` / `aria-expanded` where it toggles.
- Keyboard: Enter sends, Escape stops, Enter / Escape save or cancel a step edit.
- Reduced motion: no spinner, caret, fold animation or travelling dot; the thread is drawn at once and streamed text appears whole.
- State is never colour alone: each state has its own glyph and words.

## Requirements

- An agent runtime that reports real step events, can pause between steps, and can restart a step with new instructions.
- Stop must cancel the work upstream, not just the animation, and keep the partial result.
- The result card keeps its link to the run that made it.
