# Milk and Pails

## Who gives milk

| Animal | Milk |
| --- | --- |
| Cow, mooshroom | Milk |
| Goat | Goat milk |
| Sheep | Sheep milk |
| Moobloom, water buffalo, yak | Milk |
| Wooly cow (Meadow) | Its variant's wooden milk, with Meadow's wooden bucket. A plain one gives a pail cow milk, a warped one nothing |

She must be a **familiar female with milk**, and must not have gone hungry yesterday. S and M can be milked once a day, L and XL twice. Each milking costs 5% familiarity, and an animal below 50% [may refuse](Looking-After-Animals#wild-caught-animals).

Meadow's wooden bucket also milks cows, mooshrooms, mooblooms, goats and sheep into the matching wooden milk buckets, and water buffalo into wooden buffalo milk.

## Starting milk

**A birth starts it.** Milk flows for three days, and at least until three days after her youngest has grown up. Every milking keeps it going for another three days, so a cow you milk daily never dries up. Skip three days and she does.

**Dairy Mash** starts a dry, familiar female's milk for three days without a birth. You get the bowl back.

A grown wild female has milk for three days from when she first appears, so win her over quickly and keep milking.

## Pails

| Pail | Holds |
| --- | --- |
| Wooden Pail | 2000 ml |
| Copper Pail | 3000 ml |
| Iron Pail | 5000 ml |

A bucket is 1000 ml. Craft a pail with a stick above a V of planks, copper ingots or iron ingots. A pail holds one kind of milk at a time. Its tooltip says what's in it, and its bar shows how full it is, in the colour of the milk.

**Milking:** use a pail on an animal, by the same rules as a bucket. Each milking adds 1000 ml. A pail that is full, or holds another milk, says so and costs the animal nothing.

**The pail's window:** use a pail in the air to open it. Its one slot takes any fluid container, such as a bucket, another pail or another mod's tank item.

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/pail_window.png" alt="The window of an Iron Pail holding 3000 ml of goat milk" width="361">

- An **empty** container fills from the pail, as much as it takes.
- A container **with milk** pours into the pail, as much as fits, and keeps the rest.
- To top up a container that already holds some milk, hold it and put the other one in the slot.
- A bucket needs a whole 1000 ml, and a stack goes in one at a time.
- **Pour out** empties the whole pail on the spot, with no confirmation, and the milk is gone.
- In creative mode the pail gains or loses the milk, but the container stays as it was.
- Closing the window gives back what's in the slot.

**Pipes and tanks** from other mods can fill and drain a pail too. They can fill it only with a milk it takes, never with a second one, and drain whatever it holds. A millilitre is a millibucket.

## Using milk

The cake recipe takes milk, goat milk or sheep milk buckets.

For other mods' recipes that only take vanilla's bucket, set `milkConversion` to `true` in the [config](Configuration). A recipe then turns a goat, sheep or other `c:buckets/milk` bucket into a vanilla milk bucket. The bucket it came in isn't handed back, and pails don't convert.

## For packs

- [Which items milk a species, and into what](Species-Settings#milk)
- [Metal pails of your own](Custom-Pails)
- Pails take the fluids in the `barnyard_romance:pail_fluids` fluid tag, which are cow, goat and sheep milk. Add to it with `"replace": false`.

Goat and sheep milk are fluids of their own, `barnyard_romance:goat_milk` and `barnyard_romance:sheep_milk`, and both are in `c:milk`. Cow milk is `minecraft:milk` on NeoForge, which Barnyard Romance switches on, and `barnyard_romance:milk` on Fabric. None of them can be poured out into the world. On Fabric, only whole millilitres (81 droplets) move.
