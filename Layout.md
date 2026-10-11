# Layout

Build UI as a tree of boxes instead of computing pixels. The model follows CSS: a box model,
flexbox rows/columns, CSS Grid and stacking.

```java
import static dev.horuse.pixelay.layout.Layout.*;

MountedLayout ui = mount(
    column(
        row(title, spacer(), balance),
        spacer(),
        row(grid(cards).rows(repeat(3, px(136))).autoColumns(px(220)).autoFlow(Grid.Flow.COLUMN),
            spacer(),
            continueButton).align(Align.END)
    ).padding(32)
);
ui.spawn(canvas);   // measure + arrange + spawn
ui.refresh();       // re-layout (texts may change size); only moved elements get packets
ui.despawn();
```

`mount` fills the whole canvas. To place a small layout at a point instead (a marker, a tooltip), use
`mountAt`:

```java
MountedLayout marker = mountAt(x, y, HAlign.CENTER, VAlign.MIDDLE,
    column(node(icon).anchor(), label).align(Align.CENTER).gap(10)
);
marker.spawn(canvas);
```

The tree gets its natural size (never wider than the canvas, texts wrap) and is aligned to `(x, y)` like a
single component. If a box is marked `anchor()`, that box is aligned to the point and the rest follows it:
above, the icon is centred on the point and the label hangs below. Only one anchor counts (a warning is
logged for more). See [[Example: Map Markers]].

## Building blocks

| Factory | CSS analogue | Notes |
|---------|--------------|-------|
| `row(...)` | `display:flex; flex-direction:row` | children left to right |
| `column(...)` | `flex-direction:column` | children top to bottom |
| `grid(...)` | `display:grid` | tracks, spans, auto placement |
| `stack(...)` | grid with one cell | children on top of each other |
| `spacer()` | `flex:1` empty box | takes free space on the main axis |
| `space(px)` | fixed gap | fixed length on the main axis |
| `node(component)` | — | wraps a component to set box properties on it |

Components can be passed directly (`row(title, button)`); use `node(component)` when you need
`margin`, `id`, `onClick`, etc. on it.

## Box properties (every box)

| Method | CSS |
|--------|-----|
| `padding(all)`, `padding(Insets)` | `padding` |
| `margin(Insets)` (negative allowed) | `margin` |
| `width(px)`, `height(px)`, `size(w, h)` | fixed size |
| `grow(n)`, `shrink(n)` | `flex-grow`, `flex-shrink` (default 0 / 1) |
| `alignSelf(Align)` | `align-self` (vertical / cross axis) |
| `justifySelf(Align)` | `justify-self` (horizontal) |
| `rowSpan(n)`, `columnSpan(n)`, `gridRow(line)`, `gridColumn(line)` | grid placement |
| `background(0xAARRGGBB)` | `background-color` (padding included, margin not) |
| `id(String)` | for `idAt(px, py)` hit testing and screen hover |
| `anchor()` | the box pinned to the point of `mountAt` |
| `onClick(player -> …)` | click handler for the whole box |
| `state(State, style -> …)`, `disabled(…)`, `selected(…)` | states and their looks, see [[States and Events]] |
| `onHoverEnter`, `onHoverLeave` | hover events, see [[States and Events]] |

`Insets(top, right, bottom, left)`, plus `Insets.all(v)`, `Insets.of(vertical, horizontal)`,
`Insets.top(v)`, `bottom`, `left`, `right`.

`Align`: `START`, `CENTER`, `END`, `STRETCH`. `Justify`: `START`, `CENTER`, `END`, `SPACE_BETWEEN`.

## Backgrounds

```java
column(title, body).padding(12).background(0xC0101820)        // dark translucent panel
row(icon, label).padding(4).background(0xFF2A6B2A)            // opaque green bar
```

Backgrounds are drawn exactly over the box, in painting order (see [[Layers]]): nested boxes above their
parents, later siblings above earlier ones, text above its own background. A layout of fake or per-player components shows its backgrounds to the same
player; a layout of server components shows them to everyone.

## Rows and columns

```java
row(a, b, c).gap(8).align(Align.CENTER).justify(Justify.SPACE_BETWEEN)
```

- `align` — cross axis (default `STRETCH`), `justify` — main axis.
- Children start at their natural size (`flex-basis: auto`).
- Free space goes to children with `grow`; missing space is taken from children with `shrink`,
  never below their min-content width (the longest word for text).
- `justifySelf` does not move a child inside a row/column (like CSS), but a text leaf still uses it
  to pin its text within its box.

## Grid

```java
grid(items)
    .columns(px(120), fr(1), auto())   // or repeat(3, fr(1))
    .rows(repeat(2, px(40)))
    .autoRows(px(40)).autoColumns(px(220))
    .autoFlow(Grid.Flow.ROW)           // or COLUMN
    .gap(8)
    .align(Align.CENTER).justifyItems(Align.STRETCH)
```

- Tracks: `px(n)`, `fr(n)` (share of the free space), `auto()` (fits the content).
- Items flow into free cells; `rowSpan`/`columnSpan` make them bigger, `gridRow`/`gridColumn`
  pin them to a line (1-based, like CSS).
- Implicit rows/columns are created with `autoRows`/`autoColumns` when items do not fit.

## Stack

```java
stack(background, node(label).alignSelf(Align.END).justifySelf(Align.END))
```

All children share the stack's area and are placed by `justifySelf`/`alignSelf`.
Great for corners, badges and overlays.

## Text wrapping

Width flows down like in CSS: a column, a stack or a grid cell gives its children its width, a row gives
growing children the space that is left. Pixelay breaks the lines itself and the client only draws them,
so what is measured is exactly what is shown. `text.line-width` in `config.yml` is the upper limit.

Lines break at spaces (the space is dropped) and after a hyphen (it stays at the line end); `\n` and
`<br>` always break. Set the rules like CSS, on `node(component)` or on the component:

| Method | CSS | Meaning |
|--------|-----|---------|
| `whiteSpace(NORMAL)` | `white-space: normal` | Wrap to the width (default) |
| `whiteSpace(NOWRAP)` | `white-space: nowrap` | Never wrap; a long line overflows |
| `wordBreak(NORMAL)` | `word-break: normal` | Never break inside a word; a long word overflows (default) |
| `wordBreak(BREAK_WORD)` | `overflow-wrap: break-word` | Break a word only when it does not fit a line of its own |
| `wordBreak(BREAK_ALL)` | `word-break: break-all` | Break between any two characters |

```java
node(description).width(600).wordBreak(TextWrap.WordBreak.BREAK_WORD)
```

An overflowing word shows red in [[Debugging]].

## Clicks and hit testing

A clickable component is clicked on its whole box, padding included; a box with `onClick` on its whole
box too. The one drawn on top wins. Clicks reach the layout by themselves on a canvas with
`worldClicks(true)` or in a [[screen|Screens]]; you can also route them yourself:

```java
ui.click(px, py, player);   // the topmost clickable box under the point
ui.idAt(px, py);            // the deepest box id under the point (hover effects)
```

Points exactly on the right or bottom canvas edge still hit the boxes along that edge.

All `spawn`/`refresh`/`despawn` calls of a mounted layout must happen on the main thread.

Examples: [[Example: Card Grid]], [[Example: Leaderboard]], [[Example: Menu Screen]].
