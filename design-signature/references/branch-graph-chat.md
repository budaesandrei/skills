# Branch graph chat

Proper names: conversation tree, branching chat, force-directed thread map, version graph.

A chat where editing an earlier message never overwrites it: it starts a new branch. Beside the thread, a branch map draws the whole conversation as a tree on a spring graph: square nodes for your messages, round ones for replies, one colour per branch, the current path bright and the others dimmed and hanging slightly lower. Nodes can be grabbed and flung; the graph wobbles and settles. A dashed ring marked `reading` sits in the lower middle and holds the current branch's latest reply. Drop any node into the ring, or click it, and the thread morphs to that branch: messages that differ slide out, the new ones slide in, and a dashed `branch B starts here · 3 versions` divider marks the fork.

- **Why it works:** people explore alternatives ("on a budget", "with kids") and lose them in a flat log. The tree makes every version a place you can see and go back to, and the physics makes switching feel like picking something up rather than pressing a tab. It is structure, not decoration: the layout means something.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/branch-graph-chat.html](../demos/branch-graph-chat.html)

**Easy to get wrong:** the graph is a second way in, not the only one. The thread still needs `‹ 2 / 3 ›` version switchers on edited messages and a plain branch list under the graph, or keyboard and screen-reader users cannot switch branches at all.

## Use when

- Assistants used for planning, writing or research, where people try variations of the same request.
- Long sessions where "go back to what we had before" is common.
- There is room for a side panel (the demo's is 380 px; below 900 px it becomes a bottom sheet behind a `Map · 3` button).

## Avoid when

- Short support chats: one path, nothing to map.
- More than about 40 to 60 nodes shown at once: the graph turns into a hairball. Collapse old branches to a single node.

## How it works

The conversation is a tree of nodes (`parent`, `kids`, `role`, `body`, branch index). The thread shows the path from the root to the active leaf. Editing a message adds a sibling under the same parent with a new branch index; switching to a branch shows its newest leaf.

**Physics**, per step, on every node:

```
repulsion  = min(900, 22000 / d²) between every pair closer than 250 px
link       = 70 x (d - L) along each parent link;  L = clamp((ringY - 40) / pathLength, 30, 72)
off-branch = +30 downwards                          (dimmed branches hang)
root       = pinned at (W/2, 40) with stiffness 80
ring       = active leaf pulled to the ring centre at 70; every other node pushed out of radius r + 42 at 60
path       = nodes on the active path pulled towards the centre line at 6
walls      = 120 x overlap, 16 px margin (30 px at the bottom)
damping    = velocity x exp(-5 dt)
```

Up to three substeps a frame at 1/90 s. A dragged node chases the pointer with `k = 1 - exp(-28 dt)` and its velocity is kept on release, capped at 1,800 px/s, so it can be flung. A press under 5 px and 350 ms counts as a click. The first layout settles silently for 240 steps so the map is arranged on its first frame.

| Setting | Value | Why |
|---|---|---|
| Ring | radius 30 px, at 66% of the panel height | A clear target below the tree |
| Drop test | within ring radius + 6 px | Forgiving, but deliberate |
| Branch colours | 6, cycling | Enough to tell branches apart |
| Hover | highlights the message in the thread and shows a short tooltip | Map and thread stay linked |
| Thread morph | old messages out in 180 ms, new ones in at 340 ms with 55 ms stagger (max 5) | The common prefix stays still |
| Stream speed | 0.12 characters per ms | Same as the rest of the catalogue's chat demos |

## Beyond the look: the tree also scopes context

The tree is a better data model for the model, not only for the reader. Continuing a branch needs only the messages on its path from the root, plus, optionally, a short summary of each sibling branch. That keeps the model's context smaller than a flat log of every version, and it stops a rejected variation from leaking into the next answer.

A cheap classifier or embedding similarity can decide, per new message, whether it continues the current branch, returns to another one, or starts a new one, so branches can form without anyone pressing Edit. The caveat: a message that refers across branches ("like the budget one, but with kids") loses that reference unless sibling summaries are included, so keep them short and always available.

## Performance and practical limits

Measured at 4x CPU slowdown in Chromium at 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. From the code:

- **One canvas** for the whole graph; the thread is ordinary DOM.
- **Structure cache.** The node list, active path and branch list are rebuilt only when a node is added or the branch changes, not every frame.
- **Cut-off repulsion.** Pairs further than 250 px apart are skipped. The pair loop is O(n²), which is why the graph should stay under about 60 nodes.
- **Sleep.** The loop stops after 20 calm frames, and while the tab is hidden; hover, drag, a new node or a branch switch wakes it.
- **Adaptive quality.** If the median of 40 frames exceeds 21 ms, the canvas pixel ratio drops to 1.25, then to 1.

Untested: Safari, Firefox, phones (the bottom sheet), high-DPI screens and real screen readers.

## Accessibility

- The canvas is `role="img"` with a label that points to the branch list; the list buttons carry `aria-current` for the branch being read.
- Version switchers on forked messages are real buttons with labels ("Previous version", "Next version"), and focus is restored to them after the switch.
- Edit opens an inline box ("Saves as a new branch. The original stays."); Enter saves, Escape cancels.
- One polite live region announces branch switches, replies and stops; Escape stops streaming; Jump to latest appears when scrolled up.
- Reduced motion: no slide transitions or caret; the graph settles off screen in up to 400 steps and is drawn once; replies appear whole.

## Requirements

- A backend that stores messages as a tree with parent ids, not as an array.
- Prompts built from the active path, not from the whole log.
- A list or switcher equivalent for everything the graph can do.
