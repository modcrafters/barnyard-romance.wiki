# For Mod Developers

Barnyard Romance has a public API in separate jars: events your mod can listen to, stop or change, and questions it can ask about an animal. The jars are on the maven at `https://maven.moddev.zone/releases`, under `net.modcrafters.minecraft.barnyardromance`. Add the one jar for your loader and Minecraft version as a compile-only dependency. It holds the whole API, your loader's own events included.

| Minecraft | API | Mod, for dev runs |
| --- | --- | --- |
| 26.3 | `fabric-26.3-api`, `neoforge-26.3-api` | `fabric-26.3`, `neoforge-26.3` |
| 1.21.1 | `neoforge-1.21.1-api` | `neoforge-1.21.1` |
| 1.20.1 | `forge-1.20.1-api` | `forge-1.20.1` |

```groovy
repositories {
    maven { url = "https://maven.moddev.zone/releases" }
}

dependencies {
    // NeoForge: neoforge-26.3-api or neoforge-1.21.1-api
    compileOnly "net.modcrafters.minecraft.barnyardromance:neoforge-26.3-api:<version>"
    // Fabric: fabric-26.3-api
    compileOnly "net.modcrafters.minecraft.barnyardromance:fabric-26.3-api:<version>"
    // Forge: forge-1.20.1-api
    compileOnly "net.modcrafters.minecraft.barnyardromance:forge-1.20.1-api:<version>"

    // Optional: the mod itself in your dev runs, to test against: neoforge-26.3, neoforge-1.21.1 or fabric-26.3
    runtimeOnly "net.modcrafters.minecraft.barnyardromance:neoforge-26.3:<version>"
}
```

The `forge-1.20.1` mod jar has Minecraft's SRG names, like every Forge 1.20.1 mod, so a dev run needs it remapped: add it with `modRuntimeOnly` on ModDevGradle's legacy plugin, or through `fg.deobf` on ForgeGradle. The API jars need no remapping.

There is also a jar with no loader in its name, `26.3-api`, `1.21.1-api` or `1.20.1-api`, for a mod that builds for several loaders from one codebase. That mod's common code can't depend on any one loader, so it compiles against this jar instead: the same API without the loader events. Each loader's code then takes its loader's jar as usual.

- Only touch the API when the mod `barnyard_romance` is loaded. Never shade the API or nest it in your jar: Barnyard Romance already carries it, and two copies clash.
- `BarnyardEvents` has the events. `Taming`, `Milking`, `DeathDrop`, `ShearYield` and `FamiliarityChange` come before Barnyard Romance acts and can be cancelled or changed. `Befriended`, `Born` and `Hatched` come after. They fire on the server, only for animals Barnyard Romance tracks. Register listeners while your mod starts.
- `BarnyardApi.animals()` answers `tracked(animal)` and `info(animal)`: sex, size, age, familiarity and pregnancy, as the stat card shows them.
- `BarnyardApi.pails()` reads and moves milk in pails, by the same rules as the pail's window and the fluid adapters: `isPail`, `capacity`, `fluid` and `amount` read a pail, `fill` and `drain` change it in place (or only report with `simulate`), all in millilitres. `fill` refuses a fluid outside `barnyard_romance:pail_fluids` and a second fluid in a pail that already holds one, and `drain` empties whatever the pail holds. A stack of more than one pail takes and gives nothing.
- The `barnyard_romance:config_enabled` load condition lets a pack's data load only while a boolean config option is on: `{"key": "milkConversion"}` in `neoforge:conditions` (with `type`) or `fabric:load_conditions` (with `condition`). On Minecraft 1.20.1 (Forge and NeoForge), write it as an entry with `type` in a top-level `conditions` array: `"conditions": [{"type": "barnyard_romance:config_enabled", "key": "milkConversion"}]`. The milk conversion recipe uses it.
- NeoForge mods can also listen on NeoForge's bus (`MilkingEvent` and the rest in `api.neoforge`, each with `apiEvent()`), Forge 1.20.1 mods on `MinecraftForge.EVENT_BUS` (the same events in `api.forge`), and Fabric mods to `BarnyardFabricEvents`. These run after the listeners on `BarnyardEvents`.

```java
BarnyardEvents.DEATH_DROP.register(drop -> {
    if (drop.stack().is(Items.BEEF)) {
        drop.setStack(new ItemStack(MyItems.CARCASS));
    }
});
```

Until 1.0, an API change that breaks callers can come in any release; the changelog lists them under **API**.

## Adding your mod's animal

To have Barnyard Romance track your mod's animal, add it to `barnyard_romance:included` (`data/barnyard_romance/tags/entity_type/included.json`, with `"replace": false`). To tell males apart by their horns, also ship an `assets/<namespace>/barnyard_horns/<name>.json` that names the animal under `entities`; see `assets/barnyard_romance/barnyard_horns/cattle.json` for an example.

What it eats comes from [diet and food files](Diets-and-Foods).
