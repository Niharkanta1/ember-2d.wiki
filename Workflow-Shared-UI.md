# Workflow: A Shared HUD and Pause Menu

Every Ember2D scene owns its UI: `ui()` is created when the scene first uses it and thrown away when the scene exits,
together with the scene's world, timers and event subscriptions. That keeps scenes independent (no menu left
listening to a level that is gone), but it means **the UI must not be written inside each scene**. Write it once as
classes and let every scene create them with one line, the way Godot reuses a saved HUD scene and Unity a UI prefab.

This page builds a small game, *Forest Run*, with two levels (`ForestScene`, `CaveScene`) that share:
- a **HUD**: score, a health bar, and a message in the middle of the screen;
- **events**: a coin pickup raises the score, damage updates and flashes the bar, death shows *Game over*;
- a **pause menu**: Resume, Restart level, Quit to title (with a confirmation), over the frozen level;
- the **score and health carried** from the forest into the cave.

It shows both ways to build the UI: in code (both repositories) and with layout files made in the editor
(ember2d-editor). The two scene classes are the same for both.

| File | What | Changes per level? |
| --- | --- | --- |
| `Run.java`, `CoinCollected.java`, `Coin.java` | the run's data and the coin event | no |
| `GameUi.java` | the game's skin, in one place | no |
| `GameHud.java` | the HUD and its events | no |
| `PauseMenu.java` | the pause overlay | no |
| `Level.java` | the gameplay both levels share (map, player, systems) | no |
| `ForestScene.java`, `CaveScene.java` | which map, which music, where the exit leads | **yes**: a few lines each |

All code on this page compiles against the current engine; the two layout files pass the engine's layout checker.

## 1. Input
The pause key and the menu keys, in `core/assets/input.json` (see [Input Bindings](Workflow-Input-Bindings)). Pause is
also in `ui_back`, so the same key closes the menu:
```json
{ "version": 1, "contexts": {
    "gameplay": {
      "actions": { "jump": ["SPACE", "PAD_A"], "pause": ["P", "PAD_START"] },
      "axes": { "move": { "left": ["A", "LEFT", "PAD_LSTICK_LEFT"], "right": ["D", "RIGHT", "PAD_LSTICK_RIGHT"],
                          "up": ["W", "UP"], "down": ["S", "DOWN"] } } },
    "ui": {
      "actions": { "ui_confirm": ["ENTER", "SPACE", "PAD_A"], "ui_back": ["ESCAPE", "BACK", "P", "PAD_B", "PAD_START"] },
      "axes": { "ui_nav": { "left": ["LEFT", "A"], "right": ["RIGHT", "D"], "up": ["UP", "W"], "down": ["DOWN", "S"] } } } },
  "touchControls": {
    "buttons": [ { "action": "pause", "label": "II", "x": 48, "y": -48, "radius": 24 } ] } }
```

## 2. Data shared by both versions
`Run` is the state that moves from one level to the next. Scenes are plain objects, so it is passed to each scene's
constructor (use [saves](Saves-Settings-and-World-Flags) for state that must survive quitting the game):
```java
package com.example.forest;

/** What carries over from one level to the next: passed to each scene's constructor. */
public final class Run {
    public int score;
    public int health = -1;   // -1: start full

    public Run copy() {
        Run r = new Run();
        r.score = score;
        r.health = health;
        return r;
    }
}
```

