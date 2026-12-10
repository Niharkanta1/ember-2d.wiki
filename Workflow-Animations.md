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

## In your game code
### Set up once per scene
```java
import dev.ember2d.animation.AnimationEvent;
import dev.ember2d.animation.AnimationLibrary;
import dev.ember2d.animation.AnimationSystem;
import dev.ember2d.animation.Animator;

// in enter(): your movement/game systems first, then animation, then drawing
AnimationLibrary clips = new AnimationLibrary(context.assets());
world.addSystem(new PlayerSystem(world, context.input()));          // yours: decides what the player does
world.addSystem(new AnimationSystem(world, clips, context.events())); // advances frames, sets Sprite.region
world.addSystem(sprites);                                             // SpriteRenderSystem draws
```
`AnimationSystem` works on every entity with an `Animator` and a `Sprite`. The clip set's images must be in the
scene's asset group (they are when `makeClips` or the editor registered them in `global` or the scene's group).

### Choose the clip from code: three ways
**1. Every frame from the state of the entity** (simplest; good for idle/run/jump):
```java
Animator anim = world.get(player, Animator.class);
Sprite sprite = world.get(player, Sprite.class);
if (!body.grounded())        anim.playIfNotPlaying(body.vy > 0 ? "jump" : "fall");
else if (Math.abs(body.vx) > 0.5f) anim.playIfNotPlaying("run");
else                         anim.playIfNotPlaying("idle");
sprite.flipX = body.facing() < 0;          // face left by mirroring; no "run_left" clip needed
```
`playIfNotPlaying` keeps the clip running; `play` restarts it from frame 0 (use it for an attack pressed twice).

**2. Once on an event, then back** (hit, attack, death):
```java
anim.play("hit");                           // a clip with "mode": "once"
...
if (anim.isFinished()) anim.play("idle");   // in your system, the next frames
```

**3. A state machine** when the rules grow (many states, priorities, "finish the attack first"): see
[Animation States](Workflow-Animation-States#in-your-game-code). Then code only sets parameters.

### Speed and pause
```java
anim.speed = Math.abs(body.vx) / body.maxSpeed;   // run cycle matches the speed; 0 freezes it
int frame = anim.frame();                          // current frame index; anim.time() = seconds into the clip
```
Animations run on game time: pausing or slowing the game (`context().time()`) affects them.

### Frame events: footsteps, hit frames, spawning
Events named in the clip set (`"events": {"2": "step", "8": "step"}`) arrive on the event bus:
```java
context.events().on(AnimationEvent.class, e -> {
    switch (e.name()) {
        case "step"  -> context().audio().playVaried("sfx.step", 0.1f);
        case "swing" -> enableHitbox(e.entity());              // damage on the frame the sword is out
        case "shoot" -> {
            Vector2 p = world().get(e.entity(), Transform.class).position;
            context().prefabs().spawn(world(), "arrow", p.x, p.y + 0.5f);
        }
        default -> { }
    }
});
```
`e.clip()` tells which clip fired it, `e.entity()` which entity.

### Animations without a prefab
```java
int bird = world.create();
world.add(bird, new Transform()).position.set(5f, 8f);
world.add(bird, new Sprite());
Animator a = world.add(bird, new Animator());
a.clipSet = "anim.bird";
a.play("fly");
```

### One clip set, many characters
Characters that share frames but differ in colour use the same `clipSet` and set `Sprite.tint` or a palette
(`sprite.paletteId`, see [Shaders and Materials](Workflow-Shaders-and-Materials)); a different look with the same
clip names is a different `clipSet` on a prefab variant, and the code stays the same.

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
