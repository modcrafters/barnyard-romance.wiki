# Version Differences

The rest of this wiki describes the newest versions. This is what's different on the older ones.

| Minecraft | Loader |
| --- | --- |
| **26.3** | Fabric (needs Fabric API) or NeoForge |
| **1.21.1** | NeoForge |
| **1.20.1** | Forge 47.1+ (also NeoForge 1.20.1) |
| **1.12.2** | Forge 14.23.5 (the core animal loop; see [1.12.2 differences](#1122-differences)) |

## 1.21.1 differences

- Pigs eat silently: their eating sound only came after 1.21.1.
- The card above an animal is placed with the FOV setting and the camera, so it doesn't follow view bobbing or zoom mods.
- The herd book has no head close-ups.

## 1.20.1 differences

The 1.20.1 jar is for Forge 47.1 or newer, and it also loads on NeoForge 1.20.1. It differs from the newer versions in these ways:

- Minecraft 1.20.1 has no scale attribute (it came in 1.20.5), so the mod sizes animals' bodies, hitboxes, shadows and riders' seats with its own hooks. If another mod that resizes entities clashes with them, set `visibleSize` in `config/barnyard_romance.json` to `false`. It's `true` by default, and only the 1.20.1 config has it. Off, every animal on the server looks and takes up room as in vanilla, for every player on it; size still counts for everything else, such as meat drops, a wolf's bite and health, babies' sizes and the size on the card. Needs a restart.
- The herd book has no head close-ups, as on 1.21.1.
- Upgrading a world from 1.20.1 to a newer Minecraft resets Barnyard Romance data: animals' sex, size, familiarity and pregnancy, plus herd book, pail and egg data. 1.20.1 saves it in its own way, and nothing carries it over.
- Pigs eat silently, and the card above an animal doesn't follow view bobbing or zoom mods, as on 1.21.1.
- A tamed wolf gets 1.20.1's 20 health, not the 40 it has from 1.20.5, so the biggest male tops out at 30 instead of 60.
- A hurt tamed wolf is back at full health after the world reloads. Vanilla 1.20.1 does that to every tamed wolf it loads, and the mod then fills a big wolf to its larger maximum.
- Clearing a metal pail's name in an anvil gives the plain item name ("Copper Pail") instead of its material's ("Lead Pail"). On 1.20.1 the material name is the pail's custom name, which the anvil clears.
- Herd sticks, wild eggs and superfoods look the same, but their names and tooltip lines come from the item, not from data on the stack, since 1.20.1 items have no components. Another mod that reads the stack's data doesn't see them.
- Wild fertilized eggs still stack to 16, through a Forge hook, since vanilla 1.20.1 can't give one stack its own size. Forge 47 and NeoForge 1.20.1 both have the hook.
- Naturalist needs 2.0.8 or newer, and 2.0.9 for servers (see [Naturalist](Supported-Animals#naturalist)).

## 1.12.2 differences

The 1.12.2 jar is for Forge 14.23.5 on Java 8, with no other mod needed. It carries the core animal loop: sex, size and age; familiarity, diets and tempting; courtship, pregnancy and births; laying hens, roosters, the nesting box and hatching; the five feeding blocks, hunger damage and runaways; Vigour, with Stud Mash, and rival males' fights; Breeder's Mash and Golden Bran; milk by the day, sheep milk, Dairy Mash and once-a-day shearing; the three pails and their window; the herd book and herd sticks; the cards above an animal; the advancements; drops by size; and, with Serene Seasons installed, the [seasons](Seasons) and the Warming Tonic. The rest of the mod comes to 1.12.2 in later releases, other mods' animals first.

Until then, 1.12.2 doesn't have:

- Other mods' animals (Naturalist and the farm-animal mods). There's no Jade: The One Probe or HWYLA support comes with the compat mods.
- The public API and its events.

What 1.12.2 has works as on the newer versions, apart from these:

- Minecraft 1.12.2 has one chicken, so there are no chicken variants or brown eggs. It has no goats, so there's no goat milk.
- 1.12.2 has no goat's ram sound, so rivals' clashes thud like a zombie at a wooden door.
- 1.12.2 has no sweet or glow berries, so Stud Mash's berries (`barnyard_romance:superfood/vigour` in `tags.json`) are an apple or anything Pam's HarvestCraft lists as `listAllberry`.
- 1.12.2 has no honey, so a Warming Tonic is sugar, a glass bottle, one of Stud Mash's berries (an apple will do) and wheat.
- Seasons come from Serene Seasons 1.2.18, its last version for 1.12.2. Set the season there with `/ss setseason mid_winter`. Seasons, as Serene Seasons has them, are in the overworld only, unless its config whitelists more dimensions.
- Sheep milk is `listAllmilk` in the ore dictionary, as Pam's HarvestCraft names milk, and the mod's cake recipe takes any bucket in the `barnyard_romance:milk_buckets` tag of `tags.json`.
- Besides meat, the drops that go by size are listed in the `barnyard_romance:sized_drops` tag of `tags.json`: leather, rabbit hide and wool.
- A dispenser shears only sheep, as vanilla's does on 1.12.2.
- Forge 1.12.2 has no milk fluid of its own. Barnyard Romance registers the fluids `milk` and `sheep_milk`, unless another mod already has, and vanilla's milk bucket holds `milk`, as Forge has it whenever some mod registers one. A pail takes the fluids listed under `fluids` in the `barnyard_romance:pail_fluids` tag of `tags.json`, by their Forge names; there's no `c:milk`.
- 1.12.2 has no copper, so the Copper Pail's recipe takes `ingotCopper` from the ore dictionary: another mod's copper makes it. Wooden Pails take any `plankWood`.
- 1.12.2 has no data packs, so a pack's recipes, custom metal pails among them, go in `config/barnyard_romance/recipes/` as JSON files, written as a mod's own recipes are: any recipe type, with `conditions` if wanted, items as objects such as `{ "item": "minecraft:stick" }` and ore dictionary entries as `{ "type": "forge:ore_dict", "ore": "ingotLead" }`. Each becomes `barnyard_romance:<file name>`, so `copper_pail.json` or `iron_pail.json` there replaces the mod's own. The file needs to be on the server; players without it can still craft it there, but only those who have it see it in the recipe book and JEI. A pail keeps its material and tint in its tag as `Metal: {Material: "minecraft:lead", Tint: 4547960}`, so `/give` or another mod's recipe can make one too, and renaming one in an anvil and clearing the name gives back its material's name.
- Vanilla's empty bucket takes only water, lava and milk from a tank, so it takes sheep milk only in the pail's window, where it becomes a sheep milk bucket. Milk conversion turns a sheep milk bucket into a milk bucket.
- A hen sitting in a nesting box isn't drawn in it. The box's window shows her in her nest.
- The advancement tab has breeding ladders only for animals 1.12.2 has, so none for goats or camels, and Locking Horns shows a sword, as 1.12.2 has no goat horn.
- Two by Two counts a pair when they mate, as vanilla does on 1.12.2, and their young at birth.
- The herd book has no head close-ups, as on 1.21.1, and its not-fed tooltips don't list what the animal eats.
- The herd book doesn't follow a mooshroom sheared into a cow. It keeps the mooshroom's last page, and the cow isn't in the book.
- The herd book and herd sticks use vanilla's knowledge book and stick textures. The sticks are only in the creative tab: there are no `/barnyard` commands.
- A 1.12.2 world's Barnyard Romance data doesn't carry over to a newer Minecraft. 1.12.2 saves it in its own way, and nothing converts it.

## Known issues

- On Fabric, shears from other mods that the game itself doesn't use for shearing can still use up an animal's shearing refusal for the day. Real vanilla shears are then refused until midnight.
