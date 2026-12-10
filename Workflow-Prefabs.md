# Workflow: Prefabs

A prefab is a JSON file under `core/assets/prefabs/` that lists an entity's components and their values. Its ID is
its path under `prefabs/` without `.json`: `prefabs/enemy/slime.json` is `enemy/slime`. Scenes, Tiled objects
(their **Class**) and code spawn prefabs by ID. Reference: [Prefabs and Data](Prefabs-and-Data).

## Without the editor
1. **Register your components** once in your `ComponentSetup`, so data can create them:
   ```java
   registry.register(Gunner.class, Gunner::new);
   ```
   An unregistered component works in debug and breaks in the Android release build.
2. **Write the prefab**, `core/assets/prefabs/enemy/slime.json`:
   ```json
   { "version": 1, "components": {
     "Sprite":   { "regionId": "atlas.shooter/slime", "origin": [8, 0], "z": 1 },
     "Collider": { "box": { "x": -0.35, "y": 0, "width": 0.7, "height": 0.6 }, "layer": 1 },
     "Health":   { "max": 3 },
     "Team":     { "id": 2 },
     "HitFlash": {} } }
   ```
   `Vector2` fields take `[x, y]`, `Rectangle` fields `{x, y, width, height}`, colours `"#RRGGBB"`.
3. **Or tune it in the running game:** start a dev run, press **F1**, select a similar entity in the
   **Inspector**, change values live and press **Copy as prefab JSON**. Paste it into the new file.
4. **Register the file:** `./gradlew assetManifest -Pgame=<game>`.
5. **Let Tiled offer it as a class** (optional): `./gradlew :demos:<game>:core:tiledTypes`, then open the generated
   `.tiled-project` in Tiled.
6. **Use it:**
   - code: `context.prefabs().spawn(world, "enemy/slime", x, y)`, with overrides
     `Map.of("Health.max", 6)`;
   - Tiled: an object with **Class** `enemy/slime`; custom properties such as `Health.max = 6` override values;
   - a scene file (ember2d-editor): `"prefab": "enemy/slime"`.
7. **Change the format later** with versions: `prefabs.setVersion(2)` and `prefabs.addMigration(1, json -> ...)`.

Saving a prefab in a dev run changes the entities spawned afterwards.

## With the editor (ember2d-editor)
1. Open the game (**Open ECS World**) and select the **Prefabs** tab.
2. **New...** and type an ID such as `enemy/slime`. The editor creates an empty prefab at the game's prefab version.
   **Duplicate...** copies the selected one (the quickest way to make a variant).
3. In the **Inspector**: **Add Component**, then edit the typed fields. Each field's default is shown dimmed; wrong
   values are red and listed in Problems (for example *prefabs/slime.json: Health.maxx: unknown field*).
4. **Preview** opens the **Prefab Preview** tab, which draws the prefab as the Scene View would.
5. **Save** (`Ctrl+S`). The editor then runs, in one Gradle run, `assetManifest` (after New, Duplicate, Rename or
   Delete), the game's `tiledTypes` task and `componentSchema`, so Tiled and the scene's typed fields know the new
   prefab.
6. **Place it:** in the World tab, add an entity and set its **Prefab**, then drag it in the Scene View. Fields you
   change on the entity are overrides; the rest come from the prefab.
7. **Rename...** changes the ID in every scene file; map objects are listed in Problems to fix in Tiled.
   **Delete...** lists every use first and moves the file to the Recycle Bin.

A file with a lower `version` than the others is marked `[old v1]`: the game loads it only with a migration, which
you write in code.

## In your game code
A prefab is only data; code spawns it, finds it, reads and changes its components, and adds the systems that make
its components do something.

