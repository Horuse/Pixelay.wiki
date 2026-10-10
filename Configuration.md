# Configuration

Files in `plugins/Pixelay/`. Apply changes with `/pixelay reload`.

## config.yml

| Key | Default | Meaning |
|-----|---------|---------|
| `debug` | `false` | Log spawn/click diagnostics |
| `cleanup-on-enable` | `true` | Remove leftover Pixelay entities on start |
| `scheduler.refresh-period-ticks` | `20` | How often surfaces refresh |
| `scheduler.heal-period-ticks` | `40` | How often surfaces are checked for dead entities |
| `config-version` | `2` | Layout of the file; older files load with a warning per changed option |
| `text.bottom-gap-font-px` | `0` | Calibration: entity position to the end of the last line (0 for 1.21.11) |
| `text.view-range` | `500` | TextDisplay view range |
| `text.full-brightness` | `true` | Ignore world light |
| `text.line-width` | `200` | Max line width (font px) before wrapping |
| `text.shadow` | `false` | Text shadow |
| `text.see-through` | `false` | Visible through blocks |
| `text.background` | `#00000000` | Background of every text, `#AARRGGBB`, drawn exactly over its box |
| `clicks.debounce-ms` | `150` | Minimum time between two clicks of a player |
| `clicks.block-sneak-dismount` | `true` | Block Shift on full-screen canvases |
| `clicks.hit-tile-size` | `0.25` | Size (blocks) of the world click tiles |
| `clicks.max-distance` | `6` | Farthest a player may click a canvas from |
| `layers.step` | `0.002` | Distance (blocks) between two depth steps ([[Layers]]) |
| `cursor.glyph` | `+` | Default cursor glyph |
| `cursor.height-px` | `17` | Default cursor height |
| `resource-packs.order` | `[]` | Pack priority for [[Resource Pack Glyphs]] |
| `chat-suppression.enabled` | `true` | Allow `ChatSuppression` |
| `chat-suppression.queue-limit` | `100` | Max queued messages per player |
| `chat-suppression.deliver-limit` | `20` | Longer queues are dropped instead of delivered |
| `packets.fake-entity-id-base` | `1000000000` | First id for fake entities (restart to change) |
| `packets.metadata.*` | 1.21.11 values | Entity metadata indexes; change only for another Minecraft version |

## Upgrading from version 1

`text.normal-offset` and `cursor.depth-offset` are gone (replaced by `layers.step`), and
`text.bottom-gap-font-px` now applies to every alignment, with 0 as the right value for 1.21.11. Pixelay
logs what to change; then add `config-version: 2`.

## Other files

| File | Who writes it |
|------|---------------|
| `screen-scales.yml` | Pixelay: players' screen sizes, unless you give your own `ScreenScaleStore` |

## Width files

| File | Who writes it |
|------|---------------|
| `font-widths.generated.yml` | Pixelay, from `resourcepacks/` (overwritten every reload) |
| `font-widths.yml` | You; always wins |

See [[Resource Pack Glyphs]].
