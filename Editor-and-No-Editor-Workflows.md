# Editor and No-Editor Workflows

Ember2D is a 2D game engine on libGDX. Every feature can be authored in two ways:

- **No-editor workflow:** you write small data files (JSON, Tiled maps, particle files, shaders), run the
  generator tasks (`newGame`, `assetManifest`, `makeClips`, `tiledTypes`), use external tools (Tiled, Aseprite,
  GDX Particle Editor) and the in-game dev tools (F1), and wire things up in Java.
- **Editor workflow:** the Ember2D editor, a desktop workbench, edits the same files with live previews that run
  the engine's own code, checks them the way the game will, and runs the Gradle tasks for you.

Both workflows produce **the same files**, so you can switch at any time: a file made in the editor can be edited by
hand, and the other way round. The game never needs the editor at run time.

## Which repository
| Repository | What it is | New games go to | Gradle path of a game |
| --- | --- | --- | --- |
| [`ember-2d`](https://github.com/Niharkanta1/ember-2d) (`main`) | the engine without the editor | `demos/<game>` | `:demos:<game>:...` |
| [`ember2d-editor`](https://github.com/Niharkanta1/ember2d-editor) (`main`), mirrored on [GitLab](https://gitlab.com/niharkanta1/ember2d-editor) | the editor plus its own copy of the engine | `projects/<game>` | `:projects:<game>:...` |

The built-in demos are in `demos/` in both. The engine in `ember2d-editor` is newer: it adds **scene files**
(`*.scene.json`), **UI layout files** (`*.ui.json`), **per-tile shapes** and the editor's helpers. Where a page
below uses one of these, it says "ember2d-editor only". You can still write those files by hand there: the
no-editor workflow works in both repositories.

All paths inside a game are relative to the game folder, for example `core/assets/prefabs/slime.json`.

## Start
**No editor** (`ember-2d`):
```sh
./gradlew newGame -PgameName=forest-run -PgamePackage=com.example.forest -Ptemplate=platformer
./gradlew :demos:forest-run:desktop:run          # dev run: hot reload, F1 dev tools
```

**Editor** (`ember2d-editor`):
```sh
./gradlew :tools:editor:run
```
1. In the **Workspace** panel, type the repository path and press **Open Repository**.
2. Fill in name, package and title, pick a template and press **Create Game**. The game is created in
   `projects/<game>`.
3. Press **Open ECS World** beside the game. The World, Prefabs and Assets tabs now show that game.
4. **Play** (`F5`) runs the game; saving a file while it runs reloads it.

Built-in `demo-*` games can be opened and edited in the editor to try things, but they are never saved.

## The topics
| Topic | No editor | Editor |
| --- | --- | --- |
| [Scenes](Workflow-Scenes) | `Scene` classes; scene files by hand | World, Inspector, Scene View, Scene Settings |
| [Prefabs](Workflow-Prefabs) | JSON files; F1 Inspector › Copy as prefab JSON | Prefabs panel, typed fields |
| [Assets](Workflow-Assets) | `assetManifest` | Assets tab, Import, Rename / Move, Project Health |
| [Animations](Workflow-Animations) | `makeClips`; `*.clips.json` | Animation tab (clip sets), Make Clips |
| [Animation States](Workflow-Animation-States) | `*.asm.json` by hand | Animation tab (state machines, graph, simulator) |
| [Tilemaps](Workflow-Tilemaps) | Tiled | Map tab (paint, layers, parallax, collision flags, points and rectangles with typed prefab fields) |
| [Animated Tiles](Workflow-Animated-Tiles) | Tiled's tile animation editor | preview only (**Animate**) |
| [Autotiles](Workflow-Autotiles) | Wang sets in Tiled; `*.autotile.json` and `TerrainPainter` | Autotile tab, Terrain brush, Re-autotile |
| [Rooms, Levels and Worlds](Workflow-Rooms-Levels-and-Worlds) | Tiled rooms and `.world` files; `*.rooms.json`, `*.graph.json` by hand | Room section, Room Set tab, Level Graph tab (preview, bake, pin), World tab (check, minimap) |
| [Particle Effects](Workflow-Particle-Effects) | GDX Particle Editor or code | Particle tab |
| [Shaders and Custom Shaders](Workflow-Shaders-and-Materials) | `*.material.json` + GLSL; `ShaderEffect` | Material tab |
| [UI Layouts](Workflow-UI-Layouts) | Scene2D code; `*.ui.json` by hand | UI Layout tab |
| [Shared HUD and Pause Menu](Workflow-Shared-UI) | UI classes in code | layout files + the same classes |
| [Input Bindings](Workflow-Input-Bindings) | `input.json` by hand | Input tab |

The engine reference pages ([Scenes and Transitions](Scenes-and-Transitions), [Animation](Animation) and the rest)
explain each API in depth; these pages are the step-by-step "how do I make one" guides.
