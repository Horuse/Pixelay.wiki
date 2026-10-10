# Canvas

`Canvas` is a plane in the world with a pixel grid.

```java
new Canvas(center, yawDegrees, resolution);
new Canvas(center, yawDegrees, pitchDegrees, contentFacingYawOffset, depthOffset, resolution);
new Canvas(center, yawDegrees, pitchDegrees, contentFacingYawOffset, depthOffset, resolution, paddingPx);
```

| Parameter | Meaning |
|-----------|---------|
| `center` | World location of the canvas centre |
| `yawDegrees` | Facing, Minecraft yaw (`0` = south, `90` = west, …) |
| `pitchDegrees` | Tilt; `-90` lays the canvas flat facing up |
| `contentFacingYawOffset` | Extra yaw for the content only, to match a background model with a baked facing |
| `depthOffset` | The canvas surface: where your background's face is, in blocks in front of `center` (see [[Layers]]) |
| `resolution` | `new CanvasResolution(pixelWidth, pixelHeight, blockWidth, blockHeight)` |
| `paddingPx` | Edge inset used by `anchorX/anchorY` |

## Resolution

`CanvasResolution(256, 144, 4, 2.25)` means 256×144 pixels stretched over 4×2.25 blocks.
Keep pixels square: `pixelWidth / pixelHeight` must equal `blockWidth / blockHeight`. Text is scaled by
the pixel height while boxes use both sizes, so with non-square pixels texts no longer fill their boxes;
Pixelay logs a warning for such a canvas.

Text size is given per component in canvas pixels, so the same layout works on a small sign or a
huge wall: change the block size and everything scales.

## Clicks

A canvas is not clickable in the world by default. `canvas.worldClicks(true)` makes it so; see
[[Clicks and Cursor]].

## Useful methods

| Method | Returns |
|--------|---------|
| `pixelToWorld(x, y)` | World location of a pixel on the text layer, in front of the surface |
| `anchorX(HAlign)`, `anchorY(VAlign)`, `anchorPoint(h, v)` | Edge/centre coordinates inside the padding |
| `pixelFromRay(origin, direction)` | The pixel a ray hits, or `null` outside the canvas |
| `rayPlanePixel(origin, direction)` | Same, but also outside the bounds (for clamping) |
| `scaleForHeightPx(px)`, `blocksForHeightPx(px)` | Conversions used by renderers |

Find what a player looks at:

```java
double[] pixel = canvas.pixelFromRay(player.getEyeLocation().toVector(),
        player.getEyeLocation().getDirection());
if (pixel != null) {
    // pixel[0], pixel[1]
}
```
