# Procedural Levels

Shared kit `kit-procgen` (package `dev.ember2d.kit.procgen`) and `JumpReachability` in `kit-platformer`. Spec F-040.
It builds levels at run time from a **pipeline** of steps written in JSON. The result is an **ordinary tile map**, so
rendering, collision, `MapSpawner`, lights and AI work on it unchanged. **The same seed gives the same level** on
every device, and every level is **checked playable** before you get it.

| Dungeon | Cave | Room grid | Town |
|---|---|---|---|
| ![Rooms and corridors](images/procgen-dungeon.png) | ![A side-on cave](images/procgen-cave.png) | ![Room templates](images/procgen-rooms.png) | ![Wave function collapse](images/procgen-town.png) |

Working example: `demos/demo-procgen` (`gradlew :demos:demo-procgen:desktop:run`). Its four pipelines in
`core/assets/levelgen/` are the best starting points to copy. The guide chapter is `documents/guide/06-procgen.md`.

**On this page:** [How it works](#how-it-works) · [Running a pipeline](#running-a-pipeline) ·
[Auto-tiling: adding a tileset](#auto-tiling-adding-and-configuring-a-tileset) ·
[Room-based generation](#room-based-generation) · [Other generators](#other-generators) ·
[Placement and checks](#placement-and-checks) · [Extending](#extending-your-own-steps-and-reachability) ·
[Testing and tuning](#testing-and-tuning) · [Troubleshooting](#troubleshooting)

---

## How it works

```
pipeline JSON ──► LevelGenerator ──► for each attempt (seed, then derived seeds):
                                       GenContext: IntGrid of cell kinds + marks + regions
                                         step 1 (shape) → step 2 (rooms) → painting → marks → place → check
                                       a step may fail(...) → next attempt
                                  ──► GeneratedLevel ──finish(ppu)──► TileMap (+ objects for MapSpawner)
```

- **Cell kinds** are the level's vocabulary, declared in the pipeline's `kinds` list (`["empty", "floor", "wall"]`).
  The first one is id 0. Shape steps write kinds; painting steps turn kinds into tiles; checks read kinds.
- **The grid is y up**, like tile maps: (0, 0) is the bottom-left cell.
- **Marks** are named cells (`start`, `exit`, your own). **Regions** are tagged rectangles (a room tagged `treasure`).
- **Layers** are the painted tile layers. They use tile ids from the tilesets of a **tile source map** (the pipeline's
  `tiles`), so a generated level never creates new textures.
- **Objects** are placed prefabs. They become Tiled objects with the prefab id as their class, so `MapSpawner`
  spawns them like objects in a hand-made map.
- **Determinism:** each step gets its own random stream (`RandomXS`, xoroshiro128**, integer maths only) from the
  seed, the attempt and its place in the pipeline. Adding a step after another does not change the earlier steps'
  numbers.

## Running a pipeline

```java
StepRegistry steps = new StepRegistry();
ProcgenKit.register(steps);                     // every built-in step and the "walk" reachability
steps.reach("jump", new JumpReachability(3, 5, new String[] {"rock"}, new String[0]));   // platformers only
LevelGenerator generator = new LevelGenerator(context.assets(), steps);

// all at once
GeneratedLevel level = generator.generate("levelgen/dungeon", seed, new GenParams());

// or a few milliseconds per frame (loading screens; kits run no threads)
GenerationJob job = generator.generateAsync("levelgen/dungeon", seed, params);
if (job.work(6f)) { level = job.result(); }     // call every frame; job.progress() drives a loading bar

level.finish(context.renderer().pixelsPerUnit());   // builds the TiledMap: render thread only
TileMap map = level.map();
new TileMapRenderer(map, context.renderer(), context.time()).attachTo(sprites);
new MapSpawner(context.prefabs()).spawn(world, map);
// level.start(out), level.exit(out): the marks in world units; level.dispose() in exit()
```

`GenParams` carries the game's inputs: `depth` (used by `perDepth` placement), `difficulty` (used by `rooms_chain`)
and free `values`. When every attempt fails, `LevelGenerationException` lists the seeds tried and the last reason.

### A pipeline file
Register it in the manifest as a `json` asset (`{"id": "levelgen/dungeon", "path": "levelgen/dungeon.gen.json",
"type": "json"}`).
```json
{"version": 1, "size": [56, 40], "tileSize": 16, "kinds": ["empty", "floor", "wall"],
 "tiles": "map.tiles_dungeon", "attempts": 30,
 "steps": [
   {"step": "fill", "kind": "empty"},
   {"step": "rooms_graph", "rooms": "rooms/dungeon", "count": 7, "branches": 3, "special": ["treasure"], ...},
   {"step": "place", "rules": [ ... ]},
   {"step": "check", "minPath": 15, "rooms": ["treasure"], "objects": true}]}
```

| Field | Meaning |
| --- | --- |
| `size` | grid width and height in cells |
| `tileSize` | pixels per tile; must match the tile source map |
| `kinds` | the cell kinds; every kind a step names must be here (a load error lists the known ones) |
| `tiles` | the map asset whose tilesets painted tile ids refer to (omit when nothing is painted) |
| `attempts` | how many seeds to try before giving up |
| `steps` | run in order; each has `step` (its registered name) and its own parameters |

Errors in a pipeline are reported all at once, each with file and JSON path. Pipelines hot-reload with the assets in
dev builds.

## Auto-tiling: adding and configuring a tileset

Shape steps only decide **which kind** each cell is. Painting picks **which tile** draws it. There are four painting
steps, from simplest to smartest:

| Step | Picks tiles by | Use when |
| --- | --- | --- |
| `tiles` | kind only (one tile, or a random one of a list) | floors, simple walls, quick prototypes |
| `autotile` | a **bitmask table**: which of the 4 or 8 neighbours share the terrain | tilesets without Tiled terrain data (most asset packs) |
| `paint` | a **Tiled Wang set**: corners or edges, several terrains meeting | tilesets you set up in Tiled's terrain editor |
| `decorate` | kind and neighbour, at random | grass tufts, cracks, torches on walls |

### Step 1: the tileset and the tile source map
1. Put the tileset image and its `.tsx` in `assets/maps/`.
2. In Tiled, give blocking tiles the boolean property `solid = true` (and `oneWay = true` for platforms). The built
   map keeps tile properties, so `TileMap.collision()` works on generated levels with no extra step.
3. Make a small **tile source map** (`maps/tiles_terrain.tmx`) that uses the tileset. Its contents do not matter; it
   exists so the engine loads the tileset and knows its `firstgid`. With one tileset, `firstgid` is 1.
4. Add it to the manifest as a `map` asset and name it in the pipeline: `"tiles": "map.tiles_terrain"`.

> **Tile ids.** `tiles` and `decorate` take Tiled **global** ids (`firstgid` + local id). Bitmask tables and Wang sets
> use **local** ids (0 is the tileset's first tile) plus the step's `firstgid` (default 1). With a single tileset,
> global id = local id + 1. Tiled shows local ids in the tileset panel.

### Step 2a: a bitmask table (`autotile`)
Write one table per terrain, `tiles/grass.autotile.json`, and add it to the manifest as a `json` asset:
```json
{"version": 1, "layout": "wang16", "terrain": "rock",
 "tiles": {"0": 6, "1": 50, "2": 6, "3": 50, "4": 6, "5": 28, "6": 6, "7": 28,
           "8": 8, "9": 52, "10": 7, "11": 51, "12": 8, "13": 30, "14": 7, "15": 29}}
```
- **`wang16`** (16 tiles): the key is the sum of the bits for each neighbour of the **same terrain**:
  north 1, east 2, south 4, west 8. Key 15 is a tile surrounded on all sides (the inner fill), key 0 an isolated one.
- **`blob47`** (47 tiles, smoother corners): north 1, north-east 2, east 4, south-east 8, south 16, south-west 32,
  west 64, north-west 128. A corner bit counts only when both edges next to it are set, which leaves 47 distinct
  keys. Use it when the tileset has inner-corner tiles.
- A value can be one id, a list of ids (a random variant), or `{"tiles": [5, 6], "weights": [3, 1]}`.
- Every key must be present, **or** give `"fill": <id>` for the missing ones. The loader lists missing keys.

Use it in the pipeline:
```json
{"step": "autotile", "table": "tiles/grass", "kinds": ["rock"], "layer": "terrain", "firstgid": 1}
```
`kinds` lists which cell kinds count as the table's terrain (several kinds can share one look).

**Finding the right tile for each key:** sketch the 16 (or 47) neighbour patterns, then find the tile whose drawn
edges match: for key 5 (north + south), the tile has open edges to the north and south and drawn borders east and
west. The demo's grass table was made exactly this way for Pixel Adventure's grass block.

### Step 2b: a Tiled Wang set (`paint`)
Use this when the tileset has a Wang set (Tiled: *Tileset → Terrain Sets*), especially when several terrains meet
(dirt, grass and water).
1. In Tiled, create a corner, edge or mixed set and paint the colours onto the tiles. Name the set and its colours.
2. libGDX's loader skips Wang sets, so the painter reads the TSX text itself. Add the `.tsx` to the manifest **as a
   `text` asset**: `{"id": "tiles.cave.tsx", "path": "maps/cave.tsx", "type": "text"}`.
3. Map cell kinds to colours:
   ```json
   {"step": "paint", "tileset": "tiles.cave.tsx", "wangSet": "cave", "firstgid": 1, "layer": "ground",
    "terrains": {"floor": "dirt", "wall": "rock"}}
   ```
- Where cells of different terrains meet, a tile corner takes the terrain **listed later** in `terrains`, so list
  the terrain that should "grow over" the other last (walls over floor).
- Kinds not listed stay empty on that layer.
- Tiles with several matching variants are picked at random by their Tiled probability.

### Step 3: details and decoration
```json
{"step": "tiles", "layer": "floor", "tiles": {"floor": [13, 13, 13, 12, 21]}, "properties": {"renderLayer": "floor"}},
{"step": "decorate", "layer": "decor", "tiles": [61, 62], "on": "floor", "nextTo": "wall", "chance": 0.1}
```
Repeating an id in a `tiles` list makes it more likely. Every painting step accepts `properties` for the layer
(for example `renderLayer`). `decorate` only fills cells still empty on its layer.

### Step 4: check it
Run the demo or your scene. When a neighbour pattern has no tile, the painter draws the terrain's full tile and logs
the pattern **once** (`procgen` logger). Add that key to the table, or fix the Wang colours in Tiled.

### Auto-tiling a hand-made map
The same painter works on a map you drew in Tiled: draw one placeholder tile per terrain (tile property `terrain =
"rock"`) on a layer, then at load:
```java
TerrainPainter painter = TerrainPainter.fromBitmaskTable(assets.get("tiles/grass", JsonValue.class), "tiles/grass");
painter.autotile(map.tiled(), "terrain", "ground", 1, new RandomXS(seed));   // the terrain layer is hidden
```

## Room-based generation

Prebuilt rooms give designers control: you draw rooms by hand, the generator decides which ones and how they connect.

### Making a room
A room is a small Tiled map (`rooms/vault.tmx`), added to the manifest as a `map` asset (`room.vault`).
In the editor, `File › New Room…` writes one from a template, and the Map tab's **Room** section sets the properties
below, adds the room layers, draws connectors with the **Connector** tool and lists the room reader's problems. A
**Room Set** tab edits the set and previews it with the stitching steps for a seed (guide 08, "Rooms" and "Room sets").
- **Tiles:** draw any tile layers. A tile with `solid = true` (or the property `kind = wall`) makes the cell a wall;
  any other tile makes it floor; cells with no tile leave the level as it was (see `empty` below). Layer names carry
  over to the level, so use the same layer names as the pipeline's other steps (`floor`, `walls`).
- **Use the same tileset with the same `firstgid` as the pipeline's tile source map.** Room tiles are copied as
  global ids.
- **Connectors:** an object layer named `connectors` with rectangles on the room's edges, each with the string
  property `side` = `left`, `right`, `up` or `down`. A rectangle 2 tiles wide is a 2-cell doorway. Two rooms join only
  where connectors on opposite sides have the **same width**.
- **Objects:** any other object layer (enemies, pickups, lights) moves with the room and is spawned as usual.
- **Chance tiles** (grid rooms): a tile layer named `chance` whose tiles have a `chance` property (0..1, default 0.5);
  each such cell becomes wall with that chance, else floor. Use them for variation inside a template.
- **Map properties** (Map → Map Properties):

| Property | Meaning | Default |
| --- | --- | --- |
| `tags` | comma-separated room types: `start`, `exit`, `treasure`, `shop`, `boss`, ... | none (a regular room) |
| `weight` | how often it is picked relative to others | 1 |
| `max` | at most this many in one level | unlimited |
| `min` | read and stored, but **not enforced yet** by the stitching steps | 0 |
| `difficulty` | `rooms_chain` leaves out rooms above `GenParams.difficulty` | 0 |
| `empty` | `floor`: cells with no tile become floor (side-on rooms where nothing drawn means air) | as before |

### The room set
A room set lists the rooms one step may use (`rooms/dungeon.rooms.json`, a `json` asset `rooms/dungeon`). An entry may
override the room's own properties:
```json
{"version": 1, "rooms": [
  {"map": "room.start", "max": 1}, {"map": "room.exit", "max": 1}, {"map": "room.vault", "max": 1},
  {"map": "room.hall", "weight": 3}, {"map": "room.cross", "weight": 2, "tags": ["treasure"]}]}
```

### Room types are tags
| Tag | How the steps use it |
| --- | --- |
| `start` | the first room (`rooms_graph`, `rooms_chain`) or the path's top room (`rooms_grid`); gets the `start` mark |
| `exit` | the last room of the main path; gets the `exit` mark |
| any tag in `special` | `rooms_graph` places one branch room per special tag first (`"special": ["treasure", "shop"]`) |
| no tag | the regular rooms that fill the main path and other branches |

Tags also become **regions** in the level, which later steps read:
- `place` rules with `"room": "treasure"` put objects only inside treasure rooms;
- `check` with `"rooms": ["treasure"]` rejects levels where no treasure room can be reached.

**Adding a new room type** therefore needs no code: draw rooms tagged `shop`, add them to the set (with `max`), add
`"shop"` to `special`, and add `place` rules with `"room": "shop"` and a `check` with `"rooms": ["shop"]`.

### The three stitching steps
| Step | Layout | Key parameters |
| --- | --- | --- |
| `rooms_graph` | top-down dungeons: a main path of `count` rooms from start to exit, `branches` side rooms, straight corridors between matching connectors | `rooms`, `count` (8), `branches` (2, at least one per `special` tag), `special`, `corridor` [min, max] cells (default [1, 4]), `loops` (chance to join facing free connectors), `floorTile`/`wallTile`, `floorLayer`/`wallLayer`, `floor`/`wall` kinds |
| `rooms_grid` | side-on, Spelunky style: equal-sized rooms in `slots` [columns, rows], a path from the top row to the bottom row | `rooms`, `slots` (default [4, 4]), `floor`, `wall` |
| `rooms_chain` | runners and linear stages: `count` segments left to right | `rooms`, `count` (6) |

- `rooms_graph` tries every fitting connector pair and picks by room weight and free space, so rooms never overlap.
  Unused connectors are walled up with `wallTile`; corridors are `floorTile` with walls beside them.
- `rooms_grid` needs **every room the same size** (the grid size is `slots` × room size, so set the pipeline `size`
  to match). Path rooms must have the openings the path needs; keep at least one room per opening combination
  (left-right, left-right-down, left-right-up, all) or the step fails.
- `rooms_chain` joins each segment's left connector to the previous one's right connector at the **same height**, so
  design segments with doorways at compatible heights.
- After stitching, `level.shared("rooms")` is the `RoomGraph` (rooms, links, depth from the start, main path), for
  game logic such as locking doors or minimap layout.

### Gotchas
- Stitching steps write into an existing grid: start the pipeline with `fill` (`empty` for graphs, the wall kind for
  grids).
- A set needs a `start` room, an `exit` room and enough untagged rooms; `max` that is too low for `count` makes
  attempts fail ("no room fits").
- Keep a one-cell wall margin in rooms that have no wall tiles on their edges, or rooms bleed into corridors.

## Other generators

| Step | Makes | Main parameters |
| --- | --- | --- |
| `cave` | cellular-automata caves joined by tunnels | `fill` 0.47, `smooth` 5, `minRegion`, `connect` true, `tunnel` width, `floor`, `wall` |
| `bsp` | rooms by binary space partitioning, L-shaped corridors | `minLeaf`, `roomMin`, `padding`, `corridor`, `loops`, `tag` (region for each room) |
| `walk` | drunkard walks (organic tunnels) | `walkers`, `fill`, `turn`, `branch`, `maxWalkers`, `width` |
| `noise` | `"mode": "height"`: a side-on surface; `"mode": "map"`: bands of kinds (overworlds) | `base`, `amplitude`, `scale`, `octaves`, `ground`, `air`; `bands` [{below, kind}] |
| `wfc` | wave function collapse: learns which tiles sit next to which in a sample and fills the grid alike | `sample` (map asset or inline rows), `context`, `backtracks`, `out` |
| `fill`, `border`, `rect`, `mark`, `connect` | basics; `connect` tunnels every island of a kind to the biggest | `kind`, `width`, `x y w h`, `name` |

**Wave function collapse** with an inline sample:
```json
{"step": "wfc", "out": "", "backtracks": 300, "context": true,
 "sample": {"rows": ["####.####", "#..#.#..#", "........."],
            "tiles": {"#": 2, ".": 1}, "kinds": {"#": "wall", ".": "floor"}}}
```
Rows are top first. `"out": ""` writes only the kinds (paint them afterwards); otherwise `out` names a layer to receive
the sample's tiles. `"context": true` learns each tile together with which neighbours are the same tile, so shapes such
as blocks and streets carry over even from a two-tile sample. WFC can contradict itself: each failure costs an
attempt, so give it a few `attempts` and follow it with `connect`.

**Combining generators** is normal: `noise` for the surface, then `cave` below it with `rect` to protect the spawn
area, then `autotile`. Each step only reads and writes the grid.

## Placement and checks

```json
{"step": "marks", "on": "air", "ground": true, "solid": ["rock"], "start": "leftmost"},
{"step": "marks", "on": "air", "ground": true, "solid": ["rock"], "reach": "jump", "exit": "farthest"},
{"step": "check", "reach": "jump", "minPath": 8},
{"step": "place", "reach": "jump", "solid": ["rock"], "rules": [
   {"prefab": "pickup/coin", "on": "air", "at": "ground", "density": 3, "minApart": 2},
   {"prefab": "enemy/slime", "on": "air", "at": "ground", "anchor": "bottom", "count": [3, 6], "minFromStart": 12}]}
```
- **`marks`**: every field that is not a parameter names a mark and its rule: `leftmost`, `rightmost`, `top`,
  `bottom`, `center`, `random`, `farthest` (most moves from `start`; needs `start` first). Marks set by room steps are
  kept unless `"force": true`.
- **`place`** rules: how many (`count` or [min, max], `density` per 100 eligible cells, `perDepth`, `required`); where
  (`on`, `at` = `any`/`ground`/`ceiling`/`dead_end`, `nextTo`, `room`, `minFromStart`, `maxFromStart`, `path` =
  `on`/`off` the shortest route, `hidden`, `minApart`); the object (`anchor`, `layer`, `properties`). Objects never go
  where the reachability cannot get.
- **`check`** rejects the attempt unless the listed `marks` are reachable from `start`, the exit is at least `minPath`
  moves away, a room of each listed tag is reachable, and (`"objects": true`) every object stands on a reachable,
  non-solid cell.
- **Order matters:** marks before checks and placement; check before expensive painting, so failed attempts are cheap.

**Reachability** decides what "reachable" means:
- `walk` (built in): edge-to-edge moves through cells that are not `wall`.
- `jump` (kit-platformer): `new JumpReachability(jumpHeight, jumpDistance, solidKinds, platformKinds)`, or
  `JumpReachability.fromBody(body, cellSize, solid, platforms)` to derive it from the hero's `PlatformerBody`. Stand,
  walk, fall, and jump with a clear arc. Keep it in sync with the real hero's jump, or the checks lie.

## Extending: your own steps and reachability

### A custom step
```java
steps.step("lava_lakes", LavaLakes::new);

final class LavaLakes implements Step {
    @Override public void run(GenContext c) {
        IntGrid g = c.grid();
        int lava = c.kinds().id("lava");                 // a kind listed in the pipeline
        int lakes = c.params().getInt("lakes", 3);       // this step's JSON
        for (int i = 0; i < lakes; i++) {
            g.fill(c.rng().nextInt(g.width() - 6), c.rng().nextInt(g.height() - 4), 6, 4, lava);
        }
        if (g.count(lava) == 0) { c.fail("no lava"); }   // rejects this attempt
    }
    @Override public void validate(JsonValue p, CellKinds kinds, List<String> problems) {
        if (!kinds.has("lava")) problems.add("needs the kind \"lava\" in \"kinds\"");
    }
}
```
Then use `{"step": "lava_lakes", "lakes": 4}` in a pipeline. Rules:
- **One instance serves every generation of the pipeline.** Keep no per-level state in fields; use the grid, marks,
  regions and `c.share(key, value)` / `c.shared(key)` (how `RoomGraph` reaches later steps).
- **Use only `c.rng()`** for randomness. `Math.random()`, `MathUtils.random`, `HashMap` iteration order or time breaks
  "same seed, same level".
- Read data through `c.assets()`, never files (kits may not use `Gdx.files`; ArchUnit checks it).
- No threads; keep each step bounded so `GenerationJob.work(millis)` can return between steps.
- `validate` runs when the pipeline loads: report problems there instead of failing at generation time.
- Register before the first `generate` call, and register built-ins with `ProcgenKit.register` first if you override
  one by name.

### A custom reachability
Implement `Reachability.distances(grid, kinds, fromX, fromY, out)` (moves to each cell, or -1) and register it with
`steps.reach("swim", ...)`. Every `marks`, `place` and `check` step that names `"reach": "swim"` then uses it.

## Level graphs: branch and merge
A **level graph** (`*.graph.json`, F-072) is a pipeline that can branch: each node is a step with an `id` and an input
(`in`). Two branches make shapes on their own, a `merge` node puts one into the other, the nodes after it work on the
result. `generate(id, seed, params)` takes a graph ID as it takes a pipeline ID. Example: `demos/demo-level-graphs`
(`gradlew :demos:demo-level-graphs:desktop:run`): a converted dungeon, a dungeon flooded by a cave branch, and a
platformer stage of room segments in noise hills, with a slider per declared parameter.

```json
{ "version": 1, "size": [56, 40], "tileSize": 16, "kinds": ["empty", "floor", "wall", "water"],
  "tiles": "map.tiles_flooded", "attempts": 30,
  "params": [ {"name": "rooms", "type": "int", "default": 7, "min": 4, "max": 10} ],
  "nodes": [
    {"id": "base", "type": "fill", "kind": "empty"},
    {"id": "dungeon", "type": "rooms_graph", "in": "base", "rooms": "rooms/dungeon", "count": {"$": "rooms"}},
    {"id": "caves", "type": "cave", "fill": 0.56, "smooth": 4, "minRegion": 0, "floor": "water", "wall": "empty"},
    {"id": "flood", "type": "merge", "in": {"a": "dungeon", "b": "caves"}, "mode": "kinds", "kinds": ["water"],
     "where": ["floor"], "tiles": "keep"},
    {"id": "water", "type": "tiles", "in": "flood", "layer": "floor", "tiles": {"water": [73, 74, 75, 76]}},
    {"id": "out", "type": "output", "in": "water"} ] }
```

| Field / node | Meaning |
| --- | --- |
| `id`, `type`, `in` | unique ID; a step name, `merge` or `output`; one input, or `{"a": .., "b": ..}` for `merge`; no `in` starts a branch on an empty level |
| `enabled: false` | the node passes its input through (bypass) |
| `label`, `editor` | for the editor only; every other field is the step's parameter |
| `merge` `mode` | `over` (where b is not empty), `kinds` (b's kind in `kinds`), `rect`, `region` (a's tagged region); `where` limits to a's kinds |
| `merge` results | b's kind (or `as`), b's tiles (`tiles: keep` keeps a's), objects `split` / `a` / `b` / `both` |
| `params` | declared `int`, `float`, `bool`, `string` with default, `min`, `max`; `{"$": "name"}` uses one; `depth` and `difficulty` are built in |

- **Order:** inputs first, otherwise file order; nodes that do not reach `output` are skipped and warned about.
- **Same seed, same level:** each node has its own random stream from the attempt seed and its ID, so editing one
  node leaves the nodes before it and beside it unchanged. Objects get a stable `genId` (`"pickups/3"`).
- **Pipelines convert:** `PipelineGraphs.convert(pipelineJson)` gives a graph with the same levels (checked over
  1,000 seeds for all four demo-procgen pipelines).
- **Parameters from the game:** `GenParams.values.put("rooms", "9")`; a bad type or a value out of range is an error.
- **Tools:** `generateAsync(graph, seed, params, GraphRun.defaults().keepStates())` keeps each node's result
  (`job.nodeState(id)`); `job.failedNode()` and `lastReason()` name the node that failed.
- **Cost:** a linear graph costs the same as its pipeline (within 2 % on desktop); a branch copy of a 128 × 128 level
  with three layers and 200 objects takes 0.04 ms on desktop.

## Saving and exporting levels
A save does not hold the level: it holds the **recipe** and the **changes** made in play (F-073, package
`dev.ember2d.kit.procgen.state`). Example: `demos/demo-level-saves` (`gradlew :demos:demo-level-saves:desktop:run`):
walk a generated dungeon, take coins, open chests, dig walls, Save, Quit, Continue.

```java
LevelState state = LevelState.of(level, params).keepSnapshot(level);   // snapshot optional
LevelEntities ids = LevelEntities.of(level, new MapSpawner(prefabs).spawn(world, level.map()));
state.changes().removeObject(ids.genId(coin));
state.changes().setTile("walls", x, y, 0);
save.put("level", state, LevelState.CODEC);
// Continue
LevelRestore r = generator.restore(save.get("level", LevelState.CODEC, null));   // r.level(), r.outcome()
```

| Outcome | When | Level |
| --- | --- | --- |
| `EXACT` | the game's data gives the same level | regenerated (only the attempt that worked), changes applied |
| `SNAPSHOT` | the data changed, the save has a snapshot | the saved level, changes applied |
| `DATA_CHANGED` | the data changed, no snapshot | new level, same seed, changes **not** applied: tell the player |

- **Size:** the demo's save is about 950 bytes; with a snapshot of the 56 × 40 level about 7 KB. Restoring costs
  about as much as generating (0.24 ms on desktop).
- **Export:** `LevelExport.tmx(level, LevelExport.tilesetsOf(tileSourceTmx, "maps", "levels"), params)` gives TMX
  text that uses the project's TSX tilesets and records the graph, seed, attempt seed, checksum and parameters as
  map properties; it opens in Tiled and the editor's Map tab. `tmj(...)` needs `.tsj` tilesets.

## Progression and generated worlds
Worlds of rooms whose locks open in order (F-080, package `dev.ember2d.kit.procgen.world`). Example:
`demos/demo-metroidvania-gen` (`gradlew :demos:demo-metroidvania-gen:desktop:run`): every seed is a side-on world of
13 or 14 rooms with a double jump, a red key and a dash; **L** lists the order of discovery, **N** a new world.

- **Check a world** (hand-made or generated) before play: `ProgressionCheck.run(world, grids, profiles, start, x, y,
  goal)` gives `finishable()`, the `order()` of discovery and `problems()` such as a key behind its own lock or two
  doors for one key. `RoomGrids.fromMaps(...)` reads Tiled rooms; objects carry `requires` and `grants`.
- **Profiles** say how far the hero reaches with each set of abilities: `JumpReachability.profiles(body, 1f, "wall")`
  in kit-platformer, from the body's tuning (`double_jump`, `dash`; wall jumps are not modelled).
- **Generate:** `RoomsWorld.generate(params, seed, profiles)`: a main path, side rooms and loops on a grid of screens,
  the `locks` in order along the main path, each item before its lock. A raised doorway needs the double jump, a pit
  the dash. Every world is checked; bad attempts are retried.
- **Play:** give `GeneratedWorld.tiledMap(...)` to the `RoomRunner` through `maps(...)`, with `manageGroups(false)`
  and `gates(...)` ([kit-common](Kit-Common) 7c). `WorldExport` writes the `.world` file and room TMX.
- **Save:** `LevelWorld` holds the seed, per-room seeds and level states, and the game's progress, in one codec.

Sweep of 1,000 seeds: all finishable with every lock after its item; 1.2 ms a world on desktop, 1.5 ms on the API 23
emulator (release); the same checksum on both.

## Testing and tuning
- **Seed sweeps:** `gradlew :demos:demo-procgen:core:seedSweep -Pseeds=1000` runs every pipeline over many seeds and
  reports timings, attempts and failures. Copy `SeedSweepTest` for your game's pipelines.
- **Golden checksums:** `GeneratedLevel.checksum()` hashes the grid, layers and objects. `ChecksumTest` compares fixed
  seeds with `checksums.txt`, so any change that alters existing levels shows up in the test run (refresh with the
  `checksums` task when the change is intended).
- **Inspect:** F1 → Panels → **Level** shows the seed, attempts, checksum and each step's time, with regenerate
  buttons. `GeneratedLevel.toTmx()` gives the level as TMX text to open in Tiled, or to bake a good seed into a
  hand-made level.
- **Share seeds:** `ProcgenPanel.seedText(seed)` gives a `XXXX-XXXX` code players can type.

Measured on the API 23 emulator (release): a 10-room dungeon 0.4 ms, a 64 × 36 cave with painting and placement
1.4 ms, a 4 × 4 room grid 0.3 ms, a 48 × 28 WFC town 194 ms (about five attempts).

## Troubleshooting
| Symptom | Likely cause |
| --- | --- |
| `nodes[3] "flood": ...` at load | a graph error: the node index and ID, every problem listed at once |
| `unknown cell kind "x"` at load | a step names a kind missing from the pipeline's `kinds` |
| `LevelGenerationException` on most seeds | a check is stricter than the generator can satisfy (`minPath`, `rooms`), the room set lacks a fitting room, or `max` is too low; the message names the failing step |
| Tiles look shifted by one | global/local id mix-up: `tiles` and `decorate` use global ids, tables and Wang sets local ids + `firstgid` |
| Log: no tile for pattern N | the table lacks key N (or the Wang colours are incomplete) |
| Grid rooms leave rock everywhere | rooms without `empty = floor`, or rooms of different sizes |
| Rooms never join | connector widths differ, or `side` is misspelt |
| Level changes between runs with the same seed | a custom step uses randomness other than `c.rng()` or iterates a hash map |
| Continue gives `DATA_CHANGED` after an update | the room set, graph or a step changed this seed's level; keep a snapshot (`keepSnapshot`) to restore old saves exactly |
| `TMJ map refers to TSJ tilesets` from `LevelExport.tmj` | the tileset is a `.tsx`; export TMX, or save the tileset as `.tsj` in Tiled |
| Player can't reach what the check said was reachable | the reachability's jump values don't match the hero |
