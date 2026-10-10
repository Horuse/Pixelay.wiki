# Configuration

Files in `plugins/Pixelay/`. Apply changes with `/pixelay reload`.

## config.yml

| Key | Default | Meaning |
|-----|---------|---------|
| `debug` | `false` | Log spawn/click diagnostics |
| `cleanup-on-enable` | `true` | Remove leftover Pixelay entities on start |
| `scheduler.refresh-period-ticks` | `20` | How often surfaces refresh |
| `scheduler.heal-period-ticks` | `40` | How often surfaces are checked for dead entities |
| `text.normal-offset` | `0.01` | Distance (blocks) of text from the plane, against Z-fighting |
| `text.bottom-gap-font-px` | `2` | Empty space under the glyphs, compensated when aligning |
| `text.view-range` | `500` | TextDisplay view range |
| `text.full-brightness` | `true` | Ignore world light |
| `text.line-width` | `200` | Max line width (font px) before wrapping |
| `text.shadow` | `false` | Text shadow |
| `text.see-through` | `false` | Visible through blocks |
| `text.background` | `#00000000` | Background of every text, `#AARRGGBB`, drawn exactly over its box |
| `clicks.debounce-ms` | `150` | Minimum time between two clicks of a player |
| `clicks.block-sneak-dismount` | `true` | Block Shift on full-screen canvases |
| `cursor.glyph` | `+` | Default cursor glyph |
| `cursor.height-px` | `17` | Default cursor height |
| `cursor.depth-offset` | `0.02` | Lift of the cursor towards the viewer |
| `resource-packs.order` | `[]` | Pack priority for [[Resource Pack Glyphs]] |
| `chat-suppression.enabled` | `true` | Allow `ChatSuppression` |
| `chat-suppression.queue-limit` | `100` | Max queued messages per player |
| `chat-suppression.deliver-limit` | `20` | Longer queues are dropped instead of delivered |
| `packets.fake-entity-id-base` | `1000000000` | First id for fake entities (restart to change) |
| `packets.metadata.*` | 1.21.11 values | Entity metadata indexes; change only for another Minecraft version |

## Width files

| File | Who writes it |
|------|---------------|
| `font-widths.generated.yml` | Pixelay, from `resourcepacks/` (overwritten every reload) |
| `font-widths.yml` | You; always wins |

See [[Resource Pack Glyphs]].
