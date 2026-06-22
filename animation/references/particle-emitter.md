# Particle Emitter, Creating And Customizing Project User Interfaces, Defining Game And Level Load Screens, Previewing Canvas Behavior ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Particle Emitter; Creating and Customizing Project User Interfaces; Defining Game and Level Load Screens; Previewing Canvas Behavior; Previewing Canvases; Using the UI Editor.

## Particle Emitter

### Particle Emitter

A **Particle Emitter** component throws off two-dimensional particles from an element.

**To try finished, in-game canvases that use a **Particle Emitter** component**

1. From Lumberyard Editor, inside the [Samples Project](sample-project-samples.md), open the UiFeatures level.

1. Press **Ctrl+G** to play the game, then choose, in this order, **Components**, **Visual Components**, and **Particle Emitter**.

You'll find particle emitter examples producing an assortment of spark effects and trail effects.

1. Press **Esc** to leave the game.

The same canvases open in the **UI Editor** too; browse to the `lumberyard_version\dev\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\ParticleEmitter` directory.

The canvases you can open are:
+ `ParticleEmitter.uicanvas`
+ `ParticleEmitterSparks.uicanvas`
+ `ParticleEmitterTrails.uicanvas`

Head to the **Properties** pane of the [UI Editor] to set up the **Particle Emitter** component's options.

**Emitter Settings**

| Name | Description |
| --- | --- |
| Emit on activate | Begin emitting the moment the component activates. |
| Hit particle count on activate | Emit and run through the average particle count once the emitter starts up. |
| Infinite life time | Give the emitter an endless lifetime. |
| Emitter life time | Type how many seconds the emitter runs for. Once that span ends, the emitter quits emitting. Available while Infinite life time is off. |
| Emit rate | Type how many particles to emit each second. |
| Emitter shape | Pick one of the following: |
| Particle count limit | Cap the number of live particles with the Active particle limit value. |
| Active particles limit | Available while Particle Count Limit is on. Type the ceiling on live particles. Once it's hit, more particles emit only as existing ones go away. The top value is 9999. |
| Fixed random seed | Lock in a fixed random seed for the emitter. Leave it off and a fresh seed is generated each time the emitter starts emitting. |
| Random seed | Available while Fixed random seed is on. Type the numeric seed used by the particle emitter when Fixed random seed is on. The field takes up to a nine-digit integer, positive or negative. |
| Emit on edge | Available while Emitter shape is Circle or Quad. Emit particles along the edge of the chosen shape. |
| Emit inside distance | Available while Emit on Edge is on. Type how far inside the edge the particles emit from. |
| Emit outside distance | Type how far outside the edge the particles emit from. |
| Initial direction type | Available while **Emitter shape** is **Circle** or **Quad**. Pick one of the following to set how the starting direction is figured: |
| Emit angle | Type the number of vertical degrees the particles emit from. |
| Emit angle variation | Type a number or use the slider to set, in degrees, how much the emit angle varies. Valid values run from 0 through 180. A value of 10 means a spread of plus or minus 10 degrees. |

**Particle Settings**

| Name | Description |
| --- | --- |
| Infinite life time | Give the particle an endless lifetime. |
| Life time | Type how many seconds the emitted particles stay active to start with. |
| Life time variation | Type how many seconds the emitted particles' lifetime may vary by. |
| Sprite pathname | Click the ellipsis (...) to bring up the Pick Texture dialog box and choose a sprite image file. |
| Animated sprite sheet | Available while the chosen sprite is a sprite sheet (more than one cell). Tick this to step each particle through the sprite sheet cell index over time. |
| Loop sprite sheet animation | Available while Animated sprite sheet is on. Tick this to loop the sprite sheet cell animation. |
| Random sprite sheet index | Available while the chosen sprite is a sprite sheet (more than one cell). Tick this to pick the starting sprite sheet cell index at random. |
| Sprite sheet index | Available while the chosen sprite is a sprite sheet (more than one cell) and Random sprite sheet index is off. Choose which sprite sheet index the emitted particles use. |
| Sprite sheet start frame | Available while the chosen sprite is a sprite sheet (more than one cell) and Random sprite sheet index is on. Choose the first frame of the sprite sheet range for animation or random index selection. |
| Sprite sheet end frame | Available while the chosen sprite is a sprite sheet (more than one cell) and Random sprite sheet index is on. Sets the last frame of the sprite sheet range for animation or random index selection. |
| Sprite sheet frame delay | Available while Animated sprite sheet is on. Type how many seconds of delay sit between each sprite sheet frame. |
| Blend mode | Pick one of the following: |

**Particle Movement**

