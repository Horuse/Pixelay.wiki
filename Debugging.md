# Debugging

`/pixelay debug layout` (permission `pixelay.admin`) toggles debug mode for you.

## Text boxes

Each component gets a translucent panel exactly over its text box:

| Colour | Meaning |
|--------|---------|
| Blue | Fits its space |
| Red | Itself bigger than its space (an overflow starts here) |
| Orange | Inside a box that overflows |

## Layout boxes

Every box of a mounted layout is drawn as a panel under the text (visible only to debugging players
within 64 blocks):

| Panel | Box |
|-------|-----|
| Light blue | `row` |
| Lime | `column` |
| Purple | `grid` |
| Grey | `stack` |
| White | `spacer` |
| Yellow | Click zone (`onClick` box or clickable component) |

The cursor shows a magenta dot on its hot spot.

Fake and per-player components show the highlight only to you; server components show it to everyone
while anyone debugs.

## Canvas outlines

`/pixelay debug bounds` outlines every canvas near you with particles on the plane its components are
drawn on, with a cross in its centre: to check that a canvas sits on its background.

## Layers

`/pixelay debug layers` pulls all layers apart, see [[Layers]].

## Common problems

| Symptom | Cause |
|---------|-------|
| An icon is off by a pixel or two, or its box is too wide | Its width is unknown or wrong: put the pack into `resourcepacks/` ([[Resource Pack Glyphs]]) |
| Text is red | The word is longer than its box: give it more width or `shrink(0)` neighbours |
| Nothing is clickable on a world canvas | Enable `canvas.worldClicks(true)` ([[Clicks and Cursor]]) |
| Texts and their boxes do not match on one canvas only | Non-square pixels: see the warning in the log ([[Canvas]]) |
| Text hidden behind the background model | `depthOffset` is behind the model's face ([[Layers]]) |
| Layers flicker | Raise `layers.step` ([[Layers]]) |
