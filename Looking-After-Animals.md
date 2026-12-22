# Looking After Animals

## Familiarity

Familiarity, from 0 to 100%, is how well an animal knows you. From **30%** it counts as familiar: it can breed, be milked and sheared, and go in a [Herd Book](Herd-Book).

**It goes up** when you feed the animal, by 20% for a food it likes best and less for a food that's second best. An animal eats once a day, and the day turns over at midnight. Sneak while you feed an animal that isn't familiar yet, or you'll scare it.

**It goes down** by:

- 5% for each day the animal goes without food
- 5% for each milking or shearing, since animals don't much enjoy them

Feeding every day never loses anything.

A newborn starts with half of its mother's familiarity, and babies don't go hungry while they're nursing.

## What they eat

| Animals | Best | Also |
| --- | --- | --- |
| Cow, mooshroom, sheep, goat, horse, donkey, llama, camel | Crops, hay bales, vegetables | Fruit (75%), seeds and bread (50%) |
| Pig | Crops, vegetables, fruit | Bread and meat (75%) |
| Rabbit | Crops, vegetables | Small flowers and fruit (75%) |
| Chicken | Seeds | |
| Wolf | Meat and fish | Vegetables and fruit (25%) |
| Cat | Fish | Meat (50%), vegetables and fruit (25%) |
| Hoglin | Crimson fungus | Crops (25%) |

The percentage is how much good a food does, for both familiarity and healing. Anything vanilla lets you feed an animal always works at 100%. Other mods' foods count when they carry the common tags, such as `c:crops`. Packs can [change all of this](Diets-and-Foods).

A meal also heals. A hurt animal that has eaten today will eat again to heal, but gains nothing else from it.

## Superfoods

Superfoods are treats. They skip the once-a-day rule and never raise familiarity. All are fed by hand; see [Recipes](Recipes#superfoods).

| Superfood | For | What it does |
| --- | --- | --- |
| **Breeder's Mash** | A pregnant female | Her pregnancy goes twice as fast for a day |
| **Golden Bran** | A pregnant female | Her litter is born better fed, so with [better odds of improving](Sizes-and-Breeding#what-babies-inherit) |
| **Dairy Mash** | A dry, familiar female | [Starts her milk](Milk-and-Pails#starting-milk) for three days |
| **Stud Mash** | A grown, familiar male | Gives back half his [Vigour](Rival-Males#vigour) |
| **Warming Tonic** | A Chilled animal | Three days of it cure a [chill](Seasons#chilled). It does count as the day's meal |

## Going hungry

An animal you've won over loses half a heart for each day without food, but never drops below half a heart. One neglected to under 10% familiarity may jump the fence, one chance in ten each day, and run off. Its herd book page says it ran away, and you can win it back with food. Tamed pets never run off, and nor does an animal on a lead or being ridden.

Days you spend away count too. A [feeding block](Feeding-Blocks) covers them.

## Wild-caught animals

An animal first won over as an adult stays a little wild. **Livestock top out at 40%** familiarity, and wolves, cats and the horse family, who live closer to you, at **80%**. Animals first fed while they're young, including every one born to your own animals, can reach 100%. This is settled the first time an animal gains any familiarity, and never changes after. Its card says "Wild: max 40%", and the herd book notes it.

**Refusals:** below 50% familiarity, one try in five, an animal refuses to be milked or sheared. That try is spent until midnight, but costs no familiarity. Shears from a dispenser get the same answer. Wild-caught livestock never get past 40%, so they always carry that risk.

## Pets

Tamed wolves, cats and horses never go wild again, but below 30% familiarity they're **grumpy**:

- a horse rears instead of letting you on
- a cat or wolf won't sit or stand when told
- a wolf sits down and watches while you're attacked within 16 blocks

A grumpy pet still follows you, and still fights back when it's attacked itself. Feed it back above 30% to win it back. A newly tamed pet starts with a week's hunger to spare.

## Shy animals

Rabbits and other animals that run from players stop running from you once they're familiar. Before that, they hold still if you sneak up holding food they eat.

## Goats

Goats don't long-jump, so a fence holds them like any other animal. To bring the jump back, set `goatLongJumps` to `true` in the [config](Configuration).

## Sheep

Sheep spawn white, their lambs are white whatever colour their parents are, and dye does nothing on them. Set `colouredSheep` to `true` in the [config](Configuration) for vanilla's coloured sheep and mixed lambs, and `sheepDyeing` to `true` to dye them.

Sheep that are already coloured stay that way until you wash them: a water bucket used on a coloured sheep washes it white and comes back empty, whatever the settings.

Shearing is once a day.
