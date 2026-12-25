# Diets and Foods

What animals eat, and what each food does, are data pack files. `/reload` picks up changes, and a file that can't be read is logged and skipped.

- A **diet** says what a group of species eats: `data/<namespace>/barnyard_romance/diets/<name>.json`
- A **food file** gives particular foods effects of their own: `data/<namespace>/barnyard_romance/foods/<name>.json`

To change one of the mod's own files, ship a file with the same path under `data/barnyard_romance/`. [See them on GitHub](https://github.com/modcrafters/barnyard-romance/tree/main/src/main/resources/data/barnyard_romance/barnyard_romance).

## Diets

This is the cat's:

```json
{
  "species": ["minecraft:cat", "minecraft:ocelot"],
  "eats": [
    { "items": "#barnyard_romance:contains_fish", "factor": 1.0 },
    { "items": "#barnyard_romance:contains_meat", "factor": 0.5 },
    { "items": "#c:foods/vegetable", "factor": 0.25 },
    { "items": "#c:foods/fruit", "factor": 0.25 }
  ],
  "refuses": []
}
```

| Key | Meaning |
| --- | --- |
| `species` | The animals that eat by this diet |
| `eats` | Foods, as an item id, a `#tag` or a list of them, each with a `factor`: how much good it does, for familiarity and healing (0 to 4, 1 if left out). The first match counts |
| `refuses` | Items the animal turns down |

The mod ships `carnivore`, `feline`, `grazer`, `herbivore`, `hoglin`, `omnivore` and `panda`. To put another animal on one of them, set [`diet` in its species entry](Species-Settings). If two diets list the same species, the first by id wins.

## Food files

This is Breeder's Mash:

```json
{
  "diets": ["barnyard_romance:grazer", "barnyard_romance:herbivore", "barnyard_romance:omnivore"],
  "items": "barnyard_romance:breeders_mash",
  "superfood": true,
  "effects": {
    "heal": 2.0,
    "pregnancySpeed": { "factor": 2.0, "ticks": 24000 }
  }
}
```

It needs `items`, and `species`, `diets` or both to say who it's for. A `superfood` skips the once-a-day rule, never raises familiarity, and can't go in a [feeding block](Feeding-Blocks).

| Effect | Meaning |
| --- | --- |
| `familiarity` | Familiarity gained, 0 to 1, in place of `familiarityGain` |
| `heal` | Health healed (2 is a heart), in place of the usual amount |
| `pregnancySpeed` | `factor` times as fast (0.1 to 10) for `ticks` ticks |
| `pregnancyProgress` | Moves a pregnancy on, or back, by this share of it (-1 to 1) |
| `babyImprove` | Has the litter born better fed, 0 to 1. Golden Bran's is 0.25 |
| `startsMilk` | `true` starts a dry female's milk, like Dairy Mash |
| `vigour` | Gives a grown male back this much Vigour, 0 to 1. Stud Mash's is 0.5 |
| `warms` | `true` counts as a day's dose against a [chill](Seasons#chilled) |

## Which rule wins

For an animal and an item, the first match decides:

1. Its diet `refuses` the item, and it isn't one of the animal's vanilla foods: it won't eat it.
2. A food file covers it: that file's effects.
3. It's one of the animal's vanilla foods: a plain meal at full value.
4. Its diet `eats` it: a plain meal, times the `factor`.
5. Otherwise it isn't food.

## Sorting out a modpack's foods

`/barnyard foods scan`, for operators, reads every recipe on the server, works out which foods have meat, fish and the other things diets ask about in them, and writes the missing tags as a data pack. Look it over, copy the `barnyard_romance_scan` folder from `barnyard_romance/scan` in the game or server folder into your world's `datapacks`, and run `/reload`. A new scan clears the tags the last one wrote and leaves anything else you've put in the pack.
