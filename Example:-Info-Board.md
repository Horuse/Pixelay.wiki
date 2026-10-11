# Example: Info Board

![Info Board in game](images/info-board.png)

A wall board with a centred title, a paragraph that wraps by itself and two live PlaceholderAPI values pinned to the bottom corners.

```java
import static dev.horuse.pixelay.layout.Layout.*;

import dev.horuse.pixelay.components.CanvasText;
import dev.horuse.pixelay.content.TextContent;
import dev.horuse.pixelay.data.Canvas;
import dev.horuse.pixelay.data.CanvasResolution;
import dev.horuse.pixelay.layout.Align;
import dev.horuse.pixelay.layout.MountedLayout;
import org.bukkit.Location;

public final class InfoBoard {

    private final Canvas canvas;
    private final MountedLayout layout;

    /** @param center centre of the board; its yaw is the way the board faces (0 = south) */
    public InfoBoard(Location center) {
        // 320x180 px on a 4x2.25 block wall
        canvas = new Canvas(center, center.getYaw(), new CanvasResolution(320, 180, 4, 2.25));

        CanvasText title = new CanvasText(0, 0, 24, TextContent.of("<gold><b>Welcome to the server"));
        CanvasText rules = new CanvasText(0, 0, 10, TextContent.of(
                "<gray>Be nice. No griefing. Have fun! Read /rules for the full list of rules."));
        CanvasText online = new CanvasText(0, 0, 10, TextContent.placeholder("<white>Online: <green>%server_online%"));
        CanvasText tps = new CanvasText(0, 0, 10, TextContent.placeholder("<white>TPS: <green>%server_tps_1%"));

        layout = mount(
            column(
                node(title).justifySelf(Align.CENTER),
                space(16),
                rules,                         // wraps to the column width
                spacer(),
                row(online, spacer(), tps)
            ).padding(16)
        );
    }

    public void show() {
        layout.spawn(canvas);
    }

    /** Call every second (or register a CanvasSurface) to update the placeholders. */
    public void refresh() {
        layout.refresh();
    }

    public void hide() {
        layout.despawn();
    }
}
```

- `space(16)` is a fixed gap, `spacer()` pushes the last row to the bottom.
- `rules` wraps to the column width (320 − 2×16 px) automatically.
- Call `refresh()` on a timer, or turn the class into a [[surface|Surfaces]] like in [[Example: Leaderboard]].
