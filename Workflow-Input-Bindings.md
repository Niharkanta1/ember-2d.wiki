# Workflow: Input Bindings

Games read **named actions and axes** (`jump`, `move`), never raw keys. The names and their keys, mouse buttons,
gamepad and touch inputs are in `core/assets/input.json` (manifest ID `input`), grouped in **contexts** (`gameplay`,
`ui`...), with optional on-screen **touch controls**. Reference: [Input](Input).

## Without the editor
1. **Write** `core/assets/input.json`:
   ```json
   { "version": 1, "contexts": {
       "gameplay": {
         "actions": { "jump": ["SPACE", "W", "PAD_A"], "dash": ["L_SHIFT", "PAD_X"], "pause": ["ESCAPE", "BACK"] },
         "axes": { "move": { "left": ["A", "LEFT", "PAD_LSTICK_LEFT"], "right": ["D", "RIGHT", "PAD_LSTICK_RIGHT"],
                             "up": ["W", "UP"], "down": ["S", "DOWN"] } } },
       "ui": {
         "actions": { "ui_confirm": ["ENTER", "SPACE"], "ui_back": ["ESCAPE", "BACK"] },
         "axes": { "ui_nav": { "left": ["LEFT"], "right": ["RIGHT"], "up": ["UP"], "down": ["DOWN"] } } } },
     "touchControls": {
       "opacity": 0.35,
       "joystick": { "axis": "move", "mode": "floating", "radius": 52, "deadZone": 0.2 },
       "buttons": [ { "action": "jump", "label": "A", "x": 60, "y": 60, "radius": 32 } ] } }
   ```
   - Bindings are libGDX key names in upper case, `MOUSE_LEFT`..., touch gestures (`TAP`, `SWIPE_LEFT`...) and pad
     inputs (`PAD_A`, `PAD_LSTICK_LEFT`...).
   - A 2D axis has `left`/`right`/`up`/`down`; a 1D axis `negative`/`positive`. Names are unique across contexts.
   - Touch positions are in dp; a button's `x` is measured from the right, a negative `y` from the top.
2. **Register and name it:** it is in the manifest as `input` (run `assetManifest`), and the game config says
   `config.inputBindings = "input";` (new games already do).
3. **Read it in code:**
   ```java
   Input input = context.input();
   if (input.justPressed("jump")) { ... }
   Vector2 move = input.axis2("move", tmp);      // length <= 1, y up
   input.pushContext("ui");                      // a menu opens; popContext() when it closes
   ```
   Kits read fixed names: kit-platformer `move`, `jump`, `dash`; the UI `ui_nav`, `ui_confirm`, `ui_back`.
4. The file is checked at boot and every problem is listed with its path; saving it in a dev run reloads the
   bindings. Players can rebind in the game with `RebindMenu`.

## With the editor (ember2d-editor)
1. **Open:** **File › Open Input Bindings**, or double-click `input.json` in the Assets panel.
2. **Contexts:** **+ Context** adds one; right-click its header to rename or remove it. `gameplay` is always there.
3. **Actions and axes:** the **+** after **Actions** or **Axes** adds one; a 2D axis has left/right/up/down and
   **Normalize diagonals**. Right-click to **Rename...** (touch controls that use the name follow), **Move to
   context** or **Remove**.
4. **Bindings:** click **+** after an action or direction and pick a key, mouse, pad or touch input from the list, or
   press **Listen...** and then the key. A binding in yellow is used twice in the same context.
5. **Touch controls** (right side): turn **On-screen touch controls** on, choose a Joystick or D-pad for the stick,
   an aim stick with an optional fire action, and up to eight buttons. The **Preview** shows them on a phone
   (landscape or portrait), a small phone or a tablet with the safe area shaded; drag a control to move it.
6. **Gestures:** tap, double-tap, long-press and swipe thresholds.
7. **Checks:** what the game's loader would report, duplicate bindings, controls off the safe area or overlapping.
   **Save** stays off while the game would refuse the file; `Ctrl+S` saves; a running game reloads the bindings.

## In your game code
The same code works for keyboard, mouse, gamepad, touch gestures and on-screen buttons, because it only uses the
names from `input.json`.

