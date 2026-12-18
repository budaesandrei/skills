# Shredder delete

Proper names: shred-to-delete, cross-cut deletion animation, undoable destructive action.

Delete a row in a table and it lifts off, travels down to a shredder slot below the table and feeds through it. Paper strips come out under the slot and fall into a bin, where they pile up. The shredder hums and its light turns amber while it works. A message offers Undo: the strips fly back up, the sheet comes out of the slot and returns to its place.

- **Why it works:** deleting becomes visible and physical, and the pile is a record of what went. Undo runs the film backwards, so it is obvious what it restores.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/shredder-delete.html](../demos/shredder-delete.html)

## Use when

- Deleting documents, invoices, drafts or messages in a product with a warm, tactile voice.
- Deletions are occasional and undoable.

## Avoid when

- Bulk deletion or deleting is a frequent, routine task: 1.5 s of theatre per row wears thin.
- The deletion cannot be undone. A playful shredder for something permanent feels careless.

## How it works

1. **Remove the row from the list at once:** mark it gone, update totals, move focus to the next row's delete button, and collapse its height over 0.32 s.
2. **Sheet:** a clone of the row travels from its place to the slot (260 to 620 ms, by distance), then slides into it at 0.2 px per ms. A clip on the chute hides everything below the slot line.
3. **Strips:** below the slot, one clone of the row per strip (at least 14, about one per 13 px of width), each cut with `clip-path: inset()` to its slice. Each emerges as the sheet feeds, then falls 380 to 540 ms to a resting place in the bin, turned 62° to 118° either way.
4. **Pile:** a height map in 6 px columns. Each strip lands on the highest column under it and adds to it, capped at the bin height.
5. **Undo** (button or Ctrl/Cmd+Z, newest first): strips fly up into the slot over 420 ms, the row opens up, the sheet comes out of the slot and climbs back to it. Their height is taken out of the pile map.

All movement is Web Animations on `transform`; the bin has an "Empty bin" button.

## Requirements

- **Keyboard and screen readers:** each delete button names its row; the message is `role="status"` and stays while hovered or focused (8 s otherwise); strips and the travelling sheet are `aria-hidden` and `inert`.
- **Reduced motion:** the row disappears, strips appear in the bin in their resting places, no hum.
- **Performance:** each delete adds about 50 clones of the row. Keep row markup light, and after many deletes swap the settled strips for one flattened image or remove `will-change`, since each strip otherwise keeps its own layer.
