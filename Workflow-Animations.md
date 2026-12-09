# Workflow: Animations (clip sets)

A clip set (`anim/<name>.clips.json`, manifest type `clips`, ID `anim.<name>`) names the frames of each clip, how
long each frame shows, how it plays (`loop`, `once`, `pingpong`) and which frames fire events. An `Animator`
component plays one clip on an entity's `Sprite`. Reference: [Animation](Animation).

## Without the editor
1. **Get the frames** into `core/assets/`: a folder of sprite strips (`gfx/frog/Run (32x32).png`), an atlas, or an
   Aseprite export (`hero.png` + `hero.json`, exported with **JSON Data**, array, **Tags**).
2. **Generate the clip set** (do not write it by hand):
   ```sh
   ./gradlew makeClips -Pgame=<game> -Pfrom=gfx/frog -Pduration=0.05     # one clip per PNG strip
   ./gradlew makeClips -Pgame=<game> -Pfrom=anim/hero.json               # one clip per Aseprite tag
   ```
   It writes `anim/frog.clips.json` and adds the images and `anim.frog` to the manifest. The frame size comes from
   `(32x32)` in the file name, else `-Pframe=32x32`, else square frames. It never overwrites a clips file.
3. **Adjust by hand** if needed: a clip's own `frameDuration`, `"mode": "once"` for hit and death clips, and
   frame events:
   ```json
   { "version": 1, "defaults": { "frameDuration": 0.1 },
     "clips": {
       "run":  { "sheet": "tex.frog_run", "frameWidth": 32, "frameHeight": 32, "frames": [0, 11],
                 "events": { "2": "step", "8": "step" } },
       "hit":  { "sheet": "tex.frog_hit", "frameWidth": 32, "frameHeight": 32, "frames": [0, 6], "mode": "once" } } }
   ```
   Other sources: `"atlas": "atlas.hero", "regions": "hero/run"`, or
   `"aseprite": "ase.hero", "texture": "tex.hero", "tag": "run"`.
4. **Put it on an entity** (prefab or scene): `"Animator": { "clipSet": "anim.frog", "clip": "idle" }`.
5. **Add the system** in the scene and switch clips from code:
   ```java
   AnimationLibrary clips = new AnimationLibrary(context.assets());
   world.addSystem(new AnimationSystem(world, clips, context.events()));
   ...
   world.get(player, Animator.class).playIfNotPlaying(moving ? "run" : "idle");
   ```
   Frame events arrive as `AnimationEvent(entity, clip, name)` on the event bus.

Saving a clip set in a dev run switches the animators on their next update. Re-exporting from Aseprite is picked up
without rerunning `makeClips`.

## With the editor (ember2d-editor)
1. **Make the clip set from images:** **File › Make Clips...** (or **Tasks › Make Clips...**). **From** is relative
   to the game's assets: a folder of PNG strips (`gfx/frog`) or an Aseprite JSON (`gfx/hero.json`). The dialog
   shows the file it will write; when the task ends the editor updates the manifest and opens the clip set.
2. **Or open one:** **File › Open Animation**, or a clip set's **Open** button in the Assets tab.
3. **Edit the clips** in the Animation tab:
   - the list on the left: **Add**, **Duplicate**, **Rename**, **Delete**, and arrows to reorder;
   - **Source**: Sheet (texture, frame size, first and last frame), Atlas (atlas and regions) or Aseprite (export,
     texture, tag);
   - **Frame duration**, **Mode** and **Events** (a name fired on a frame).
4. **Preview** plays the clip with the game's own `AnimationSystem`: **Play/Pause**, **Step**, speed 0.25x–4x,
   **Grid**, **Onion**, zoom. Click a frame in the strip to hold it.
5. **Problems:** *The game will refuse this file* lists what the game would report; the field gets a red underline.
6. **Save** (`Ctrl+S`); undo and redo with `Ctrl+Z` and `Ctrl+Y`. Saving while the game runs reloads the clips.
7. **Use it:** select the entity or prefab, **Add Component** › `Animator`, set `clipSet` and `clip`.

## Practical example: a frog with idle, run and hit
**No editor:** put `Idle (32x32).png`, `Run (32x32).png` and `Hit (32x32).png` in `core/assets/gfx/frog/`, run
`makeClips -Pgame=<game> -Pfrom=gfx/frog -Pduration=0.05`, then add `"mode": "once"` to `hit` in
`anim/frog.clips.json` and `"Animator": {"clipSet": "anim.frog", "clip": "idle"}` to the player prefab.

**Editor:** import the three PNGs into `gfx/frog`, **Make Clips...** with From `gfx/frog`, select `hit`, set
**Mode** to `once`, check it in the preview, `Ctrl+S`. Then give the player prefab an `Animator` in the Inspector.
To pick the clip from the player's state without code, add a state machine:
[Animation States](Workflow-Animation-States).

## Common mistakes
| Symptom | Fix |
| --- | --- |
| The sprite shows the whole sheet | add an `Animator` (it sets the frame), or use an atlas region |
| The first frame flashes white | some packs start a clip with a flash frame; start the clip one frame later |
| `makeClips` refuses to run | the clips file exists: delete it or pass `-Pname=` |
