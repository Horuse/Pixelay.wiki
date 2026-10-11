# Screens

`ScreenSession` turns a canvas into a full-screen UI for one player: the player becomes a spectator
locked onto an invisible camera in front of a canvas that fills their view, a cursor follows their look
and clicks go to the layout under it.

```java
ScreenSession.builder(player)
    .camera(viewLocation)                    // where the camera stands and which way it looks
    .content(canvas -> mount(myLayout))      // the UI, built for the player's canvas
    .calibration(CalibrationScreen.options().build())
    .onClose((session, reason) -> ...)
    .open();
```

## What a session does

- Switches the player to spectator, mounts them on an invisible camera (an armor stand marker) and
  keeps the camera there, also after clicks and Shift.
- Moves the cursor from the look the client sends; the pointed pixel is the camera ray hitting the
  canvas, so it is exact at any screen size.
- Catches clicks without anything visible in front of the camera and sends them to the layout.
- Hides other players (also ones who join later) and holds back chat.
- Keeps the screen's chunks loaded.
- Gives everything back on `close()`, when the player quits and when Pixelay is disabled.

## Options

| Builder method | Default | Meaning |
|----------------|---------|---------|
| `camera(Location)` | required | Camera position; its yaw is the view direction (the screen is level) |
| `distance(blocks)` | 3 | Camera to canvas. Keep this space free of blocks |
| `resolution(w, h)` | 1920 x 1080 | Canvas pixels; match the players' screen aspect |
| `verticalFov(deg)` | 70 | The view the canvas fills at scale 1 (Minecraft's default FOV) |
| `content(canvas -> layout)` | required | Your UI. Use `fake` components for the player |
| `cursor(glyph, height, hx, hy)` | `cursor.glyph` from config | A resource-pack cursor and its hot spot |
| `calibration(options)` | none | Adds the size calibration screen |
| `scaleStore(store)` | `screen-scales.yml` | Where each player's screen size is kept |
| `scaleRange(min, max)` | 0.5 - 2.0 | Allowed screen sizes |
| `hideOthers(bool)` | true | Hide other players and hide the viewer from them |
| `suppressChat(bool)` | true | Hold back chat while the screen is open |
| `restoreOnClose(bool)` | true | Give back game mode and position on close |
| `onOpen`, `onClose`, `onHover`, `onScaleChanged` | none | Callbacks |

`onClose` gets a `CloseReason`: `CLOSED` (you called `close()`), `QUIT` or `SHUTDOWN`.
The cursor drives the hover state and events of the layout (see [[States and Events]]); `onHover` also
gets the id of the box under the cursor (see `Box.id`).

At runtime: `session.cursor()`, `hovered()`, `scale()`, `calibrate()`, `setContent(layout)`,
`refresh()`, `close()`. `ScreenSession.of(player)` and `isInSession(player)` find a player's session.

## Screen size and calibration

At scale 1 the canvas exactly fills a `verticalFov` view. Players with another FOV, window or monitor
fix it once on the calibration screen: four corner marks, `-`/`+` and Done. The size is saved by the
`ScreenScaleStore`, and a player with no saved size sees the calibration first.

```java
CalibrationScreen.options()                                 // every setter is optional
    .hint("<white>Fit the 4 marks to your screen")             // MiniMessage
    .buttons("<white>-", "<white>+")
    .done("<green>Done", "<yellow>Done")                       // normal, under the cursor
    .value(percent -> "<yellow>" + percent + "%")
    .cornerGlyphs(new String[] { "\uE350", "\uE351", "\uE352", "\uE353" }, 60)
    .sizes(56, 72, 110, 72)                                    // hint, value, buttons, done
    .step(0.05)
    .build();
```

Without glyphs the corner marks are drawn as panels, so it works without a resource pack. With glyphs,
crop their textures to the drawing (see [[Resource Pack Glyphs]]).

Keep scales in your own database:

```java
.scaleStore(new ScreenScaleStore() {
    public Double load(UUID player) { return myDb.loadScale(player); }   // null = never calibrated
    public void save(UUID player, double scale) { myDb.saveScale(player, scale); }
})
```

Full example: [[Example: Menu Screen]].
