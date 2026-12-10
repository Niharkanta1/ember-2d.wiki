# Workflow: Shaders and Custom Shaders

Ember2D has three levels of shader use:

| Level | What | Where |
| --- | --- | --- |
| No GLSL | `Sprite.flash`, `outline`, `paletteId` | [Sprite Materials](Sprite-Materials) §1–4 |
| Built-in materials | `material.wind`, `material.dissolve`, `material.scroll`, `material.water` | [Sprite Materials](Sprite-Materials) §7 |
| **Custom materials** | your own `*.material.json` + GLSL fragment (and optional vertex) shader | this page |
| Whole-screen effects | post-processing, `ShaderEffect` | [Post-Processing](Post-Processing) |

A material is a `*.material.json` file naming `shader` assets by ID, with uniform values and extra textures. A sprite
uses it with `materialId`; a Tiled tile layer with the layer property `material`.

## Without the editor
1. **Write the fragment shader**, `core/assets/materials/glow.frag`, in GLSL ES 1.00 so it runs on Android:
   ```glsl
   #ifdef GL_ES
   precision mediump float;
   #endif
   varying vec4 v_color;
   varying vec2 v_texCoords;
   uniform sampler2D u_texture;
   uniform float u_time;          // set by the engine
   uniform vec4 u_flash;          // set by the engine (hit flash)
   uniform vec4 u_glowColor;
   uniform float u_strength;
   uniform float u_speed;
   void main() {
       vec4 c = texture2D(u_texture, v_texCoords) * v_color;
       float pulse = 0.5 + 0.5 * sin(u_time * u_speed);
       c.rgb += u_glowColor.rgb * u_glowColor.a * u_strength * pulse * c.a;
       c.rgb = mix(c.rgb, u_flash.rgb, u_flash.a);
       gl_FragColor = c;
   }
   ```
   The default vertex shader gives you `v_texCoords`, `v_color` and `v_worldPos`; the engine sets `u_time`,
   `u_screen` and `u_flash` when the shader declares them.
2. **Write the material**, `core/assets/materials/glow.material.json`:
   ```json
   { "fragment": "shader.glow.frag",
     "uniforms": { "u_glowColor": "#ffd27aff", "u_strength": 0.6, "u_speed": 3 },
     "textures": {} }
   ```
   Add `"vertex": "shader.<file>"` for your own vertex shader, and `"textures": {"u_noise": "tex.noise"}` for extra
   samplers.
3. **Register both:** `./gradlew assetManifest -Pgame=<game>` (`material.glow` and `shader.glow.frag`).
4. **Use it:**
   - on a sprite (prefab or scene): `"Sprite": { "regionId": "tex.gem", "materialId": "material.glow" }`;
   - per sprite values: `"params": { "u_strength": 0.9 }` (or `sprite.params.set("u_strength", 0.9f)` in code; a
     sprite with its own params costs a batch flush);
   - a whole tile layer: the Tiled layer property `material` = `material.glow`.
5. **Iterate:** in a dev run, saving the shader rebuilds the material; if it stops compiling, the last good one stays
   and the error is logged.
6. **Whole-screen effects** are a `ShaderEffect` subclass added to the renderer ([Post-Processing](Post-Processing)
   §5).

## With the editor (ember2d-editor)
1. **New Material...** (File menu): a template (Blank, Tint Flash, Outline, or copies of the built-in Dissolve, Scroll
   and Water shaders), a folder (default `materials`) and a name. It writes `<name>.frag` and
   `<name>.material.json`, runs `assetManifest` and opens a **Material** tab.
2. **Open:** **File › Open Material**; **File › Open Built-in Material** (read-only; **Copy as New Material...**
   makes an editable copy); **Edit Material** beside a sprite's `materialId` in the Inspector.
3. **Shaders:** pick the fragment and vertex shader from the game's `shader.*` IDs.
4. **Uniforms:** colours get a colour picker, numbers drag fields. *In the shader but not in the file* lists uniforms
   the shader declares, with **Add**. **Textures** binds extra samplers.
5. **Write GLSL** in your own editor (**Open in External Editor**; set `ui.externalShaderEditor`, for example
   `code -g {file}:{line}`). The tab checks the files every half second and recompiles.
6. **Errors:** the driver's log, one line per error, with **Open at line N**; the preview keeps the last good shader.
7. **Preview:** Play/Pause, a `u_time` slider, zoom, background; subject: the test card, a sprite or atlas region,
   or a tile layer of one of the game's maps.
8. **Save** (`Ctrl+S`). The Scene View draws sprite and tile-layer materials.

The preview compiles with the desktop GL driver; Android GLES can be stricter, so run the game on a device before you
ship a new shader.

## In your game code
Pick the lightest tool that does the job:

