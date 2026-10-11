# States and Events

Boxes have states, like CSS pseudo-classes, and each state can change how the box looks. Hover also
comes as events, to react to it anywhere.

```java
node(button).padding(16)
    .state(State.HOVERED, style -> style.text("<yellow>Play").background(0x30FFFFFF))
    .state(State.DISABLED, style -> style.text("<dark_gray>Play"))
    .disabled(() -> !match.isOpen())
    .onClick(player -> match.join(player))
    .onHoverEnter(player -> info.set("Join the next match"))
    .onHoverLeave(player -> info.set(""));
```

## States

| State | CSS | Switched by |
|-------|-----|-------------|
| `State.DISABLED` | `:disabled` | `disabled(true)` or `disabled(() -> condition)` |
| `State.HOVERED` | `:hover` | The pointer (a [[screen|Screens]] cursor), over the box or a box inside it |
| `State.SELECTED` | `:checked` | `selected(true)` or `selected(() -> condition)` |
| custom | `:state(name)` | `toggle("name", true)`, like `classList.toggle` |

- Conditions (`() -> ...`) are checked on every refresh of the layout, so a card becomes disabled as soon
  as its last slot is taken.
- `is(State.X)` and `is("name")` tell the current state.
- Like CSS, only the topmost box under the cursor (the one a click would reach) and its ancestors are hovered,
  not the boxes drawn under it.
- A **disabled** box swallows clicks: nothing runs, not even a parent's `onClick`, and the same for
  everything inside it.

## Styles

`state(state, style -> ...)` gives a state its look; `state("name", style -> ...)` does it for a custom
state. A style sets:

| Method | Changes |
|--------|---------|
| `background(argb)` | The box background |
| `text("...")`, `text(TextContent)` | The text of the component (on `node(component)`; on a container it is ignored, with a warning in the log) |
| `padding(...)`, `margin(Insets)` | Padding and margin; the layout is redone |

When several states apply, the style declared later wins, property by property, as with CSS rules of the
same specificity. So declare `DISABLED` after `HOVERED`, and a disabled button will not light up under the
cursor. Unset properties keep their normal value.

A style changes only its own box. To restyle texts inside a box by the box's state (CSS
`.card:hover .name`), use a `TextContent` that checks the state, or the hover events below.

## Hover events

`onHoverEnter(player -> ...)` and `onHoverLeave(player -> ...)` run when the pointer enters and leaves the
box (or a box inside it, like CSS). Use them for anything: describe the hovered item in another place,
play a sound, remember what is hovered. They also run (`leave`) when a screen closes or switches to its
calibration.

Hover needs a pointer: a [[screen|Screens]] moves it with its cursor. For your own pointer call
`layout.pointerAt(px, py, player)` and `layout.pointerLeft(player)`.

There is no pressed state: Minecraft sends a click, but never when the button is released.

Examples: [[Example: Card Grid]], [[Example: Hover Descriptions]].
