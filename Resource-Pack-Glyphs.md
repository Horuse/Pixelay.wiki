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
`font-widths.generated.yml`, with the pack and texture of every entry:

```yaml
"\uE324": { advance: 11, ascent: 8, height: 10 }  # MyPack: myserver:font/icons/medic.png
```

`advance` is the glyph's width; `ascent` and `height` are copied from its provider, so Pixelay knows where
a glyph taller than a text line is drawn and sizes, aligns and makes clickable the whole icon. That file is rewritten on every
start and reload: do not edit it.

Several packs? The first one that defines a character wins, like the client's pack list. Set the order
in `config.yml`:

```yaml
resource-packs:
  order: [ "MyServerPack.zip", "Icons" ]   # highest priority first; others follow alphabetically
```

`ttf` and `unihex` providers are not measured (a warning is logged): add those characters by hand.

## Manual

`font-widths.yml` is yours; its entries always win over the generated ones. An entry is the advance
alone or the full form:

```yaml
glyphs:
  "\uE000": 12
  "\uE001": { advance: 17, ascent: 6, height: 16 }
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

## Draw icons without transparent margins

Crop every icon texture to its drawing: no transparent rows or columns around it. The box of a glyph is
its cell (and its line), not its visible pixels, so empty margins push the drawing away from where the
box is aligned:

- with margins, `justifySelf(END)` puts the *box* in the corner and the drawing stays a few pixels away,
  and you end up fixing it with negative margins;
- without them the box is the drawing: alignment, backgrounds and click zones fit exactly.

Also:

- transparent columns on the **left** count in the width and shift the drawing right;
- the glyph is drawn from `7 - ascent` to `7 - ascent + height` font pixels below the line top; with
  `ascent: 7` its top is the top of the line, like vanilla letters.