### Your own component, registered once
```java
// core/src/main/java/com/example/forest/Coin.java: plain public fields, settable from prefabs, scenes and Tiled
public final class Coin {
    public int value = 1;
}

// ForestRunComponents.java (made by New Game; config.components = new ForestRunComponents())
public final class ForestRunComponents implements ComponentSetup {
    @Override
    public void register(ComponentRegistry registry) {
        CommonKit.register(registry);                     // Health, Team, Hitbox, Hurtbox, TriggerZone, ...
        registry.register(CameraFollow.class, CameraFollow::new)
                .register(Coin.class, Coin::new);
    }
}
```
Prefab `prefabs/pickup/coin.json`:
```json
{ "version": 1, "components": {
  "Sprite":   { "regionId": "tex.items_coin", "origin": [8, 0] },
  "Collider": { "box": { "x": -0.3, "y": 0, "width": 0.6, "height": 0.6 }, "trigger": true },
  "Coin":     { "value": 5 } } }
```

### Spawn it
```java
int coin = context.prefabs().spawn(world, "pickup/coin", 12f, 3f);                    // x, y in world units
int big  = context.prefabs().spawn(world, "pickup/coin", 14f, 3f, Map.of("Coin.value", 50));   // with overrides
```
Every spawned entity gets a `Transform` at the position; `EntitySpawned(entity, prefab)` is published.

**Spawn when something happens**, for example loot when an enemy dies (kit-common's `Died` event):
```java
context.events().on(Died.class, e -> {
    Transform t = world().get(e.entity(), Transform.class);
    if (t != null && world().hasTag(e.entity(), "enemy")) {
        context().prefabs().spawn(world(), "pickup/coin", t.position.x, t.position.y);
    }
});
```

### Find entities that came from a scene file or a map
```java
int player = world.findByName("Player");       // the Name in the editor, or the Tiled object's name
IntArray enemies = new IntArray();
world.findByTag("enemy", enemies);              // Tags in the editor (tags are not set by Tiled)
IntArray spawned = new MapSpawner(context.prefabs()).spawn(world, map);   // or keep what a spawner returns
```

### Read and change its components
```java
Health hp = world.get(player, Health.class);         // null if it has none; world.has(player, Health.class)
hp.max = 6;
Sprite sprite = world.get(player, Sprite.class);
sprite.flipX = true;
world.get(player, Transform.class).position.set(4f, 2f);   // teleport
world.add(player, new Coin());                        // add a component at run time
world.remove(player, Coin.class);
world.destroy(coin);                                  // remove the entity
```

### Give a component behaviour: a system
```java
final class CoinSystem extends EntitySystem {
    private final int player;
    private int score;

    CoinSystem(World world, int player) {
        super(Phase.UPDATE, world.family(Coin.class, Transform.class));
        this.player = player;
    }

    @Override
    protected void process(int coin, float delta) {
        Vector2 p = world().get(player, Transform.class).position;
        if (world().get(coin, Transform.class).position.dst2(p) < 0.5f) {
            score += world().get(coin, Coin.class).value;
            world().destroy(coin);
        }
    }
}
// in enter():  world.addSystem(new CoinSystem(world, player));
```
(Or use a trigger `Collider` and the `TriggerEntered` event instead of a distance check.)

### Variants: data, not code
Different enemies with the same behaviour are different prefabs (or overrides), not new classes. Write code only for
new behaviour; see [Working Without an Editor](Working-Without-an-Editor#3-custom-enemies-and-behaviour).

## Practical example: a red slime variant
**No editor:** copy `prefabs/enemy/slime.json` to `prefabs/enemy/red_slime.json`, add
`"paletteId": "tex.palette.red_slime"` to `Sprite`, set `"Health": {"max": 6}`, run `assetManifest`, and place it
in Tiled with Class `enemy/red_slime`.

**Editor:** select `enemy/slime` › **Duplicate...** › `enemy/red_slime`, set `Sprite.paletteId` and `Health.max` in
the Inspector, `Ctrl+S`, then add an entity with Prefab `enemy/red_slime` in the World tab and press `F5`.

## Common mistakes
| Symptom | Fix |
| --- | --- |
| "Unknown component" when loading | register it in your `ComponentSetup` |
| Tiled does not list the new prefab | rerun `tiledTypes` (the editor does it after each save) |
| Works on desktop, missing on Android release | the component is not registered, so R8 removed it |
