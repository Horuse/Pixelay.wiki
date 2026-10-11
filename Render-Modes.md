# Render Modes

Every component is drawn by a renderer. Pick one with the factory method:

| Mode | Factory | Entities | Who sees it | Clicks |
|------|---------|----------|-------------|--------|
| Server | constructor | Real `TextDisplay` (+ `Interaction`) | Everyone | Automatic |
| Per-player | `.perPlayer(viewer, …)` | Real entities, hidden from others | One player | Automatic |
| Fake | `.fake(viewer, …)` | None on the server, packets only | One player | Your hit testing |

**Which one?**

- A public board in the world: **server**.
- A personal UI that must be clickable with almost no code: **per-player**.
- Full-screen menus, many viewers, frequent updates: **fake**. Nothing exists on the server,
  so there is nothing to clean up after crashes and no entity load.

Server and per-player entities are tagged and non-persistent; with `cleanup-on-enable: true` leftovers
from a crash are removed on start.
