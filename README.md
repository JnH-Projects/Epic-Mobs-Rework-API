# Epic Mobs Rework: Developer API

The public developer API for [Epic Mobs Rework](https://www.jhprojects.dev/epic-mobs-rework),
a Spigot plugin for custom mobs, bosses, raids, arenas and companions.

This repository contains the API artifact, the documentation and runnable examples.
The plugin itself is closed source; everything you need to build against it is here.

```java
EpicMobsProvider.find().ifPresent(api -> {
    getLogger().info("Epic Mobs " + api.version()
            + " with " + api.getDefinitions().size() + " definitions");
});
```

## What the API gives you

| | |
| --- | --- |
| **Queries** | live mobs, definitions (including their MythicMobs type), raids, arenas, per-player kill and codex counts |
| **Events** | 11 Bukkit events covering spawn, damage, death, abilities, loot, raids and companions |
| **Mutation** | spawn a mob, remove a mob, start a raid, stop a raid (Premium only) |

Everything lives in one package, `me.jaymar921.epicmobs.api`. That package is the whole
contract: nothing in it names a class outside it apart from Bukkit and the JDK, and it ships
as its own thin artifact, so you compile against a handful of interfaces rather than against
the plugin.

## Start here

1. **[Getting started](docs/01-getting-started.md)** - add the dependency, hook the API, write your first listener.
2. **[Core concepts](docs/02-core-concepts.md)** - views, keys, editions, reloads, threading.
3. **[API reference](docs/03-api-reference.md)** - every method on every interface.
4. **[Events](docs/04-events.md)** - all 11 events, when they fire and what you can change.
5. **[Mutation](docs/05-mutation.md)** - the four calls that change the world.
6. **[Best practices](docs/06-best-practices.md)** - the rules that keep your plugin correct.

## Examples

Seven complete, compilable plugins in [`examples/`](examples/), smallest first:

| Example | Shows |
| --- | --- |
| [QuickStartPlugin](examples/src/main/java/com/example/epicmobs/QuickStartPlugin.java) | resolving the API, one listener, graceful absence |
| [MobInspectorPlugin](examples/src/main/java/com/example/epicmobs/MobInspectorPlugin.java) | queries: handles, definitions, damage tables, a `/mobinfo` command |
| [SpawnControlPlugin](examples/src/main/java/com/example/epicmobs/SpawnControlPlugin.java) | refusing and relocating spawns with `EpicMobPreSpawnEvent` |
| [BountyPlugin](examples/src/main/java/com/example/epicmobs/BountyPlugin.java) | paying rewards on death, first-kill bonuses, kill counts |
| [LootAugmentPlugin](examples/src/main/java/com/example/epicmobs/LootAugmentPlugin.java) | editing the drop list, participation drops, permission-gated luck |
| [RaidAnnouncerPlugin](examples/src/main/java/com/example/epicmobs/RaidAnnouncerPlugin.java) | raid start, wave and end events plus a live progress bar |
| [CompanionPerksPlugin](examples/src/main/java/com/example/epicmobs/CompanionPerksPlugin.java) | companion summon and death, owner-scoped effects |

See [examples/README.md](examples/README.md) for how to build and run them.

## Downloads

| Plugin | `apiVersion()` | Artifact |
| --- | --- | --- |
| 1.8.2 | 2 | [`EpicMobsRework-api.jar`](releases/1.8.2/EpicMobsRework-api.jar) |
| 1.8.1 | 2 | [`EpicMobsRework-api.jar`](releases/1.8.1/EpicMobsRework-api.jar) |
| 1.8.0 | 2 | [`EpicMobsRework-api.jar`](releases/1.8.0/EpicMobsRework-api.jar) |
| 1.7.2 | 2 | [`EpicMobsRework-api.jar`](releases/1.7.2/EpicMobsRework-api.jar) |
| 1.7.1 | 2 | [`EpicMobsRework-api.jar`](releases/1.7.1/EpicMobsRework-api.jar) |
| 1.7.0 | 2 | [`EpicMobsRework-api.jar`](releases/1.7.0/EpicMobsRework-api.jar) |
| 1.6.0 | 2 | [`EpicMobsRework-api.jar`](releases/1.6.0/EpicMobsRework-api.jar) |
| 1.2.0 | 2 | [`EpicMobsRework-api.jar`](releases/1.2.0/EpicMobsRework-api.jar) |
| 1.1.0 | 2 | [`EpicMobsRework-api.jar`](releases/1.1.0/EpicMobsRework-api.jar) |
| 1.0.0 | 1 | [`EpicMobsRework-api.jar`](releases/1.0.0/EpicMobsRework-api.jar) |
| 1.0-RC1 | 1 | [`EpicMobsRework-api.jar`](releases/1.0-RC1/EpicMobsRework-api.jar) |

Build against the newest jar unless you need to run on an older server. What changed
between them is in [CHANGELOG.md](CHANGELOG.md).

The API jar contains interfaces and events only. It has no dependencies of its own beyond
the Bukkit API you already have, and it is always `provided` scope: the real implementation
comes from the plugin at runtime.

## Requirements

| | |
| --- | --- |
| Java | 16 or newer. The jar is compiled for 16, so a plugin built on 21 uses it as is |
| Server | Spigot, Paper or Folia, 1.16.5 to 26.4 (Folia from plugin 1.3.0) |
| Plugin | Epic Mobs Rework installed on the server at runtime |

1.3.0, 1.4.0 and 1.5.0 shipped the same API as 1.2.0 and have no jar of their own here:
build against 1.2.0's or any newer jar here, they hold the same classes.

## License

The documentation in [`docs/`](docs/) and the example code in [`examples/`](examples/) are
[MIT](LICENSE). Copy them into your own plugin, change them, ship them, no attribution
needed.

`EpicMobsRework-api.jar` in [`releases/`](releases/) is built from the Epic Mobs Rework
source and is covered by that project's own license, not by this one.

## Support

| | |
| --- | --- |
| Plugin page | <https://www.jhprojects.dev/epic-mobs-rework> |
| Issues with this API | [open an issue](../../issues) |
| API changes by version | [CHANGELOG.md](CHANGELOG.md) |
