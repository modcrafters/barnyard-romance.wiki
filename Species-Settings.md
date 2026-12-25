# Species Settings

Most settings can be changed for one animal at a time, in the `species` block of `config/barnyard_romance.json`. Changes need a restart. Anything you leave out, or set to `null`, keeps its usual value.

```json
{
  "species": {
    "minecraft:cow": {
      "litterMin": 1,
      "litterMax": 2,
      "fights": false
    },
    "minecraft:fox": { "enabled": true }
  }
}
```

| Key | Meaning |
| --- | --- |
| `enabled` | Whether the mod changes this animal at all. See [Supported Animals](Supported-Animals#adding-and-leaving-out-animals) |
| `femaleScale`, `maleScale`, `scaleVariation` | Its sizes |
| `pregnancyTicksMin`, `pregnancyTicksMax` | How long a pregnancy lasts, in ticks (24000 is a day) |
| `litterMin`, `litterMax` | Babies per birth, up to 8 |
| `youngTicks`, `oldAfterTicks`, `deathAfterTicks` | [Ageing](Configuration#ageing). 0 turns a step off |
| `diet` | The id of the [diet](Diets-and-Foods) it eats by, such as `barnyard_romance:omnivore` |
| `bellyStart`, `bellyMaxWiden` | Its pregnant belly |
| `fights` | Whether its males [fight their rivals](Rival-Males) |
| `eggs` | Laying eggs, [below](#eggs) |
| `milk` | What milks it, and into what, [below](#milk) |
| `stew` | `true` puts the animal's own bowl interaction under the mod's rules: it turns the bowl away from an animal that isn't familiar, and costs familiarity like milking. Mooshrooms and mooblooms have it on. It doesn't make other animals give stew. `false` leaves the bowl to vanilla or the animal's mod |
| `shearing` | On by default: once a day, costs familiarity, and the animal can refuse. `false` leaves shearing to vanilla or the animal's mod |
| `seasons` | `false` keeps the [seasons](Seasons) away |

## Eggs

Chickens, and the birds in [Supported Animals](Supported-Animals), lay by default. Another bird lays once its entry says so:

```json
{
  "species": {
    "somemod:quail": {
      "enabled": true,
      "eggs": { "enabled": true, "plainEgg": "somemod:quail_egg" }
    }
  }
}
```

| Key in `eggs` | Default | Meaning |
| --- | --- | --- |
| `enabled` | true for the birds above | Whether it lays instead of getting pregnant |
| `plainEgg` | vanilla's egg | The item it lays |
| `hatchTicksMin`, `hatchTicksMax` | 20000, 28000 | How long a fertilized egg takes in a box |
| `smallPerDay` | 1 | Eggs a day for an S or M hen |
| `largePerDay` | 2 | Eggs a day for an L or XL hen |
| `happyBonus` | 1 | Extra eggs a day when she's familiar |
| `boxRange` | 16 | Blocks she looks for a Nesting Box |
| `roosterRange` | 16 | Blocks a rooster can be from her |
| `thrownHatchChance` | 0.125 | Chance a thrown fertilized egg hatches |

## Milk

`milk` is a list. Each entry has a `bucket` (the item in hand: an item id, or `#` and an item tag such as `#barnyard_romance:pails`), a `result` (the item you get) and an optional `sound`.

```json
{
  "species": {
    "minecraft:cow": {
      "milk": [ { "bucket": "minecraft:bucket", "result": "minecraft:milk_bucket" } ]
    },
    "minecraft:pig": {
      "milk": [ { "bucket": "minecraft:glass_bottle", "result": "minecraft:honey_bottle", "sound": "minecraft:item.bottle.fill" } ]
    }
  }
}
```

- **The list replaces the built-in one,** it doesn't add to it. The cow above can't be milked with Meadow's wooden bucket any more.
- An item that milks some species but isn't in this one's list does nothing on it, never vanilla's milking.
- An empty list, `"milk": []`, stops a species giving milk.
- When a held item matches several entries, one naming the item itself wins over one naming a tag.
- An entry missing its `bucket` or `result` is skipped and logged.
- Without `sound`, goats get a goat's milking sound and everything else a cow's.

**Pails** look for an entry naming that pail, then `#barnyard_romance:pails`, then `minecraft:bucket`. The milk bucket the entry gives is poured in as its fluid. A pail does nothing on an animal whose milk isn't in the `barnyard_romance:pail_fluids` fluid tag.
