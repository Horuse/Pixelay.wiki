# Resource Pack Glyphs

Pixelay measures text itself to place it and to size click boxes. The vanilla font is built in.
Custom characters from a resource pack (icons, cursors, frames) have widths only the pack knows, so
Pixelay reads them from the pack.

## Automatic (recommended)

1. Put your pack into `plugins/Pixelay/resourcepacks/` — a `.zip` or an unpacked folder
   (the one containing `pack.mcmeta`; a zip with one top folder works too).
2. Run `/pixelay reload` (or restart).

Pixelay reads `assets/minecraft/font/default.json` of every pack, follows `reference` providers,
measures every `bitmap` (and `space`) character the same way the client does and writes the result to
`font-widths.generated.yml`, with the pack and texture of every entry. That file is rewritten on every
start and reload: do not edit it.

Several packs? The first one that defines a character wins, like the client's pack list. Set the order
in `config.yml`:

```yaml
resource-packs:
  order: [ "MyServerPack.zip", "Icons" ]   # highest priority first; others follow alphabetically
```

`ttf` and `unihex` providers are not measured (a warning is logged): add those characters by hand.

## Manual

`font-widths.yml` is yours; its entries always win over the generated ones:

```yaml
glyphs:
  "": 12
```

The value is the character's **advance** in font pixels. For a bitmap glyph the client computes it
from the PNG:

```
advance = round(inkWidth × height / cellHeight) + 1
```

- `inkWidth` — the rightmost column of the character's cell that has a non-transparent pixel, plus 1,
  counted from the left edge of the cell (transparent columns on the left count, on the right they
  do not).
- `cellHeight` — texture height ÷ number of rows in `chars`.
- `height` — from the provider (default 8).
- `+ 1` — the 1 px spacing the client adds after every character.

Example: an 11×17 cursor with `"height": 17` → `round(11 × 17/17) + 1 = 12`.

## Tips for pixel-perfect icons

- Transparent columns on the **left** of a glyph shift its drawing right; trim them in the texture.
- `ascent` moves the glyph up relative to the line: with `ascent: 7` the top of the glyph is the
  top of the text box (like vanilla letters).
