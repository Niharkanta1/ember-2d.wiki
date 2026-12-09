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
