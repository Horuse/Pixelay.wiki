# Text Content

Components take a `TextContent`, re-evaluated on every refresh.

```java
TextContent.of("<gold>Static text");
TextContent.supplier(() -> "<white>Players: " + Bukkit.getOnlinePlayers().size());
TextContent.placeholder("<white>Online: %server_online%");  // needs PlaceholderAPI
```

Any lambda works too: `TextContent` is a functional interface (`String render()`).

A refresh only sends packets when the rendered text (or the box) actually changed.

> **Security.** All text is parsed as MiniMessage and `placeholder(...)` expands every `%...%`.
> Never pass player input (chat, names, signs) directly: escape it with
> `MiniMessage.miniMessage().escapeTags(input)` and strip `%`.

## Multiple lines

Use `<br>` or `\n`. Lines are 10 font pixels apart. Text also wraps by itself at the available width,
never breaking a word (see [[Layout#text-wrapping]]).
