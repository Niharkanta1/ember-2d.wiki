# Workflow: Animated Tiles

An animated tile (water, torches, conveyor belts) is a tile in a tileset whose **animation** lists other tiles of the
same tileset with a duration each. Every cell that uses the tile animates. Ember2D plays Tiled's tile animations on
**game time**: they stop when the game pauses and follow the time scale.

**Tile animations are made in Tiled in both workflows.** The Ember2D editor shows and plays them, but does not create
or change them.

## Without the editor (Tiled)
1. **Draw the frames** next to each other in the tileset image, for example four water tiles in a row.
2. **Open the tileset** (`.tsx`) in Tiled and select the first water tile.
3. **Tileset › Tile Animation Editor:** drag the frame tiles from the tileset into the frame list and set each
   duration in milliseconds (for example 150).
4. **Save the tileset.** Tiled writes the animation into the `.tsx`:
   ```xml
   <tile id="2">
     <animation>
       <frame tileid="2" duration="150"/>
       <frame tileid="3" duration="150"/>
       <frame tileid="4" duration="150"/>
       <frame tileid="5" duration="150"/>
     </animation>
   </tile>
   ```
5. **Paint the first tile** (id 2) in the map. Nothing else is needed: `TileMap.load` turns animated tiles into
   game-time tiles, and `TileMapRenderer` draws the current frame.
6. **Check it:** start a dev run. Saving the tileset in Tiled reloads the map.

Animated tiles can carry the same properties as other tiles (`solid`, `oneWay`). With per-tile shapes
(ember2d-editor only), an animated tile uses the shapes of the tile that is placed for every frame.

## With the editor (ember2d-editor)
1. **Make the animation in Tiled** as above (the Map tab's **Open in Tiled** opens the map there).
2. **Back in the editor**, the Map tab reloads the changed tileset.
3. **Preview:** tick **Animate** in the Map tab's toolbar: animated tiles play as in the game.
4. **Inspect a tile:** select it in the tileset palette; the details show its animation frames (read-only) next to
   its `solid` and `oneWay` checkboxes.
5. **Paint** the animated tile like any other tile; **Play** (`F5`) shows it in the game.

## In your game code
### Nothing to write for the usual case
Load and draw the map as in [Tilemaps](Workflow-Tilemaps#a-complete-level-scene); the animation is part of the
tileset:
```java
TileMap map = TileMap.load(context.assets(), "map.level1", context.renderer().pixelsPerUnit());
new TileMapRenderer(map, context.renderer(), context.time()).attachTo(sprites);   // plays on game time
```
All animated tiles of a map share one clock, so every water cell is on the same frame.

### Pausing, slow motion and menus
Tile animations follow game time:
```java
context().time().setPaused(true);      // water and torches stop with the game (a pause menu)
context().time().setTimeScale(0.3f);      // and slow down with it (bullet time)
```
Pushing a pause scene with `context().scenes().push(...)` also stops the level below, tiles included.

### Turn an animation on or off: swap the tile
A tile is animated or not; to switch a conveyor belt or a fountain on, paint the animated tile into the cells from
code (the tileset already holds the game-time version):
```java
TiledMapTileSet set = map.tiled().getTileSets().getTileSet("tiles");
int firstgid = set.getProperties().get("firstgid", Integer.class);
TiledMapTile running = set.getTile(firstgid + 40);    // the animated tile (local id 40)
TiledMapTile stopped = set.getTile(firstgid + 44);    // a still frame
TiledMapTileLayer belt = (TiledMapTileLayer) map.tiled().getLayers().get("ground");
for (int x = 10; x < 18; x++) {
    belt.getCell(x, 2).setTile(on ? running : stopped);
}
```

### React to animated tiles (water, lava, conveyors)
Give the tile a property in Tiled (`kind` = `water`) and read it under the player:
```java
Vector2 pos = world().get(player, Transform.class).position;
TiledMapTile t = map.tile("ground", map.tileX(pos.x), map.tileY(pos.y - 0.1f));
if (t != null && "water".equals(t.getProperties().get("kind", String.class))) {
    world().get(player, TopDownBody.class).maxSpeed = 2f;      // wading (kit-topdown)
    context().audio().play("sfx.splash");
}
```

### When to use a sprite instead
Tile animations loop forever and all cells share one frame. For something that plays **once** or **per object**
(a chest opening, a breaking block, a door), place an object with a prefab Class that has a `Sprite` and an
`Animator` (see [Animations](Workflow-Animations#in-your-game-code)) instead of a tile.

## Practical example: animated water
1. Add four 16 × 16 water frames to `gfx/tiles.png`, in tile slots 40–43.
2. In Tiled, open `tiles.tsx`, select tile 40, open the Tile Animation Editor and add tiles 40, 41, 42 and 43 at 150
   ms each. Save.
3. **No editor:** paint tile 40 along the bottom of `level1.tmx` in Tiled; add `oneWay` or leave it non-solid;
   save; run the game.
   **Editor:** open `level1.tmx` in a Map tab, pick tile 40 in the palette, paint with the Brush or Bucket, tick
   **Animate** to see it move, `Ctrl+S`, `F5`.

## Common mistakes
| Symptom | Fix |
| --- | --- |
| The tile does not move | paint the tile that has the animation (the first frame), not a frame tile; tick **Animate** in the editor |
| It keeps moving in the pause menu | it should not: animated tiles use game time; check that the game pauses `context.time()` |
| Frames come from another image | Tiled animations can only use tiles of the same tileset |
