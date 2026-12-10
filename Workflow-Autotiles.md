# Workflow: Autotiles

Autotiling picks each cell's tile from which neighbours are the same terrain, so you paint a rough shape and get
proper edges and corners. Ember2D (kit-procgen's `TerrainPainter`) supports two kinds of rules:

| Rules | File | Made in |
| --- | --- | --- |
| **Bitmask tables**: `wang16` (4 edges, 16 tiles) or `blob47` (edges and corners, 47 tiles) | `tiles/<id>.autotile.json` | by hand, or the editor's Autotile tab |
| **Tiled Wang sets**: Corner, Edge or Mixed, several terrains | inside the `.tsx` | Tiled's Terrain Sets panel |

The full guide, with a 47-tile worked example, is
[Tilesets and autotile](https://github.com/Niharkanta1/ember2d-editor/blob/main/documents/guide/08-tilesets-and-autotile.md).

## Without the editor
### A bitmask table
1. **Write the table**, `core/assets/tiles/dirt.autotile.json`. Each key is a mask: the sum of the bits of the
   same-terrain neighbours (`wang16`: N 1, E 2, S 4, W 8). Values are tile ids local to the tileset (0 is its first
   tile):
   ```json
   { "version": 1, "layout": "wang16", "terrain": "dirt", "fill": 15,
     "tiles": { "0": [0], "1": [1], "2": [2], "3": [3], "5": [5], "10": [10],
                "15": { "tiles": [15, 16], "weights": [3, 1] } } }
   ```
   `fill` is used for masks without tiles; variants are picked at random by weight.
2. **Register it:** `./gradlew assetManifest -Pgame=<game>`.
3. **Paint at load time** from a rough terrain layer: give one plain tile the property `terrain = dirt`, paint the
   level's shape with it on a layer named `terrain`, then:
   ```java
   String table = "tile.dirt.autotile";   // the manifest ID assetManifest gives tiles/dirt.autotile.json
   TerrainPainter painter = TerrainPainter.fromBitmaskTable(context.assets().get(table, JsonValue.class),
           context.assets().path(table));
   painter.autotile(map.tiled(), "terrain", "ground", firstgid, new RandomXS(seed));
   ```
   `firstgid` is the tileset's first global id in the map. A table with problems throws one exception listing them
   all (for example *tiles: 3 mask(s) missing and no "fill": [5, 7, 13]*).
4. **Or in a procgen pipeline:** `{"step": "autotile", "table": "tiles/dirt", "kinds": ["dirt"], "layer": "ground"}`
   ([Procedural Levels](Procedural-Levels)).

### A Tiled Wang set
1. In Tiled, open the tileset, **Terrain Sets › Add** (Corner, Edge or Mixed), add the terrains and mark each tile's
   corners or edges.
2. Paint with Tiled's terrain brush, or paint a terrain layer and use
   `TerrainPainter.fromWangSet(tsx, "Ground", file).autotile(...)` (or the procgen `paint` step).

## With the editor (ember2d-editor)
1. **File › New Autotile Table...**: an id (the file is `tiles/<id>.autotile.json`), the layout (`wang16` or
   `blob47`), the terrain name and the tileset. It writes an empty table and runs `assetManifest`.
2. **Assign tiles** in the Autotile tab: click a mask (a 3 × 3 picture: orange centre, light neighbours), then click
   a tile. `Shift`+click adds a variant; set weights under the masks. **Pick fill** sets the fill tile.
3. **Checks:** red masks have no tiles and no fill (the game refuses the table), amber ones use the fill or have a
   warning, green are assigned. *Missing N* counts the gaps; *The game will refuse this table* quotes the game's own
   parser.
4. **Test pad:** drag on the 16 × 10 grid (right-drag removes): it is painted by the game's `TerrainPainter` from your
   unsaved table.
5. **Save** (`Ctrl+S`).
6. **Paint a map with it:** in a Map tab press **Terrain** (`T`), pick the table in the Terrain section, drag to draw
   the terrain and `Shift`+drag to remove it. Neighbours update as the game would paint them.
7. **Repaint a whole layer:** **Layers › Re-autotile...**: choose the terrain layer, the output layer, the painter (a
   table, or a Wang set from one of the map's tilesets) and a seed. The result is exactly what the game paints.

The Terrain brush paints bitmask tables; Wang sets are painted in Tiled or with Re-autotile.

## In your game code
Pick the way that fits the level; all three end in ordinary tiles on a tile layer, so drawing, collision and
spawning work as in [Tilemaps](Workflow-Tilemaps#in-your-game-code).

| Way | When | Code needed |
| --- | --- | --- |
| **A. Painted in the editor or Tiled, saved in the map** | hand-made levels | none: load the map as usual |
| **B. Painted when the level loads** from a rough `terrain` layer | levels you want to restyle by swapping the table, or variants that differ per run | a few lines in `enter` |
| **C. Painted by a procgen pipeline** | generated levels | a pipeline step, no Java |

### A. Already painted (most games)
The editor's Terrain brush and **Re-autotile...** write the finished tiles into the `.tmx`. The game just loads it:
```java
TileMap map = TileMap.load(context.assets(), "map.level1", context.renderer().pixelsPerUnit());
```

### B. Paint when the level loads
Add `api project(':kits:kit-procgen')` to the game's `core/build.gradle`. Paint **before** the renderer and the
collision grid are made from the map:
```java
import com.badlogic.gdx.maps.tiled.TiledMapTileSet;
import com.badlogic.gdx.utils.JsonValue;
import dev.ember2d.kit.procgen.RandomXS;
import dev.ember2d.kit.procgen.paint.TerrainPainter;

TileMap map = TileMap.load(context.assets(), "map.level1", context.renderer().pixelsPerUnit());

String tableId = "tile.dirt.autotile";                       // tiles/dirt.autotile.json
TerrainPainter dirt = TerrainPainter.fromBitmaskTable(
        context.assets().get(tableId, JsonValue.class), context.assets().path(tableId));
TiledMapTileSet dirtTiles = map.tiled().getTileSets().getTileSet("dirt");     // the tileset's name in the map
int firstgid = dirtTiles.getProperties().get("firstgid", Integer.class);
dirt.autotile(map.tiled(), "terrain", "ground", firstgid, new RandomXS(1234L));
// "terrain" is hidden; "ground" is created if the map has no such layer

new TileMapRenderer(map, context.renderer(), context.time()).attachTo(sprites);
collision.addTileGrid(map.collision(), 0);
```
- **Same seed, same variants:** use a fixed seed for a level that must look the same every time; a new seed
  (`new RandomXS(System.nanoTime())`) changes only the weighted variants, never the shape.
- **Collision:** painted tiles collide if the tileset marks them `solid`. `map.collision()` is built the first time
  it is called, so call it after painting.
- **Several terrains:** call `autotile` once per table, each into its own layer (`dirt` → `ground`, `water` →
  `water`).
- **Wang sets** from a `.tsx`: `TerrainPainter.fromWangSet(tsxText, "Ground", "maps/tiles.tsx")`, where `tsxText` is
  the tileset file's text (add a `text` entry for the `.tsx` to `manifest.json` by hand, since `assetManifest` skips `.tsx` files, and use
  `context.assets().get(id, String.class)`).

### Paint from your own grid (a level made in code)
`paint` works on plain arrays, with no `TiledMap`, for example for a minimap or your own generator:
```java
int w = 40, h = 20;
int[] terrain = new int[w * h];                 // 0 = empty, else dirt.terrain("dirt")
int dirtId = dirt.terrain("dirt");
for (int x = 0; x < w; x++) for (int y = 0; y < 3; y++) terrain[y * w + x] = dirtId;   // rows from the bottom
int[] gids = new int[w * h];
dirt.paint(terrain, w, h, firstgid, gids, new RandomXS(7L));
TiledMapTileLayer layer = (TiledMapTileLayer) map.tiled().getLayers().get("ground");
for (int y = 0; y < h; y++) for (int x = 0; x < w; x++) {
    TiledMapTile tile = map.tiled().getTileSets().getTile(gids[y * w + x]);   // null for 0
    layer.setCell(x, y, tile == null ? null : new TiledMapTileLayer.Cell().setTile(tile));
}
```

### C. In a generated level
```json
{"step": "autotile", "table": "tiles/dirt", "kinds": ["dirt"], "layer": "ground"}
```
The generator paints while it builds the map; `level.map()` already holds the tiles
([Procedural Levels](Procedural-Levels)).

### Change the terrain while playing (dig, build)
Change the terrain layer, then repaint the output layer:
```java
TiledMapTileLayer terrainLayer = (TiledMapTileLayer) map.tiled().getLayers().get("terrain");
terrainLayer.setCell(tx, ty, null);                               // dig a hole
dirt.autotile(map.tiled(), "terrain", "ground", firstgid, new RandomXS(1234L));   // repaints the whole layer
map.collision().setSolid(tx, ty, false);
```
The whole layer is repainted, so tiles with weighted variants elsewhere may change their variant; for large maps
or variant-heavy tables, repaint only a small window around the change with `paint` on a sub-grid and copy those
cells back.

## Practical example: a dirt path (blob47)
`assets/stomp-quest/Dirt-Green-Tiles-1-Sharp.png` is an 11 × 5 sheet of 16 px tiles in the `blob47` layout.

**No editor:** make `dirt.tsx` from the image in Tiled; save the ready-made table from the guide's §7.2 as
`tiles/dirt.autotile.json`; run `assetManifest`; paint the path with a `terrain = dirt` tile on a `terrain` layer;
call `TerrainPainter.fromBitmaskTable(...).autotile(map.tiled(), "terrain", "ground", firstgid, rng)` when the level
loads.

**Editor:** **New Tileset from Image...** (16 × 16, name `dirt`); **New Autotile Table...** (`dirt`, `blob47`,
terrain `dirt`, `dirt.tsx`); assign the 47 masks until *Missing 0*; try shapes on the test pad; open a map, press
`T`, pick `dirt.autotile.json` and draw the path; `Ctrl+S`; `F5`.

## Common mistakes
| Symptom | Fix |
| --- | --- |
| The game refuses the table | fill every mask, or set a `fill` tile |
| Wrong tiles everywhere | the table's ids belong to another tileset: pick the right one in the Autotile tab's header |
| Corners look wrong in `blob47` | a corner counts only when both its edges are the same terrain; check the mask pictures |
