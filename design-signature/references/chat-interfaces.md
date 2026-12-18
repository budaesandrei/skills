# Chat interfaces

A guidance note for designing chat and agent interfaces in this direction. It has no demo of its own; the four patterns it points to do: [agent-cursors](agent-cursors.md), [agent-plan-rail](agent-plan-rail.md), [branch-graph-chat](branch-graph-chat.md) and [fluid-voice-chat](fluid-voice-chat.md).

The short version: get the baseline right first, because every assistant is judged on it. Then make one thing distinctive by showing the **structure** of the work (plans, branches, agents), not by decorating the bubbles.

## The baseline every chat must get right

None of this is signature; all of it is expected.

- **Reading column.** Cap the message column at about 720 to 768 px and lines at about 65 to 72 characters, line height about 1.6. ([setproduct](https://www.setproduct.com/blog/ai-chat-interface-ui-design))
- **Scroll anchoring.** Follow new output only while the reader is at the bottom; scrolling up more than about 80 px stops following and shows **Jump to latest**. Never push the start of the current reply above the top: people read from the beginning. ([Smashing](https://smashingmagazine.com/2026/05/designing-stable-interfaces-streaming-content/), [NN/g](https://nngroup.com/articles/ai-chatbots-design-guidelines))
- **Stable streaming.** Buffer tokens and flush once per frame into one text node; never rebuild the HTML per token. Keep a caret at the end so a pause doesn't look like the end. ([Smashing](https://smashingmagazine.com/2026/05/designing-stable-interfaces-streaming-content/))
- **A Stop that really stops.** Stop takes Send's place, works from the keyboard (Escape), asks for no confirmation, cancels the upstream call, and keeps the partial reply marked "interrupted" with retry or discard. ([metacto](https://www.metacto.com/blogs/ai-chat-ux-patterns-production))
- **Honest status labels.** "Searching 312 docs", "Waiting on venue replies · 2 / 3", not one "Thinking…" spinner for every state. ([metacto](https://www.metacto.com/blogs/ai-chat-ux-patterns-production))
- **Visible tool steps, folded to one line.** Show what the agent did, then fold it to a quiet summary line that expands on demand; at full weight the process overwhelms. ([LukeW](https://lukew.com/ff/2142/showing-the-work-of-agents-in-ui))
- **Branch instead of overwrite.** Editing a message creates a version, never replaces one. ([metacto](https://www.metacto.com/blogs/ai-chat-ux-patterns-production))
- **Layered citations.** A marker in the text, a quick look on hover or tap, a full source panel, and a way to say the source is wrong. ([aiuxplayground](https://aiuxplayground.com/teardowns/perplexity/citations))
- **Approvals with evidence and undo.** An approval shows the action, its evidence, the risk and how to roll it back; a bare Approve button invites rubber-stamping. Reversible actions can run and be reviewed after. ([uxdesign.cc](https://uxdesign.cc/human-in-the-loop-ai-needs-more-than-an-approve-button-682a1b9e45d3))
- **One polite live region.** Announce each finished reply (and stops) once, from a single region; never put `aria-live` on streaming text. Status updates never move focus. Wrap messages in `article`s with hidden "You said" / "Assistant said" headings. ([Smashing](https://smashingmagazine.com/2026/11/making-immersive-llm-chat-experiences-more-accessible/))
- **Keyboard.** Enter sends, Shift+Enter breaks a line, Escape stops, a skip link to the message box, every icon button labelled.
- **Reduced motion.** Replies appear whole, no caret blink, no decorative motion. ([Smashing](https://smashingmagazine.com/2026/11/making-immersive-llm-chat-experiences-more-accessible/))
- **Say what failed.** A timeout, a refusal and a dropped connection must not all read "Something went wrong"; give the reason and one recovery action. ([setproduct](https://www.setproduct.com/blog/ai-chat-interface-ui-design))

## What makes one distinctive: structure, not decoration

The mainstream chat look is a column of bubbles and a box. It is fine, and it is everywhere, so it says nothing about the product. The way to stand out is to make the shape of the work visible, in a way that also helps:

- **Plans.** An agent run is a process, not a conversation ([LukeW](https://lukew.com/ff/2135/an-alternative-chat-ui-layout)). Put the plan where the person is looking, with real status, and let them pause, hold or edit a step: [agent-plan-rail](agent-plan-rail.md).
- **Branches.** People try variations and lose them in a flat log; a navigable tree inside the same chat is a recurring request ([OpenAI community](https://community.openai.com/t/feature-request-a-navigable-conversation-tree-within-the-same-chat/1393926)). A spatial layout must encode meaning, or it's just chat with extra coordinates ([uxdesign.cc](https://uxdesign.cc/stop-answering-me-show-me-where-i-am-ccb60129ade9)): [branch-graph-chat](branch-graph-chat.md), which also shows how the tree keeps the model's context small.
- **Agents made visible.** Several workers acting at once, each named and coloured, as on shared canvases where agents have their own cursors ([tldraw](https://tldraw.dev/use-cases/ai-enabled-canvas)): [agent-cursors](agent-cursors.md).
- **Voice given a shape.** When the conversation is spoken, a stage that shows whose turn it is and how hard they are talking: [fluid-voice-chat](fluid-voice-chat.md).
- **Chat is not always the answer.** Once the task is known, a task-specific canvas often beats a thread ([GitHub](https://blog.github.com/ai-and-ml/github-copilot/when-chat-is-the-wrong-ui/)). Use chat to start and steer.

Pick one of these per product. Two structural ideas competing for the same column is noise.

## Avoid

- **The look every assistant shares** (centred column, grey bubbles, a pill composer, a sparkle icon) when the brief asks for something memorable. It reads as generic, because it is.
- **Frosted-glass bubbles on a drifting gradient aurora.** Polished, and now read as generated filler.
- **Animating the text being read**, such as words blooming in like ink, letters scrambling or settling. In a chat it pulls the eye away from the content people are trying to read. It can work once, for a page headline that is read a single time.
- **Fluid or matter effects on the text.** They belong around the conversation: a voice stage, an empty state, the space while waiting. The words themselves stay still and plain.
- **Showing every tool call, timeline and control at full weight.** Fold the process; expand on demand.
- **Over-humanised personas** and confident claims the bot cannot back up.

## Choosing

1. Build the baseline above first; it is not optional and it is not the signature.
2. Ask what structure the product really has: a plan with steps, alternative versions, several agents, voice turns. Pick the matching pattern; if there is none, a clean baseline is the right answer.
3. Restyle the pattern to the product's type and colour; never ship a demo's look.
4. Measure frame times while streaming and scrolling, at 4x CPU slowdown, before calling it done.
