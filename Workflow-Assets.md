# Workflow: Assets

Every file a game loads by ID is listed in `core/assets/manifest.json` with an ID, a type and a group. Groups are
loaded with scenes (`assetGroup()`); `global` is always loaded. Reference: [Assets](Assets).

## Without the editor
1. **Copy the files** into the game's `core/assets/`, in the conventional folders: `gfx/`, `anim/`, `maps/`,
   `fx/`, `sfx/`, `music/`, `prefabs/`, `fonts/`, `i18n/`.
2. **Update the manifest** (never by hand):
   ```sh
   ./gradlew assetManifest -Pgame=<game>                   # add new files
   ./gradlew assetManifest -Pgame=<game> -Pprune=true      # also drop entries whose file is gone
   ```
   It prints what it added, for example `added sfx.jump (sfx/jump.wav, sound)`. Entries already in the file keep
   their ID, type, group and options.
3. **IDs come from the path:** `gfx/hero/run.png` → `tex.hero_run`, `sfx/jump.wav` → `sfx.jump`,
   `music/theme.ogg` → `music.theme`, `maps/level1.tmx` → `map.level1` (in its own group `level1`),
   `fx/spark.p` → `fx.spark`, `anim/hero.clips.json` → `anim.hero`, `*.material.json` → `material.<name>`.
4. **Use them by ID:** `context.assets().get("sfx.jump", Sound.class)`, a prefab's `"regionId": "tex.hero_run"`.
5. **Fonts:** new fonts get size 16. Edit `"font": {"size": 8}` once; the tool keeps it.
6. **Rename a file:** rename it, rerun `assetManifest -Pprune=true`, then search your data and code for the old
   ID by hand.

Images loaded by another asset (atlas pages, particle images, tileset images) need no entry; the tool leaves them out.

## With the editor (ember2d-editor)
1. Open the game and select the **Assets** tab. **Folders** shows `core/assets/` as on disk; **Manifest** shows the
   entries with **Id**, **Type**, **Group**, **Path** and **Status**.
2. **Import:** drop files or folders on the editor window, or **File › Import Assets...**. Choose the target folder;
   for existing files pick **Replace**, **Keep both** or **Skip**. After the copy, accept **Update the manifest**.
3. **Status** tells you what is missing: *not in manifest* (yellow; **Update Manifest** fixes it), *missing file*
   (red), *loaded by other*, *other*.
4. **Preview:** click a file. Images zoom with a pixel grid, atlases list their regions, fonts show sample text,
   sounds play, particle effects loop.
5. **References:** **Used by** (in the Asset Preview) lists every scene, prefab, map, clip set and material that uses
   the file; **Uses** (in the Inspector) lists what an entity or prefab refers to. Click a row to go there.
6. **Rename / Move...** (right-click): changes the file, its manifest entry and every scene, prefab, clip set, state
   machine and material value that uses the ID. Tiled files and code are listed under **Fix by hand**.
7. **Project Health** checks the whole game: missing IDs and regions, missing files, unreadable files, the component
   schema and build prerequisites.
8. **Tasks** menu: **Update Manifest**, **Make Clips...**, **Tiled Types**, **Build**, **Clean Build Files**.

## In your game code
Most assets are used **by ID in data** (prefabs, scenes, maps, clip sets) and the engine loads them. Code needs them
for sounds, fonts, texts and anything you build yourself.

### Get an asset by ID
| Manifest type | Java type | Example |
| --- | --- | --- |
| `texture` | `Texture` (or `assets.region(id)`) | `context.assets().region("tex.items_coin")` |
| `atlas` | `TextureAtlas` (regions: `region("atlas.hero/run")`) | `context.assets().region("atlas.ui/heart")` |
| `font`, `freetype` | `BitmapFont` | `context.assets().get("font.pixel", BitmapFont.class)` |
| `sound` / `music` | `Sound` / `Music` | play them through `context.audio()` instead (below) |
| `json`, `prefab`, `scene`, `clips`, `asm`, `material`, `ui` | `JsonValue` | `context.assets().get("data.waves", JsonValue.class)` |
| `text`, `shader` | `String` | `context.assets().get("text.credits", String.class)` (`assetManifest` skips `.txt`: add a `text` entry by hand) |
| `map` | `TiledMap` | use `TileMap.load(assets, id, ppu)` instead |
| `particle` | `ParticleEffect` | use `Particles.spawn(id, x, y)` instead |
| `skin` | `Skin` | `ui().setSkin(context.assets().get("skin.ui", Skin.class), false)` |

