# How Rendering Works

Background for contributors and the curious: the client rules Pixelay is built on (Minecraft 1.21.11).

## Units

- 1 font pixel = 1/40 block at scale 1. Pixelay scales each `TextDisplay` so one text line
  (9 font px) is `heightPx` canvas pixels tall.
- A line is 9 font px; lines are 10 font px apart.

## Width

- Every character's advance includes 1 px of spacing after it. The client measures a line as the
  sum of advances, so a line is 1 px wider than its drawing.
- Pixelay's text box is the **drawing**: the widest line's advance minus that trailing pixel.
- Bold adds 1 px to every advance.

## Position

- A `TextDisplay` stands at the **bottom-centre** of its text block; the block grows upwards.
- The client draws the text from `1 − W/2` font px (W = widest advance), so the drawing is centred
  on the entity. Pixelay offsets the entity so the drawing lands exactly in the box.
- The entity stands at the end of the last line, whatever the alignment, so the drawing always fills its
  box. A line box is the extent of its glyphs: 0..9 for vanilla letters, `7 - ascent` to
  `7 - ascent + height` for a bitmap glyph.

## Backgrounds

The client's own text background is uneven (1 px larger on the left and top, and covering the
trailing spacing). Pixelay never uses it: backgrounds and debug highlights are separate panels — a
one-space `TextDisplay` whose background is stretched with a non-uniform scale exactly over the box.

## Depth

See [[Layers]]: steps in CSS painting order in front of the canvas surface.

## Wrapping

The client wraps when the sum of advances exceeds `line_width`, at the last space; the space at the
break is dropped. Pixelay's measurement follows the same rules, so line counts match.
