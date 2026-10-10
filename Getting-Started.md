# Getting Started

A canvas is a rectangle in the world with its own pixel grid. Here is a 256×144 px board,
4 × 2.25 blocks big, facing south:

```java
import dev.horuse.pixelay.components.CanvasButton;
import dev.horuse.pixelay.components.CanvasText;
import dev.horuse.pixelay.content.TextContent;
import dev.horuse.pixelay.data.Canvas;
import dev.horuse.pixelay.data.CanvasResolution;
import dev.horuse.pixelay.data.HAlign;
import dev.horuse.pixelay.data.VAlign;

Canvas canvas = new Canvas(location, 0f, new CanvasResolution(256, 144, 4, 2.25));

CanvasText title = new CanvasText(128, 12, 16, TextContent.of("<gold><b>Welcome"))
        .align(HAlign.CENTER, VAlign.TOP);
title.spawn(canvas);

CanvasButton play = new CanvasButton(128, 100, 12, TextContent.of("<green>[ Play ]"),
        player -> player.sendMessage("Click!"));
play.spawn(canvas);
```

- `location` is the **centre** of the canvas.
- Coordinates are canvas pixels: `(0, 0)` is the top-left corner, `(256, 144)` the bottom-right.
- The third number of a component is its **height in canvas pixels** (one text line).
- `align(HAlign, VAlign)` says which point of the text box sits on `(x, y)`: here the
  title's top-centre is at `(128, 12)`.
- All text is [MiniMessage](https://docs.advntr.dev/minimessage/format.html).

Remove everything with `despawn()` on each component.

Placing everything by hand gets tedious fast. The [[Layout]] DSL does it for you:

```java
import static dev.horuse.pixelay.layout.Layout.*;

MountedLayout ui = mount(
    column(title, spacer(), play).align(Align.CENTER).padding(12)
);
ui.spawn(canvas);
```

Next: [[Canvas]], [[Components]], [[Layout]], or jump to the [[Example: Info Board]].