The game's own event and the coin component (register `Coin` in the game's `ComponentSetup`, see
[Prefabs](Workflow-Prefabs#in-your-game-code)):
```java
package com.example.forest;

/** Published by the game when the player picks up a coin. */
public record CoinCollected(int value) {
}

package com.example.forest;

public final class Coin {
    public int value = 1;
}
```

`Damaged` and `Died` come from kit-common's `HealthSystem` (`core/build.gradle`: `api project(':kits:kit-common')`).

## 3. Without the editor: the UI in code
Works in both repositories.

### The skin, once
```java
package com.example.forest;

import com.badlogic.gdx.graphics.g2d.BitmapFont;
import dev.ember2d.assets.Assets;
import dev.ember2d.ui.Ui;
import dev.ember2d.ui.UiSkins;

/** The game's look, in one place. */
public final class GameUi {
    private GameUi() {
    }

    /** Sets the skin on a scene's UI; call it before creating widgets. */
    public static Ui styled(Ui ui, Assets assets) {
        ui.setSkin(UiSkins.pixel(assets.get("font.pixel", BitmapFont.class)), true);
        return ui;
    }
}
```

### GameHud
Built in the scene's `enter()`. Its event subscriptions are made while the scene is active, so the engine cancels them
when the scene exits; its widgets go with the scene's UI. Nothing to clean up.
```java
package com.example.forest;

import com.badlogic.gdx.graphics.Color;
import com.badlogic.gdx.scenes.scene2d.actions.Actions;
import com.badlogic.gdx.scenes.scene2d.ui.Label;
import com.badlogic.gdx.scenes.scene2d.ui.Table;
import dev.ember2d.app.EngineContext;
import dev.ember2d.ecs.World;
import dev.ember2d.kit.common.Damaged;
import dev.ember2d.kit.common.Died;
import dev.ember2d.kit.common.Health;
import dev.ember2d.ui.HudBar;
import dev.ember2d.ui.HudCounter;
import dev.ember2d.ui.Ui;

/**
 * The in-game HUD: score, health bar and a centre message. Build it in a scene's enter(); it is removed with the
 * scene's UI, and its event subscriptions end with the scene.
 */
public final class GameHud {
    private final World world;
    private final int player;
    private final Run run;
    private final HudCounter score;
    private final HudBar health;
    private final Label message;

    public GameHud(Ui ui, EngineContext context, World world, int player, Run run) {
        this.world = world;
        this.player = player;
        this.run = run;

        score = new HudCounter(ui.skin(), "Score", null);
        health = new HudBar(ui.skin());
        message = new Label("", ui.skin(), "title");

        Table top = new Table();
        top.add(score).left().padRight(12f);
        top.add(health).width(60f);
        Table root = ui.root();
        root.top().left().pad(6f);
        root.add(top).left().row();
        root.add(message).expand().center();

        score.setValue(run.score);
        refreshHealth();

        // Subscriptions made while a scene is active end with that scene: no cleanup code.
        context.events().on(CoinCollected.class, e -> {
            run.score += e.value();
            score.setValue(run.score);
            score.clearActions();
            score.setOrigin(score.getWidth() / 2f, score.getHeight() / 2f);
            score.setTransform(true);
            score.addAction(Actions.sequence(Actions.scaleTo(1.3f, 1.3f, 0.06f), Actions.scaleTo(1f, 1f, 0.12f)));
        });
        context.events().on(Damaged.class, e -> {
            if (e.target() == player) {
                refreshHealth();
                health.setColor(Color.RED);
                health.addAction(Actions.color(Color.WHITE, 0.3f));
            }
        });
        context.events().on(Died.class, e -> {
            if (e.entity() == player) {
                show("Game over");
            }
        });
    }

    /** Shows a line in the middle of the screen; an empty text hides it. */
    public void show(String text) {
        message.setText(text);
    }

    /** Reads the player's Health; call it after healing too. */
    public void refreshHealth() {
        Health hp = world.get(player, Health.class);
        if (hp != null) {
            int current = hp.current < 0 ? hp.max : hp.current;
            run.health = current;
            health.setValue(current / (float) hp.max);
        }
    }
}
```

### PauseMenu
An **overlay inside the level scene**, not a pushed scene: only the top scene of the stack is drawn, so a pushed
pause scene would hide the level. The overlay pauses game time (the world stops, the UI keeps running on real time),
pauses the music and pushes the `ui` input context so the arrows drive the menu instead of the player.
```java
package com.example.forest;

import com.badlogic.gdx.graphics.Color;
import com.badlogic.gdx.scenes.scene2d.ui.Label;
import com.badlogic.gdx.scenes.scene2d.ui.Table;
import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Transition;
import dev.ember2d.ui.ConfirmDialog;
import dev.ember2d.ui.MenuList;
import dev.ember2d.ui.Ui;

/**
 * A pause overlay over the running level: stops game time and music, hands the keys to the menu, and gives them
 * back on close. Call update() from the scene's update() and close() from its exit().
 */
public final class PauseMenu {
    private final Ui ui;
    private final EngineContext context;
    private final Runnable restart;
    private Table overlay;

    public PauseMenu(Ui ui, EngineContext context, Runnable restart) {
        this.ui = ui;
        this.context = context;
        this.restart = restart;
    }

    /** Opens on the "pause" action; call it every frame. */
    public void update() {
        if (overlay == null && context.input().justPressed("pause")) {
            open();
        }
    }

    public boolean isOpen() {
        return overlay != null;
    }

    public void open() {
        if (overlay != null) {
            return;
        }
        context.time().setPaused(true);
        context.audio().pauseMusic();
        context.input().pushContext("ui");     // menus read ui_nav, ui_confirm, ui_back

        overlay = new Table();
        overlay.setFillParent(true);
        overlay.setBackground(ui.skin().newDrawable("white", new Color(0f, 0f, 0f, 0.6f)));   // dims the level

        Table panel = new Table();
        panel.setBackground(ui.skin().getDrawable("panel"));
        panel.pad(8f);
        panel.add(new Label("Paused", ui.skin(), "title")).padBottom(6f).row();
        MenuList menu = new MenuList(ui);
        menu.add("Resume", this::close);
        menu.add("Restart level", () -> {
            close();
            restart.run();
        });
        menu.add("Quit to title", () -> ConfirmDialog.show(ui, "Quit to the title?", "Yes", "No",
                () -> {
                    close();
                    context.scenes().replace(new TitleScene(), Transition.fade(0.4f));
                }));
        menu.onBack(this::close);                // Escape, Android Back, pad B
        panel.add(menu);
        overlay.add(panel);
        ui.stage().addActor(overlay);
        menu.focus(0);
    }

    /** Closes the overlay and gives time, music and keys back. Safe to call when closed. */
    public void close() {
        if (overlay == null) {
            return;
        }
        overlay.remove();
        overlay = null;
        context.input().popContext();
        context.audio().resumeMusic();
        context.time().setPaused(false);
    }
}
```

## 4. With the editor: the UI as layout files (ember2d-editor)
The look moves into two `.ui.json` files you edit visually; the classes keep only the data and the events. Their
constructors and methods are the same as in section 3, so **the scenes do not change**.

### Make the layouts in the editor
1. **File › New UI Layout...** › template **HUD** › name `hud`. In the UI Layout tab:
   - keep or add a **Label** named `score` and a **ProgressBar** named `health` (the names are what the code finds);
   - add a **Label** named `message`, style `title`, empty text, **Visible** off, with a cell that expands in X and Y
     and aligns to the centre;
   - check it on the *Phone* profile (notch) and `Ctrl+S`.
2. **File › New UI Layout...** › template **Menu** › name `pause`. Name the Menu `menu`, give it three TextButtons
   with the events `resume`, `restart` and `quit`, and set the Menu's **Back** event to `resume`. Tick **Interact**,
   press the buttons and watch the events in the **Events** list. `Ctrl+S`.
3. The editor runs `assetManifest`: the layouts are `ui.hud` and `ui.pause`.

### Or write them by hand
`core/assets/ui/hud.ui.json`:
```json
{
  "version": 1,
  "skin": {"pixel": "font.pixel"},
  "root": {
    "type": "Table",
    "name": "hud",
    "pad": 6,
    "align": "topLeft",
    "children": [
      {
        "type": "Container",
        "name": "bar",
        "background": "panel",
        "pad": 4,
        "child": {
          "type": "Table",
          "name": "row",
          "children": [
            {"type": "Label", "name": "score_label", "text": "Score", "cell": {"padRight": 4}},
            {"type": "Label", "name": "score", "text": "0", "cell": {"width": 32, "align": "left", "padRight": 8}},
            {"type": "ProgressBar", "name": "health", "min": 0, "max": 3, "step": 1, "value": 3,
             "cell": {"width": 60}}
          ]
        },
        "cell": {"align": "left", "row": true}
      },
      {
        "type": "Label",
        "name": "message",
        "style": "title",
        "text": "",
        "visible": false,
        "cell": {"expandX": true, "expandY": true, "align": "center"}
      }
    ]
  }
}
```

`core/assets/ui/pause.ui.json`:
```json
{
  "version": 1,
  "skin": {"pixel": "font.pixel"},
  "root": {
    "type": "Table",
    "name": "pause",
    "children": [
      {
        "type": "Container",
        "name": "panel",
        "background": "panel",
        "pad": 8,
        "fill": true,
        "child": {
          "type": "Table",
          "name": "column",
          "children": [
            {"type": "Label", "name": "title", "style": "title", "text": "Paused", "cell": {"padBottom": 6, "row": true}},
            {
              "type": "Menu",
              "name": "menu",
              "back": "resume",
              "items": [
                {"type": "TextButton", "name": "resume", "text": "Resume", "event": "resume"},
                {"type": "TextButton", "name": "restart", "text": "Restart level", "event": "restart"},
                {"type": "TextButton", "name": "quit", "text": "Quit to title", "event": "quit"}
              ]
            }
          ]
        },
        "cell": {"width": 140}
      }
    ]
  }
}
```

Then `./gradlew assetManifest -Pgame=<game>`. (Use `{"key": "hud.score"}` instead of plain text for translated
texts, see [Localisation](Localisation).)

### GameHud from the layout
```java
package com.example.forest;

import com.badlogic.gdx.graphics.Color;
import com.badlogic.gdx.scenes.scene2d.actions.Actions;
import com.badlogic.gdx.scenes.scene2d.ui.Label;
import com.badlogic.gdx.scenes.scene2d.ui.ProgressBar;
import dev.ember2d.app.EngineContext;
import dev.ember2d.ecs.World;
import dev.ember2d.kit.common.Damaged;
import dev.ember2d.kit.common.Died;
import dev.ember2d.kit.common.Health;
import dev.ember2d.ui.Ui;
import dev.ember2d.ui.UiLayout;
import dev.ember2d.ui.UiLayouts;

/** The HUD from ui/hud.ui.json: the look is in the file, the data in this class. */
public final class GameHud {
    private final World world;
    private final int player;
    private final Run run;
    private final Label score;
    private final ProgressBar health;
    private final Label message;

    public GameHud(Ui ui, EngineContext context, World world, int player, Run run) {
        this.world = world;
        this.player = player;
        this.run = run;

        UiLayouts layouts = new UiLayouts(context.assets(), ui, context.strings(), context.events());
        UiLayout hud = layouts.load("ui.hud");
        ui.root().add(hud.root()).grow();
        score = hud.find("score", Label.class);
        health = hud.find("health", ProgressBar.class);
        message = hud.find("message", Label.class);

        score.setText(Integer.toString(run.score));
        refreshHealth();

        context.events().on(CoinCollected.class, e -> {
            run.score += e.value();
            score.setText(Integer.toString(run.score));
        });
        context.events().on(Damaged.class, e -> {
            if (e.target() == player) {
                refreshHealth();
                health.setColor(Color.RED);
                health.addAction(Actions.color(Color.WHITE, 0.3f));
            }
        });
        context.events().on(Died.class, e -> {
            if (e.entity() == player) {
                show("Game over");
            }
        });
    }

    public void show(String text) {
        message.setText(text);
        message.setVisible(!text.isEmpty());
    }

    public void refreshHealth() {
        Health hp = world.get(player, Health.class);
        if (hp != null) {
            int current = hp.current < 0 ? hp.max : hp.current;
            run.health = current;
            health.setRange(0f, hp.max);
            health.setValue(current);
        }
    }
}
```

### PauseMenu from the layout
The buttons publish `UiLayoutEvent`s on the event bus; the menu answers the ones from `ui.pause`. The layout's
root fills the screen; dim the level behind it with
`((Table) overlay).setBackground(ui.skin().newDrawable("white", new Color(0f, 0f, 0f, 0.6f)))` if you like.
```java
package com.example.forest;

import com.badlogic.gdx.scenes.scene2d.Actor;
import com.badlogic.gdx.scenes.scene2d.ui.Table;
import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Transition;
import dev.ember2d.ui.ConfirmDialog;
import dev.ember2d.ui.MenuList;
import dev.ember2d.ui.Ui;
import dev.ember2d.ui.UiLayout;
import dev.ember2d.ui.UiLayoutEvent;
import dev.ember2d.ui.UiLayouts;

/** The pause overlay from ui/pause.ui.json; same use as the code version. */
public final class PauseMenu {
    private final Ui ui;
    private final EngineContext context;
    private final Runnable restart;
    private final UiLayouts layouts;
    private Actor overlay;

    public PauseMenu(Ui ui, EngineContext context, Runnable restart) {
        this.ui = ui;
        this.context = context;
        this.restart = restart;
        this.layouts = new UiLayouts(context.assets(), ui, context.strings(), context.events());
        context.events().on(UiLayoutEvent.class, e -> {
            if (!e.layout().equals("ui.pause")) {
                return;
            }
            switch (e.event()) {
                case "resume" -> close();
                case "restart" -> {
                    close();
                    restart.run();
                }
                case "quit" -> ConfirmDialog.show(ui, "Quit to the title?", "Yes", "No", () -> {
                    close();
                    context.scenes().replace(new TitleScene(), Transition.fade(0.4f));
                });
                default -> { }
            }
        });
    }

    public void update() {
        if (overlay == null && context.input().justPressed("pause")) {
            open();
        }
    }

    public boolean isOpen() {
        return overlay != null;
    }

    public void open() {
        if (overlay != null) {
            return;
        }
        context.time().setPaused(true);
        context.audio().pauseMusic();
        context.input().pushContext("ui");
        UiLayout pause = layouts.load("ui.pause");      // new widgets each time it opens
        overlay = pause.root();
        ((Table) overlay).setFillParent(true);
        ui.stage().addActor(overlay);
        pause.find("menu", MenuList.class).focus(0);
    }

    public void close() {
        if (overlay == null) {
            return;
        }
        overlay.remove();
        overlay = null;
        context.input().popContext();
        context.audio().resumeMusic();
        context.time().setPaused(false);
    }
}
```

## 5. The two scenes (both versions)
The gameplay both levels share, from [Tilemaps](Workflow-Tilemaps#a-complete-level-scene), plus the coin pickup
that publishes `CoinCollected`:
```java
package com.example.forest;

import com.badlogic.gdx.math.Rectangle;
import dev.ember2d.app.EngineContext;
import dev.ember2d.camera.CameraFollow;
import dev.ember2d.camera.CameraFollowSystem;
import dev.ember2d.collision.Collision;
import dev.ember2d.collision.CollisionSystem;
import dev.ember2d.collision.TriggerEntered;
import dev.ember2d.data.MapSpawner;
import dev.ember2d.ecs.World;
import dev.ember2d.kit.common.Health;
import dev.ember2d.kit.common.HealthSystem;
import dev.ember2d.kit.common.HitSystem;
import dev.ember2d.render.SpriteRenderSystem;
import dev.ember2d.tilemap.TileMap;
import dev.ember2d.tilemap.TileMapRenderer;

/** The gameplay both levels share (see the Tilemaps workflow): returns the player. */
final class Level {
    private Level() {
    }

    static int build(EngineContext context, World world, String mapId, Run run) {
        TileMap map = TileMap.load(context.assets(), mapId, context.renderer().pixelsPerUnit());
        SpriteRenderSystem sprites = new SpriteRenderSystem(world, context.renderer(), context.assets(),
                context.time());
        new TileMapRenderer(map, context.renderer(), context.time()).attachTo(sprites);
        Collision collision = new Collision(world, context.events());
        collision.addTileGrid(map.collision(), 0);
        new MapSpawner(context.prefabs()).spawn(world, map);
        int player = world.findByName("player");
        Health hp = world.get(player, Health.class);
        if (hp != null && run.health > 0) {
            hp.current = run.health;               // health carries over between levels
        }
        world.addSystem(new CollisionSystem(world, collision));
        HealthSystem health = new HealthSystem(world, context.events());   // publishes Damaged and Died
        world.addSystem(health);
        world.addSystem(new HitSystem(world, health));                     // Hitbox meets Hurtbox: damage
        world.addSystem(new CameraFollowSystem(world, context.renderer().camera(), context.time()));
        world.addSystem(sprites);
        CameraFollow follow = world.add(world.create(), new CameraFollow());
        follow.target = world.ref(player);
        follow.bounds = map.bounds(new Rectangle());

        // coins: trigger colliders with a Coin component
        context.events().on(TriggerEntered.class, e -> {
            Coin coin = world.get(e.trigger(), Coin.class);
            if (coin != null && e.actor() == player) {
                context.events().publish(new CoinCollected(coin.value));
                context.audio().play("sfx.coin");
                world.destroy(e.trigger());
            }
        });
        return player;
    }
}
```

**ForestScene**: the UI is three lines, the rest is what makes this level different.
```java
package com.example.forest;

import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Scene;
import dev.ember2d.app.Transition;
import dev.ember2d.collision.TriggerEntered;
import dev.ember2d.kit.common.Died;

public final class ForestScene extends Scene {
    private final Run run;
    private GameHud hud;
    private PauseMenu pause;

    public ForestScene(Run run) {
        this.run = run;
    }

    @Override
    protected String assetGroup() {
        return "forest";
    }

    @Override
    protected void enter(EngineContext context) {
        int player = Level.build(context, world(), "map.forest", run);
        context.audio().playMusic("music.forest", 1f);

        GameUi.styled(ui(), context.assets());
        hud = new GameHud(ui(), context, world(), player, run);
        Run atStart = run.copy();              // "Restart level" goes back to this
        pause = new PauseMenu(ui(), context, () -> context.scenes().replace(new ForestScene(atStart.copy())));

        // this level's own rules
        context.events().on(TriggerEntered.class, e -> {
            if (e.actor() == player && world().hasTag(e.trigger(), "exit")) {
                context().scenes().replace(new CaveScene(run), Transition.fade(0.5f));
            }
        });
        context.events().on(Died.class, e -> {
            if (e.entity() == player) {
                timers().after(2f, () -> context().scenes().replace(new ForestScene(new Run())));
            }
        });
    }

    @Override
    protected void update(float delta) {
        pause.update();
    }

    @Override
    protected void exit() {
        pause.close();
    }
}
```

**CaveScene**: the same UI lines; at its exit the HUD shows a message, then the game returns to the title.
```java
package com.example.forest;

import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Scene;
import dev.ember2d.app.Transition;
import dev.ember2d.collision.TriggerEntered;

public final class CaveScene extends Scene {
    private final Run run;
    private PauseMenu pause;

    public CaveScene(Run run) {
        this.run = run;
    }

    @Override
    protected String assetGroup() {
        return "cave";
    }

    @Override
    protected void enter(EngineContext context) {
        int player = Level.build(context, world(), "map.cave", run);
        context.audio().playMusic("music.cave", 1f);

        GameUi.styled(ui(), context.assets());
        GameHud hud = new GameHud(ui(), context, world(), player, run);
        Run atStart = run.copy();              // "Restart level" goes back to this
        pause = new PauseMenu(ui(), context, () -> context.scenes().replace(new CaveScene(atStart.copy())));

        context.events().on(TriggerEntered.class, e -> {
            if (e.actor() == player && world().hasTag(e.trigger(), "exit")) {
                hud.show("You escaped! Score " + run.score);
                timers().after(2f, () -> context().scenes().replace(new TitleScene(), Transition.fade(0.5f)));
            }
        });
    }

    @Override
    protected void update(float delta) {
        pause.update();
    }

    @Override
    protected void exit() {
        pause.close();
    }
}
```

A third level is another small scene class: its map, its music, where its exit goes.

## 6. How it fits together
- **Order in `enter`:** gameplay first (the HUD needs the player), then `GameUi.styled(...)` before any widget, then
  the HUD and the pause menu.
- **Clean-up is automatic** for widgets, timers and `context.events().on(...)` subscriptions made while the scene is
  active. What is *not* per scene: paused time, paused music and the input context stack. That is why
  `PauseMenu.close()` restores them and every scene calls it in `exit()`.
- **The UI runs on real time,** so the menu works while the game is paused; `timers()` and `tweens()` run on game
  time and stop with it.
- **Restart:** `context.scenes().restart()` would re-enter the same scene object, keeping coins collected before the
  restart. The scenes therefore replace themselves with a new scene built from a copy of `Run` taken at the start.
- **Events instead of polling:** the HUD changes only when `CoinCollected`, `Damaged` or `Died` arrives. Code that
  changes health without damage (healing, a checkpoint) calls `hud.refreshHealth()`.
- **Same names, both ways:** the code and the layout versions have the same constructors and methods, so a game can
  start with the code version and switch to layout files later without touching the scenes.

## 7. Other ways to share UI
| Way | Good for | Watch out |
| --- | --- | --- |
| **UI classes created by each scene** (this page) | most games | each scene adds three lines |
| **An abstract `LevelScene` base class** holding the HUD, pause menu and gameplay; levels override `mapId()` and `next()` | many levels that differ only in data | the base class grows; prefer the classes above inside it |
| **One long-lived scene** that swaps levels or rooms inside it ([Tiled worlds and `RoomRunner`](Workflow-Tilemaps#several-rooms-a-tiled-world-ember2d-editor-only)) | Metroidvania-style worlds | the HUD is built once and never rebuilt; level state is yours to reset |
| **A pushed scene** (`context.scenes().push(new InventoryScene(run))`) | full-screen screens: inventory, world map, shop | the level below is not drawn and does not update until `pop()` |

## Common mistakes
| Symptom | Fix |
| --- | --- |
| Widgets draw as black boxes | call `GameUi.styled(ui(), assets)` before creating the HUD |
| The arrow keys do nothing in the menu | the `ui` context needs `ui_nav`, `ui_confirm` and `ui_back` (section 1); the menu pushes it |
| The next level starts paused or menu keys stay active | call `pause.close()` in every scene's `exit()` |
| The HUD shows the old score after a level change | pass the same `Run` to the next scene, and read it in the HUD's constructor |
| `UI layout ui.hud has no widget named "score"` | the widget's Name in the layout differs from the code |
| The pause screen hides the level | it was pushed as a scene; make it an overlay in the level's UI |
