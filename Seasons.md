# Seasons

*New in 0.0.9, after a first try in 0.0.8-beta.*

With [Serene Seasons](https://modrinth.com/mod/serene-seasons) installed, animals feel the year. Seasons nudge the farm, never stop it: every winter rule is a chance, or something you can prevent or cure.

Without Serene Seasons nothing here happens. Tropical biomes (with its wet and dry seasons) and dimensions without seasons have none.

| Season | What changes |
| --- | --- |
| **Spring** | More milk. The first shearing gives half again as much wool. Fertilized eggs hatch sooner, and thrown ones more often |
| **Summer** | A quarter less wool. In early summer, more milk, and babies are born to grow up **Hardy** |
| **Autumn** | Males are in rut: they fight more often and spend less Vigour on a mating |
| **Winter** | Less milk. The cold can cost you love, eggs and healthy young |

## Winter

- A female fed into love may refuse for the day, one time in four. She still eats, and you can try again after midnight.
- A baby born, or an animal sheared, somewhere that isn't warm is **Chilled**.
- A hen that isn't warm, with no warm nesting box in reach, lays nothing on half her winter days.

**Keep them warm.** A spot is warm near a light: block light of 9 or more, about five blocks from a torch. A lit barn or coop is all it takes.

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/chilled.jpg" alt="A sheared sheep and a lamb in the snow under frozen hearts">

*Sheared and born in the cold: both are Chilled.*

## Chilled

A Chilled animal shows frozen hearts and moves a lot slower. A baby grows more slowly. An adult gives less milk and wool and recovers fertility more slowly.

A chill from shearing ends when the wool grows back. Otherwise, feed the animal a **[Warming Tonic](Recipes#superfoods)** once a day. Three days of it, on any days, cure the chill. A dose counts as the day's meal and hands back the glass bottle.

A baby that grows up still Chilled is **Frail** for life: one size letter smaller, with less health, fertility and Vigour. Its size is passed on to its young, but the rest isn't.

## Hardy

A baby born in early summer shows golden hearts and grows faster. It grows up **Hardy**: more health, fertility and Vigour for life, at the same size.

The herd book, the card and Jade show all of this, with an animal's tonic days.

## Settings

The [config's `seasons` block](Configuration#seasons) switches the whole feature or any one rule off, and has every number. A species entry's `"seasons": false` leaves [that species](Species-Settings) out.
