# Example: Menu Screen

A private full-screen menu: the player is put in spectator mode in front of a 1920×1080 canvas, a cursor follows their look and clicks are routed through the layout. Everything is packet-only (`fake`), so other players see nothing.

```java
import static dev.horuse.pixelay.layout.Layout.*;

import dev.horuse.pixelay.components.CanvasClickCatcher;
import dev.horuse.pixelay.components.CanvasCursor;
import dev.horuse.pixelay.components.CanvasText;
import dev.horuse.pixelay.content.TextContent;
import dev.horuse.pixelay.data.Canvas;
import dev.horuse.pixelay.data.CanvasResolution;
import dev.horuse.pixelay.layout.Align;
import dev.horuse.pixelay.layout.MountedLayout;
import dev.horuse.pixelay.listeners.ChatSuppression;
import org.bukkit.GameMode;
import org.bukkit.Location;
import org.bukkit.entity.Player;
import org.bukkit.plugin.Plugin;
import org.bukkit.scheduler.BukkitTask;
import org.bukkit.util.Vector;

/**
 * A private full-screen menu: the player is put into spectator mode in front of a canvas, a cursor
 * follows their look, clicks are caught without any entity and routed through the layout.
 */
public final class MenuScreen {

    private static final double WIDTH = 1920;
    private static final double HEIGHT = 1080;

    private final Player viewer;
    private final Canvas canvas;
    private final MountedLayout layout;
    private final CanvasCursor cursor;
    private final CanvasClickCatcher clicks;
    private BukkitTask task;
    private double[] pointer;

    /**
     * @param eye where the player's camera will be; the canvas is placed 1 block in front of it.
     *     The canvas size below fits a 70° vertical FOV at that distance.
     */
    public MenuScreen(Player viewer, Location eye) {
        this.viewer = viewer;
        Vector forward = eye.getDirection().setY(0).normalize();
        Location center = eye.clone().add(forward);
        double blockHeight = 2 * Math.tan(Math.toRadians(35));
        double blockWidth = blockHeight * 16 / 9;
        canvas = new Canvas(center, eye.getYaw() + 180, new CanvasResolution(WIDTH, HEIGHT, blockWidth, blockHeight));

        CanvasText title = CanvasText.fake(viewer, 0, 0, 72, TextContent.of("<gold><b>Main menu"));
        CanvasText play = CanvasText.fake(viewer, 0, 0, 48, TextContent.of("<green>Play"));
        CanvasText quit = CanvasText.fake(viewer, 0, 0, 48, TextContent.of("<red>Quit"));

        layout = mount(
            column(
                title,
                space(80),
                node(play).onClick(player -> player.sendMessage("Play!")),
                space(24),
                node(quit).onClick(this::close)
            ).align(Align.CENTER).padding(120)
        );
        cursor = new CanvasCursor(viewer);           // the glyph from config.yml (cursor.glyph)
        clicks = new CanvasClickCatcher(viewer, player -> {
            if (pointer != null) {
                layout.click(pointer[0], pointer[1], player);
            }
        });
    }

    public void open(Plugin plugin, Location eye) {
        viewer.setGameMode(GameMode.SPECTATOR);
        viewer.teleport(eye);
        ChatSuppression.suppress(viewer);
        layout.spawn(canvas);
        clicks.spawn(canvas);
        task = plugin.getServer().getScheduler().runTaskTimer(plugin, this::tick, 1, 1);
    }

    private void tick() {
        Location eye = viewer.getEyeLocation();
        double[] hit = canvas.rayPlanePixel(eye.toVector(), eye.getDirection());
        if (hit == null) {
            pointer = null;
            cursor.hide();
            return;
        }
        pointer = new double[] {
            Math.max(0, Math.min(WIDTH, hit[0])),
            Math.max(0, Math.min(HEIGHT, hit[1])),
        };
        cursor.move(canvas, pointer[0], pointer[1]);
    }

    public void close(Player player) {
        if (task != null) {
            task.cancel();
        }
        clicks.despawn();
        cursor.despawn();
        layout.despawn();
        ChatSuppression.restore(viewer);
        viewer.setGameMode(GameMode.SURVIVAL);
    }
}
```

- The canvas is sized to fill a 70° vertical field of view at 1 block; players with another FOV see it bigger or smaller (offer a scale setting).
- `CanvasClickCatcher` gets the click without any entity in front of the camera.
- Save and restore the player's game mode and location in a real plugin.
