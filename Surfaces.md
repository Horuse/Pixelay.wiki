# Surfaces

A `CanvasSurface` is anything you want Pixelay to tick: refreshed every
`scheduler.refresh-period-ticks` and respawned when an entity dies (checked every
`scheduler.heal-period-ticks`).

```java
public final class Board implements CanvasSurface {

    private final Canvas canvas;
    private final MountedLayout layout;

    public Board(Canvas canvas, MountedLayout layout) {
        this.canvas = canvas;
        this.layout = layout;
    }

    public void show() {
        layout.spawn(canvas);
        Pixelay.manager().register(this);
    }

    public void hide() {
        Pixelay.manager().unregister(this);
        layout.despawn();
    }

    @Override public void refresh() { layout.refresh(); }
    @Override public boolean isValid() { return layout.isValid(); }
    @Override public void respawn() { layout.despawn(); layout.spawn(canvas); }
}
```

Unregister surfaces in your plugin's `onDisable`.
