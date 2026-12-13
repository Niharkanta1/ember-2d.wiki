# Workflow: Rooms, Levels and Worlds

This page goes from a single **room** to a **level** made of rooms, then to a **world** of levels, and then shows
how a game loads and plays each of them in its scenes. Every step has a no-editor way (Tiled and JSON files) and an
editor way (ember2d-editor); the game code is the same either way.

| Word | What it is | File | Read by |
| --- | --- | --- | --- |
| **Room** | a small Tiled map with openings (connectors) on its edges | `rooms/<name>.tmx` | the room stitchers |
| **Room set** | the list of rooms a stitcher picks from, with weights and limits | `rooms/<set>.rooms.json` | `rooms_graph`, `rooms_grid`, `rooms_chain` |
| **Level** | a generated map: a pipeline (`*.gen.json`) or a level graph (`*.graph.json`) | `levelgen/<name>.graph.json` | `LevelGenerator` |
| **World** | hand-made rooms side by side (a Tiled world), or a generated world of rooms, or a big level whose regions are filled by their own graphs | `maps/<name>.world` | `MapWorld`, `RoomRunner`, `RoomsWorld` |

Reference: [Procedural Levels](Procedural-Levels), [Tilemaps and Tiled](Tilemaps-and-Tiled). The demos used below:
`demo-room-terrain` (rooms and room sets), `demo-level-graphs` and `demo-bake` (levels), `demo-map-world`,
`demo-world-view` and `demo-metroidvania-gen` (worlds), `demo-overworld` (a 256 x 256 world of regions).

## 0. Before you start
1. **The kits.** In the game's `core/build.gradle`:
   ```groovy
   dependencies {
       api project(':ember-core')
       api project(':kits:kit-procgen')      // levels, room sets, generated worlds, saves of levels
       api project(':kits:kit-common')       // RoomRunner, WorldProgress, Gates, minimaps (map worlds)
       api project(':kits:kit-platformer')   // a side-on hero (or kit-topdown for a top-down one)
   }
   ```
   Register the kit components the hero uses (`PlatformerKit.register(registry)` or `TopDownKit.register(...)`) in
   the game's `ComponentSetup`.
2. **One tileset for everything.** Rooms are copied tile by tile into levels, so rooms, the level's tile source map
   and generated maps must share the same tilesets with the same first GIDs. In the tileset (`.tsx`) give wall tiles
   the bool property `solid = true` and platforms `oneWay = true`: that is what collision reads.
3. **A tile source map.** A small map (any size, even 1 x 1) that lists the tilesets, for example
   `maps/tiles_dungeon.tmx`. Levels name it in `"tiles"`; the painted tile IDs come from its tilesets.
4. **Asset IDs.** `./gradlew assetManifest -Pgame=<game>` adds new files. It keeps entries you edited, so give the
   procedural files short IDs once, by hand, in `core/assets/manifest.json`:
   ```json
   {"id": "map.tiles_dungeon", "path": "maps/tiles_dungeon.tmx", "type": "map",  "group": "global"},
   {"id": "map.start",         "path": "rooms/start.tmx",        "type": "map",  "group": "global"},
   {"id": "rooms/dungeon",     "path": "rooms/dungeon.rooms.json", "type": "json", "group": "global"},
   {"id": "levelgen/dungeon",  "path": "levelgen/dungeon.graph.json", "type": "json", "group": "global"},
   {"id": "world.castle",      "path": "maps/castle.world",      "type": "json", "group": "global"}
   ```
   - Room maps, room sets and graphs must be **loaded when the level is generated**: put them in `global`, or in a
     group the scene loads (`assetGroup()`).
   - `assetManifest` gives a map its own group (`rooms/start.tmx` becomes `map.start` in group `start`). Change the
     group to `global` for rooms.
   - `.world` files get no entry from `assetManifest`. Add them by hand as `json`, as above.
   - The demos use IDs like `levelgen/dungeon` and `rooms/dungeon`; the editor reads whatever ID the manifest has.

---

## 1. Rooms

A room is a small map:
- **Tiles.** Solid tiles are walls; everything else is floor. For side-on rooms where an empty cell is air, set the
  map property `empty = floor`.
- **Connectors.** Rectangles on an object layer named `connectors`, one tile deep, on the room's edge, each with the
  string property `side` (`left`, `right`, `up`, `down`). Stitchers join rooms only through matching connectors
  and wall up the ones they do not use.
- **Room properties.** Map properties: `tags` (comma separated: `start`, `exit`, `treasure`, `boss`...), `weight`
  (how often it is picked, default 1), `min`, `max` (how many per level) and `difficulty`.
- **Optional layers:**
  - `markers`: point objects for the generator and the game (`enemy_spot`, `poi`, `spawn`). The object's name is
    its type. They are copied into the level, not spawned.
  - `chance`: tiles with a `chance` property become wall or floor at random.
  - `terrain`: walls drawn with an autotile table or a Wang set, repainted over the whole level so walls join
    across rooms without seams.
