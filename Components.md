# Components

All components extend `AbstractCanvasComponent` and share:

| Method | Purpose |
|--------|---------|
| `spawn(canvas)` / `despawn()` | Create / remove the entities |
| `refresh()` | Re-render the text; moves the entity if the text box changed |
| `isValid()` | Whether the entities are alive |
| `align(HAlign, VAlign)` | Which point of the text box is the anchor `(x, y)` |
| `hitbox(widthPx, heightPx)` | Fixed click box instead of the measured text box |
| `measuredHitboxPx()` | The measured `{width, height}` after spawn |

Inside a [[Layout]] the layout places components, so `align` is not used there.

## CanvasText

```java
new CanvasText(x, y, heightPx, TextContent.of("<white>Hello"));
CanvasText.perPlayer(viewer, x, y, heightPx, content);  // one player
CanvasText.fake(viewer, x, y, heightPx, content);    // packets only
```

The text box is exactly the drawn text: from the first to the last pixel horizontally; vertically the
lines (9 font pixels each, 10 apart), stretched by glyphs taller than a line (icons). Long text wraps at `text.line-width`, or at the
width a layout gives it.

## CanvasButton

A text with a click handler.

```java
new CanvasButton(x, y, heightPx, content, player -> { ... });
CanvasButton.perPlayer(viewer, x, y, heightPx, content, onClick);
CanvasButton.fake(viewer, x, y, heightPx, content, onClick);
```

Buttons in every render mode are clicked the same way, on their exact box, once clicks reach their
canvas: `canvas.worldClicks(true)` in the world, or a [[Screens|screen]]. See [[Clicks and Cursor]].

## CanvasCursor

A glyph that follows the player's look on a full-screen canvas (always packet-only).

```java
CanvasCursor cursor = new CanvasCursor(viewer, "\u0098", 17, 0, 0); // glyph, height, hot spot x/y
cursor.move(canvas, pixelX, pixelY);  // the hot spot goes exactly to this pixel
cursor.hide();
```

The hot spot is given in font pixels from the top-left of the glyph. See [[Example: Custom Cursor]].

## CanvasClickCatcher

Low-level: catches the raw click of a spectator player. [[Screens]] use it for you.
