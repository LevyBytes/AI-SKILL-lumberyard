# Particle Emitter

<a id="source-particle-emitter-creating-and-customizing-project-user-interfaces-defining-game-and-level-load-screens-previewing-canvas-behavior-"></a> <a id="source-overview"></a> <a id="source-particle-emitter"></a> <a id="source-particle-emitter-1"></a>

A **Particle Emitter** component throws off two-dimensional particles from an element.

**To try finished, in-game canvases that use a **Particle Emitter** component**

1. From Lumberyard Editor, inside the [Samples Project](../../../samples/samples-project.md), open the UiFeatures level.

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
