# Installation

## Server

Requirements:

- Paper 1.21.11, Java 21
- [PacketEvents](https://github.com/retrooper/packetevents) 2.12+
- [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) (optional, for `%placeholders%`)

1. Download the jar from [Releases](https://github.com/Horuse/Pixelay/releases) or build it with `./gradlew build`.
2. Put it and PacketEvents into `plugins/`.
3. Start the server. `plugins/Pixelay/` now contains `config.yml`, `font-widths.yml` and an empty
   `resourcepacks/` folder.
4. If your resource pack adds font characters (icons, cursors), drop it into `resourcepacks/`
   (see [[Resource Pack Glyphs]]), then run `/pixelay reload`.

## Plugin developers

Pixelay is published through [JitPack](https://jitpack.io/#Horuse/Pixelay).

Gradle:

```gradle
repositories {
    maven { url = 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.Horuse:Pixelay:<tag>'
}
```

Maven:

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.Horuse</groupId>
    <artifactId>Pixelay</artifactId>
    <version>TAG</version>
    <scope>provided</scope>
</dependency>
```

Declare the dependency in `plugin.yml` so Pixelay loads first:

```yaml
depend: [ Pixelay ]
```

Use `compileOnly` / `provided`: the server provides Pixelay at runtime, do not shade it.
