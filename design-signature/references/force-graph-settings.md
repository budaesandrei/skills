# Force graph settings

Proper names: force-directed graph, spring layout, node-link diagram, permission graph.

A roles-and-permissions settings page with two views of the same data side by side. On the left, an ordinary form: pick a role, tick its permissions. Inherited permissions show as ticked and disabled, with "from Viewer" beside them. On the right, a live graph: roles are dark pills, stacked by seniority so inheritance reads bottom to top; permissions are dots round the outside. Ticking a box grows a new edge from the role to the permission and the graph shifts to make room; unticking retracts it. Every node can be grabbed and tugged; the rest of the graph pulls along on its springs and settles when let go. Clicking a role selects it; clicking a permission focuses its checkbox.

- **Why it works:** people tug nodes for fun, and while they do it they learn the structure: what hangs off which role, what is inherited, which permission is shared. Anything that looks grabbable should be grabbable. The form stays the real control, so nothing about the task gets harder.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/force-graph-settings.html](../demos/force-graph-settings.html)

**Easy to get wrong:** a graph that is always in motion is tiring and costs battery. This one cools down (alpha decay) and goes to sleep; it only warms up when the data changes or a node is dragged, and it starts nearly settled so the first view is calm.

## Use when

- Settings or admin pages with relations worth seeing: roles and permissions, teams and projects, services and dependencies, tags.
- 10 to about 60 nodes, where the shape tells something the list cannot.
- A list or form can stay the source of truth beside it.

## Avoid when

- The graph would be the only way to edit or read the data.
- There are hundreds of nodes: it becomes a hairball, and the all-pairs repulsion below gets expensive (use a quadtree, or do not use a graph).
- The structure is a plain list or a strict tree that an indented list shows better.

## How it works

The simulation is the familiar velocity Verlet with alpha cooling (as in d3-force), written inline:

1. **Repulsion** between every pair: strength 320 between roles, 170 role to permission, 110 between permissions, times alpha, divided by the squared distance (never less than 300).
2. **Springs** on every link: inheritance (dashed, length 130, stiffness 0.05), a grant (length 92, stiffness 0.09), and, for the selected role only, a faint link to each inherited permission (length 150, stiffness 0.012).
3. **Layout forces:** a weak pull to the centre (0.012); roles pulled firmly (0.16) to a height by depth (Viewer at the bottom, Owner at the top), permissions to the middle.
4. **Integrate:** velocity decays by 0.58 each tick; nodes stay inside the card. Alpha moves towards its target by 2.8% a tick and the loop sleeps below 0.004.
5. **Edges** are tracked by key, so a new grant grows from the role over 260 ms and a removed one retracts over 220 ms, both with a cubic ease.

| Setting | Value | Why |
|---|---|---|
| Reheat on toggle | alpha 0.45 | Enough to make room, not to scramble |
| Reheat on role change | alpha 0.3 | Mostly the highlight changes |
| While dragging | alpha target 0.25 | The rest follows the hand |
| Drag threshold | 4 px | Below it, it is a click |
| Warm-up | 160 ticks before first paint | Calm first view |
| Hit targets | 34 px round roles, 16 px round dots, plus the permission label | Easy to grab |

## Requirements

- **The form is the interface:** radios for the role, checkboxes with descriptions, an inheritance line in text, an unsaved-changes count in a `role="status"`, Save and Discard. Everything can be done without the graph.
- **The graph is a picture:** the canvas has `role="img"` and a label saying it shows the same data as the list. Hovering a permission dot highlights its row in the list.
- **Never colour alone:** "granted here" and "from Admin" are written as text tags; the graph legend explains fill, outline and dashes.
- **Reduced motion:** the layout settles instantly (260 ticks) and edges appear without growing. Dragging still selects on click; a dragged node is re-settled on release.

## Performance

Seventeen nodes cost nothing: the all-pairs loop is 136 pairs. The loop runs only while the graph is warm, an edge is animating or a node is held, and stops when the card is off screen or the tab is hidden. After 20 frames over 24 ms the canvas drops to a pixel ratio of 1, once. On resize, node positions scale with the card.

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. Not tested: Safari, Firefox, phones (dragging on small screens), high-DPI screens, real screen readers. For a spring-driven layout of fixed cards rather than a graph, see [balance-pricing](balance-pricing.md).
