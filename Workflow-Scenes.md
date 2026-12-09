# Workflow: Scenes

A scene is one screen: a menu, a level, a cutscene. It owns a `World` (entities and systems), timers, tweens, a UI
layer and an asset group ([Scenes and Transitions](Scenes-and-Transitions)). What fills the world can come from
code, from a Tiled map, or (ember2d-editor only) from a **scene file**.

## Without the editor

### 1. A scene in code (both repositories)
1. Create a class that extends `Scene`:
   ```java
   final class LevelScene extends Scene {
       @Override
       protected String assetGroup() {
           return "level1";                     // the map's group: loaded before enter, unloaded after exit
       }

       @Override
       protected void enter(EngineContext context) {
           World world = world();
           SpriteRenderSystem sprites = new SpriteRenderSystem(world, context.renderer(), context.assets(),
                   context.time());
           world.addSystem(sprites);
           TileMap map = TileMap.load(context.assets(), "map.level1", context.renderer().pixelsPerUnit());
           new TileMapRenderer(map, context.renderer(), context.time()).attachTo(sprites);
           new MapSpawner(context.prefabs()).spawn(world, map);           // Tiled objects become prefabs
           context.prefabs().spawn(world, "pickup/coin", 4f, 2f);         // or spawn from code
       }
   }
   ```
2. Make it the first scene in your game class: `config.firstScene = LevelScene::new;`.
3. Switch scenes from code: `context().scenes().replace(new LevelScene(), Transition.fade(0.3f));`.
4. Run `./gradlew :demos:<game>:desktop:run`. Saving the map or a prefab restarts the scene (hot reload).

### 2. A scene file by hand (ember2d-editor only)
1. Write `core/assets/scenes/main.scene.json`:
   ```json
   {
     "version": 1,
     "settings": {
       "map": "map.level1",
       "camera": { "position": [10, 7], "bounds": "map" },
       "music": { "id": "music.theme", "fade": 1.5 }
     },
     "entities": [
       { "id": "player-1", "name": "Player", "tags": ["player"], "prefab": "player", "position": [6, 2.6] },
       { "id": "sign-1", "name": "Sign", "position": [10, 7.5],
         "components": { "Text": { "font": "font.pixel", "text": "Walk right", "align": "CENTER" } } }
     ]
   }
   ```
   - `components` on a prefab entity override only the fields you give; `Transform` is not allowed there (use
     `position`). Unknown keys are errors.
2. Register it: `./gradlew assetManifest -Pgame=<game>`. Each file in `scenes/` gets an ID from its path:
   `scenes/main.scene.json` is `scene.main`, `scenes/levels/forest.scene.json` is `scene.levels.forest`.
3. Load it in the scene's `enter`:
   ```java
   LoadedScene level = new SceneLoader(context.assets(), context.prefabs(), context.renderer(), context.audio(),
           context.time()).load(world, "scene.main", sprites);
   ```
   `SceneLoader` checks the whole file, loads the map and its objects, spawns the entities, attaches the map
   renderer, sets the camera and starts the music. A bad file throws one `SceneDataException` listing every
   problem, and nothing is spawned. For entities only, use
   `new SceneSpawner(context.prefabs(), context.assets()).spawn(world, "scene.main")`.
4. **One class, many files:** pass the ID in the constructor (`new MainScene("scene.town")`). Games made from the
   blank template already load `scene.main` this way.

## With the editor (ember2d-editor)
1. **Open the game:** Workspace › **Open ECS World**. The World tab lists the entities of the open scene.
2. **Add entities:** **Add Entity**, then in the **Inspector** set **Name**, **Tags**, **Prefab** (a prefab ID, or
   none) and **Position**.
3. **Add components:** pick one in **Choose component** and press **Add Component**. Each field gets a widget for
   its type; greyed values are defaults and are not written. **Raw JSON** shows the same data as text.
4. **Place things visually:** in the **Scene View**, click to select and drag to move (`Ctrl` snaps to the tile
   grid, `F` frames the selection).
5. **Scene Settings** (in the Scene panel): pick the **Map**, the **Camera** start, zoom and bounds, the **Music**
   and, if the game uses lighting, the **Lighting** block. The panel shows the `assetGroup()` line to paste into
   your scene class.
6. **More scenes:** **New...**, **Duplicate...**, **Rename...** and **Delete** in the Scene panel's header. The
   editor writes the file and updates the manifest. After a rename, Problems lists every line in your code that
   still names the old ID.
7. **Save** (`Ctrl+S`): the first save creates the file and runs `assetManifest`.
8. **Play** (`F5`), or **Play This Scene** (`Ctrl+F5`) to start at the open scene. Saving while the game runs
   reloads the scene.

The editor never changes your Java code: which scene comes next is still decided in code, with the scene ID.

## Practical example: a town and a forest
`demos/demo-scenes` (ember2d-editor) has three scene files (`town`, `forest`, `cave`) and one class, `AreaScene`:

- each file has an `Area` entity (title, ground colour) and `Door` entities whose `target` names the next scene;
- walking into a door runs `context().scenes().replace(new AreaScene(target), Transition.fade(0.3f))`.

**No editor:** copy `town.scene.json` to `forest.scene.json`, change the entities, run `assetManifest`.
**Editor:** Scene panel › **Duplicate...** › name `forest`, move the doors in the Scene View, set the door's
`target` in the Inspector, `Ctrl+S`, then `Ctrl+F5`.

## Common mistakes
| Symptom | Fix |
| --- | --- |
| "Asset … is not loaded" for the map | return the map's group from `assetGroup()` |
| A new scene file does nothing | it is not in the manifest: run `assetManifest` (the editor marks it `(not in manifest)`) |
| Changes in a `demo-*` game are lost | built-in demos are never saved; create your own game |
