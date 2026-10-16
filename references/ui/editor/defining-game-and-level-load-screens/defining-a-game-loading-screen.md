# Defining Game and Level Load Screens: Defining Game and Level Load Screens, Defining a Game Loading Screen

<a id="source-defining-game-and-level-load-screens"></a> <a id="source-defining-game-and-level-load-screens-1"></a> <a id="source-defining-a-game-loading-screen"></a>

With the **UI Editor** you can build a game or level loading screen. The game loading screen shows while the game loads; the level loading screen shows while a level loads. Each level can have its own loading screen defined.

Lumberyard v1.24 reworked load screens so they handle more than UI canvases when you bring in RAD Game Tools' Bink video files. You can point to either a UI canvas or a Bink video file. On top of that, Bink videos support multi-threaded load screens, so a load screen can render without hitches while levels load.

Both the game and level loading screens are defined by entering their paths as parameters inside `game.cfg` and `level.cfg`.

### Defining a Game Loading Screen

To set up a game loading screen, start with one of these:
+ Build the loading screen canvas in the **UI Editor** and save it inside your Lumberyard project directory.
+ Save a Bink video file inside your Lumberyard project directory.

After that, add or change parameters in `game.cfg`, found at the root of your project directory.

**To add game loading screen parameters to `game.cfg`**

1. In a text editor, open `game.cfg` at the root of your project directory.

1. Add or change the following parameters in `game.cfg`:
   + `game_load_screen_uicanvas_path` – Path, relative to your project, of the `.uicanvas` game load screen file. Reach for this when a UI canvas drives your loading screen.
**Example**

Say your game load canvas lives at `lumberyard_version\dev\SamplesProject\UI\Canvases\UiAnimMultiSequence.uicanvas`; then the path you'd give is:

`\UI\Canvases\UiAnimMultiSequence.uicanvas`
   + `game_load_screen_bink_path` – Path, relative to your project, of the .bk2 game load screen file. Reach for this when a Bink video drives your loading screen.
   + `game_load_screen_minimum_time` – The shortest span, in seconds, the game load screen stays up. This keeps quick loads from flashing the screen by. A value of 0 sets no floor, and 0 is the default.
   + `game_load_screen_sequence_to_auto_play` – Which game load screen animation sequence kicks off at load.
   + `game_load_screen_sequence_fix_fps` – A locked frame rate for the game load screen animation at load. It defaults to `60`; pass `-1` to skip it and run off the real time-delta instead.
   + `ly_EnableLoadingThread` – Experimental. Setting this to 1 turns on fully threaded loading, drawing the load screen on a thread that isn't busy loading data. For now only Bink load screens support it.

Here are these parameters shown in a `game.cfg` file:

```
game_load_screen_uicanvas_path="UI\Canvases\UiAnimMultiSequence.uicanvas"
game_load_screen_minimum_time=5
game_load_screen_sequence_to_auto_play="TopRowMove"
game_load_screen_sequence_fix_fps=4.0
```

```
game_load_screen_bink_path="Videos\GameLoadingScreen.bk2"
game_load_screen_minimum_time=5
```
