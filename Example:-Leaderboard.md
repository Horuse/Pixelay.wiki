# Example: Leaderboard

![Leaderboard in game](images/leaderboard.png)

A top-10 table built with a CSS grid: a narrow rank column, a flexible name column and an auto-sized score column aligned right. It implements `CanvasSurface`, so Pixelay refreshes and self-heals it.

```java
import static dev.horuse.pixelay.layout.Layout.*;

import dev.horuse.pixelay.CanvasSurface;
import dev.horuse.pixelay.Pixelay;
import dev.horuse.pixelay.components.CanvasText;
import dev.horuse.pixelay.content.TextContent;
import dev.horuse.pixelay.data.Canvas;
import dev.horuse.pixelay.data.CanvasResolution;
import dev.horuse.pixelay.layout.Align;
import dev.horuse.pixelay.layout.LayoutItem;
import dev.horuse.pixelay.layout.MountedLayout;
import java.util.ArrayList;
import java.util.List;
import java.util.function.IntFunction;
import org.bukkit.Location;

/** Top 10 table that refreshes itself through the Pixelay scheduler. */
public final class Leaderboard implements CanvasSurface {

    /** Your data source: name and score of the player at a rank (0-based), or null. */
    public interface Scores {
        String name(int rank);
        int score(int rank);
    }

    private static final int ROWS = 10;

    private final Canvas canvas;
    private final MountedLayout layout;

    /** @param center centre of the board; its yaw is the way the board faces (0 = south) */
    public Leaderboard(Location center, Scores scores) {
        canvas = new Canvas(center, center.getYaw(), new CanvasResolution(240, 200, 3, 2.5));

        List<LayoutItem> cells = new ArrayList<>();
        cells.add(text("<gray>#"));
        cells.add(text("<gray>Player"));
        cells.add(text("<gray>Score"));
        for (int i = 0; i < ROWS; i++) {
            int rank = i;
            cells.add(text("<yellow>" + (rank + 1)));
            cells.add(live(r -> scores.name(r) != null ? "<white>" + scores.name(r) : "<dark_gray>-", rank));
            cells.add(node(live(r -> scores.name(r) != null ? "<green>" + scores.score(r) : "", rank))
                .justifySelf(Align.END));
        }

        layout = mount(
            column(
                node(text("<gold><b>Top players")).justifySelf(Align.CENTER),
                space(8),
                grid(cells.toArray(LayoutItem[]::new))
                    .columns(px(24), fr(1), auto())
                    .autoRows(px(14))
                    .gap(4)
            ).padding(10)
        );
    }

    private static CanvasText text(String miniMessage) {
        return new CanvasText(0, 0, 9, TextContent.of(miniMessage));
    }

    private static CanvasText live(IntFunction<String> cell, int rank) {
        return new CanvasText(0, 0, 9, () -> cell.apply(rank));
    }

    public void show() {
        layout.spawn(canvas);
        Pixelay.manager().register(this);
    }

    public void hide() {
        Pixelay.manager().unregister(this);
        layout.despawn();
    }

    @Override
    public void refresh() {
        layout.refresh();
    }

    @Override
    public boolean isValid() {
        return layout.isValid();
    }

    @Override
    public void respawn() {
        layout.despawn();
        layout.spawn(canvas);
    }
}
```

- `columns(px(24), fr(1), auto())` — fixed, flexible, fit-to-content, exactly like CSS.
- Cells are plain components; only the ones whose text changed get packets on refresh.
- `TextContent` is a lambda, so any data source works.
