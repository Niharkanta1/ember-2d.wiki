# Workflow: Tilemaps

Levels are [Tiled](https://www.mapeditor.org) maps (TMX or TMJ, orthogonal, not infinite) with tilesets (`.tsx`)
in the game's assets. One tile is one world unit; the map's bottom-left corner is (0, 0). Reference:
[Tilemaps and Tiled](Tilemaps-and-Tiled).

## Without the editor (Tiled)
1. **Make a tileset:** in Tiled, **New Tileset**, based on an image in `core/assets/gfx/` (or `maps/`), with the
   tile size, margin and spacing of the sheet. Save the `.tsx` in the game's assets.
2. **Collision flags:** select tiles in the tileset and add the bool property `solid` (walls, ground) or `oneWay`
   (platforms you can jump through). A tile layer named `collision` makes every non-empty cell solid.
3. **Make the map:** **New Map**, orthogonal, fixed size, the same tile size; save it as `core/assets/maps/level1.tmx`.
4. **Layers:** paint tile layers (`sky`, `ground`, `front`, `collision`). Per layer, set Tiled's **Parallax** factor,
   offset and opacity, and the custom string property `renderLayer` (`background`, `world`, `foreground`) to choose
   where it is drawn among the sprites.
5. **Objects:** on an object layer, give an object a **Class** that is a prefab ID (`enemy/slime`) and custom
   properties such as `Health.max` to override values. Run `./gradlew :demos:<game>:core:tiledTypes` so Tiled lists
   your prefabs and their fields.
6. **Register it:** `./gradlew assetManifest -Pgame=<game>`. The map becomes `map.level1` in group `level1`.
7. **Load it** in the scene (see [Scenes](Workflow-Scenes)):
   ```java
   TileMap map = TileMap.load(context.assets(), "map.level1", context.renderer().pixelsPerUnit());
   new TileMapRenderer(map, context.renderer(), context.time()).attachTo(sprites);
   new Collision(world, context.events()).addTileGrid(map.collision(), 0);
   new MapSpawner(context.prefabs()).spawn(world, map);
   camera.bounds = map.bounds(new Rectangle());
   ```
   With a scene file (ember2d-editor), `"settings": {"map": "map.level1"}` does all of this.

Saving the map or tileset in Tiled during a dev run reloads it and restarts the scene.

## With the editor (ember2d-editor)
1. **New tileset:** **File › New Tileset from Image...**: pick or copy in a PNG, set tile size, margin and spacing;
   the grid and tile count are drawn over the image. It writes `<name>.tsx` beside the image.
2. **New map:** **File › New Map...**: a name, the size and tile size, one of the game's tilesets and a layer preset
   (*Empty*, *Side view* with `sky`, `far`, `ground`, `front`, `collision`, or *Top down*). It writes
   `assets/maps/<name>.tmx`, runs `assetManifest` and opens a **Map** tab. Existing maps: **File › Open Map**, or
   **Edit map** in Scene Settings.
3. **Paint:** **Brush** (`B`), **Eraser** (`E`), **Rectangle** (`R`), **Bucket** (`G`), **Picker** (`I`), **Select**
   (`M`), copy and paste; `X`, `Y`, `Z` flip and rotate the brush. Painting goes to the layer selected in the
   **Layers** panel.
4. **Collision:** in the tileset palette, select a tile and tick **solid** or **oneWay**. The **Collision** overlay
   tints solid cells red and one-way cells yellow.
5. **Layers:** **+ Tiles**, **+ Group**, **Duplicate**, **Remove**, drag to reorder; per layer set **Name**,
   **Render layer**, **Parallax** (presets 1, 0.5, 0.25, 0), offset, opacity and tint. **Draw Order** shows the
   order the game draws in.
6. **Map properties:** resize with an anchor, and edit custom properties.
7. **Save** (`Ctrl+S`): the map and every changed tileset are written safely; a running game reloads the map.
8. **Use it in a scene:** Scene Settings › **Map**, camera **Bounds** `map`.

Objects, Wang sets and infinite maps stay in Tiled: **Open in Tiled** starts it on the same file. Maps with features
the editor cannot keep (for example infinite or isometric maps) open read-only, with the reason.

## In your game code
A map made in Tiled or in the editor is the same `.tmx` file; the game code is the same either way.

### A complete level scene
```java
import com.badlogic.gdx.math.Rectangle;
import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Scene;
import dev.ember2d.camera.CameraFollow;
import dev.ember2d.camera.CameraFollowSystem;
import dev.ember2d.collision.Collision;
import dev.ember2d.collision.CollisionSystem;
import dev.ember2d.data.MapSpawner;
import dev.ember2d.ecs.World;
import dev.ember2d.render.RenderLayer;
import dev.ember2d.render.SortMode;
import dev.ember2d.render.SpriteRenderSystem;
import dev.ember2d.tilemap.TileMap;
import dev.ember2d.tilemap.TileMapRenderer;

public final class LevelScene extends Scene {
    private final String mapId;          // "map.level1"
    private TileMap map;
    private int player;

    public LevelScene(String mapId) { this.mapId = mapId; }

    @Override
    protected String assetGroup() {
        return mapId.substring("map.".length());   // assetManifest puts maps/level1.tmx in group "level1"
    }

    @Override
    protected void enter(EngineContext context) {
        World world = world();
        context.renderer().setLayers(new RenderLayer("background", SortMode.NONE),
                new RenderLayer("world", SortMode.Y_SORT), new RenderLayer("foreground", SortMode.NONE));

        // 1. the map and its drawing
        map = TileMap.load(context.assets(), mapId, context.renderer().pixelsPerUnit());
        SpriteRenderSystem sprites = new SpriteRenderSystem(world, context.renderer(), context.assets(),
                context.time());
        new TileMapRenderer(map, context.renderer(), context.time()).attachTo(sprites);

        // 2. collision: solid / oneWay tiles and the "collision" layer
        Collision collision = new Collision(world, context.events());
        collision.addTileGrid(map.collision(), 0);

        // 3. the objects placed in the map (Class = prefab ID)
        new MapSpawner(context.prefabs()).spawn(world, map);
        player = world.findByName("player");      // the object's Name in Tiled

        // 4. systems (movement first, drawing last)
        world.addSystem(new CollisionSystem(world, collision));
        world.addSystem(new CameraFollowSystem(world, context.renderer().camera(), context.time()));
        world.addSystem(sprites);

        // 5. camera: follow the player, stay inside the map
        int cam = world.create();
        CameraFollow follow = world.add(cam, new CameraFollow());
        follow.target = world.ref(player);
        follow.bounds = map.bounds(new Rectangle());
    }
}
```
- Movement comes from a kit or your own system: kit-platformer (`PlatformerSystem`, side view) or kit-topdown
  (`TopDownSystem`); see `demos/demo-platformer` and `demos/demo-topdown`.
- No player object in the map? Spawn one: `player = context.prefabs().spawn(world, "player", 2f, 3f);`
- Layers are drawn where their `renderLayer` property says; scenes must declare those layers with `setLayers`.

### Another level
Each level is a new scene with the next map; the old map and its group are unloaded:
```java
context().scenes().replace(new LevelScene("map.level2"), Transition.fade(0.4f));
```
Put the next map's ID in a map property (Tiled: **Map › Map Properties**, string `next` = `map.level2`) and read it:
```java
String next = map.properties().get("next", String.class);
```

### Read the map at run time
```java
int tx = map.tileX(worldX), ty = map.tileY(worldY);              // world position -> cell
TiledMapTile t = map.tile("ground", tx, ty);                      // null for an empty cell
boolean spikes = t != null && t.getProperties().get("spikes", false, Boolean.class);
Vector2 centre = map.tileCenter(tx, ty, new Vector2());           // cell -> world position
boolean wall = map.collision().solid(tx, ty);
float width = map.worldWidth();                                   // in world units (tiles)
```

### Change tiles at run time (break a block, open a gate)
```java
TiledMapTileLayer ground = (TiledMapTileLayer) map.tiled().getLayers().get("ground");
ground.setCell(tx, ty, null);                       // the tile disappears (drawn from the layer every frame)
map.collision().setSolid(tx, ty, false);            // and stops blocking
```

### Object data other than prefabs
Objects without a Class (spawn points, camera zones, text) are plain Tiled objects; read them from `map.tiled()`:
```java
for (MapObject o : map.tiled().getLayers().get("markers").getObjects()) {
    float x = o.getProperties().get("x", Float.class) / 16f;   // pixels -> tiles (16 px tiles)
    ...
}
```

### Maps made by code: generated levels (kit-procgen)
A generated level gives a `TileMap` too, so everything above applies:
```java
// core/build.gradle: api project(':kits:kit-procgen')
StepRegistry steps = new StepRegistry();
ProcgenKit.register(steps);
LevelGenerator generator = new LevelGenerator(context.assets(), steps);
GeneratedLevel level = generator.generate("levelgen/dungeon", seed, null);   // or generateAsync(...).work(ms)
level.finish(context.renderer().pixelsPerUnit());
TileMap map = level.map();
new TileMapRenderer(map, context.renderer(), context.time()).attachTo(sprites);
new MapSpawner(context.prefabs()).spawn(world, map);
Vector2 start = level.start(new Vector2());
```
See [Procedural Levels](Procedural-Levels), `demos/demo-procgen` (async generation with a progress bar) and
`demos/demo-level-saves` (saving and restoring a generated level with `LevelState`).

### Several rooms: a Tiled world (ember2d-editor only)
Make the rooms as separate maps, arrange them in Tiled's **World** view and save `maps/castle.world`. Register it as a
`json` asset (`{"id": "world.castle", "path": "maps/castle.world", "type": "json", "group": "global"}`). Rooms whose
edges touch are joined automatically; a door is an object with the string property `exit` = the target room's name
(and optionally `to` = the name of the arrival object, default `arrive`).
```java
// core/build.gradle: api project(':kits:kit-common')
MapWorld castle = MapWorld.load(context.assets(), "world.castle", context.renderer().pixelsPerUnit());
RoomRunner rooms = new RoomRunner(context, world, collision, castle, player, listener)   // listener draws each room
        .camera(context.renderer().camera(), follow);
rooms.enter("hall", 3f, 2f);              // room name = map file name, local position
// every frame:  rooms.update(context().time().unscaledDelta());
// saving:       saveData.put("world", rooms.progress(), WorldProgress.CODEC);  later rooms.restore(saved)
```
The full scene is in [Scenes](Workflow-Scenes#many-rooms-in-one-scene-tiled-worlds-ember2d-editor-only) and
`demos/demo-map-world`.

## Practical example: a side-view level with parallax
**No editor:** in Tiled make `level1.tmx` (64 × 12 tiles of 16 px) with `sky` (parallax 0.25, `renderLayer`
`background`), `ground` (`renderLayer` `world`) and `collision`; tick `solid` on the ground tiles in the tileset;
place an object with Class `player`; run `assetManifest`; load it as above.

**Editor:** **New Map...** › `level1`, 64 × 12, 16 px, preset *Side view*; paint `ground` with the Brush and the
Bucket; tick **solid** on the ground tiles; set `sky` to parallax 0.25; `Ctrl+S`; choose `map.level1` in Scene
Settings with **Bounds** `map`; add the player entity in the Scene View; `F5`.

## Common mistakes
| Symptom | Fix |
| --- | --- |
| An object does not appear | give it a Class that is a prefab ID |
| "Tiled 1.10 or later" | resave the map with Tiled 1.10+ |
| The player falls through the floor | tick `solid` on the tiles, or paint them on the `collision` layer |
| Thin lines between tiles | see [Tilesets and autotile](https://github.com/Niharkanta1/ember2d-editor/blob/main/documents/guide/08-tilesets-and-autotile.md) §2.3 (bleeding) |