- **Objects.** Objects on other layers (a chest, a torch) move with the room into the level and are spawned like any
  map object (Class = prefab ID).

### Without the editor (Tiled)
1. **New Map:** orthogonal, fixed size (for example 7 x 7), the game's tile size and its tileset. Save it as
   `core/assets/rooms/start.tmx`.
2. **Paint the walls** on a tile layer named `walls`: a border of solid tiles with gaps where the doors are.
3. **Add the connectors:** a new object layer `connectors`. Over each gap draw a rectangle one tile deep on the edge
   and add the string property `side`:

   ```xml
   <objectgroup name="connectors">
     <object x="0"  y="48" width="16" height="16"><properties><property name="side" value="left"/></properties></object>
     <object x="96" y="48" width="16" height="16"><properties><property name="side" value="right"/></properties></object>
     <object x="48" y="0"  width="16" height="16"><properties><property name="side" value="up"/></properties></object>
   </objectgroup>
   ```
   Tiled's y grows down, so `up` is the top edge (y = 0) and `down` the bottom edge.
4. **Room properties:** **Map › Map Properties**, add `tags` = `start` for the room the player starts in (one room
   tagged `exit` for the goal). Ordinary rooms need no tags.
5. **Markers (optional):** an object layer `markers` with points named `enemy_spot` where slimes may stand.
6. **Register it:** run `assetManifest`, then set the room's group to `global` (step 0).

Make a few rooms: one `start`, one `exit`, and some halls, crossings and corridors with different connectors.

### With the editor (ember2d-editor)
1. **File › New Room...** asks for a name, the size in tiles, a template (*Closed box*, *Four doors*, *Corridor*),
   the door width and the tileset (use the level's tile source tileset). It writes `assets/rooms/<name>.tmx` with
   a `walls` layer and a `connectors` layer, updates the manifest and opens the room in a **Map** tab.
2. **Paint** with Brush, Rectangle and Bucket. The **Terrain brush** paints autotiled walls on a `terrain` layer.
3. **Room section** (above the Layers panel): set **tags**, **weight**, **min**, **max**, **difficulty**, and tick
   **Cells without a tile are floor** for side-on rooms. Values the runtime would refuse are refused here, with the
   reason.
4. **Room layers:** the buttons add `connectors`, `chance`, `markers` and `terrain`.
5. **Connectors:** select the `connectors` layer; the Rectangle tool becomes **Connector**. Drag along an edge: it
   snaps to the edge and gets its `side`, shown as an arrow.
6. **Problems** in the Room section (and the Problems panel) list what the game's room reader would report: no
   connectors, a connector off its edge, an unknown side.
7. **Save** (`Ctrl+S`).

### Generated rooms (optional)
A room can also be made by a level graph that ends in a `connectors` node:
```json
{"id": "doors", "type": "connectors", "in": "cave", "floor": "floor", "width": [3, 3], "sides": ["left", "right"]},
{"id": "out", "type": "output", "in": "doors"}
```
Add a `room` header to the graph for its properties: `"room": {"tags": ["hall"], "weight": 2, "max": 3}`.
- **In the editor:** the graph preview's **Bake to Room...** writes `rooms/<graph>.tmx` (or several **Variants**,
  `_1`, `_2`...) and can add them to a room set.
- **At run time:** list the graph in a room set, and each level makes its own rooms (section 2).

---

## 2. Levels

### 2.1 A room set
A room set lists the rooms a stitcher picks from. Values here override the room map's own:
```json
{"version": 1, "rooms": [
  {"map": "map.start", "max": 1},
  {"map": "map.exit",  "max": 1},
  {"map": "map.vault", "max": 1, "tags": ["treasure"]},
  {"map": "map.hall",  "weight": 3},
  {"map": "map.cross", "weight": 2},
  {"graph": "levelgen/cave_room", "count": 2, "weight": 2}
]}
```
The last entry generates two rooms per level from a room graph (section 1); their IDs are
`gen:levelgen/cave_room/0` and `/1`.

