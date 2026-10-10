# Pixelay

Pixel-perfect text, buttons and cursors on flat in-world canvases for Paper servers.

Pixelay maps a 2D pixel grid onto a plane in the world and draws on it with `TextDisplay` entities.
You work in pixels (`x` right, `y` down, origin top-left) or with a CSS-like layout DSL; Pixelay takes
care of world transforms, rotation, exact font measurement, alignment, click hitboxes and refreshes.

## Guide

| Page | What you learn |
|------|----------------|
| [[Installation]] | Server setup and adding the API to your plugin |
| [[Getting Started]] | Your first canvas in five minutes |
| [[Canvas]] | Pixel planes: size, rotation, padding, anchors, rays |
| [[Components]] | `CanvasText`, `CanvasButton`, `CanvasCursor`, `CanvasClickCatcher` |
| [[Render Modes]] | Server, per-player and packet-only entities |
| [[Text Content]] | Constant, live and PlaceholderAPI text |
| [[Layout]] | Box model, rows/columns, grid, stack, wrapping |
| [[Clicks and Cursor]] | How clicks reach your buttons, hit zones, the cursor |
| [[States and Events]] | Hover, selected, disabled and custom states; hover events |
| [[Screens]] | Full-screen UIs: camera, cursor, clicks and size calibration in one call |
| [[Layers]] | What is drawn in front of what, and the canvas surface |
| [[Surfaces]] | Automatic refresh and self-healing |
| [[Resource Pack Glyphs]] | Exact widths for custom font characters |
| [[Debugging]] | `/pixelay debug layout` and what the colours mean |
| [[Configuration]] | Every option of `config.yml` and the width files |
| [[Commands and Permissions]] | Admin commands |
| [[How Rendering Works]] | The client rules Pixelay relies on |

## Examples

| Example | Shows |
|---------|-------|
| [[Example: Info Board]] | A static board with a title and live placeholders |
| [[Example: Leaderboard]] | A grid table that refreshes every second |
| [[Example: Menu Screen]] | A full-screen menu with `ScreenSession` |
| [[Example: Card Grid]] | Selectable cards with selected, disabled and hover states |
| [[Example: Hover Descriptions]] | Hover events: buttons describe themselves in another panel |
| [[Example: Custom Cursor]] | A resource-pack cursor with an exact hot spot |
| [[Example: Map Markers]] | Clickable markers on a lying world map with `mountAt` |
