# Example: Map Markers

Clickable markers on a world map lying on a table. Each marker is a small layout pinned to its point with `mountAt`: the icon is centred on the point and the label hangs below it. World clicks are enabled on the canvas, so players click the icons directly.

```java
import static dev.horuse.pixelay.layout.Layout.*;

import dev.horuse.pixelay.components.CanvasButton;
import dev.horuse.pixelay.components.CanvasText;
import dev.horuse.pixelay.content.TextContent;
import dev.horuse.pixelay.data.Canvas;
import dev.horuse.pixelay.data.CanvasResolution;
import dev.horuse.pixelay.data.HAlign;
import dev.horuse.pixelay.data.VAlign;
import dev.horuse.pixelay.layout.Align;
import dev.horuse.pixelay.layout.MountedLayout;
import java.util.ArrayList;
import java.util.List;
import org.bukkit.Location;

/** A world map on a table: clickable markers, each an icon pinned to its point with a label under it. */
public final class MapMarkers {

    public record Marker(String name, double x, double z) {}

    private final Canvas canvas;
    private final List<MountedLayout> markers = new ArrayList<>();

    /**
     * @param center centre of the map picture (its yaw turns the map), {@code depthOffset} the distance from it
     *     to the picture's face
     */
    public MapMarkers(Location center, float depthOffset) {
        // 1 px = 1 world block of a 2000x1000 region; pixels stay square: 2000/1000 = 6/3.
        canvas = new Canvas(center, center.getYaw(), -90f, 0f, depthOffset, new CanvasResolution(2000, 1000, 6, 3))
            .worldClicks(true);
    }

    public void show(List<Marker> list) {
        for (Marker marker : list) {
            CanvasButton icon = new CanvasButton(0, 0, 60, TextContent.of("<white>■"),
                player -> player.sendMessage("Teleport to " + marker.name()));
            CanvasText label = new CanvasText(0, 0, 40, TextContent.of("<yellow>" + marker.name()));
            MountedLayout layout = mountAt(marker.x(), marker.z(), HAlign.CENTER, VAlign.MIDDLE,
                column(node(icon).anchor(), label).align(Align.CENTER).gap(10));
            layout.spawn(canvas);
            markers.add(layout);
        }
    }

    public void hide() {
        markers.forEach(MountedLayout::despawn);
        markers.clear();
    }
}
```

- `depthOffset` is the face of the map picture, so markers sit right on it (see [[Layers]]).
- Pixels are square: 2000/1000 = 6/3 blocks (see [[Canvas]]).
- The icon is clicked on its exact box, whatever the map rotation (see [[Clicks and Cursor]]).
- `anchor()` pins the icon, not the whole block; move the label above with `column(label, icon)`.