- **Without the editor:** write `core/assets/rooms/dungeon.rooms.json` as above and add it to the manifest (step 0).
- **With the editor:** **File › New Room Set...**, then in the **Room Set** tab: **Add room** (rooms in `rooms/`
  first), set the overrides per row (an empty field uses the map's value, shown as a hint), reorder with the arrows.
  - **Preview:** pick the stitcher (graph, grid or chain), the count and a seed; **New seed** tries another. The
    level is drawn with each room's outline and the main path in orange.
  - **Check 20 seeds** lists rooms that no level picked and the reasons levels failed. Fix those before going on.

### 2.2 The stitchers
| Step | Builds | Main parameters |
| --- | --- | --- |
| `rooms_graph` | a main path of `count` rooms from the `start` room to the `exit` room, plus `branches` and `loops`, joined by corridors | `rooms`, `count`, `branches`, `corridor`, `loops`, `terrain` |
| `rooms_grid` | equal rooms in `slots`, a path from the top row to the bottom row (Spelunky style) | `rooms`, `slots` |
| `rooms_chain` | segments left to right, doorways at matching heights (side-on runs) | `rooms`, `count` |

### 2.3 A level graph
A level graph (`*.graph.json`) is a set of nodes: each node is a step with an `id`, its input `in`, and the step's
parameters. Nodes can branch and merge. This one stitches the room set, floods part of it with a cave branch, places
slimes and coins, and checks that the exit can be reached:

```json
{ "version": 1, "size": [64, 44], "tileSize": 16, "kinds": ["empty", "floor", "wall", "water"],
  "tiles": "map.tiles_dungeon", "attempts": 30,
  "params": [ {"name": "rooms", "type": "int", "default": 8, "min": 4, "max": 12} ],
  "nodes": [
    {"id": "base",    "type": "fill", "kind": "empty"},
    {"id": "dungeon", "type": "rooms_graph", "in": "base", "rooms": "rooms/dungeon",
     "count": {"$": "rooms"}, "branches": 2, "corridor": [2, 4], "loops": 0.15,
     "terrain": {"layer": "terrain", "table": "tiles/walls", "kind": "wall"}},
    {"id": "caves",   "type": "cave", "fill": 0.56, "smooth": 4, "minRegion": 0, "floor": "water", "wall": "empty"},
    {"id": "flood",   "type": "merge", "in": {"a": "dungeon", "b": "caves"}, "mode": "kinds", "kinds": ["water"],
     "where": ["floor"], "tiles": "keep"},
    {"id": "water",   "type": "tiles", "in": "flood", "layer": "floor", "tiles": {"water": [73, 74, 75, 76]}},
    {"id": "people",  "type": "place", "in": "water", "solid": ["wall", "water"], "rules": [
       {"prefab": "enemy/slime", "at": "marker:enemy_spot", "count": [2, 5], "minFromStart": 6},
       {"prefab": "pickup/coin", "on": "floor", "density": 2, "path": "off"}]},
    {"id": "check",   "type": "check", "in": "people", "minPath": 15, "objects": true},
    {"id": "out",     "type": "output", "in": "check"} ] }
```

What each part does:
- **Header.** `size` is in cells, `tileSize` in pixels. `kinds` are the cell kinds; the first is cell 0. `tiles` is
  the tile source map. `attempts` is how many seeds are tried before the generator gives up.
- **`params`** are values the game (or the editor's sliders) can change; `{"$": "rooms"}` uses one.
- **Order.** Inputs run before the nodes that use them. A node without `in` starts an empty branch. Nodes that do
  not lead to `output` are not run.
- **`merge`** puts branch `b` into `a`: `mode` `over`, `kinds`, `rect` or `region`; `where` limits it to cells of
  `a`'s kinds; `tiles: "keep"` keeps `a`'s tiles.
- **`place`** puts prefabs only where the player can get (`reach`); `at: "marker:enemy_spot"` uses the rooms'
  markers.
- **`check`** rejects the attempt if the exit, the listed marks or the objects cannot be reached; the next seed is
  tried.
- Other steps: shapes (`cave`, `bsp`, `walk`, `noise`, `wfc`), painting (`paint` with a Wang set, `autotile`,
  `tiles`, `decorate`), `marks` (start and exit), `regions`, `road`, `subgraph` (section 3.3). The full list is in
  [Procedural Levels](Procedural-Levels).

A **pipeline** (`*.gen.json`) is the same without branches: `"steps": [{"step": "fill", ...}, ...]`. Games read
either.

### 2.4 Building the level
**Without the editor:**
1. Write `core/assets/levelgen/dungeon.graph.json` and add it to the manifest (step 0).
2. Run the game: generation errors list every problem with the file and JSON path, for example
   `nodes[3] (merge): "b" names no node`.
3. Check many seeds headless (section 5) before you play.

**With the editor:**
1. **File › New Level Graph**, from a template (**Dungeon**, **Cave**, **Platformer rooms**, **Overworld**), or
   **File › Open Pipeline as Graph** for an existing pipeline. It opens a **Level Graph** tab.
2. **Add nodes** from the palette (Shape, Rooms, Paint, Place, Check, Flow), or right-click the canvas. Drag from an
   output pin to an input pin to link them. **B** bypasses a node, **F** frames the graph.
3. **Edit a node** in the Node panel: one field per parameter, with its default and range as a tooltip. The **$**
   button links a field to a graph parameter.
4. **Graph panel:** size, tile size, attempts, the tile source map, the kinds and the parameters.
5. **Preview** (below the canvas): the level the game will make, with the same checksum. Type a seed, **New seed**,
   **Again**. Click a node to see its own result. The right column lists each node's time.
6. **Problems** list what the game's parser reports; click one to select its node.
7. **Your own steps** appear after **Build** in the preview (section 4.6).
8. **Play this seed** starts the game's dev run with this graph, seed and values.

### 2.5 Keeping a good seed
- **Bake to Map...** writes the level you see as an ordinary map, `maps/<graph>_<seed>.tmx`, to finish by hand. Load
  it like any map.
- **Pin Level...** writes `levels/<name>.level.json`: the graph, the seed and your hand edits on top. The level still
  follows the graph when the graph changes. Load it with `PinnedLevel.load` (section 4.4).

---

## 3. Worlds

There are three kinds of world. Pick the one that fits your game:

| Kind | Use it for | Made with | Played with |
| --- | --- | --- | --- |
| **Map world** (3.1) | hand-made rooms side by side: a castle, a Metroidvania map | a Tiled `.world` file | `MapWorld` + `RoomRunner` |
| **Generated world of rooms** (3.2) | a new world of screens every run, with locks that open in order | `RoomsWorld.generate` | `RoomRunner` with generated maps |
| **Large level of regions** (3.3) | one big open map: an overworld whose towns, forests and lakes have their own graphs | a level graph with `regions` and `subgraph` | one level, as in section 4.1 |

### 3.1 A map world
A `.world` file places room maps in one coordinate space. Rooms whose edges touch are neighbours, and the touching
stretch of edge is an **exit** between them; the world needs no other exit data.

**Without the editor (Tiled):**
1. Make each room as an ordinary map in `maps/` (not a stitcher room: no `connectors` layer needed). Use sizes that
   are whole screens, for example 20 x 12 tiles for a 320 x 192 view.
2. Leave **gaps in the outer wall only where an exit is**: walking through a gap into a touching room scrolls there.
3. **World › New World...**, save `maps/castle.world`, then **World › Add Map** for each room and drag the rooms
   into place so their edges touch where the player may pass. The file:
   ```json
   {"type": "world", "onlyShowAdjacentMaps": false, "maps": [
     {"fileName": "hall.tmx",    "x": 0,   "y": 0,   "width": 320, "height": 192},
     {"fileName": "gallery.tmx", "x": 320, "y": 0,   "width": 640, "height": 192},
     {"fileName": "crypt.tmx",   "x": 0,   "y": 480, "width": 320, "height": 192}]}
   ```
4. **Doors** (rooms that do not touch): an object in each room with the string property `exit` = the target room's
   name (its file name, `crypt`), `to` = the name of the object in the target room where the player arrives, and
   optionally `transition` = `fade` (default), `scroll` or `cut`. Put doors on an object layer with the bool property
   `spawn = false`.
5. **Locks and keys (optional):** `requires` = `key:red` on a door or on an object within one tile of an edge;
   `grants` = `key:red` on a pickup. Names are `key:<name>` (counted, used up), `ability:<name>` (kept) or
   `flag:<name>`.
6. **Manifest:** give each room map its own group named by its ID, so the runner loads neighbours in the
   background, and add the world by hand:
   ```json
   {"id": "world.castle", "path": "maps/castle.world", "type": "json", "group": "global"},
   {"id": "room.hall",    "path": "maps/hall.tmx",     "type": "map",  "group": "room.hall"},
   {"id": "room.gallery", "path": "maps/gallery.tmx",  "type": "map",  "group": "room.gallery"}
   ```

**With the editor (World tab):**
1. **File › Open World** (or **Open in World tab** in the Assets panel) opens the world, with every room drawn in
   place. The grid is one screen of the game; change it in the toolbar.
2. **Arrange:** drag rooms (they snap to screens; Alt snaps to tiles), Ctrl-click to move several. Rooms that
   overlap turn red and the world cannot be saved until they no longer overlap.
3. **New Room:** right-drag over empty cells, pick a name, a template, a tileset and the door width. The editor
   writes `maps/<name>.tmx`, adds it to the world and the manifest, and opens it in a Map tab. Double-click a room to
   edit it.
4. **See the connections:** open exits are green lines, doors are arrows, locks are drawn in the key's colour,
   pickups as `+key:red`.
5. **The progression check** runs after each edit: the side panel says whether the world can be finished from the
   **Start** room and lists the problems ("needs key:red, never granted"). Unreachable rooms are tinted red. Pick
   your hero's jump profiles in **Abilities** (section 4.6).
6. **Minimap preview:** the game's own minimap of this world, step by step as the check enters the rooms.
7. **Save** (`Ctrl+S`) writes the file as Tiled does. **Open in Tiled** opens it there.

### 3.2 A generated world of rooms
`RoomsWorld.generate` lays rooms on a grid of screens: a main path from the start to the goal, side rooms and loops,
and locks on the main path whose items are always placed before them. Every world is checked finishable before it is
returned.
```java
RoomsWorld.Params p = new RoomsWorld.Params();
p.width = 8;                 // the grid, in screens
p.height = 6;
p.length = 10;               // rooms on the main path
p.branches = 4;
p.loops = 1;
p.locks = List.of("ability:double_jump", "key:red", "ability:dash");   // in the order they open
p.pickups.putAll(Map.of("ability:double_jump", "boots", "key:red", "key", "ability:dash", "orb"));   // prefabs
p.goalType = "goal";

AbilityProfiles profiles = JumpReachability.profiles(new PlatformerBody(), 1f, "wall");   // how far the hero reaches
GeneratedWorld gen = RoomsWorld.generate(p, seed, profiles);
```
The doorway before `double_jump` is raised and the one before `dash` has a pit, so the check (and the player) needs
the ability. Play it as a map world (section 4.3).

### 3.3 A large level of regions
One graph shapes the land, marks out **regions**, and fills each region with its own graph. From `demo-overworld`:
```json
{"id": "townZones", "type": "regions", "in": "wet", "tag": "town", "size": [28, 24], "count": 2,
 "on": ["grass", "sand"], "coverage": 0.85, "gap": 16, "margin": 8},
{"id": "ground", "type": "tiles", "layer": "ground", "tiles": {"water": [243], "grass": [7, 8, 9]}},
{"id": "towns", "type": "subgraph", "graph": "levelgen/town", "region": "town",
 "params": {"houses": {"$": "houses"}}},
{"id": "start", "type": "marks", "on": "grass", "start": "center"},
{"id": "roads", "type": "road", "from": "start", "to": ["town#0.square", "town#1.square"], "kind": "road",
 "costs": {"grass": 2, "forest": 5, "water": 12, "house": 40}},
{"id": "playable", "type": "check", "reach": "hike", "marks": ["town#0.square", "town#1.square"]}
```
- `regions` puts `count` rectangles of `size` where at least `coverage` of the cells are of the `on` kinds.
- `subgraph` runs `levelgen/town` in each region, resized to it. Its `size` is the smallest region it accepts; its
  marks come back as `town#0.square`, `town#1.square`. The parent must have every kind the town uses. Subgraphs may
  nest 4 deep; cycles are refused when the graph loads.
- `road` digs the cheapest way to each mark; a cost of 0 is never crossed.
- Up to 256 x 256: 13 ms on desktop, 40 ms on the API 24 emulator, a save with a snapshot about 200 KB.

---

## 4. In your game code

### 4.1 Generate a level and play it in a scene
One scene generates the level a few milliseconds a frame behind a loading line, then builds the map, collision,
objects and the hero, exactly as for a hand-made map:

```java
import com.badlogic.gdx.math.Rectangle;
import com.badlogic.gdx.math.Vector2;
import com.badlogic.gdx.scenes.scene2d.ui.Label;
import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Scene;
import dev.ember2d.camera.CameraFollow;
import dev.ember2d.camera.CameraFollowSystem;
import dev.ember2d.collision.Collision;
import dev.ember2d.collision.CollisionSystem;
import dev.ember2d.data.MapSpawner;
import dev.ember2d.ecs.World;
import dev.ember2d.kit.procgen.GenParams;
import dev.ember2d.kit.procgen.GeneratedLevel;
import dev.ember2d.kit.procgen.GenerationJob;
import dev.ember2d.kit.procgen.LevelGenerationException;
import dev.ember2d.kit.procgen.LevelGenerator;
import dev.ember2d.kit.procgen.ProcgenKit;
import dev.ember2d.kit.procgen.StepRegistry;
import dev.ember2d.kit.topdown.TopDownSystem;
import dev.ember2d.render.RenderLayer;
import dev.ember2d.render.SortMode;
import dev.ember2d.render.SpriteRenderSystem;
import dev.ember2d.tilemap.TileMap;
import dev.ember2d.tilemap.TileMapRenderer;

public final class DungeonScene extends Scene {
    private final long seed;
    private GenerationJob job;
    private GeneratedLevel level;
    private Label status;

    public DungeonScene(long seed) { this.seed = seed; }

    @Override
    protected void enter(EngineContext context) {
        context.renderer().setLayers(new RenderLayer("floor", SortMode.NONE), new RenderLayer("world", SortMode.Y_SORT));
        status = new Label("Generating...", ui().skin());
        ui().root().top().left().add(status);

        StepRegistry steps = new StepRegistry();
        ProcgenKit.register(steps);                       // built-in steps and the "walk" reachability
        LevelGenerator generator = new LevelGenerator(context.assets(), steps);

        GenParams params = new GenParams();
        params.values.put("rooms", "10");                 // a declared graph parameter (else its default)
        job = generator.generateAsync("levelgen/dungeon", seed, params);
    }

    @Override
    protected void update(float delta) {
        if (job == null) return;
        try {
            if (!job.work(6f)) {                          // 6 ms of steps this frame, then back to the frame
                status.setText("Generating " + Math.round(job.progress() * 100f) + "%");
                return;
            }
            level = job.result();
            job = null;
            build();
        } catch (LevelGenerationException e) {            // no seed passed the checks in "attempts" tries
            job = null;
            status.setText("No level: " + e.reason());
        }
    }

    private void build() {
        EngineContext context = context();
        World world = world();
        level.finish(context.renderer().pixelsPerUnit());    // builds the TiledMap (on the render thread)
        TileMap map = level.map();                           // from here on: a map like any other
        for (var layer : map.tiled().getLayers()) {          // generated layers have no renderLayer: draw them under the sprites
            if (layer.getProperties().get(TileMapRenderer.RENDER_LAYER) == null) {
                layer.getProperties().put(TileMapRenderer.RENDER_LAYER, "floor");
            }
        }

        SpriteRenderSystem sprites = new SpriteRenderSystem(world, context.renderer(), context.assets(), context.time());
        new TileMapRenderer(map, context.renderer(), context.time()).attachTo(sprites);

        Collision collision = new Collision(world, context.events());
        collision.addTileGrid(map.collision(), 0);           // tiles with solid = true in the tileset
        new MapSpawner(context.prefabs()).spawn(world, map); // the placed slimes and coins

        Vector2 start = level.start(new Vector2());          // the "start" mark, in world units
        int hero = context.prefabs().spawn(world, "hero", start.x, start.y);

        world.addSystem(new TopDownSystem(world, collision, context.input(), context.events()));
        world.addSystem(new CollisionSystem(world, collision));
        world.addSystem(new CameraFollowSystem(world, context.renderer().camera(), context.time()));
        world.addSystem(sprites);

        int cam = world.create();
        CameraFollow follow = world.add(cam, new CameraFollow());
        follow.target = world.ref(hero);
        follow.bounds = map.bounds(new Rectangle());
        status.setText("Seed " + seed + ", " + level.attempts() + " attempt(s)");
    }

    @Override
    protected void exit() {
        if (job != null) job.cancel();
        if (level != null) level.dispose();
    }
}
```
- **Next level / New seed:** `context().scenes().replace(new DungeonScene(seed + 1), Transition.fade(0.4f));`
- **Depth and difficulty:** `params.depth = 3; params.difficulty = 0.6f;` rooms above the difficulty are left out,
  `perDepth` rules place more.
- **All at once** (a test, a tool): `GeneratedLevel level = generator.generate("levelgen/dungeon", seed, params);`
- **Side-on games:** use `PlatformerSystem` and register the jump reachability so placement and checks know how far
  the hero jumps: `steps.reach("jump", new JumpReachability(3, 5, new String[] {"wall"}, new String[0]));` and
  `"reach": "jump"` in `place` and `check`.

### 4.2 Read what the generator made
```java
GridPoint2 exitCell = level.grid().mark("exit");                  // marks: start, exit, town#0.square...
Vector2 exit = level.exit(new Vector2());                         // the exit mark in world units
int kind = level.grid().get(x, y);                                // a cell's kind
boolean water = "water".equals(level.kinds().name(kind));
for (PlacedObjects.PlacedObject m : level.markers()) {            // room markers: type, x, y, properties
    if (m.type.equals("poi")) addMapIcon(m.x, m.y);
}
RoomGraph rooms = level.shared("rooms");                          // rooms_graph: rooms, links, depth, main path
long checksum = level.checksum();                                 // the same on every device for the same seed
```

### 4.3 Play a world room by room
One scene plays every room of a map world through a `RoomRunner` (kit-common). Each room keeps its own
coordinates; the runner builds the room's map, swaps the collision grid, spawns its objects, sets the camera bounds,
scrolls at open edges and fades at doors:

```java
import com.badlogic.gdx.graphics.Color;
import com.badlogic.gdx.scenes.scene2d.ui.Image;
import com.badlogic.gdx.utils.IdentityMap;
import dev.ember2d.kit.common.world.RoomListener;
import dev.ember2d.kit.common.world.RoomRunner;
import dev.ember2d.kit.common.world.WorldProgress;
import dev.ember2d.kit.platformer.PlatformerSystem;
import dev.ember2d.tilemap.MapWorld;
import dev.ember2d.tilemap.WorldRoom;
// plus the imports of 4.1

public final class CastleScene extends Scene {
    private RoomRunner rooms;
    private Image cover;
    private final IdentityMap<TileMap, TileMapRenderer> renderers = new IdentityMap<>();

    @Override
    protected void enter(EngineContext context) {
        World world = world();
        var r = context.renderer();
        r.setLayers(new RenderLayer("world", SortMode.Z));

        Collision collision = new Collision(world, context.events());
        world.addSystem(new PlatformerSystem(world, collision, context.input(), context.events()));
        world.addSystem(new CollisionSystem(world, collision));
        world.addSystem(new CameraFollowSystem(world, r.camera(), context.time()));
        SpriteRenderSystem sprites = new SpriteRenderSystem(world, r, context.assets(), context.time());
        world.addSystem(sprites);

        int hero = context.prefabs().spawn(world, "hero", 2f, 1f);   // made once; the runner moves it
        int cam = world.create();
        CameraFollow follow = world.add(cam, new CameraFollow());
        follow.target = world.ref(hero);

        MapWorld map = MapWorld.load(context.assets(), "world.castle", r.pixelsPerUnit());
        rooms = new RoomRunner(context, world, collision, map, hero, new RoomListener() {
            @Override public void roomEntered(WorldRoom room, TileMap tiles) {
                renderers.put(tiles, new TileMapRenderer(tiles, r, context.time()).attachTo(sprites));
            }
            @Override public void roomLeft(WorldRoom room, TileMap tiles) {
                TileMapRenderer old = renderers.remove(tiles);
                if (old != null) sprites.removeLayerContent(old);
            }
        }).camera(r.camera(), follow);

        cover = new Image(ui().skin().newDrawable("white", Color.BLACK));   // the fade at doors
        cover.setFillParent(true);
        cover.getColor().a = 0f;
        ui().stage().addActor(cover);

        rooms.enter("hall", 2f, 1f);                       // room name = its file name; position in room units
    }

    @Override
    protected void update(float delta) {
        if (!rooms.busy() && context().input().justPressed("door") && rooms.doorAtPlayer() != null) {
            rooms.useDoor();
        }
        rooms.update(context().time().unscaledDelta());   // also while a scroll pauses game time
        cover.getColor().a = rooms.cover();
    }

    @Override
    protected void exit() { rooms.dispose(); }
}
```
- Entities spawned from a room are destroyed when you leave it (enemies reset). Tag an entity `persistent` to keep
  it.
- `rooms.room()` is the current room; `map.toWorld(rooms.room(), x, y, out)` turns a room position into world
  units (for a minimap).
- **Locks at run time:** `WorldFlags flags = new WorldFlags(context.events()); Gates gates = new Gates(flags);`
  then `.gates(gates)` on the runner. Override `exitBlocked(ExitBlocked b)` in the listener to show
  "Locked: " + `b.missing()`, and `granted(Granted g)` to give the hero what `g.grants()` names
  (`body.airJumps = gates.open("ability:double_jump") ? 1 : 0;`).
- **A generated world** (3.2) plays the same way; give the runner the generated maps:
  ```java
  MapWorld map = gen.world(r.pixelsPerUnit());                          // rooms r00, r01...
  TiledMap tiles = context.assets().get("map.gen_tiles", TiledMap.class); // any map with the tileset
  rooms = new RoomRunner(context, world, collision, map, hero, listener)
          .maps(room -> TileMap.of(gen.tiledMap(room.name(), tiles, WALL_GID, PLATFORM_GID),
                  "gen." + room.name(), r.pixelsPerUnit()))
          .manageGroups(false)                                          // generated rooms have no asset groups
          .gates(gates);
  ```
- **Check a hand-made world in code** (a test, or at start in dev runs):
  ```java
  AbilityProfiles profiles = JumpReachability.profiles(heroBody, 1f, "wall");
  ProgressionCheck.Result res = ProgressionCheck.run(map,
          RoomGrids.fromMaps(room -> TileMap.load(assets, room.mapId(), ppu)), profiles, "hall", 2f, 3f, "vault");
  if (!res.finishable()) res.problems().forEach(LOG::warn);
  ```
- **A minimap** of the world: `MinimapData.ofWorld(map, 20f, 12f, room -> TileMap.load(...))` with
  `MinimapWidget` and `FullMapView` (kit-common, see [Procedural Levels](Procedural-Levels), minimaps).

### 4.4 Save and continue
**A generated level:** a save stores the recipe (graph, seed, the attempt that worked, parameters, checksum) and the
changes made in play, not the level:
```java
LevelState state = LevelState.of(level, params);
state.keepSnapshot(level);                                  // optional: survives an update that changes the graph
IntArray spawned = new MapSpawner(context.prefabs()).spawn(world, level.map());
LevelEntities ids = LevelEntities.of(level, spawned);       // generated object ID <-> entity

state.changes().removeObject(ids.genId(coin));              // a coin taken
state.changes().setProperty(ids.genId(chest), "Chest.open", true);
state.changes().setTile("walls", x, y, 0);                  // a wall dug

SaveData save = new SaveData().put("level", state, LevelState.CODEC);
context.saves().save(1, new SlotMeta("dungeon", playTime, "Depth 3"), save);
```
Continue:
```java
LoadResult loaded = context.saves().load(1);
LevelRestore r = generator.restore(loaded.data().get("level", LevelState.CODEC, null));
GeneratedLevel level = r.level();          // changes applied; finish, draw and spawn it as in 4.1
switch (r.outcome()) {                     // EXACT, SNAPSHOT (graph changed, snapshot used), DATA_CHANGED
    case DATA_CHANGED -> showMessage(r.message());   // a new level from the same seed, changes not applied
    default -> { }
}
```
**A map world:** `rooms.progress()` is a `WorldProgress` (rooms visited, current room and position):
```java
save.put("world", rooms.progress(), WorldProgress.CODEC);
flags.save(save);                                          // keys, abilities, opened locks
// continue
WorldProgress p = loaded.data().get("world", WorldProgress.CODEC, null);
rooms.restore(p);
rooms.enter(p.room(), p.x(), p.y());
```
**A generated world:** `LevelWorld` keeps the world seed, a `LevelState` per generated room and your own progress:
```java
LevelWorld run = new LevelWorld("rooms_world", gen.seed());
run.progress().put("world", rooms.progress(), WorldProgress.CODEC);
save.put("run", run, LevelWorld.CODEC);
// continue: generate the world again from run.seed(), load the flags, rooms.restore(...)
```
**A pinned level** (edited in the editor, shipped with the game):
```java
GeneratedLevel level = PinnedLevel.load(generator, context.assets(), "levels/keep");
```

### 4.5 Several scenes
- **Title → level → next level:** each level is a new scene; the old one disposes its level.
  ```java
  context().scenes().replace(new DungeonScene(seed, depth + 1), Transition.fade(0.4f));
  ```
- **A world with levels inside** (an overworld with dungeons): keep the world scene underneath and push the dungeon
  on top, then pop back to where the player was.
  ```java
  context().scenes().push(new DungeonScene(run.seed("dungeon:" + entrance), 1));   // own seed per entrance
  // in the dungeon, at its exit:
  context().scenes().pop();
  ```
  `run.seed(key)` depends only on the world seed and the key, so adding dungeons does not change the others.
- **Asset groups:** a scene's `assetGroup()` is loaded before `enter` and unloaded after `exit`. Put a level's room
  maps, room set and graph in that group, or in `global`.

### 4.6 Your own steps, and the editor
A step of your own is a lambda or a class on the `GenContext`:
```java
public final class GameSteps implements StepSetup {
    @Override
    public void register(StepRegistry steps) {
        steps.reach("jump", new JumpReachability(3, 5, new String[] {"wall"}, new String[0]));
        steps.profiles("hero", JumpReachability.profiles(new PlatformerBody(), 1f, "wall"));   // World tab check
        steps.step("lava_lakes", () -> c -> {
            IntGrid g = c.grid();
            int lava = c.kinds().id("lava");
            for (int i = 0; i < 3; i++) {
                g.fill(c.rng().nextInt(g.width() - 6), c.rng().nextInt(g.height() - 4), 6, 4, lava);
            }
        }, new StepInfo(StepInfo.SHAPE, "a few lakes of lava", List.of()));
    }
}
```
- Use only `c.rng()` for random numbers: the same seed then gives the same level on every device.
- List the class in `core/src/main/resources/META-INF/services/dev.ember2d.kit.procgen.StepSetup` so the editor's
  preview, the World tab and **Play this seed** use it after **Build**.
- In the game, register through the same class: `ProcgenKit.register(steps); new GameSteps().register(steps);`
- **Play this seed:** `generateAsync` takes the editor's graph, seed and values by itself the first time. If your
  game picks its first level itself, read `DevLevel.requested()`.

---

## 5. Test it
- **Many seeds, headless:** generate a few hundred seeds in a test and assert what matters (the exit is reachable,
  nothing stands in a wall, the save is small):
  ```java
  @Test
  void everySeedIsPlayable() {
      LevelGenerator generator = new LevelGenerator(HeadlessAssets.create(), steps);
      for (long seed = 0; seed < 200; seed++) {
          GeneratedLevel level = generator.generate("levelgen/dungeon", seed, null);   // throws if no attempt passes
          assertThat(level.grid().mark("exit")).isNotNull();
      }
  }
  ```
- **Stored checksums:** keep `checksums.txt` with the checksum of a few fixed seeds and compare them in a test, so a
  level never changes by accident (`demo-overworld`'s `ChecksumTest`).
- **Worlds:** run `ProgressionCheck` in a test over the world (`demo-world-view`), or sweep `RoomsWorld.generate`
  over 1,000 seeds (`demo-metroidvania-gen`'s `GenSweepTest`).
- **In the editor:** **Check 20 seeds** in the Room Set tab, the preview's per-node times, the World tab's check.
- **Look at a level:** `level.toTmx()` gives it as a Tiled map.

## 6. Common mistakes
| Symptom | Cause | Fix |
| --- | --- | --- |
| `No asset "rooms/dungeon"` while generating | the room set or room maps are not loaded | put them in `global` or the scene's `assetGroup()` |
| A room is never picked | no connector matches its neighbours, or `max` reached | Room Set **Check 20 seeds**; add connectors on more sides |
| "a room tileset differs" error | the room uses another tileset or first GID than the tile source map | use the same `.tsx` files in the same order everywhere |
| The hero walks through walls | the wall tiles have no `solid = true` | set it in the tileset (palette or Tiled) |
| Seams between rooms | walls painted per room | draw walls on a `terrain` layer and give the stitcher `terrain` |
| `LevelGenerationException` after 30 attempts | a `check` or `place` rule can never pass | read `e.reason()`; the editor preview names the node |
| The world tab says "needs key:red, never granted" | no reachable pickup grants it | add a `grants` pickup before the lock |
| A `.world` file is missing from the manifest | `assetManifest` does not add `.world` files | add it by hand as `json` |
| A long first frame on phones | one big node (noise at 256 x 256) runs in one frame | keep a loading screen up while generating |

**See also:** [Procedural Levels](Procedural-Levels) (every step and parameter), [Tilemaps](Workflow-Tilemaps),
[Autotiles](Workflow-Autotiles), [Scenes](Workflow-Scenes), [Saves, Settings and World Flags](Saves-Settings-and-World-Flags).
