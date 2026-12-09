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
