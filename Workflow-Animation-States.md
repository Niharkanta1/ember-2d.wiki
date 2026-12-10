# Workflow: Animation States (state machines)

An animation state machine (`anim/<name>.asm.json`, manifest type `asm`, ID `asm.<name>`) picks the clip from
**parameters** your code sets (`grounded`, `speedX`, a `hit` trigger). It has states (each plays a clip),
transitions with conditions, and an initial state. Reference: [Animation](Animation#3-the-animation-state-machine).

## Without the editor
1. **Make the clip set first** ([Animations](Workflow-Animations)).
2. **Write the state machine**, `core/assets/anim/frog.asm.json`:
   ```json
   { "version": 1, "clipSet": "anim.frog",
     "parameters": { "grounded": "bool", "speedX": "float", "velY": "float", "hit": "trigger" },
     "initial": "idle",
     "states": {
       "idle": { "clip": "idle" },
       "run":  { "clip": "run", "speed": 0.125, "speedParam": "speedX" },
       "jump": { "clip": "jump" },
       "fall": { "clip": "fall" },
       "hit":  { "clip": "hit", "exitOnFinish": true } },
     "transitions": [
       { "from": "*",    "to": "hit",  "when": "hit", "priority": 10 },
       { "from": "idle", "to": "run",  "when": "grounded && speedX > 0.5" },
       { "from": "run",  "to": "idle", "when": "grounded && speedX <= 0.5" },
       { "from": "*",    "to": "jump", "when": "!grounded && velY > 0" },
       { "from": "*",    "to": "fall", "when": "!grounded && velY <= 0" },
       { "from": "fall", "to": "idle", "when": "grounded" } ] }
   ```
   - **Parameter types:** `bool`, `int`, `float`, `trigger` (true for one evaluation).
   - **Conditions:** `name`, `!name`, `name > 0.5` (`>` `>=` `<` `<=` `==` `!=`), joined by `&&`. Two transitions
     make an "or".
   - **Choosing:** the highest `priority` wins, then file order. `from: "*"` is any state (never re-entering the
     current one). `minTime` and `exitTime` delay a transition; `exitOnFinish` returns to `initial` when a `once`
     clip ends.
3. **Register it:** `./gradlew assetManifest -Pgame=<game>` (ID `asm.frog`).
4. **Put it on the entity:** `"AnimationStateMachine": { "definition": "asm.frog" }` (with an `Animator`).
5. **Add the systems** in this order and set the parameters from code:
   ```java
   AnimationLibrary clips = new AnimationLibrary(context.assets());
   world.addSystem(new AsmSystem(world, new AsmLibrary(context.assets(), clips), context.events()));   // first
   world.addSystem(new AnimationSystem(world, clips, context.events()));                               // then
   ...
   AnimationStateMachine asm = world.get(player, AnimationStateMachine.class);
   asm.setBool("grounded", grounded);
   asm.setFloat("speedX", Math.abs(vx));
   asm.trigger("hit");
   ```
   kit-platformer's `PlatformerSystem` sets `grounded`, `speedX`, `velY` and more by itself when the machine
   declares them.
6. **Check it live:** in a dev run, the F1 **Animation** panel shows the state and lets you change parameters.

## With the editor (ember2d-editor)
1. **File › New Animation...**: pick the clip set and a name. **Create** writes `<name>.asm.json` beside the clip
   set with one state per clip and the first one initial, runs `assetManifest` and opens it.
2. **Parameters:** add each with a name and a type. Renaming one rewrites every condition that uses it.
3. **States:** set each state's **Clip**, **Speed**, **x Param** (`speedParam`) and **Exit** (`exitOnFinish`).
4. **Transitions:** **From** (a state or `*`), **To**, **When** (the condition), **Prio**, **Min t**, **Exit t**.
   The arrows reorder rows; order breaks ties.
5. **The graph** shows states as boxes and transitions as arrows; the initial state has a green border, problems
   are red. Click a box or arrow to select its row; drag boxes to arrange them.
6. **The simulator** runs the machine with the game's `AsmSystem` and `AnimationSystem` at 60 updates a second:
   set the parameters on the left (checkboxes, drag fields, a button per trigger) and watch the state, the clip,
   the last transition and the **Log**. The preview shows the frame the game would draw.
7. **Save** (`Ctrl+S`). A file the game would refuse asks first. Saving while the game runs reloads the machine.

## In your game code
### Systems, in this order
```java
AnimationLibrary clips = new AnimationLibrary(context.assets());
world.addSystem(new PlayerSystem(world, context.input()));   // 1. yours: moves the player and sets parameters
world.addSystem(new AsmSystem(world, new AsmLibrary(context.assets(), clips), context.events()));   // 2.
world.addSystem(new AnimationSystem(world, clips, context.events()));                               // 3.
world.addSystem(sprites);                                                                           // 4.
```
`AsmSystem` reads the parameters in the same frame they were set, so the system that sets them comes before it.
(kit-platformer's `PlatformerSystem` runs in the earlier FIXED phase, so its parameters are always ready.)

### Set parameters, not clips
With a state machine, code never calls `Animator.play`; it describes the entity:
```java
final class PlayerSystem extends EntitySystem {
    private final Input input;

    PlayerSystem(World world, Input input) {
        super(Phase.UPDATE, world.family(PlayerBody.class, AnimationStateMachine.class));
        this.input = input;
    }

    @Override
    protected void process(int e, float delta) {
        PlayerBody body = world().get(e, PlayerBody.class);    // your own movement component
        AnimationStateMachine asm = world().get(e, AnimationStateMachine.class);
        asm.setBool("grounded", body.grounded);
        asm.setFloat("speedX", Math.abs(body.vx));
        asm.setFloat("velY", body.vy);
        if (input.justPressed("attack")) asm.trigger("attack");  // one-shot: cleared after one evaluation
        if (body.vx != 0f) world().get(e, Sprite.class).flipX = body.vx < 0f;   // facing stays when stopped
    }
}
```
Set every parameter every frame (or whenever it changes); a parameter keeps its last value.

### Triggers from anywhere
Damage, pickups and cutscenes can fire triggers through events:
```java
context.events().on(Damaged.class, e -> {              // kit-common
    AnimationStateMachine asm = world().get(e.target(), AnimationStateMachine.class);
    if (asm != null) asm.trigger("hit");
});
```

### React to states
```java
context.events().on(AnimationStateEntered.class, e -> {
    if (e.entity() == player && e.state().equals("attack")) context().audio().play("sfx.swing");
});
// or ask directly
AnimationStateMachine asm = world.get(player, AnimationStateMachine.class);
boolean busy = asm.currentState().equals("attack") && asm.timeInState() < 0.3f;   // block movement mid-swing
```
`AnimationStateExited` fires on leaving a state; `asm.lastTransition()` names the transition taken (handy in logs).

### Gameplay rules vs animation rules
Keep game rules (can the player attack now?) in your system and let the machine only choose what to show. When an
animation must finish before gameplay continues, use `exitOnFinish` in the machine and check
`asm.currentState()` in code, or listen for `AnimationStateExited`.

### Several characters, one machine
Every enemy prefab can point at the same `asm.*` file if their clip sets use the same clip names; each entity has
its own parameters and state.

## Practical example: jump and fall
**No editor:** add `"velY": "float"` to `parameters`, states `jump` and `fall`, and the transitions
`!grounded && velY > 0` → `jump`, `!grounded && velY <= 0` → `fall`, `grounded` from `fall` → `idle`. Set `velY`
from the body's velocity each step (or let kit-platformer do it), and press F1 › Animation to check.

**Editor:** open `frog.asm.json`, add the `velY` float, add the two states and three transitions, then in the
simulator untick `grounded` and drag `velY` from 3 to −3: the graph goes `idle → jump → fall`; tick `grounded` and
it returns to `idle`. Save and press `F5`.

## Common mistakes
| Symptom | Fix |
| --- | --- |
| The clip never changes | add `AsmSystem` before `AnimationSystem`; set the parameters every step |
| `has no parameter "x"` | declare it under `parameters` |
| Two transitions fight | give the important one a higher `priority`, or reorder |
