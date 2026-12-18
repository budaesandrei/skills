# Floor-plan walkthrough

Proper names: floor-plan navigation, plan-to-3D transition, architectural model walkthrough, explorable room menu.

The home page is a drawn floor plan: thin walls, door swings, window symbols, dimensions and a north arrow, with each room labelled as a section (Work, Studio, Meeting). Click a room and the camera flies down into it while the plan's lines rise into walls, so you land at eye height inside a white card model of that room. Drag to look around. Blue markers on objects (a pin-up wall, a model table, a bookshelf) open the content in a side sheet, and a marker on the door walks you through the hall into the next room. Back or Esc flies up to the plan.

- **Why it works:** the menu and the place are the same object. The plan tells you what rooms exist; entering one rewards the click with somewhere to stand, and the content sits on things in that room. A plan that only tilts towards you when clicked is merely pleasant; actually stepping inside the space is what makes it memorable.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/floorplan-walkthrough.html](../demos/floorplan-walkthrough.html)

**Easy to get wrong:** the plan and the rooms must be one model. The demo never swaps a 2D drawing for a 3D scene: the plan is the 3D model squashed to 1.2% of its height, and flying in scales the height back up (`uGrow`), so the lines visibly extrude into walls. Plan-only marks (door arcs, window lines, dimensions) fade out as the walls rise.

## Use when

- Architecture, interiors, venues, co-working spaces, galleries, hotels: anything whose subject is a place.
- A portfolio or studio site with three to five sections that can be rooms, each with two or three things worth opening.

## Avoid when

- The visitor needs to scan or compare everything quickly (a shop, a docs site): rooms hide content behind travel.
- The site has more than five or six sections; a plan with many small rooms is hard to read.
- There is no time to model furniture. Empty rooms make the walkthrough pointless.

## How it works

1. **Geometry built once** from a few helpers (`box`, `prism`, `cyl`, `wall` with openings, `door` with swing arcs) into three static WebGL 2 buffers: triangles, lines, plan-only lines. Faces are shaded by a fixed light from the windows; floors get baked contact shadows near every wall and furniture footprint, on a 0.2 m grid.
2. **Fly down:** position follows a cubic Bezier (up and over, then down to eye height); yaw, pitch, `grow` and field of view each run on their own window of the same eased clock, so the walls rise before the camera tilts to the horizon.
3. **Look around:** drag turns yaw and pitch with a flick that coasts and decays; arrow keys turn too. Pitch is clamped so you never look straight up or down.
4. **Hotspots** are HTML buttons placed each frame by projecting a 3D point. Opening one dollies to a viewpoint and turns so the object sits in the part of the screen the sheet does not cover.
5. **Walk:** a Catmull-Rom path at eye height through the room's door and the hall; the gaze looks a little ahead along the path, then settles on the next room's view. A tiny head bob fades in and out.
6. **History:** each room is a `#hash` and a history entry, so Back returns to the plan and a link can open a room directly.

| Setting | Value | Why |
|---|---|---|
| `WH`, `EYE` | 3.0 m walls, 1.6 m eye | Real proportions |
| `G0` | 0.012 | Plan "flatness": walls as thin outlines |
| Fly down / up | 2400 / 2000 ms, cubic ease | Long enough to see the walls rise |
| Room field of view | 52°, 62° or 74° by aspect ratio | Phones in portrait still see the room |
| Drag coast | decay rate 4.2 per second, max 5 rad/s yaw, 3 pitch | A flick carries, then stops |
| Pitch limits | -1.15 to 1.0 rad | No disorienting views |
| Hotspot dolly | 1300 ms | A short step, not a flight |
| Walk speed | 2.3 m/s, 2.6 to 5.2 s | Walking pace |
| Head bob | 0.012 m | Felt, not seen |
| Distance fog | fades into the paper colour from 16 to 55 m | No hard edge to the world |

## Requirements

- **Keyboard:** rooms are real buttons over the plan; each room has a card with its hotspots as a list of buttons and a "Walk to" button; Esc closes the sheet, then returns to the plan; focus moves to each new heading and back to the button that opened it.
- **Screen readers:** the canvas is `aria-hidden`; all content lives in HTML cards and sheets.
- **Reduced motion:** every flight, walk and dolly is instant; look-around has no smoothing.
- **No WebGL 2:** the room buttons, cards and sheets still work over a blank canvas.

## Performance

Measured in Chromium at 4x CPU slowdown, 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. What makes that possible: all geometry in static buffers drawn in three calls, lighting and contact shadows baked into vertex colours, no shadow maps or post-processing, pixel ratio capped at 1.5, and a loop that runs only while the camera moves. As a safety net, every 45 frames the median frame time is checked; over 21 ms drops the render scale one step (1, 0.8, 0.66, 0.5), never back up. Untested: Safari, Firefox, phones, high-DPI screens and real screen readers.
