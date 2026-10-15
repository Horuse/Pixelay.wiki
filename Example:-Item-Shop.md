# Example: Item Shop

![Item Shop in game](images/item-shop.png)

Items in a grid over a block background. `CanvasItem` draws an item as in an inventory slot, `CanvasBlock` stretched over the whole `stack` is the background. The hovered slot gets a background and a click names the item (see [[States and Events]]).

Pass a viewer to draw it with packets for one player (a [[screen|Screens]]), or `null` to draw it with real entities on a world canvas with `worldClicks(true)` (the screenshot).

```java
import static dev.horuse.pixelay.layout.Layout.*;

import dev.horuse.pixelay.components.CanvasBlock;
import dev.horuse.pixelay.components.CanvasItem;
import dev.horuse.pixelay.components.CanvasText;
import dev.horuse.pixelay.content.TextContent;
import dev.horuse.pixelay.layout.Align;
import dev.horuse.pixelay.layout.Box;
import dev.horuse.pixelay.layout.Insets;
import dev.horuse.pixelay.layout.MountedLayout;
import dev.horuse.pixelay.layout.State;
import java.util.List;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;

/** Items in a grid over a block background; the hovered slot is highlighted and a click names the item. */
public final class ItemShop {

    private static final List<Material> ITEMS = List.of(
        Material.DIAMOND_SWORD,
        Material.BOW,
        Material.GOLDEN_APPLE,
        Material.GRASS_BLOCK,
        Material.CHEST,
        Material.SHIELD,
        Material.ENDER_PEARL,
        Material.OAK_LOG
    );

    private ItemShop() {}

    /** @param viewer the only player who sees it (packet-only), or {@code null} for everyone (real entities) */
    public static MountedLayout build(Player viewer, double itemPx, double titlePx) {
        CanvasBlock background = viewer != null
            ? CanvasBlock.fake(viewer, 0, 0, 0, 0, Material.DARK_OAK_PLANKS::createBlockData)
            : new CanvasBlock(0, 0, 0, 0, Material.DARK_OAK_PLANKS::createBlockData);
        CanvasText title = viewer != null
            ? CanvasText.fake(viewer, 0, 0, titlePx, TextContent.of("<gold><b>Item shop"))
            : new CanvasText(0, 0, titlePx, TextContent.of("<gold><b>Item shop"));
        Box<?>[] slots = ITEMS.stream().map(material -> slot(viewer, material, itemPx)).toArray(Box[]::new);
        return mount(
            stack(
                // Stretched over the whole stack: the block is the background of the shop.
                node(background).justifySelf(Align.STRETCH).alignSelf(Align.STRETCH),
                column(
                    node(title).justifySelf(Align.CENTER),
                    grid(slots).columns(repeat(4, auto())).gap(itemPx / 4).margin(Insets.top(itemPx / 2))
                )
                    .align(Align.CENTER)
                    .padding(itemPx / 2)
            )
        );
    }

    private static Box<?> slot(Player viewer, Material material, double itemPx) {
        CanvasItem item = viewer != null
            ? CanvasItem.fake(viewer, 0, 0, itemPx, () -> new ItemStack(material))
            : new CanvasItem(0, 0, itemPx, () -> new ItemStack(material));
        return node(item)
            .padding(itemPx / 8)
            .state(State.HOVERED, style -> style.background(0x40FFFFFF))
            .onClick(player -> player.sendMessage("Clicked " + material.getKey().getKey()));
    }
}
```
