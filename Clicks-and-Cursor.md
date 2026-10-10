# Clicks and Cursor

Every click on a canvas takes one path: it becomes a **canvas pixel**, and that pixel goes to the
clickable boxes under it. Where the click comes from does not matter, so a button works the same on a
wall, on a table map or on a full-screen screen.

## Where clicks come from

| Source | How | Use it for |
|--------|-----|------------|
| World | `canvas.worldClicks(true)` | Boards, maps, terminals players walk up to |
| Screen | [[Screens]] (`ScreenSession`) | Full-screen menus with a cursor |
| Your code | `CanvasClicks.click(canvas, viewer, px, py, player)` | Commands, items, your own input |

### World clicks

```java
Canvas canvas = new Canvas(center, yaw, resolution).worldClicks(true);
```

Pixelay lays invisible `Interaction` tiles over the canvas plane. They only notice *that* a player
clicked; *where* is decided by the player's look ray hitting the plane. So the hit zone is exactly the
drawn box, whatever the canvas rotation: an `Interaction` is an axis-aligned box with a square base and
can never follow a rotated or lying canvas by itself.

- Off by default: a canvas with its own input (a screen) spawns nothing extra.
- Set it before spawning anything clickable.
- The tiles depend on the orientation: a few flat squares for a lying canvas aligned with the world
  axes, columns for a standing one, small cubes for a tilted one. Size: `clicks.hit-tile-size`.
- A click must come from the same world and within `clicks.max-distance` blocks (eye to the clicked
  point). Clicks are packets handled before the server's own reach check, so this also stops modified
  clients clicking from afar.
- Private (`fake`/`packet`) components get tiles only their viewer can click.

## What gets clicked

- In a [[Layout]], a clickable component is clicked on its **whole box, padding included**:
  `node(button).padding(10)` grows the click zone; `margin` does not.
- A box with `onClick` is clicked on its whole box too.
- When several overlap, the one drawn on top wins (see [[Layers]]).
- A disabled box swallows the click, also for everything inside it (see [[States and Events]]).
- Outside a layout, a component is clicked on its text box.

## Cursor

`CanvasCursor` draws a glyph on the pointed pixel:

```java
CanvasCursor cursor = new CanvasCursor(viewer, "\uE000", 17, 0, 0); // glyph, height, hot spot x/y
cursor.move(canvas, px, py);
```

The hot spot is in font pixels from the top-left of the glyph, so `(0, 0)` puts the glyph's top-left
pixel on the pointer. The cursor sits one depth step above everything else on its canvas: as close to
the drawing as possible, so it does not drift from the pointed pixel when seen at an angle.
With `/pixelay debug layout` a magenta dot marks the exact hot spot.

[[Screens]] move the cursor for you.
