# Example: Card Grid

Selectable cards in a grid that fills column by column; a card can span several rows. Each card is a whole clickable box with an id for hover effects. Use it as the content of a [[Screens|screen]] (hover comes from `onHover`) or on a canvas with `worldClicks(true)`.

```java
import static dev.horuse.pixelay.layout.Layout.*;

import dev.horuse.pixelay.components.CanvasText;
import dev.horuse.pixelay.content.TextContent;
import dev.horuse.pixelay.data.Canvas;
import dev.horuse.pixelay.layout.Align;
import dev.horuse.pixelay.layout.Grid;
import dev.horuse.pixelay.layout.Insets;
import dev.horuse.pixelay.layout.Justify;
import dev.horuse.pixelay.layout.LayoutItem;
import dev.horuse.pixelay.layout.MountedLayout;
import java.util.List;
import org.bukkit.entity.Player;

/** Selectable cards in a grid; a tall card spans several rows. Clicks come from your hit testing. */
public final class CardGrid {

    public record Card(String id, String icon, String name, String info, int rowSpan) {}

    private final MountedLayout layout;
    private String selected;

    public CardGrid(Player viewer, List<Card> cards) {
        LayoutItem[] items = cards.stream().map(card -> card(viewer, card)).toArray(LayoutItem[]::new);
        layout = mount(
            column(
                spacer(),
                grid(items)
                    .rows(repeat(3, px(136)))
                    .autoColumns(px(220))
                    .autoFlow(Grid.Flow.COLUMN)      // fill columns top to bottom
                    .gap(8)
            ).padding(32)
        );
    }

    private LayoutItem card(Player viewer, Card card) {
        return column(
            CanvasText.fake(viewer, 0, 0, 40, TextContent.of(card.icon())),
            node(CanvasText.fake(viewer, 0, 0, 18, () -> (card.id().equals(selected) ? "<green>" : "<white>") + card.name()))
                .margin(Insets.top(8)),
            node(CanvasText.fake(viewer, 0, 0, 12, TextContent.of("<gray>" + card.info())))
                .margin(Insets.top(10))
        )
            .align(Align.CENTER)
            .justify(Justify.CENTER)
            .rowSpan(card.rowSpan())
            .id(card.id())                          // hover: layout.idAt(px, py)
            .onClick(player -> {
                selected = card.id();
                layout.refresh();
            });
    }

    public MountedLayout layout() {
        return layout;
    }

    public void show(Canvas canvas) {
        layout.spawn(canvas);
    }

    /** Route a click at a canvas pixel (see the Menu Screen example). */
    public boolean click(double px, double py, Player player) {
        return layout.click(px, py, player);
    }
}
```

- `autoColumns(px(220))` creates as many columns as the cards need.
- `rowSpan(n)` makes a tall card, other cards flow around it.
- Use `layout().idAt(px, py)` for hover highlighting.
