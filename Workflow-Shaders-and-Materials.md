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
