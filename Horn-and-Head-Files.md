# Horn and Head Files

Resource pack files that say where an animal's horns go and where the herd book finds its head. They only change how animals are drawn.

## Horn files

Horn shapes are resource pack files at `assets/<namespace>/barnyard_horns/<name>.json`. The mod ships `cattle.json` (cows and mooshrooms), `sheep.json`, `goat.json` and `wooly_cow.json` (Meadow's wooly cow, drawn from Meadow's own skin, so it does nothing without Meadow). To change one, put a file with the same namespace and name in a resource pack. To give a modded animal horns, add a new file that names it. The animal also needs to be tracked by the mod, so it must have a sex.

```json
{
  "entities": ["examplemod:yak"],
  "attach": "head",
  "offset": [0, 0, 0],
  "texture": "examplemod:textures/entity/yak_horns.png",
  "texture_size": [32, 32],
  "female_chance": 0.5,
  "hide": ["head/horns", { "part": "head", "size": [1, 3, 1] }],
  "male": [
    {
      "pivot": [-4, -3, -4], "rotation": [0, 0, 10], "side": "right", "mirror": true,
      "cubes": [ { "from": [-4, -1, -1], "size": [4, 2, 2], "uv": [0, 0], "inflate": 0 } ],
      "children": [ { "pivot": [-4, 0, 0], "rotation": [0, -25, 25], "cubes": [ { "from": [-3, -1, -1], "size": [3, 2, 2], "uv": [0, 4] } ] } ]
    }
  ],
  "female": []
}
```

- Every number is in model pixels or degrees, like vanilla model code and Blockbench.
- `attach` is the model part the horns hang from, as a `/`-separated path from the model's root. `offset` moves the horns' centre, for heads that are not centred on x = 0 (a goat's head is at −0.5).
- `attach` can also be a list, tried in order: the first part the model has wins, and each entry carries its own offset, as in `"attach": [{ "part": "body/EMF_body/EMF_head2", "offset": [0, 7, 6] }, { "part": "head", "offset": [-0.5, 0, 0] }]`. A plain path in the list has no offset. With a list, leave out the top-level `offset`. The shipped files put Fresh Animations' head first, since Entity Model Features draws its real head there and leaves vanilla's `head` empty.
- A part has a `pivot` and a `rotation` (applied Z, then Y, then X), cubes placed relative to the pivot, and optional `children` placed relative to it. Each horn part grows from its pivot.
- `mirror: true` adds the same part mirrored onto the other side, so each pair is written once. `side` (`left` is +X, the animal's own left) lets a goat that has lost one horn skip that side.
- A female has horns when a fixed random number from her UUID is below `female_chance`, so she keeps the same horns for life.
- `hide` lists vanilla horns (and a resource pack's, such as Fresh Animations') to hide whenever the mod draws this animal's horns. It takes either a part path or the cubes of one part matching `size` (and `from`, if given). Entries a model doesn't have are ignored, so one list can cover every variant on every version.
- Models built some other way, such as GeckoLib, can't take horns from these files. A file whose `attach` parts are all missing logs one warning and draws nothing.

## Head files

The herd book's close-ups frame the animal's head. Files at `assets/<namespace>/barnyard_heads/<name>.json` say where it is: `{ "entities": ["examplemod:yak"], "head": ["body/neck/head", "head"] }`. The first path the model has is framed, with everything under it. Files that name the animal come first, then files without `entities`, which are for every animal. The mod ships `default.json`, which tries Fresh Animations' heads before vanilla's `head`. A model with none of the paths frames every part named `head`.
