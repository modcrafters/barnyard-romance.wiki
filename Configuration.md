# Configuration

| File | What it's for |
| --- | --- |
| `config/barnyard_romance.json` | How the mod plays. On a server, the server's file counts |
| `config/barnyard_romance-client.json` | What's drawn on your own screen |

Both are written the first time the game starts, and **changes need a restart**. A key that's missing keeps its default, so a file from an older version still works. If the whole file can't be read, the log says so and every default is used.

Chances and percentages go from 0 to 1, so 0.3 is 30%. Times are in ticks: 24000 is a Minecraft day, or 20 real minutes. Health is in half hearts: 2 is a heart.

To change one animal only, see [Species Settings](Species-Settings).

## General

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | true | The whole mod. Off, every animal is left alone |
| `herdSticks` | false | The [Herd Sticks](Herd-Book#herd-sticks) and their commands, for testing |
| `goatLongJumps` | false | Whether goats keep vanilla's long jump, over your fence |
| `colouredSheep` | false | Whether sheep spawn in colours and pass them on |
| `sheepDyeing` | false | Whether dye works on sheep |
| `milkConversion` | false | A recipe that turns [any milk bucket](Milk-and-Pails#using-milk) into vanilla's |
| `visibleSize` | true | **1.20.1 only.** Whether animals look and take up room by their size. Turn it off if another mod that resizes entities clashes |
| `exclude` | `[]` | Animals to [leave out](Supported-Animals#adding-and-leaving-out-animals), by id or whole mod (`"somemod:*"`) |
| `species` | | [Settings for one animal](Species-Settings) |

## Sizes and sexes

| Key | Default | Meaning |
| --- | --- | --- |
| `femaleRatio` | 0.5 | Chance an animal is female |
| `femaleScale` | 0.87 | A middling female's size, where 1 is vanilla's |
| `maleScale` | 1.13 | A middling male's size |
| `scaleVariation` | 0.1 | How far sizes go either side of those |

An install from before these defaults keeps the numbers already in its file. When you change them, every animal keeps its size letter and grows or shrinks to match.

## Pregnancy

| Key | Default | Meaning |
| --- | --- | --- |
| `pregnancyEnabled` | true | Off, breeding gives an instant baby |
| `pregnancyTicksMin`, `pregnancyTicksMax` | 24000 | How long a pregnancy lasts, up to 480000 |
| `litterMin`, `litterMax` | 1 | Babies per birth, up to 8 |
| `bellyStart` | 0.4 | How far through a pregnancy the belly starts to show |
| `bellyMaxWiden` | 0.15 | How much wider she is at the end |

**The pregnancy and litter numbers here are only for animals with none of their own.** Every vanilla animal the mod changes, and most from other mods, [has its own](Sizes-and-Breeding#pregnancy). To change those, use a [species entry](Species-Settings).

## Ageing

All three count from birth, except `youngTicks`, which counts from growing up. 0 turns a step off.

| Key | Default | Meaning |
| --- | --- | --- |
| `youngTicks` | 24000 (1 day) | How long an animal is young, and can't breed |
| `oldAfterTicks` | 720000 (30 days) | When it gets old |
| `deathAfterTicks` | 1440000 (60 days) | When it dies of old age |

## Hunger and feeding blocks

These four go in the `hunger` block:

| Key | Default | Meaning |
| --- | --- | --- |
| `hurts` | true | Whether hungry animals lose health |
| `dailyDamage` | 1.0 | Health lost for each hungry day |
| `minHealth` | 1.0 | Hunger never takes an animal below this |
| `catchUp` | `EVERY_DAY` | What days away from a pen do: `EVERY_DAY` counts them all, `ONE_DAY` only one, `NONE` none |

And these in the `tuning` block:

| Key | Default | Meaning |
| --- | --- | --- |
| `feederRange` | 16 | Blocks a [feeding block's](Feeding-Blocks) herd can be from it |
| `escapeBelow` | 0.1 | Familiarity under which a neglected animal may run off |
| `escapeChance` | 0.1 | Chance a day that it does. 0 turns it off |
| `birdFeederFullDays`, `troughFullDays`, `feederFullDays`, `mangerFullDays`, `petBowlFullDays` | 2 | Days of food for its herd that look full, 1 to 365. Only the look, not how much it holds |

Everything from here to [Seasons](#seasons) goes in the `tuning` block too.

## Familiarity

| Key | Default | Meaning |
| --- | --- | --- |
| `familiarityGain` | 0.2 | Gained from a meal |
| `familiarityThreshold` | 0.3 | Where an animal counts as familiar |
| `familiarityHungerLoss` | 0.05 | Lost each day without food. 0 turns it off |
| `familiarityMilkingCost` | 0.05 | Lost each milking |
| `familiarityShearingCost` | 0.05 | Lost each shearing |
| `wildFamiliarityCap` | 0.4 | The most [wild-caught](Looking-After-Animals#wild-caught-animals) livestock can reach. 1 turns the cap off |
| `wildPetFamiliarityCap` | 0.8 | The same for wolves, cats and the horse family |
| `refusalBelow` | 0.5 | Below this, milking and shearing can be refused |
| `refusalChance` | 0.2 | Chance of a refusal per try. 0 turns refusals off |
| `sulkRange` | 16 | Blocks within which a grumpy wolf sits and watches you get hurt |

A cap below `familiarityThreshold` means wild-caught animals can never breed or give milk or wool.

## Food

| Key | Default | Meaning |
| --- | --- | --- |
| `foodHealFactor` | 0.5 | Health healed per point of hunger the food would give a player |
| `foodHealDefault` | 1.0 | Health healed by food a player can't eat |

## Growth and inheritance

| Key | Default | Meaning |
| --- | --- | --- |
| `growthFastTicks` | 15000 | How long the fastest baby takes to grow up |
| `growthSlowTicks` | 30000 | How long the slowest takes |
| `growthWildTicks` | 24000 | How long a baby with no known parents takes |
| `improveBaseChance` | 0.35 | Chance a baby's trait improves on its parents' |
| `improveNutritionChance` | 0.45 | Added to that for a mother at 100% familiarity, less for one below |
| `improveStep` | 0.25 | How much it improves. 0.25 is one size letter |
| `inheritSpread` | 0.05 | The random give or take on every trait |

## Fertility and old age

| Key | Default | Meaning |
| --- | --- | --- |
| `fertilityCostPerBirth` | 0.25 | Fertility each birth costs a mother |
| `fertilityRecoveryPerDay` | 0.1 | What she gets back a day |
| `fertilityMinToConceive` | 0.25 | Below this she can't conceive |
| `oldFertilityFactor` | 0.5 | How fast an old animal recovers it, next to a younger one |
| `deathSpread` | 0.1 | How far either side of `deathAfterTicks` animals die |

## Milk, meat and wool

| Key | Default | Meaning |
| --- | --- | --- |
| `lactationTicks` | 72000 (3 days) | How long a birth starts milk for |
| `milkKeepsFlowingTicks` | 72000 (3 days) | How long milk lasts after a milking, or from Dairy Mash |
| `milkingsPerDaySmall` | 1 | Milkings a day for S and M. 0 turns milking off for them |
| `milkingsPerDayLarge` | 2 | Milkings a day for L and XL |
| `maleYield` | 1.25 | Males' meat, hide and wool |
| `femaleYield` | 1.0 | Females' meat, hide and wool |
| `oldYieldFactor` | 0.75 | Old animals' share of that |
| `yieldScaleExponent` | 1.0 | How strongly size counts for hide and wool. 0 makes it not count |

## Rival males and Vigour

| Key | Default | Meaning |
| --- | --- | --- |
| `vigourPerMating` | 0.3 | [Vigour](Rival-Males#vigour) one mating costs a male |
| `vigourPerEgg` | 0.15 | Vigour one fertilized egg costs a rooster |
| `hungryMatingHealth` | 2.0 | Health a mating costs a hungry male |
| `hungryEggHealth` | 1.0 | Health a fertilized egg costs a hungry rooster |
| `matingRange` | 16 | Blocks around a female in love where males count, and between roosters or wild males that fight on their own. Older files call it `rivalRange`, which still works |
| `rivalFightChance` | 0.5 | Chance two males fight over a female. 0 turns it off |
| `roosterFightChance` | 0.25 | Chance a day that a pair of roosters fight |
| `wildFightChance` | 0.05 | Chance a day that a pair of wild males fight |
| `fightStopRange` | 8 | Blocks within which arriving with food stops a fight |
| `fightTruceTicks` | 1000 | How long two stopped fighters leave each other alone |

All ranges can be 1 to 64 blocks.

## Seasons

These go in the `seasons` block, and only matter with [Serene Seasons](Seasons) installed.

| Switch | Default | What it turns off |
| --- | --- | --- |
| `enabled` | true | Everything seasons do |
| `refusal` | true | Females refusing love in winter |
| `chill` | true | Chilled and Frail animals |
| `eggs` | true | Hens laying nothing in the cold |
| `summerBorn` | true | Hardy animals |
| `rut` | true | Autumn's rut |
| `wool` | true | Spring's and summer's change in wool |
| `milk` | true | Spring's, early summer's and winter's change in milk |
| `hatching` | true | Spring's faster, surer hatching |

Factors multiply the usual amount or time, so 1.5 is half again as much.

| Number | Default | Meaning |
| --- | --- | --- |
| `warmLight` | 9 | Block light that makes a spot warm, 0 to 15 |
| `winterRefusalChance` | 0.25 | Chance a female refuses for the day |
| `winterNoEggChance` | 0.5 | Chance a cold hen lays nothing that day |
| `chilledSpeed` | 0.6 | A Chilled animal's speed |
| `chilledGrowth` | 1.5 | How long a Chilled baby takes to grow |
| `chilledYield` | 0.75 | A Chilled adult's milk, wool and fertility recovery |
| `tonicDoses` | 3 | Days of Warming Tonic to cure a chill |
| `frailFactor` | 0.8 | A Frail animal's health, fertility and Vigour |
| `hardyFactor` | 1.15 | A Hardy animal's health, fertility and Vigour |
| `summerGrowth` | 0.75 | How long an early-summer baby takes to grow |
| `rutFightFactor` | 1.5 | How often males fight in autumn |
| `rutMatingCost` | 0.75 | The Vigour a mating costs in autumn |
| `springWoolFactor` | 1.5 | Wool from spring's first shearing |
| `summerWoolFactor` | 0.75 | Summer's wool |
| `springMilkFactor` | 1.15 | Milk in spring and early summer |
| `winterMilkFactor` | 0.85 | Winter's milk |
| `springHatchFactor` | 0.75 | How long a fertilized egg takes in spring |
| `springThrownHatchFactor` | 1.5 | How often a thrown one hatches in spring |

## Client settings

In `config/barnyard_romance-client.json`. They only change your own screen.

| Key | Default | Meaning |
| --- | --- | --- |
| `belly` | true | Whether pregnant females look it |
| `horns` | true | Whether the mod draws horns. Off brings back exactly what vanilla draws |
