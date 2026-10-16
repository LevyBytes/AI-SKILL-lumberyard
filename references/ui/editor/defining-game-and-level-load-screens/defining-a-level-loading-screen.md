# Defining Game and Level Load Screens: Defining a Level Loading Screen

<a id="source-defining-a-level-loading-screen"></a>

To set up a level loading screen, start with one of these:
+ Build the loading screen canvas in the **UI Editor** and save it inside your level's directory.
+ Save a Bink video file inside your level's directory.

After that, add or change parameters in `level.cfg`, found at the root of your level directory.

**To add level loading screen parameters to `level.cfg`**

1. In a text editor, open `level.cfg` at the root of your level directory.

1. Add or change the following parameters in `level.cfg`:
   + `level_load_screen_uicanvas_path` – Path, relative to your project, of the `.uicanvas` level load screen file. Reach for this when a UI canvas drives your loading screen.
**Example**

Suppose your level load canvas sits at `lumberyard_version\dev\StarterGame\Levels\StarterGame\UiAnimMultiSequence.uicanvas` (the level directory's root, the same place as `level.cfg`); then give this path:

`Levels\StarterGame\UiAnimMultiSequence.uicanvas`
   + `level_load_screen_bink_path` – Path, relative to your project, of the .bk2 level load screen file. Reach for this when a Bink video drives your loading screen.
   + `level_load_screen_minimum_time` – The shortest span, in seconds, the level load screen stays up. This keeps quick loads from flashing the screen by. A value of 0 sets no floor, and 0 is the default.
   + `level_load_screen_sequence_to_auto_play` – Which level load screen animation sequence kicks off at load.
   + `level_load_screen_sequence_fix_fps` – A locked frame rate for the level load screen animation at load. It defaults to `60`; pass `-1` to skip it and run off the real time-delta instead.
   + `ly_EnableLoadingThread` – Experimental. Setting this to 1 turns on fully threaded loading, drawing the load screen on a thread that isn't busy loading data. For now only Bink load screens support it.

Here are these parameters shown in a `level.cfg` file:

```
level_load_screen_uicanvas_path="Levels\StarterGame\UiAnimMultiSequence.uicanvas"
level_load_screen_minimum_time=3
level_load_screen_sequence_to_auto_play="TopRowMove"
level_load_screen_sequence_fix_fps=4.0
```

```
level_load_screen_bink_path="Videos\IntroLevelLoadingScreen.bk2"
level_load_screen_minimum_time=3
```


Prerequisites: [owning Defining Game and Level Load Screens context](defining-a-game-loading-screen.md).
