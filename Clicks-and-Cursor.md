# Clicks and Cursor

## Server and per-player components

`CanvasButton` (server or `.packet`) spawns an `Interaction` entity over its text box.
Pixelay routes the click to your handler; nothing else to do.

## Fake components and layouts

Fake components exist only on the client, so the server cannot see clicks on them. Resolve them
yourself:

1. Get the pixel the player looks at: `canvas.pixelFromRay(eye, direction)`.
2. Ask the layout: `layout.click(px, py, player)` (or `CanvasLayout.contains(...)` for single
   components).

## Full-screen spectator screens

For menus the player is usually in spectator mode looking at a canvas in front of the camera.
Spectators cannot hit entities, so Pixelay offers:

- **`CanvasClickCatcher`** — receives the player's click (via the spectate packet) without any
  entity in front of the camera.
- **`CanvasClickCatcher.registerCameraReset(player, reset)`** — called when the click would move the
  spectator camera, so you can put it back.
- **Sneak-dismount blocking** (`clicks.block-sneak-dismount`) and **chat suppression**
  (`ChatSuppression.suppress(player)` / `restore(player)`).

## Cursor

`CanvasCursor` draws a glyph where the player looks. Each tick (or on look packets):

```java
double[] pixel = canvas.rayPlanePixel(eye, direction);
if (pixel == null) { cursor.hide(); return; }
double px = Math.max(0, Math.min(width, pixel[0]));
double py = Math.max(0, Math.min(height, pixel[1]));
cursor.move(canvas, px, py);
```

The hot spot `(hotspotX, hotspotY)` is in font pixels from the top-left of the glyph's line box,
so `(0, 0)` puts the top-left of the glyph on the pointer. With `/pixelay debug layout` a magenta dot
marks the exact hot spot.

The cursor is lifted towards the viewer by `cursor.depth-offset`, so it is always above other text.

Full flow: [[Example: Menu Screen]].
