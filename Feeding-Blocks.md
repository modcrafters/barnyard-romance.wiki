# Feeding Blocks

Five blocks feed your animals when you can't:

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/feeding_blocks.jpg" alt="A Bird Feeder, Trough, Feeder, Manger and Pet Bowl, all full">

*Bird Feeder, Trough, Feeder, Manger and Pet Bowl.*

| Block | Feeds |
| --- | --- |
| **Bird Feeder** | Chickens and parrots, and other mods' ducks, geese and turkeys |
| **Trough** | Rabbits |
| **Feeder** | Pigs and goats, and Naturalist's boar |
| **Manger** | Cows, mooshrooms, sheep, the horse family, llamas and camels, and Naturalist's ostriches and other mods' cattle |
| **Pet Bowl** | Wolves, cats and ocelots |

Each block's tooltip lists the animals it feeds. The recipes are [here](Recipes#blocks).

## Filling one

Put in any ordinary food one of its animals eats, by hand, from a hopper or from pipes. [Superfoods](Looking-After-Animals#superfoods) are for feeding by hand.

**One item is one animal's meal.** The food you see rises and falls through four levels, and full means two days' food for its herd. A comparator reads it like a chest.

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/manger_window.png" alt="A Manger window: enough for 9 days, 4 animals" width="361">

## Who eats

A block's herd is the **familiar** animals of its kinds within 16 blocks that can walk to it. Each morning from sunrise they come over a few at a time, eat one item each, and wander off to make room. A pet told to sit within two blocks of its bowl eats where it sits.

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/feeding_time.jpg" alt="Animals at their feeding blocks">

A meal from a block is the animal's meal for the day. It heals, keeps hunger away, and keeps milk, eggs and Vigour coming. But it **never wins familiarity or puts an animal in love**. That takes your hand.

The herd book says which block fed an animal today, with a half drumstick in its list.

## While you're away

The block keeps feeding. When you come back, the days you missed are settled in order: the food is shared evenly among the herd day by day, and the days it ran out count as [hungry ones](Looking-After-Animals#going-hungry). Fill it for the trip: five cows for ten days need 50 items.

## Placing

The Manger and the Feeder are as tall as a fence to livestock, so nobody climbs onto them. You can step over a Pet Bowl, and a chicken may hop onto its feeder.

## For packs

Move a species to another block with the entity tags `barnyard_romance:feeds_from/<block>`: `bird_feeder`, `trough`, `feeder`, `manger` and `pet_bowl`. The [config](Configuration#hunger-and-feeding-blocks) has the range, and how many days' food looks full.
