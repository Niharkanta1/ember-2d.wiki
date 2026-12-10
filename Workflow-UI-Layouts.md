# Workflow: UI Layouts

Game UI is libGDX **Scene2D.ui** with Ember2D's conventions (`Ui`, `UiSkins.pixel`, `MenuList`, `HudBar`...).
Reference: [UI](UI). There are two ways to build a screen:

- **In code** (both repositories): build tables and widgets in the scene's `enter`.
- **As data** (ember2d-editor only): a `*.ui.json` layout in `core/assets/ui/` (manifest type `ui`, ID `ui.<name>`),
  built by `UiLayouts`. Buttons, sliders and tabs publish `UiLayoutEvent`s; code finds widgets by name.

To share one HUD and pause menu between all levels instead of building them in every scene, see
[Shared HUD and Pause Menu](Workflow-Shared-UI).

## Without the editor
### In code
```java
@Override
protected void enter(EngineContext context) {
    Ui ui = ui();
    ui.setSkin(UiSkins.pixel(context.assets().get("font.pixel", BitmapFont.class)), true);   // before any widget
    context.input().pushContext("ui");                // menus read ui_nav, ui_confirm, ui_back
    MenuList menu = new MenuList(ui);
    menu.add("Play", () -> context.scenes().replace(new LevelScene(), Transition.fade(0.3f)));
    menu.add("Quit", Gdx.app::exit);
    ui.root().add(menu);
    menu.focus(0);
}
```

### As a layout file (ember2d-editor only)
1. **Write** `core/assets/ui/title.ui.json`:
   ```json
   {
     "version": 1,
     "skin": {"pixel": "font.pixel"},
     "root": {
       "type": "Table",
       "name": "title",
       "children": [
         {"type": "Label", "name": "heading", "style": "title", "text": {"key": "title.heading"},
          "cell": {"padBottom": 4, "row": true}},
         {"type": "Menu", "name": "main", "back": "quit",
          "items": [
            {"type": "TextButton", "name": "play", "text": {"key": "title.play"}, "event": "play"},
            {"type": "TextButton", "name": "quit", "text": {"key": "title.quit"}, "event": "quit"}
          ]}
       ]
     }
   }
   ```
   `text` is a plain string or `{"key": ...}` for a string-table key. A Menu holds only TextButtons.
2. **Register it:** `./gradlew assetManifest -Pgame=<game>` (ID `ui.title`).
3. **Show it and react to its events:**
   ```java
   UiLayouts layouts = new UiLayouts(context.assets(), ui(), context.strings(), context.events());
   layouts.listen(event -> {
       switch (event.event()) {
           case "play" -> context.scenes().replace(new PlayScene(), Transition.fade(0.3f));
           case "quit" -> Gdx.app.exit();
           default -> { }
       }
   });
   UiLayout layout = layouts.load("ui.title");
   ui().root().add(layout.root()).grow();
   ```
4. **Bind data** by name: `Label score = hud.find("score", Label.class); score.setText("12");`.
5. A bad layout throws one `UiLayoutException` listing every problem. Saving the file in a dev run reloads it.

## With the editor (ember2d-editor)
1. **File › New UI Layout...**: a template (Blank, Menu or HUD) and a name. It writes `ui/<name>.ui.json`, runs
   `assetManifest` and opens a **UI Layout** tab. Existing layouts: **File › Open UI Layout**, or right-click a `ui`
   asset › **Open in UI Layout tab**.
2. **Widgets and hierarchy** (left): **Add** buttons for the thirteen widget types; drag in the tree to move widgets
   into containers; **Up**, **Down**, **Duplicate**, **Remove**.
3. **Properties** (middle): the widget's fields, its **Cell** (row, padding, size, alignment, grow) inside a Table, and
   for text a **Key** checkbox with the game's string keys. Images are a skin drawable, a texture or atlas region, or
   a nine-patch with draggable split lines.
4. **Skin** (top line): the game's UI skin, `pixel` with one of the game's fonts, or a skin asset.
5. **Preview** (right): the layout built by the game's own `UiLayouts` on a chosen screen profile (desktop, phone
   with a notch, tablet, free size, portrait) in each of the game's languages. With **Interact** on you can press
   buttons and drag sliders and see the events in the **Events** list.
6. **Checks:** every problem the game would report, plus missing string keys in a language. **Save** (`Ctrl+S`); a
   running game reloads the layout.
7. **Code** is still yours: load the layout with `UiLayouts`, listen for events and bind widgets by name, as above.

## In your game code
Every scene has its own UI (`ui()`): a Scene2D stage drawn over the world at the virtual resolution, cleared when the
scene ends. Set the skin first, then build or load widgets.

