# Supported Animals

Barnyard Romance changes only these animals. Every other one stays as it is unless a pack adds it.

| From | Animals |
| --- | --- |
| Vanilla farm animals | Cow, mooshroom, sheep, goat, pig, chicken, rabbit, hoglin |
| Vanilla working animals | Horse, donkey, mule, llama, trader llama, camel |
| Vanilla pets | Wolf, cat |
| [Naturalist](https://modrinth.com/mod/naturalist) | Boar, duck, turkey, ostrich |
| [Untitled Duck Mod](https://modrinth.com/mod/untitled-duck-mod) | Duck, goose |
| [Friends&Foes](https://modrinth.com/mod/friends-and-foes) | Moobloom |
| [Let's Do] [Meadow](https://modrinth.com/mod/lets-do-meadow) | Water buffalo, wooly cow (highland, umbra and warped) |
| [Autumnity](https://modrinth.com/mod/autumnity) | Turkey |
| [Environmental](https://modrinth.com/mod/environmental) | Duck, yak |

Wild animals such as foxes, ocelots, pandas, polar bears, bees and parrots stay vanilla. Packs can [add or leave out](#adding-and-leaving-out-animals) any animal.

## Farm-animal mods

| Mod | Forge 1.20.1 | NeoForge 1.21.1 | NeoForge and Fabric 26.3 |
| --- | --- | --- | --- |
| Untitled Duck Mod | Yes | Yes | Yes |
| Friends&Foes | Yes | Yes | Yes |
| Meadow | Yes | Yes | |
| Autumnity | Yes | Yes | |
| Environmental | Yes | Yes | |

None of them work with it on 1.12.2 yet. On 1.20.1 they're tested with Untitled Duck Mod 1.7.0-fix, Friends&Foes 5.0.5, Meadow 1.3.25, Autumnity 5.0.2 and Environmental 4.1.2.

- **Birds** lay in a [Nesting Box](Eggs-and-Nesting-Boxes) like chickens. The mods' own egg timers, breeding foods and thrown-egg hatching give way to Barnyard Romance's.
- **Cattle** (moobloom, water buffalo, wooly cow, yak) give [milk](Milk-and-Pails), fight and eat from a Manger. Wooly cows and yaks are sheared by the usual rules.
- **Wooly bulls** wear bigger Highland horns. Most wooly cows have none, and one in four has a pair of small nubs.
- **Switched off** by a pack, any of these animals gets its own mod's behaviour back.

## Naturalist

Four of [Naturalist's](https://modrinth.com/mod/naturalist) creatures count as livestock. Their males are only different in size.

| Creature | How young arrive |
| --- | --- |
| Boar | Pregnancy, like cows and pigs |
| Duck, turkey | Eggs in a Nesting Box, like chickens |
| Ostrich | Naturalist's own eggs, but it takes a male and a female |

- Ducks and ostriches tame through familiarity, like wolves and cats, instead of Naturalist's chance when feeding their young.
- Food doesn't breed ducks or turkeys. You need a Nesting Box and a male nearby.
- Ducks lay duck eggs and turkeys lay ordinary eggs. A thrown duck egg doesn't hatch, unless a pack switches ducks off, which brings Naturalist's hatching back.
- Its other creatures, deer included, are left alone.

On Minecraft 1.20.1, use Naturalist 2.0.8 or newer: 2.0.7 crashes the game at start. 2.0.9 also fixes joining a server, and is the version tested there.

## Other mods it works with

| Mod | What you get |
| --- | --- |
| [Serene Seasons](https://modrinth.com/mod/serene-seasons) | [Seasons](Seasons) |
| [Jade](https://modrinth.com/mod/jade) | An animal's stats in Jade's tooltip |
| Fresh Animations | Horns and herd book close-ups follow its heads |

## Adding and leaving out animals

**In the config,** a [species entry](Species-Settings) with `"enabled": true` adds an animal, and `"enabled": false` leaves it out. To leave out many, list them in `exclude`, by id or a whole mod:

```json
"exclude": ["minecraft:cow", "somemod:*"]
```

**In a mod or data pack,** use the entity tags `barnyard_romance:included` and `barnyard_romance:excluded`.

The first of these that applies decides:

1. The species entry's `enabled`.
2. The `exclude` list and the `excluded` tag: left out.
3. The `included` tag: added.
4. The built-in list above.

**Leaving an animal out never wipes what the mod saved on it.** It breeds, grows and looks the way vanilla or its own mod has it, with no stats on show. A pregnancy waits until the species is turned back on.

[Breeding ladders](Advancements#breeding-ladders) follow the config, not the tags: a species switched on only by the `included` tag gets no ladder, and one left out only by the `excluded` tag keeps its ladder.
