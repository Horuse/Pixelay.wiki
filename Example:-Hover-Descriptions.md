# Example: Hover Descriptions

![Hover Descriptions in game](images/hover-descriptions.gif)

Hover events: each button on the left changes the description panel on the right while the cursor is over it, and is highlighted with a hover style. Use it as the content of a [[screen|Screens]].

```java
import static dev.horuse.pixelay.layout.Layout.*;

import dev.horuse.pixelay.components.CanvasText;
import dev.horuse.pixelay.content.TextContent;
import dev.horuse.pixelay.content.TextWrap;
import dev.horuse.pixelay.layout.Align;
import dev.horuse.pixelay.layout.Leaf;
import dev.horuse.pixelay.layout.MountedLayout;
import dev.horuse.pixelay.layout.State;
import org.bukkit.entity.Player;

/** Hover events: buttons on the left describe themselves in a panel on the right while hovered. */
public final class HoverDescriptions {

    private static final String HINT = "<gray>Point at a button";

    private HoverDescriptions() {}

    /** Use it as the content of a ScreenSession (the cursor drives the hover). */
    public static MountedLayout build(Player viewer) {
        String[] description = { HINT };
        CanvasText info = CanvasText.fake(viewer, 0, 0, 40, () -> description[0]);
        return mount(
            row(
                column(
                    button(viewer, "Play", "<white>Join the next match", description),
                    button(viewer, "Shop", "<white>Spend your credits on new gear and classes", description),
                    button(viewer, "Quit", "<white>Leave the menu", description)
                ).gap(24),
                spacer(),
                node(info).width(600).wordBreak(TextWrap.WordBreak.BREAK_WORD)
            ).align(Align.CENTER).padding(120)
        );
    }

    private static Leaf button(Player viewer, String label, String text, String[] description) {
        return node(CanvasText.fake(viewer, 0, 0, 64, TextContent.of("<green>" + label)))
            .padding(16)
            .state(State.HOVERED, style -> style.text("<yellow>" + label).background(0x30FFFFFF))
            .onHoverEnter(player -> description[0] = text)
            .onHoverLeave(player -> description[0] = HINT);
    }
}
```

- `onHoverEnter` / `onHoverLeave` can change anything; here a shared description.
- The description wraps inside 600 px and breaks long words (`BREAK_WORD`).
- The hover style changes the button's own text and background.