| You want | Use | Code |
| --- | --- | --- |
| flash white when hit, outline when selected, recolour a variant | `Sprite` fields | one line, no GLSL |
| dissolve on death, scrolling lava, waving grass, water | a built-in material + params | a few lines |
| your own look on some sprites or tile layers | a custom `*.material.json` | a few lines + GLSL |
| change the whole picture (sepia, CRT, bloom) | a post effect / `ShaderEffect` | a class |

### 1. Sprite effects, no shader code
```java
Sprite s = world.get(enemy, Sprite.class);
s.flash = 1f;                                   // white; fade it yourself, or use kit-common's HitFlash component
s.flashColor.set(1f, 0.2f, 0.2f, 1f);           // red flash
s.outline.set(1f, 1f, 0f, 1f);                  // 1-pixel yellow outline (alpha 0 turns it off)
s.paletteId = "tex.palette.red_slime";          // palette swap; null for the original colours
```

### 2. Built-in materials, driven from code
**Dissolve an enemy when it dies**, then remove it:
```java
Sprite s = world.get(enemy, Sprite.class);
s.materialId = MaterialLibrary.DISSOLVE;                         // "material.dissolve"
s.params.set("u_progress", 0f);
tweens().to(() -> s.params.get("u_progress", 0f), v -> s.params.set("u_progress", v), 1f, 0.6f,
        Interpolation.linear);                                   // the scene's tweens, on game time
timers().after(0.6f, () -> world().destroy(enemy));
```
Or by hand, in a system or `update(delta)`:
```java
progress = Math.min(1f, progress + delta / 0.6f);
s.params.set("u_progress", progress);
if (progress >= 1f) world().destroy(enemy);
```
`s.materialId = null` returns to the plain sprite shader. Other built-ins: `MaterialLibrary.WIND`, `SCROLL`, `WATER`
(their params are listed in [Sprite Materials](Sprite-Materials) §7).

### 3. Your own material
Set it in data (`"materialId": "material.glow"` on a Sprite, or the tile-layer property `material`), or in code:
```java
Sprite gem = world.get(gemEntity, Sprite.class);
gem.materialId = "material.glow";
gem.params.set("u_strength", 0.9f)                       // per-sprite uniform values (floats, vec2-4, Color)
          .set("u_glowColor", new Color(0.4f, 0.8f, 1f, 1f));
```
- **Same values for many sprites:** leave `params` empty and change the material's defaults in its JSON; sprites
  without own params batch together.
- **Extra textures from code** (a render target, a generated noise texture):
  `context.renderer().materialLibrary().setTexture("material.glow", "u_noise", texture);`
- **Animate a value for everyone:** declare `uniform float u_time;` in the shader; the engine sets it.
- **Check compile errors** in code: `context.renderer().materialLibrary().compileLog("material.glow")`.

### 4. Whole-screen effects
```java
PostProcessing post = context.renderer().post();
Vignette v = post.add(new Vignette());
v.intensity = 0.35f;
Sepia sepia = post.add(new Sepia());           // your ShaderEffect subclass, see Post-Processing §5
sepia.enabled = flashback;                      // switch on and off at run time
sepia.amount = 0.5f;                            // every effect has amount 0..1
// exit():  post.clear();
```
A full `ShaderEffect` example (GLSL in a Java text block, `uniforms(shader, context)` per frame) is in
[Post-Processing](Post-Processing#5-your-own-effect). Effects chosen in the editor's Scene Settings are loaded with
the scene file; `post.find(Vignette.class)` gets them from code.

### 5. Render passes: reflections and other two-step effects
```java
WaterReflection reflection = new WaterReflection(context.renderer(), sprites, "water", waterTopY, 0.5f);
context.renderer().addPass(reflection);
// exit(): context.renderer().removePass(reflection);
```

## Practical example: a pulsing gem
`demos/demo-materials` (ember2d-editor) has `material.glow`, `material.outline` and `material.stripe`, and a map
whose `water` layer uses `material.water`.

**No editor:** write `glow.frag` and `glow.material.json` as above, run `assetManifest`, set the gem prefab's
`Sprite.materialId` to `material.glow`, and run the game; edit `u_speed` in the JSON while it runs.

**Editor:** **New Material...** › template *Tint Flash* › name `glow`; add the uniforms `u_glowColor`, `u_strength`
and `u_speed` in the shader (external editor), press **Add** for each in the tab, tune them with the preview subject
set to the gem's texture, `Ctrl+S`; then set `materialId` on the gem in the Inspector and `F5`.

## Common mistakes
| Symptom | Fix |
| --- | --- |
| Black or missing sprite on Android | add `precision mediump float;` under `#ifdef GL_ES`; avoid implicit int/float casts |
| A uniform has no effect | its name differs from the file's key, or the compiler removed an unused uniform |
| Outline or palette swap stops working | with a material, those are off; `flash` still works via `u_flash` |
