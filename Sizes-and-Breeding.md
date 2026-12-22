# Sizes and Breeding

## Males and females

Every animal is male or female, for life. You can tell by looking at many of them: rams, bulls and billy goats have horns, while ewes, cows and nanny goats only sometimes have small ones. Roosters have a red comb and big wattles. Horns appear when an animal stops being a baby and grow until it's an adult.

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/horns.jpg" alt="A ram, a bull and a billy goat with their horns">

*A ram, a bull and a billy goat.*

## Sizes

Animals are **S, M, L or XL**, and males are bigger than females. Wild animals are only S or M, so **L and XL come from breeding**.

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/sizes.jpg" alt="Four cattle in a row, from smallest to largest">

*From the smallest cow to the largest bull.*

Bigger animals give more:

- **Meat:** 2–3 from the smallest, 8–9 from the largest.
- **Leather, rabbit hide and wool:** vanilla's amount, scaled by size.
- **Milk:** L and XL can be milked twice a day, S and M once.
- **Eggs:** an L or XL hen lays one more a day.
- **Wolves** bite and last by their size. The smallest female bites for 1 and has half a vanilla wolf's health. The largest male bites for 8 and has half again as much health. Halfway between is a vanilla wolf, and the damage they take is unchanged.

Males give a quarter more meat, hide and wool than females, and old animals a quarter less.

## Breeding

Both animals must be familiar and grown. Feed the female: only females fall in love, and the mod finds her a familiar male within 16 blocks who can walk to her. A fence or a wall keeps him out. Horses still pair with donkeys for mules. If there's more than one male, see [Rival Males](Rival-Males).

## Pregnancy

| Animal | Pregnancy (Minecraft days) | Litter |
| --- | --- | --- |
| Cow, mooshroom, llama | 2.5–3 | 1 |
| Horse, donkey, camel | 3–4 | 1 |
| Sheep, goat | 1.5–2 | 1–2 |
| Pig | 1.25–1.5 | 2–4 |
| Rabbit | 0.5–0.75 | 2–5 |
| Wolf, cat | 1–1.25 | 1–3 |
| Hoglin | 1.25–1.5 | 2–3 |

A Minecraft day is 20 real minutes. Time skipped by sleeping or with `/time add` counts too, even for an animal that was unloaded at the time. Her belly starts to show 40% of the way through.

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/pregnant_belly.jpg" alt="Two cows from above, the right one wider" width="560">

*Right: a cow about to give birth.*

**Breeder's Mash** makes a pregnancy go twice as fast for a day. [Birds lay eggs instead](Eggs-and-Nesting-Boxes).

## What babies inherit

A baby's size, growth speed and weight are each the average of its parents, give or take a little, with a chance to come out a step better: a whole size letter, for its size.

That chance depends on **how familiar the mother is**. It's 35% for a mother who doesn't know you, and 80% at 100% familiarity. **Golden Bran**, fed while she's pregnant, counts as 25% more familiarity.

So for big animals: raise your mothers from babies ([wild-caught livestock stop at 40%](Looking-After-Animals#wild-caught-animals)), feed them every day, and breed your largest pairs.

## Fertility

Each birth costs a mother 25% of her fertility, however many babies there are. She gets back 10% a day, or 5% once she's old. Below 25% she can't conceive. Males have no fertility; [Vigour](Rival-Males#vigour) is their limit.

## Growing up and growing old

| Stage | When |
| --- | --- |
| **Baby** | Until it grows up, in 15,000 to 30,000 ticks (about 12 to 25 real minutes) by its inherited growth speed |
| **Young** | For a day after that. It can't breed yet |
| **Adult** | From then on |
| **Old** | From 30 Minecraft days after its birth. It gives less, and recovers fertility at half speed |
| **Dies of old age** | Around 60 Minecraft days after its birth, give or take 10% |

Animals that were already grown when you met them have no known birthday, so they never grow old. To switch old age off for all of them, set `oldAfterTicks` and `deathAfterTicks` to 0 in the [config](Configuration#ageing).

## Bellies and horns on your screen

Bellies and horns only change how animals are drawn, not their hitbox. Each player can switch them off in [`barnyard_romance-client.json`](Configuration#client-settings).