| Name | Description |
| --- | --- |
| Relative to emitter | Move the particles together with the element the Particle Emitter component is attached to. Turn this off and the element drops a trail of particles as the emitter travels across the canvas. |
| Movement co-ordinate type | Pick the coordinate space the particles move in: |
| Speed | Available while Movement co-ordinate type is Cartesian. Type a number setting the starting speed of emitted particles once the emit direction is worked out. |
| Speed variation | Available while Movement co-ordinate type is Cartesian. Type a number setting how much the starting speed of emitted particles varies once the emit direction is worked out. |
| Initial velocity | Available while Movement co-ordinate type is Polar. Type X and Y values for the starting velocity of emitted particles. |
| Initial velocity variation | Available while Movement co-ordinate type is Polar. Type X and Y values for how much the starting velocity of emitted particles varies. |
| Acceleration co-ordinate type | Pick the coordinate space used for particle acceleration: |
| Acceleration | Type X and Y values for each emitted particle's acceleration. |
| Orientation velocity based | Aim the top of each particle along its current velocity vector. |
| Initial orientation velocity based | Aim the top of each particle along its starting velocity vector. |
| Initial rotation | Type how many degrees of initial rotation clockwise from vertical the particle has. |
| Initial rotation variation | Type how many degrees the initial rotation varies by. A value of 10 means a spread of plus or minus 10 degrees around the chosen initial rotation. |
| Rotation speed | Type the rotation speed in degrees clockwise per second. |
| Rotation speed variation | Type how much the rotation speed varies, in degrees clockwise per second. A value of 10 means a spread of plus or minus 10 degrees in the chosen rotation speed. |

**Particle Size**

| Name | Description |
| --- | --- |
| Lock aspect ratio | Pins the emitted particles' width and height to the current aspect ratio. |
| Pivot | Type X and Y values placing the particles' pivot between (0,0) at the top left and (1,1) at the bottom right. |
| Size | Type X and Y values for each emitted particle's size. |
| Size variation | Type X and Y values for how much each emitted particle's size varies. |

**Particle Color**

| Name | Description |
| --- | --- |
| Color | Type RGB values for each emitted particle's color, or click the white square to open the Select Color dialog box. |
| Color brightness variation | Type a decimal from 0 to 1 for how much each emitted particle's brightness varies. |
| Color tint variation | Type a decimal from 0 to 1 for how much each emitted particle's tint varies. |
| Alpha | Type a decimal from 0 to 1 for the alpha applied to emitted particles. |

**Timelines**

| Name | Description |
| --- | --- |
| Speed multiplier | Click the plus sign (+) to add keyframes whose curve multiplies the particle's speed across its lifetime. |
| Width multiplier | Available while **Lock aspect ratio** (under **Particle Size**) is off.  Click the plus sign (**+**) to add keyframes whose curve multiplies the particle's width across its lifetime. |
| Height multiplier | Available while **Lock aspect ratio** (under **Particle Size**) is off.  Click the plus sign (**+**) to add keyframes whose curve multiplies the particle's height across its lifetime. |
| Size multiplier | Click the plus sign (+) to add keyframes whose curve multiplies the particle's size across its lifetime. |
| Color multiplier | Click the plus sign (+) to add keyframes whose curve multiplies the particle's color across its lifetime. |
| Alpha multiplier | Click the plus sign (+) to add keyframes whose curve multiplies the particle's alpha across its lifetime. |
| Time | Type a value from `0` to `1` marking when the keyframe lands in the particle's lifetime.  Here `0` is the start of that lifetime and `1` is the end. |
| Multiplier | Type a value from `-100` through `100` to multiply against whatever this timeline drives.  As an example, with a speed value of `50.0` and a speed multiplier of `2.0` at a keyframe, speed at that keyframe is `100`. |
| In tangent | Governs the in tangent of the current keyframe. Pick one of the following: |
| Out tangent | Governs the out tangent of the current keyframe. Pick one of the following: |
| Ease In | Makes a curve drift gradually into a flat tangent.  Picture, say, a keyframe whose **In tangent** is **Ease In** and **Out tangent** is **Ease Out**: it mirrors how an x3 (x-cubed) curve flattens at its origin tangent. |
| Ease Out | Makes a curve drift gradually away from a flat tangent.  Take a keyframe with **Ease In** on its **In tangent** and **Ease Out** on its **Out tangent**; the shape matches an x3 (x-cubed) curve's flattened tangent right at the origin. |
| Linear | Makes the curve run in a straight line from the keyframe toward the next or previous one. |
| Step | Makes the curve jump straight from the current keyframe value to the next or previous keyframe value. |

## Creating and Customizing Project User Interfaces

### Creating and Customizing Project User Interfaces

The **UI Editor** lets you build and tailor many pieces of a game's user interface—images, text, buttons, menus, scroll boxes, and heads-up displays (HUDs) among them. For a walkthrough on making UI for games, see [Lumberyard Tutorials].

