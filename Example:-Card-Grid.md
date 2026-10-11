# Example: Card Grid

![Card Grid in game](images/card-grid.gif)

Selectable cards in a grid that fills column by column; a card can span several rows. The chosen card is `SELECTED`, cards that can not be chosen are `DISABLED` and the card under the cursor is highlighted (see [[States and Events]]).

```java
import static dev.horuse.pixelay.layout.Layout.*;

import dev.horuse.pixelay.components.CanvasText;
import dev.horuse.pixelay.content.TextContent;
import dev.horuse.pixelay.layout.Align;
import dev.horuse.pixelay.layout.Grid;
import dev.horuse.pixelay.layout.Insets;
import dev.horuse.pixelay.layout.Justify;
import dev.horuse.pixelay.layout.LayoutItem;
import dev.horuse.pixelay.layout.MountedLayout;
import dev.horuse.pixelay.layout.State;
import java.util.List;
import java.util.function.Predicate;
import org.bukkit.entity.Player;

/**
 * Selectable cards in a grid: the chosen card is SELECTED, cards that can not be chosen are DISABLED (their
 * clicks are swallowed), and the card under the cursor is highlighted. A tall card spans several rows.
 */
public final class CardGrid {

    public record Card(String id, String icon, String name, int rowSpan) {}

    private final Player viewer;
    private final Predicate<Card> available;
    private String selected;

    public CardGrid(Player viewer, Predicate<Card> available) {
        this.viewer = viewer;
        this.available = available;
    }

    /** Use it as the content of a ScreenSession, or mount it on a canvas with worldClicks(true). */
    public MountedLayout build(List<Card> cards) {
        LayoutItem[] items = cards.stream().map(this::card).toArray(LayoutItem[]::new);
        return mount(
            column(
                spacer(),
                grid(items).rows(repeat(3, px(136))).autoColumns(px(220)).autoFlow(Grid.Flow.COLUMN).gap(8)
            ).padding(32)
        );
    }

    private LayoutItem card(Card card) {
        CanvasText icon = CanvasText.fake(viewer, 0, 0, 40, TextContent.of(card.icon()));
        CanvasText name = CanvasText.fake(viewer, 0, 0, 18, () -> available.test(card) ? "<white>" + card.name() : "<dark_gray>" + card.name());
        return column(icon, node(name).margin(Insets.top(8)))
            .align(Align.CENTER)
            .justify(Justify.CENTER)
            .rowSpan(card.rowSpan())
            .selected(() -> card.id().equals(selected))
            .disabled(() -> !available.test(card))
            .state(State.SELECTED, style -> style.background(0x4022AA22))
            .state(State.HOVERED, style -> style.background(0x30FFFFFF))
            .onClick(player -> selected = card.id());
    }
}
```

- `autoColumns(px(220))` creates as many columns as the cards need; `rowSpan(n)` makes a tall card.
- `selected(...)` and `disabled(...)` take conditions, checked on every refresh: a card turns disabled as soon as it becomes unavailable.
- A click on a disabled card does nothing.
- The name greys itself; a style only changes its own box.
