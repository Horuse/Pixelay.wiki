# Layers

Everything Pixelay draws lies in front of the **canvas surface**, a plane moved out by the canvas'
`depthOffset`. Set `depthOffset` to where your background is (the face of a map model, a wall), and
Pixelay stacks its layers in front of it.

## Painting order

Layouts give their boxes depth steps in the order CSS paints them: a parent before its children, an
earlier sibling before a later one. A box goes one step above every box painted before it that it
overlaps, so:

- nested boxes are always in front of their parents;
- in a `stack`, a later child is drawn over an earlier one (and gets the click);
- boxes that do not overlap share a step, so the stack only grows where things really overlap.

A container takes one step (its background), a component two (its text background and its text).
Debug panels sit half a step under the box they outline. The cursor is one step above everything on
its canvas. A layout using more than 60 overlapping steps logs a warning.

## Step size

`layers.step` in `config.yml` (default `0.002` blocks) is the distance between two steps. Too small and
layers flicker into each other from far away; too big and things float off the surface.

## Seeing the layers

`/pixelay debug layers` pulls the layers of your private (`fake` and `perPlayer`) canvases 0.1 block
apart, like the 3D view of browser devtools. Only you see it; shared canvases stay as they are, since their
entities are the same for everyone. Look at a canvas from the side; run it again to restore. Together with
`/pixelay debug layout` you see every box as its own sheet.

## Common problems

| Symptom | Cause |
|---------|-------|
| Text or backgrounds hidden behind a model | `depthOffset` is behind the model's face: measure the face and set it there |
| Layers flicker into each other | Raise `layers.step` |
| Things float visibly in front of the surface | Lower `layers.step`, or check `depthOffset` |
