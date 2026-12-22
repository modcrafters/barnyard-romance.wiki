# Herd Book

Craft a **Herd Book** from a book and a wheat.

- **Use it on a familiar animal** to add it.
- **Use it in the air** to read it: a live list of your herd, from anywhere, with feeding, pregnancy, milk, eggs and family at a glance.
- **Use it on an animal that's already in it** to open that animal's page.

<img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/herd_book.png" alt="The herd book's list of cows" width="362"> <img src="https://raw.githubusercontent.com/wiki/modcrafters/barnyard-romance/images/herd_book_page.png" alt="Daisy's page in the herd book" width="362">

Newborns join their mother's books by themselves.

The book also remembers animals that are gone: killed by a rival, or run away. An animal whose species [isn't tracked any more](Supported-Animals) stays in with its name and family, but its page says "Not tracked". Its record comes back when the species is switched on again.

## Copies

Put a herd book that has animals in it, a book, a feather and an ink sac anywhere in the crafting grid. You get a copy, and the original stays in the grid.

The copy is **the same herd, not a snapshot**: an animal added or removed with either book shows in both. Give one to someone you farm with, or keep a spare in a chest. Books that share a herd have the same mark in their tooltip, such as "Herd 3FA2C1".

## Stats without the book

Sneak while looking at an animal to see all its stats on the card above it. With [Jade](https://modrinth.com/mod/jade) installed, they show in Jade's tooltip instead.

## Herd Sticks

For testing. Set `herdSticks` to `true` in the [config](Configuration) and restart. You get the Herd Sticks in the creative tab, which raise, lower or set an animal's familiarity or pregnancy, and these commands, for operators, to hand them out:

```
/barnyard familiarity up|down
/barnyard familiarity set <percent>
/barnyard pregnancy up|down
/barnyard pregnancy set <percent>
```

The `set` ones need creative mode.