**Topics**
+ [Using the UI Editor](ui-editor-using.md)
+ [Working with UI Canvases](ui-editor-creating-canvases.md)
+ [Defining Game and Level Load Screens](ui-editor-load-screens.md)
+ [Working with UI Slices](ui-editor-working-slices.md)
+ [UI Elements](ui-editor-elements.md)
+ [UI Components](ui-editor-components.md)
+ [Implementing New Fonts](ui-fonts.md)
+ [TrueType Fonts](graphics-rendering-truetype.md)
+ [Animating the UI](ui-animating.md)
+ [UI Lua Reference](lua-scripting-ces-api-ui.md)

## Defining Game and Level Load Screens

### Defining Game and Level Load Screens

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

### Defining a Level Loading Screen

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

## Previewing Canvas Behavior

### Previewing Canvas Behavior

When you switch the **UI Editor** into **Preview**, the canvas elements behave exactly as they would in the running game.

Give these a try:
+ Hover over an interactive element to surface its hover state.
+ Click an interactive element to surface its pressed state.
+ Drag sliders around.
+ Type and edit text.
+ Drive the UI with keyboard, mouse, or gamepad.

**Note**
When an interactive component has its **Input enabled** setting cleared (unchecked), that element renders in its disabled state and ignores hover or click actions.

### Animation List

Every UI animation sequence on the canvas you're previewing shows up in the **Animation List** pane. Pick a sequence to reach its reset, play, pause, and set-to-end controls. Holding **Ctrl** or **Shift** lets you select and drive several animations together. Animations can also run independently and at the same time, so one can play while you pause another.

### Action Log

Actions produced as you interact with interactive elements on the canvas during **Preview** are recorded in the **Action Log** pane. These entries let the canvas designer confirm that the right actions fire.

For this to work, the interactive element's properties need text strings typed into their **Actions** section.

**To enable Action Log entries**

1. From the **UI Editor** viewport or **Hierarchy** pane, pick the element carrying the interactive component.

1. Within the **Properties** pane, under the **Actions** category, type a text string for each action you want logged.

These strings are entirely up to you; enter whatever wording helps you confirm the correct actions are firing.

As an example, in the image below **EnablerChanged** shows up each time the **Enable Input** check box flips state (off to on, or on to off). **EnablerOn** appears when the box is checked, and **EnablerOff** appears when it's cleared.

While in **Preview**, Script Canvas and Lua scripts stay inactive. Anything you do inside canvas **Preview** leaves everything outside the canvas untouched.

## Previewing Canvases

### Previewing Canvases

Previewing your game UI canvas lets you check how it might appear across different screen resolutions and watch the interactive elements shift between states.

**Topics**
+ [Setting Canvas Size in Preview](ui-editor-previewing-setting-size.md)
+ [Previewing Canvas Behavior](ui-editor-previewing-behavior.md)

The **UI Editor** **Preview** is made up of these parts:

1. **Toolbar** – Tools for viewing the current **Viewport size**, the **Preview canvas size** (which you can select), and the **Canvas scale**.

1. **Viewport** – Shows the UI canvas the way it would look at the chosen resolution.

1. [**Animation List**](ui-editor-previewing-behavior.md#animation-list-pane) – The canvas's animation sequences, driven through the playback toolbar. Closing this pane gives the viewport more room; bring it back from the **View** menu.

1. [**Action Log**](ui-editor-previewing-behavior.md#action-log) – A record of actions fired by the canvas's interactable elements. Closing this pane enlarges the viewport; restore it through the **View** menu.

**To open UI canvas **Preview****

Pick any one of these:
+ On the **UI Editor** toolbar, choose **Preview**.
+ From the **UI Editor** menu, choose **Preview**, **Preview**.
+ Hit **Ctrl+P**.

When you're finished, choose **End Preview** to leave the canvas preview.

## Using the UI Editor

### Using the UI Editor

With the **UI Editor** you can create, customize, and animate a range of game user interface elements and components—menus, buttons, heads-up displays (HUDs), and the like.

The **UI Editor** is composed of these parts:

1. **Toolbar** – Frequently used tools and settings

1. **Hierarchy pane** – A list of the UI elements you create

1. **UI canvas tab bar** – A tabbed view of open canvases

1. **Viewport** – Shows the UI elements on the current canvas

1. **Properties pane** – Component properties for whichever element is selected

1. **Animation Editor** – The tool for animating UI elements

**Note**
You can tear off and redock the **Hierarchy** pane, the **Properties** pane, the **Animation Editor**, and parts of the toolbar to tailor the **UI Editor** to your liking.

**To open the UI Editor**
+ Within Lumberyard Editor, pick **Tools** and then **UI Editor**.

**Topics**
+ [Toolbar](ui-editor-toolbar.md)
+ [Rulers and Guides](ui-editor-rulers-guides.md)
+ [Asset Drag and Drop](ui-editor-asset-drag-and-drop.md)
+ [Sprite Editor](ui-editor-sprite-editor.md)
