# Example: Custom Cursor

A cursor drawn with a resource-pack character (give it to a screen with `ScreenSession.Builder.cursor`). Pixelay must know its width (put the pack into `plugins/Pixelay/resourcepacks/`, see [[Resource Pack Glyphs]]) and its hot spot.

```java
import dev.horuse.pixelay.components.CanvasCursor;
import org.bukkit.entity.Player;

public final class CustomCursor {

    private CustomCursor() {}

    /**
     * An arrow from the resource pack: character \uE000, 17 font px tall, its tip in the top-left
     * pixel of the texture, so the hot spot is (0, 0).
     */
    public static CanvasCursor arrow(Player viewer) {
        return new CanvasCursor(viewer, "\uE000", 17, 0, 0);
    }
}
```

Font provider in the pack:

```json
{ "type": "bitmap", "file": "myserver:font/cursor.png", "ascent": 7, "height": 17, "chars": ["\uE000"] }
```

- Draw the tip in the **top-left pixel** of the texture, with no transparent columns on the left.
- `ascent: 7` puts the top of the glyph at the top of the text box, so the hot spot is `(0, 0)`.
- Check it with `/pixelay debug layout`: the magenta dot must sit on the tip.