### Load a layout file and react to it (ember2d-editor)
```java
UiLayouts layouts = new UiLayouts(context.assets(), ui(), context.strings(), context.events());
UiLayout title = layouts.load("ui.title");           // builds new widgets each call
ui().root().add(title.root()).grow();

// a) one listener for this screen (replaces an earlier listen)
layouts.listen(e -> {
    switch (e.event()) {
        case "play"   -> context().scenes().replace(new LevelScene("map.level1"), Transition.fade(0.3f));
        case "volume" -> context().audio().setVolume(AudioCategory.MUSIC, e.value());   // sliders send their value
        case "music"  -> musicOn = e.value() != 0f;                          // check boxes send 1 or 0
        case "quit"   -> Gdx.app.exit();
        default -> { }
    }
});
// b) or the event bus, from any system:
context.events().on(UiLayoutEvent.class, e -> { if (e.event().equals("pause")) pause(); });
```
`UiLayoutEvent(layout, event, widget, value)`: `layout` is the layout ID, `widget` the widget's name.

### Bind game data to named widgets (a HUD)
```java
UiLayout hud = layouts.load("ui.hud");
ui().root().add(hud.root()).grow();
Label score = hud.find("score", Label.class);            // the widget's Name in the editor
ProgressBar health = hud.find("health", ProgressBar.class);

// when the data changes (cheaper than every frame):
context.events().on(Damaged.class, e -> {
    if (e.target() == player) health.setValue(e.healthLeft());
});
score.setText(Integer.toString(coins));
```
- `hud.has("timer")` checks for an optional widget; `find` throws for a missing name or the wrong type.
- Fill widgets with current values right after loading (for example an options screen:
  `layout.find("volume", Slider.class).setValue(savedVolume)`).

### Several layouts in one scene
A HUD plus a pause panel: load both, add both to the root (or the stage), show one at a time:
```java
UiLayout pause = layouts.load("ui.pause");
pause.root().setVisible(false);
ui().stage().addActor(pause.root());
((Table) pause.root()).setFillParent(true);    // when the layout's root is a Table
...
pause.root().setVisible(true);
context().time().setPaused(true);
context().input().pushContext("ui");             // keyboard and pad drive the menu
```

### Build UI in code (both repositories)
```java
Ui ui = ui();
ui.setSkin(UiSkins.pixel(context.assets().get("font.pixel", BitmapFont.class)), true);   // first

// a menu that keyboard, gamepad, mouse and touch can drive
MenuList menu = new MenuList(ui);
menu.add("Continue", this::resume);
menu.addValue("Volume", () -> volume, v -> volume = v, 0, 10, 1);   // left/right changes it
menu.add("Quit to title", () -> context().scenes().replace(new TitleScene()));
menu.onBack(this::resume);                                           // Escape / Back / B
ui.root().add(menu);
menu.focus(0);

// a HUD row
HudCounter coins = new HudCounter(ui.skin(), "Coins", null);
HudBar hp = new HudBar(ui.skin());
Table hud = new Table();
hud.top().left().pad(4f);
hud.add(coins).left().row();
hud.add(hp).left();
hud.setFillParent(true);
ui.stage().addActor(hud);
coins.setValue(12);
hp.setValue(0.75f);                       // 0..1

// a yes/no question
ConfirmDialog.show(ui, "Quit the game?", "Yes", "No", Gdx.app::exit);
```
Any Scene2D widget works (`Label`, `TextButton`, `Slider`, `Image`, `Window`...) with the skin's styles.

### Mixing both
Load a layout for the static parts and add code-built widgets into a named container:
`layout.find("list", Table.class).add(new Label(name, ui().skin())).row();`

### World-space text instead
Damage numbers and name tags that move with the world are not UI: use a `Text` component on an entity
(`TextRenderer`), which the camera moves with the world.

## Practical example: a title menu and a HUD
`demos/demo-ui-layout` (ember2d-editor) has `ui.title`, `ui.options` (vertical tabs, sliders, a fullscreen check box)
and `ui.hud` (a score label and a health bar), loaded by `MainScene`, `OptionsScene` and `PlayScene`.

**No editor:** copy `title.ui.json` into your game, change the button texts and events, run `assetManifest`, and load
it in your menu scene as above. For `ember-2d` (no layout files), build the same menu with `MenuList` in code.

**Editor:** **New UI Layout...** › template *Menu* › name `title`; rename the buttons and set their **Event**; pick
the *Phone* profile and check the notch's safe area; tick **Interact** and press *Play* to see `play` in Events;
`Ctrl+S`. Then add the four lines of code that load it and switch scenes on `play`.

## Common mistakes
| Symptom | Fix |
| --- | --- |
| A widget draws as a black box | set the skin before creating widgets (code), or pick a skin (layout) |
| Keys do nothing in the menu | push the `ui` input context; bind `ui_nav`, `ui_confirm`, `ui_back` |
| A text shows its key | the key is missing from the language's string table (the editor warns) |
