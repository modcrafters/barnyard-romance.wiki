# Custom Pails

A data pack can add metal pails of its own, such as a Lead Pail, with one recipe.

Use a `barnyard_romance:pail_shaped` recipe under `data/<namespace>/recipe/`, with `pail` in place of `result`:

| Key in `pail` | Meaning |
| --- | --- |
| `material` | A material ID. It gives the pail its name |
| `tint` | The metal's colour, as `#RRGGBB` |
| `variant` | `copper` (3000 ml) or `iron` (5000 ml). It gives the shape, the registered item and the capacity |

This makes a 5000 ml Lead Pail from `examplemod:lead_ingot` on 26.3:

```json
{
  "type": "barnyard_romance:pail_shaped",
  "pattern": [" S ", "M M", " M "],
  "key": {
    "S": "minecraft:stick",
    "M": "examplemod:lead_ingot"
  },
  "pail": { "material": "lead", "tint": "#456578", "variant": "iron" }
}
```

On 1.21.1, write the ingredients as objects, such as `{ "item": "examplemod:lead_ingot" }`. On 1.12.2, recipes go in the config folder: see [Version Differences](Version-Differences#1122-differences).

## Names

To translate a material's name in a resource pack, use a key such as `pail_material.barnyard_romance.minecraft.lead` for `lead`, or `pail_material.barnyard_romance.examplemod.lead` for `examplemod:lead`.

## Replacing the built-in pails

The Copper and Iron Pail recipes use this type too, with `minecraft:copper` and `#FF9C70`, and `minecraft:iron` and `#CCD1DE`. Replace them at `data/barnyard_romance/recipe/copper_pail.json` and `iron_pail.json`.

A pail from the creative tab or `/give` has no name or tint of its own, so it uses the item's name and its variant's default tint, which match the built-in recipes.