```java
TextureRegion coin = context.assets().region("tex.items_coin");
BitmapFont font = context.assets().get("font.pixel", BitmapFont.class);
context.audio().play("sfx.coin");                 // sounds by ID, with volume categories and limits
context.audio().playMusic("music.forest", 1f);    // cross-fades over 1 s, loops
```
`get` throws if the group holding the asset is not loaded (the message names the group) or the ID is unknown. Fetch
assets in `enter` (or later), not in constructors: the scene's group is loaded just before `enter`.

### Your own data files
Game tables (waves, shop items, dialogue) are `json` assets: put `data/waves.json` in `core/assets/`, run
`assetManifest` (ID `data.waves`), then read it:
```java
JsonValue waves = context.assets().get("data.waves", JsonValue.class);
for (JsonValue wave : waves.get("waves")) {
    String enemy = wave.getString("enemy");
    int count = wave.getInt("count", 1);
    ...
}
```
Saving the file in a dev run reloads it (see "Hot reload" below).

### Groups: what is in memory when
- `global`: loaded at start, never unloaded (fonts, UI, the player, shared sounds).
- One group per level or area: `maps/level1.tmx` gets group `level1`; move enemies or music used only there into
  the same group (the Group column in the editor, or `"group"` in `manifest.json`).
- A scene names its group; it is loaded before `enter` and unloaded after `exit` unless the next scene uses it:
```java
@Override
protected String assetGroup() {
    return "level1";
}
```

### Load ahead, show progress
```java
// on the title screen: start loading level 1 while the player reads the menu
context().scenes().preload("level1");

// or with your own loading bar
AsyncLoad load = context().assets().loadGroup("level2");     // the engine advances it every frame
// update(): bar.setValue(load.progress());  if (load.isDone()) context().scenes().replace(new LevelScene(2));
```
`context().scenes().cancelPreload("level1")` drops a preload you no longer need; `assets.unloadGroup("level1")` frees
a group you loaded yourself.

### Check before use
```java
if (context.assets().contains("music.boss")) { ... }      // listed in the manifest
if (context.assets().isLoaded("music.boss")) { ... }      // its group is loaded
```

### Hot reload (dev runs)
Saved files reload while the game runs. Clip sets, materials, prefabs and input are picked up by the engine; maps and
scene files restart the scene. React to your own data files in the scene:
```java
@Override
protected boolean onAssetReloaded(AssetReloaded event) {
    if (event.id().equals("data.waves")) {
        waves = context().assets().get("data.waves", JsonValue.class);
        return true;                       // handled; no restart
    }
    return false;
}
```

## Practical example: adding a coin
**No editor:** copy `coin.png` to `core/assets/gfx/items/coin.png` and `coin.wav` to `core/assets/sfx/coin.wav`,
run `assetManifest -Pgame=<game>`, then use `"regionId": "tex.items_coin"` in the coin prefab and
`context.audio().play("sfx.coin")` when it is picked up.

**Editor:** drag both files onto the editor, set the target folders, accept **Update the manifest**, select
`tex.items_coin` to check its preview, then set it in the coin prefab's `Sprite.regionId` from the Inspector. Project
Health stays at 0 problems.

## Common mistakes
| Symptom | Fix |
| --- | --- |
| "Asset … is not loaded" | the asset's group is not loaded: return it from `assetGroup()` or move it to `global` |
| "Unknown asset id" | the file is not in the manifest: run `assetManifest` |
| A renamed file breaks a map | Tiled files refer to files by path; fix them in Tiled |
