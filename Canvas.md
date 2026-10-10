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
| `depthOffset` | Pushes every component out of the plane (blocks), e.g. when the background is in front of the wall |
| `resolution` | `new CanvasResolution(pixelWidth, pixelHeight, blockWidth, blockHeight)` |
| `paddingPx` | Edge inset used by `anchorX/anchorY` |

## Resolution

`CanvasResolution(256, 144, 4, 2.25)` means 256×144 pixels stretched over 4×2.25 blocks.
Keep the pixel and block aspect ratios equal, otherwise text is scaled unevenly.

Text size is given per component in canvas pixels, so the same layout works on a small sign or a
huge wall: change the block size and everything scales.

## Useful methods

| Method | Returns |
|--------|---------|
| `pixelToWorld(x, y)` | World location of a pixel (pushed out by `text.normal-offset`) |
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
