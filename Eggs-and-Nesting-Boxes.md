# Eggs and Nesting Boxes

Chickens lay eggs instead of breeding. Seeds feed them and win familiarity, but never put them in love. Other mods' [ducks, geese and turkeys](Supported-Animals) work the same way.

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/rooster_and_hen.jpg" alt="A rooster with a red comb beside a smaller hen" width="600">

*A rooster and a hen.*

## Laying

Each day an adult hen lays:

- 1 egg if she's S or M, 2 if she's L or XL
- one more if she's familiar
- none on a day after she went hungry

She lays them all together, at a random time between sunrise and sunset.

When her eggs are due, she looks for a **Nesting Box** within 16 blocks that she can walk to, that no other hen is sitting in and that has room. She sits for a quarter of an in-game hour, plus five minutes for each egg after the first. Any eggs that don't fit are left in front of the box. With no box, or while she's on a lead, she lays on the ground like in vanilla.

## Getting chicks

1. Put a Nesting Box where your hens can reach it.
2. Keep an adult rooster within 16 blocks who can walk to them, and feed him.
3. Leave the **Fertilized Eggs** in the box. They hatch after about a day.

An egg is fertilized only if it's laid **in a box** and the rooster has the [Vigour](Rival-Males#vigour) for it, 15% an egg. The closest rooster is the father. The chick inherits from both parents [like a calf](Sizes-and-Breeding#what-babies-inherit) and joins its mother's herd books. Time skipped by sleeping counts too.

**Don't take a fertilized egg out.** Out of its box, any way at all, it becomes a **Wild Fertilized Egg**, which forgets its parents and its countdown. Put back in any box, it starts over and hatches a chick like one met in the wild, with no parents and no herd book. The tooltip warns you first.

**Throwing eggs:** plain eggs never hatch. A fertilized egg, wild or not, hatches one time in eight, into a small, light chick with no known parents.

## The Nesting Box

Planks in a U with wheat in the middle ([recipe](Recipes#blocks)). Right-click it to see its sixteen nests: a fertilized egg has a nest to itself with its countdown underneath, plain eggs pile up to 16, and a sitting hen's nest is marked.

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/nesting_box.jpg" alt="A hen sitting in a nesting box, with a rooster, a hen and a chick beside it">

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/nesting_box_window.png" alt="The nesting box window, with countdowns under three fertilized eggs" width="361">

- You can take any egg out and put fertilized eggs back, but only hens add plain eggs.
- Hoppers underneath and other mods' pipes take plain eggs only, so your chicks are safe.
- Breaking the box drops all its eggs, including the ones a sitting hen was about to leave, and lets her out. If she can't come out, say because her animal's mod is gone, the box drops with her still in it. Place it again to give her another try.

Fertilized eggs in a box never stack, as each remembers its own parents. Wild ones stack to 16. Both count as eggs in recipes.

## Tomorrow's eggs

In the [Herd Book](Herd-Book), each adult hen has an egg icon for tomorrow: speckled for fertilized eggs, plain for plain ones and black for none. Its tooltip says how many, and why they're not better:

| Reason | What to do |
| --- | --- |
| Not fed today | Feed her |
| No rooster nearby | Bring one within 16 blocks, with a way to walk to her |
| The rooster hasn't eaten today | Feed him |
| No nesting box with room nearby | Place one, or empty one |
| Not familiar | One egg fewer until she knows you |

The rooster and the box are checked around her when the book last saw her.

Pack makers can change the numbers, or make another bird lay, with a species entry's [`eggs` block](Species-Settings#eggs).