### Where to read input
**In a system** (preferred for anything that moves entities):
```java
final class PlayerSystem extends EntitySystem {
    private final Input input;
    private final Vector2 move = new Vector2();          // reused, no garbage per frame

    PlayerSystem(World world, Input input) {
        super(Phase.UPDATE, world.family(Player.class, Transform.class));
        this.input = input;
    }

    @Override
    protected void process(int e, float delta) {
        input.axis2("move", move);                        // -1..1 each, length <= 1, y up
        Transform t = world().get(e, Transform.class);
        t.position.mulAdd(move, 5f * delta);              // 5 units a second
        if (input.justPressed("attack")) attack(e);
    }
}
// enter():  world.addSystem(new PlayerSystem(world, context.input()));
```
**In the scene's `update`** for scene-level keys (pause, restart, open the map):
```java
if (context().input().justPressed("pause")) openPause();
```
Or use a kit that reads the standard names for you: kit-platformer (`move`, `jump`, `dash`, set per body with
`PlatformerBody.moveAxis` / `jumpAction`) and kit-topdown.

### The reading calls
```java
input.pressed("fire")            // held this frame: automatic fire, holding a shield
input.justPressed("jump")        // the frame it went down: jump, open a menu
input.justReleased("jump")       // the frame it came up: variable jump height, release a charged shot
input.heldTime("charge")         // seconds held: charge attacks
input.axis("zoom")               // a 1D axis (negative/positive), -1..1
input.axis2("aim", tmp)          // a 2D axis: sticks, WASD, arrows, the on-screen joystick
input.pointerWorld(tmp)          // mouse / first touch in world units: aim at the cursor, click on entities
input.gamepadConnected()         // show pad button hints instead of keys
input.vibrate(80)                // phones (respects the haptics setting)
```
Example: a charged shot (`heldTime` is 0 once the input is up, so keep the last value while it is held):
```java
if (input.pressed("fire")) {
    charge = Math.min(1f, input.heldTime("fire") / 1.5f);   // 0..1 over 1.5 s
} else if (input.justReleased("fire")) {
    shoot(charge);
    charge = 0f;
}
```

Example: aim at the mouse or touch.
```java
Vector2 target = input.pointerWorld(tmp);
Vector2 from = world().get(player, Transform.class).position;
float angle = MathUtils.atan2(target.y - from.y, target.x - from.x);
```

### Contexts: menus, dialogs, vehicles
```java
input.pushContext("ui");      // a menu opens: gameplay actions whose keys the menu uses are hidden
...
input.popContext();           // closing it brings gameplay back
input.pushContext("vehicle"); // a different control set while driving
```
- Push in the place that opens the menu and pop where it closes; pop what you pushed in the scene's `exit()` (the
  stack lives across scenes).
- Touch buttons show only while their context is on top, so they hide in menus automatically.
- `context.events().on(InputContextChanged.class, e -> ...)` tells you when the top context changes.

### Let players rebind
```java
List<RebindMenu.Entry> controls = List.of(
        RebindMenu.action("jump", "Jump"), RebindMenu.action("dash", "Dash"),
        RebindMenu.axis("move", "left", "Left"), RebindMenu.axis("move", "right", "Right"));
menu.add("Controls", () -> RebindMenu.open(ui(), controls, context()::saveSettings));   // saved for next start
```
Or in code: `input.rebindAction("jump", List.of("K", "PAD_A"))`, `input.resetBinding("jump")`,
`input.resetAllBindings()`, then `context.saveSettings()`. Show the current keys with `input.actionInputs("jump")`.

### Touch-only tweaks
`input.setTouchButtonVisible("dash", false)` hides a button until the ability is unlocked;
`TouchLayoutEditor.open(ui(), input, context()::saveSettings)` lets players move and resize the on-screen controls.

## Practical example: walk, jump and dash with touch buttons
`demos/demo-input` (ember2d-editor) is a dot that walks (`move`), dashes (`dash`) and jumps (`jump`), and lists the
current bindings on screen.

**No editor:** add `"dash": ["L_SHIFT", "PAD_X"]` to `gameplay.actions` in `input.json`, add a touch button
`{ "action": "dash", "label": "B", "x": 140, "y": 60, "radius": 32 }`, then in code
`if (input.justPressed("dash")) dash();`. Run with F5 or `desktop:run` and press Shift.

**Editor:** open the Input tab, **+** after Actions › `dash`, **+** › **Listen...** › press Shift, **+** › `PAD_X`;
under Buttons add one for `dash` and drag it beside the jump button in the *Phone (landscape)* preview until no
overlap warning remains; `Ctrl+S`. While the demo runs, its bindings list updates within half a second.

## Common mistakes
| Symptom | Fix |
| --- | --- |
| "Unknown input action" | the name is not bound; guard optional actions with `hasAction` |
| Menu keys do nothing after a scene change | pop the input contexts you pushed in the scene's `exit()` |
| A touch button sits under the notch | move it inside the safe area (the editor's preview shows it) |
