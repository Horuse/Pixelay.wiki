# Example: Menu Screen

![Menu Screen in game](images/menu-screen.png)

A private full-screen menu in one call: `ScreenSession` puts the player in front of the canvas, moves the cursor, routes clicks to the layout and shows the size calibration to players who never did it. See [[Screens]].

```java
import static dev.horuse.pixelay.layout.Layout.*;

import dev.horuse.pixelay.components.CanvasText;
import dev.horuse.pixelay.content.TextContent;
import dev.horuse.pixelay.layout.Align;
import dev.horuse.pixelay.screen.CalibrationScreen;
import dev.horuse.pixelay.screen.ScreenSession;
import org.bukkit.Location;
import org.bukkit.entity.Player;

/** A private full-screen menu: camera, cursor, clicks and screen-size calibration come from ScreenSession. */
public final class MenuScreen {

    private MenuScreen() {}

    /**
     * @param camera where the camera stands and which way it looks; keep 3 blocks in front of it free
     */
    public static ScreenSession open(Player player, Location camera) {
        return ScreenSession.builder(player)
            .camera(camera)
            .content(canvas -> mount(
                column(
                    CanvasText.fake(player, 0, 0, 96, TextContent.of("<gold><b>Main menu")),
                    space(80),
                    node(CanvasText.fake(player, 0, 0, 64, TextContent.of("<green>Play")))
                        .padding(16)
                        .onClick(p -> p.sendMessage("Play!")),
                    node(CanvasText.fake(player, 0, 0, 64, TextContent.of("<red>Quit")))
                        .padding(16)
                        .onClick(p -> ScreenSession.of(p).ifPresent(ScreenSession::close))
                ).align(Align.CENTER).padding(120)
            ))
            .calibration(CalibrationScreen.options().build())
            .onClose((session, reason) -> player.sendMessage("Menu closed: " + reason))
            .open();
    }
}
```

- Everything is `fake` (packet-only): other players see nothing.
- Players with no saved screen size see the calibration first; the size is kept in `screen-scales.yml`.
- Keep the space between the camera and the canvas free of blocks.
- On close the player gets their game mode and position back (`restoreOnClose(false)` to handle it yourself).
