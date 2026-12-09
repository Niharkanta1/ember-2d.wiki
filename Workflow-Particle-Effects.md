# Workflow: Particle Effects

Effects are libGDX particle files (`.p`) with their images next to them, usually in `core/assets/fx/`. The manifest
lists them as type `particle`, ID `fx.<name>`. A `Particles` object plays them in world units on a render layer; a
`ParticleSource` component attaches one to an entity. Reference: [Particles](Particles).

## Without the editor
1. **Design the effect** in **GDX Particle Editor** (libGDX's desktop particle editor, Java 11+), or build it in
   code with libGDX's `ParticleEmitter` and `effect.save(writer)` as the shooter demo does
   (`assets-src/demo-shooter/fx/MakeEffects.java`). A code-built emitter starts fully transparent: set
   `getTransparency().setHigh(1f)`.
2. **Copy** the `.p` file and its images into `core/assets/fx/`.
3. **Register it:** `./gradlew assetManifest -Pgame=<game>` (it becomes `fx.<name>`; its images are left out because
   the effect loads them).
4. **Play it from code:**
   ```java
   Particles particles = new Particles(context.assets(), context.renderer().pixelsPerUnit(), "fx");
   sprites.addLayerContent(particles);              // drawn in the "fx" render layer
   particles.spawn("fx.hit", x, y);                 // one-shot, freed when done
   // every frame: particles.update(delta);   in exit(): particles.clear();
   ```
5. **Or attach it to an entity** (prefab or scene): `"ParticleSource": { "effect": "fx.torch", "offsetY": 0.8 }` and
   add `world.addSystem(new ParticleSystem(world, particles));`. `despawnWhenDone` removes the entity when a one-shot
   effect ends.

## With the editor (ember2d-editor)
1. **New effect:** **File › New Particle Effect...**: a preset (Sparks, Smoke, Dust or Rain) and a name. It writes
   `core/assets/fx/<name>.p` and the preset's image, runs `assetManifest` and opens a **Particle** tab.
2. **Open an existing one:** **File › Open Particle Effect**, right-click a `particle` asset › **Edit in Particle
   tab**, or **Edit effect** beside a `ParticleSource`'s `effect` field in the Inspector.
3. **Emitters:** add, duplicate, reorder, rename; the checkbox hides one in the preview only; right-click › **Solo**.
4. **Values** in groups (Emission, Spawn, Size, Motion, Colour): ranges, scaled values with a **curve** over the
   particle's life (double-click adds a point), and **Tint** as a gradient. **Options**: Attached, Continuous, Aligned,
   Additive, Behind, Premultiplied Alpha, Sprite Mode. **Images**: the PNGs next to the `.p` file.
5. **Preview:** the effect at the game's scale (one grid square is one world unit, the orange frame is the game's
   view). Drag to move the emitter; **Moving** circles it to show trails; a line per emitter shows live particles
   against Count max.
6. **Checks** (also in Problems): missing images, transparency 0 everywhere, more particles than Count max, particles
   larger than half the view or smaller than a pixel, emitters that emit nothing.
7. **Save** (`Ctrl+S`). While the game runs, saving restarts its scene, which picks up the new effect.
8. **See it in the scene:** the Scene View's **Particles** toggle plays every `ParticleSource` at its entity.

## Practical example: a torch
**No editor:** design a small flame in GDX Particle Editor (continuous, additive, life 400–700 ms, velocity up,
tint orange to red, transparency fading to 0), save as `fx/torch.p` with `flame.png`, run `assetManifest`, and give the
torch prefab `"ParticleSource": {"effect": "fx.torch", "offsetY": 0.6}`.

**Editor:** **New Particle Effect...** › preset *Smoke* › name `torch`; tick **Additive**; set the Tint gradient from
orange to red; shorten Life; check the preview and that there are no warnings; `Ctrl+S`. Then select the torch
entity, **Add Component** › `ParticleSource`, set `effect` to `fx.torch`, and turn on **Particles** in the Scene
View.

## Common mistakes
| Symptom | Fix |
| --- | --- |
| Nothing shows | transparency is 0 (the editor warns); or `Particles` is not attached with `addLayerContent` |
| Effects are huge | build `Particles` with `renderer().pixelsPerUnit()` |
| Effects freeze | call `particles.update(delta)` every frame |
| Effects stay after a scene change | `particles.clear()` in `exit()` |
