# Adding Lighting, Moving An Entity In A Scene, Animating Characters In Scenes, Animating Depth Of Field ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Adding Lighting; Moving an Entity in a Scene; Animating Characters in Scenes; Animating Depth of Field; Adding a Camera; Positioning a Camera; Controlling the Playhead; Debugging Cinematic Scenes with Console Variables; Create cinematic sequences; Moving a Component Entity in a Sequence; Using the Track View Editor.

## Adding Lighting

### Adding Lighting

A sequence can run its own lighting setup, built from light components and/or time-of-day settings that fire only while the sequence plays. Drop the light components into the sequence, then add whichever tracks you mean to animate. To dial in the time of day, point the [Console Variable Node](cinematics-track-view-nodes-cvar.md) at those settings.

##

### Cinematic Lighting Best Practices

Below are the suggested guidelines and best practices for lighting in cinematics.
+ Switch lights on and off from within the Track View. Leaving lights off by default keeps them from rendering by accident in game or disrupting a scene shot. Animate each light's **Visible** track to control when it comes on or goes dark.
+ Turn off gameplay and cubemap lights for individual shots where they would otherwise interfere.
+ On pre-rendered cinematic scenes, drive the right time of day with the console variable `e_timeofday`.

For more information, see [Using the Console Window](console-intro.md).
+ On real-time cinematics, fire the correct time of day from a track event node instead. For more information, see [Event Node](cinematics-track-view-nodes-event.md).
+ On pre-rendered cinematic scenes, switch on high quality shadows mode through the [Shadows Setup Node](cinematics-track-view-nodes-shadows.md).
+ On pre-rendered cinematic scenes, performance is a non-issue, so leave shadow casting on at all times and add as many spotlights as the shot calls for. Lean on projector textures for spotlights wherever you can. Hold the **SpecularMultiplier** value at `1`.
+ Point lights produce far better shadowmaps when the **ProjectorFOV** value sits as low as it can. Nudging the **ProjectorFOV** value up a bit softens the shadows, at the cost of some shadowmap accuracy.
+ Skip ambient lights, since they flatten contrast and light up places you didn't intend. Instead, drive the darkest shadow as deep as possible with cubemaps, then layer in lights to lift the overall illumination.

### Light Components and Exposed Tracks

The light components below, along with their properties, can be added as animatable tracks within a sequence.

**[Area Light](component-area-light.md) component**
+ **Ambient**
+ **Area FOV**
+ **Area Height**
+ **Area Max Distance**
+ **Area Width**
+ **Color**
+ **Diffuse Multiplier**
+ **Specular Multiplier**
+ **Visible**

**[Environment Probe](component-environment-probe.md) component**
+ **Color**
+ **Diffuse Multiplier**
+ **Probe Area Dimensions**
+ **Probe Attenuation Fallout**
+ **Probe Box Height**
+ **Probe Box Length**
+ **Probe Box Projected**
+ **Probe Box Width**
+ **Probe Fade**
+ **Probe Sort Priority**
+ **Specular Multiplier**
+ **Visible**

**[Point Light](component-point-light.md) component**
+ **Ambient**
+ **Color**
+ **Diffuse Multiplier**
+ **Point Attenuation Bulb Size**
+ **Point Max Distance**
+ **Specular Multiplier**
+ **Visible**

**[Projector Light](component-projector-light.md) component**
+ **Ambient**
+ **Color**
+ **Diffuse Multiplier**
+ **Projector Attenuation Bulb Size**
+ **Projector FOV**
+ **Projector Max Distance**
+ **Projector Near Plane**
+ **Specular Multiplier**
+ **Visible**

## Moving an Entity in a Scene

### Moving an Entity in a Scene

Any entity in a scene can be moved or rotated through the Track View.

**To move a character in a scene**

1. Within the Track View, drop the character into whichever sequence you want, then press the red record button.

1. Back in the Lumberyard viewport, click the character and move or rotate it however you like. Keys are written automatically at wherever the slider sits on the track view sequence timeline slider.

1. Open **Key Properties** by double-clicking the key, then tune the values as needed.

1. Press the ****Curve Editor**** button, then pick out the tracks whose curve needs work.

1. Draw a selection box around every key you intend to change.

1. Press the **Set In/Out Tangents to Auto** button.

## Animating Characters in Scenes

### Animating Characters in Scenes

Building character animations through the Track View starts with adding the **Simple Motion** component and the **Actor** component onto an entity. That gives you a character, which you then drop into a track view sequence.

**Topics**
+ [Creating Character Animations with the Simple Motion Component](create-cinematics-with-simple-motion-animations-in-track-view-editor.md)
+ [Moving an Entity in a Scene](cinematics-animation-char-move.md)

## Animating Depth of Field

### Animating Depth of Field

Camera focus — depth of field (DoF) — lends scenes realism by mimicking how an actual camera behaves. A broad DoF holds the whole scene sharp, while a shallow DoF keeps only objects at one chosen distance from the camera crisp.

Below are the guidelines and best practices for dialing in camera focus:
+ Hold your characters sharp at all times.
+ Move focus in a slow, measured way.
+ Go easy with camera focus
+ Steer DoF away from distant scenes. It shines when it separates a close subject from its background.
+ Let your own eyes focus across various distances and notice what reads sharp versus blurred. Your thumb makes a handy reference. That gives you a feel for how the scene ought to look.

DoF renders only under the single view pane layout — the default — in the Lumberyard Editor viewport. Run a multiple view pane layout with the sequence camera outside the active pane, and DoF won't render. To handle that, do the following.

**To set the viewport for a single view pane layout**

1. From Lumberyard Editor, right-click the **Perspective** title bar in the viewport and pick **Configure Layout**

1. Within the **Layout Configuration** dialog box, choose the single view pane, then click **OK**.

1. Right-click the **Perspective** title bar once more and pick **Sequence Camera**.

**To add a Depth of Field node**

1. Inside the Track View, pick or create whichever sequence you want.

1. From the node browser, right-click the **Director** node or any **Camera** node and choose **Add Depth of Field Node**.

**Camera** nodes win out over the **Director** node. Reach for the **Director** DoF node when the same DoF setup should cover several cameras. Most of the time, though, giving each camera its own DoF setup buys you tighter control.

Add as many keys as you like, and lean on the ****Curve Editor**** to refine how DoF settings shift over time.

For more information, see [Using Animation Curves](cinematics-track-view-editor-animation-curves.md).

## Adding a Camera

### Adding a Camera

Dropping a camera into a sequence lets the sequence be shown from a chosen vantage point, giving you a handle on what the animation reveals and how.

Certain sequences call for several cameras to cut among for separate shots, and you can fold any number of component entity cameras into your sequence. The [Director (Scene) Node](cinematics-track-view-nodes-director.md) likewise lets you pin down which cameras are live for the sequence. You can also set the depth of field (DoF) inside the sequence to steer the camera's focus for that sequence.

The topics below walk through working with cameras.

**Topics**
+ [Adding a Director (Scene) Node](cinematics-adding-a-director-scene-node.md)
+ [Positioning a Camera](cinematics-cameras-positioning-blending.md)
+ [Animating Depth of Field](cinematics-cameras-focus.md)

## Positioning a Camera

### Positioning a Camera

A camera's position and rotation are yours to steer, setting its facing direction throughout a sequence. Animate either over time to make the camera dynamic. Where several cameras are in play, you also decide whether they snap over at once or ease from one to the next.

### Animating the Camera

The suggested approach is to switch into record mode and then animate the camera while looking through that particular camera's lens. For more information, see [Using Record Mode](cinematics-using-record-mode.md).

**Note**
The component entity camera can still be nudged around the level from the default editor camera. That route, though, makes it harder to tell which way the camera is pointing.

**Example**

1. Within a level, a component entity carries a **Camera** component. That component entity belongs to your sequence.

1. By default, the entity's **Transform** component supplies the **Position** and **Rotation** tracks in the sequence.

1. To lock in the game object's present position and rotation, place an animation key at the timeline's `0` mark on each of the two tracks.

1. Grab the playhead and drag it elsewhere along the timeline.

1. Slide the Track View window aside or dock it so it stays open without covering the viewport for the level you have open

1. Click the **Start Animation Recording** icon to switch into record mode.

1. Over in the viewport window's left corner, right-click **Perspective**, choose **Camera**, and then name the camera that belongs to your sequence. The label flips from **Perspective** to **Camera entity: *NameOfYourCamera***.

1. As long as you're looking through the camera's lens, moving around the level carries the camera along with you, rotations included. Under record mode this lays down animation keys wherever the playhead currently sits.

1. Shift the playhead whenever you want another animation key in the timeline, then move the camera view around inside the level.

1. Once you're done, click the **Start Animation Recording** icon again to leave record mode.

### Blending Cameras

By default, swapping between cameras happens instantly. For a softer hand-off, though, you can blend the cameras into one another. Blend a camera into and out of the camera-controlled sequence, or blend among the cameras that make up the sequence.

### Blending from Game Camera to Sequence Camera

**To use the default game camera**

1. Beneath the **Director** node, on the **Camera** track, drop an animation key onto the timeline.

1. Double-click that animation key and confirm the **Camera** property reads **None**.

1. Place a second key on the **Camera** track's timeline. It can sit at the start of the sequence, the end, or both.

1. Double-click the animation key sitting before a camera change and, for **Blend time**, give a value in seconds. That value sets how the current camera eases into the next.
**Note**
Doing this builds a blend running the game camera into the sequence one, or carrying the sequence camera back out to the game camera, according to where you drop the key and tune the **Blend time**.

### Blending Cameras within a Sequence

A blended camera key carries the current camera's position, rotation, and field of view across into the next camera on the **Camera** track. That lets the cut play as one continuous camera move rather than a hard jump cut.

**To create a blended camera key**

1. Pick the key for the first camera in the blend.

1. Double-click the key and do the following:

1. For **Camera**, pick the camera you want to begin with.

1. For **Blend time**, give a value above `0`. This is the span, in seconds, over which the blend plays out.
**Example**

When the first camera comes in as a track view node, you then have to add at least one animation key to the **Position**, **Rotation**, and **Field of View** tracks while using blended sequence cameras.

Here, the **Camera** track opens at `0` seconds on **CinematicsCamera** and blends into **Camera5** by `2` seconds.

## Controlling the Playhead

### Controlling the Playhead

The main controls for driving the sequence timeline's playhead live on the Track View's **Play** toolbar.

The **Play** toolbar carries the controls below.

****

| Toolbar Options | Description |
| --- | --- |
| **Go to start of sequence** | Sends the playhead to your sequence's **In** marker. For more information, see [Setting the In and Out Markers](#setting-the-in-out-markers). |
| **Play** | Kicks off play mode and runs the playhead forward along the sequence timeline. Use the drop-down menu to govern play speed.  **1x** is the default. The remaining choices are **2x**, **1/2x**, **1/4x**, and **1/8x**. |
| **Stop** | Halts the playhead. From the drop-down menu, pick the default **Stop** or **Stop with Hard Reset**, the latter sending the playhead back to the sequence's start. |
| **Pause** | Within play mode, freezes the playhead at its current spot in the timeline. Selecting it again resumes playback. |
| **Go to end of sequence** | Sends the playhead to the sequence's **Out** marker.  For more information, see [Setting the In and Out Markers](#setting-the-in-out-markers). |
| **Start Animation Recording** | Better known as record mode, this lets you manipulate level objects while animation keys land in the sequence on their own.  For more information, see [Using Record Mode](cinematics-using-record-mode.md). |
| **Start Auto Recording** | Selecting this also turns on record mode. The playhead advances through the timeline on its own according to the drop-down menu setting.  **1 sec** is the default. The rest are **1/2 sec**, **1/5 sec**, **1/10 sec**, **1/25** sec, **1/50** sec, and **1/100** sec. |
| Loop | Within play mode, once the playhead hits the **End** marker it loops back to the sequence's **In** marker and replays the sequence. |
| **Playhead Location** | Reports where the playhead currently sits in the timeline along with the assigned frame rate. |
| **Frame Rate** | Sets the sequence's frame rate. That same number also drives frame snapping. |
| **Active Camera/Camera Name** | The camera name refreshes to show which camera the **Director Node** has live, but only when the **Editor Viewport Camera** is set to **Sequence Camera**. |
| **Undo** | Rolls back the prior action. |
| **Redo** | Reapplies the prior action. |

**Note**
The playhead can also be dragged by hand along the timeline. Up top on the sequence timeline, grab the playhead and drag it wherever you like.

### Setting the In and Out Markers

The **In** and **Out** markers show up as small red triangles atop the sequence timeline. Out of the box, the **In** and **Out** markers sit at the sequence's start and end. Shift a marker by right-clicking up top on the timeline along the frames/seconds ruler. Wherever you right-click, the Track View figures out which marker is nearest the cursor and slides that one.

So, on a 300-frame sequence, right-clicking at the 50 frame tick drops the **In** marker there. Right-click at the 200 frame tick and the **Out** marker lands there instead.

**Note**
Moving the **In** and **Out** markers pushes the new range onto the **Go to start of sequence**, **Play**, **Go to end of Sequence**, and **Loop** settings. For instance, shift the **In** marker to the two second mark and the **Go to start of sequence** icon now sends the playhead to the two second mark.

## Debugging Cinematic Scenes with Console Variables

### Debugging Cinematic Scenes with Console Variables

While profiling a scene, you can set the console variables below. For more information, see [Using the Console Window](console-intro.md).

**Cinematic Scene Console Variables**

| Console Variable | Description | Valid Values |
| --- | --- | --- |
| e_DisplayInfo | Shows baseline performance figures. This console variable also flags a warning whenever you push past texture streaming memory. | `0` = Off `1` = On `2` = Enhanced `3` = Compact |
| p_profile_entities | Plays your scene and hunts for fluctuations. Lean on this console variable to pin down which entities drive the big peaks. | `0` = Off (default) `1` = On |
| r_Stats | Switches render statistics on and off. Give it `6` to surface assets carrying heavy draw calls or too many materials.  This helps you spot, for example, where shadows could be turned off, and so on. | `0` = Off `1` = Displays per-frame and global render statistics. `2` = Displays shaders for selected object. `3` = Displays the CPU times for render passes and video memory usage. `4` = Displays CPU times for render passes only. `5` = Displays occlusion query calls. `6` = Displays per-instance draw call count. `8` = Displays information about the total number of instances and batches. `13` = Displays information about cleared render targets. |
| e_DebugDraw | Draws helpers carrying per-object information. Give it `2` to show polycount. Give it `3` to show the current level of detail ([LOD]) for the selected entity. For instance, you might type the following into the console window:  e_DebugDraw 2 | 3 `1` = Name of the used `.cgf` file, polycount, and used LOD.  `2` = Displays color coded polygon count.  `3` = Displays color coded LODs count. Flashing colors indicate a single LOD.  `4` = Displays object texture memory usage.  `5` = Displays color coded number of render materials.  `6` = Displays ambient color.  `7`= Displays triangle count, number of render materials, and texture memory `10` = Renders geometry with simple lines and triangles `13` = Displays occlusion amount.   This can take a long time to calculate, depending on level size.   `15` = Displays exported helpers. `16` = Displays the debug gun. Select an object for more information. `17` = Displays streaming information (buffer sizes). `19` = Displays physics proxy triangle count for each object. `20` = Displays the texture memory usage for character attachments. `21` = Displays an animated object distance to the camera. `22` = Displays an object's current LOD vertex count. `23` = Displays an object in red if it's casting a shadow. `24` = Displays objects with 0 LOD with red text. `25` = Display objects with 0 LOD with red text and objects with 1 LOD with blue text. |
| e_CameraFreeze | Pins your current view in place, letting you glance around with nothing redrawn. Use this console variable to track down and resolve issues such as object culling and LOD. A white frame marks the view frustum. | `0` = Off (default) `1` = On |

## Create cinematic sequences

### Create cinematic sequences

Cinematics — also called sequences or cutscenes — are interactive movie animations whose control over objects and events plays out over time. Lumberyard lets you fold such cutscenes into your game.

You can also script events so that a run of objects, animations, and sounds fires off in the game. Players take in these sequences from their own (first person) angle or someone else's (third person).

A sequence is built from the elements below (given top-down), all created and managed out of the Track View:
+ **Node** – Every sequence is headed by a top-level director (scene) node and then holds one or more camera nodes, image effects nodes, and entity nodes.
+ **Track** – Each node, depending on its kind, carries several tracks — position, animation, sound, lighting, text, events, and so on. The track timeline pane is where tracks appear.
+ **Key** – A key fixes a property's value at one moment. As the sequence runs, keys are interpolated from the in and out tangent values you set in the Track View.

**Topics**
+ [Using the Track View Editor](cinematics-track-view-editor.md)
+ [Populating a Scene](cinematics-populating-a-scene.md)
+ [Animating Characters in Scenes](cinematics-animation-intro.md)
+ [Capturing Image Frames](cinematics-image-capture.md)
+ [Debugging Cinematic Scenes with Console Variables](cinematics-debugging.md)

## Moving a Component Entity in a Sequence

### Moving a Component Entity in a Sequence

A **Transform** component rides on every component entity. So the moment such an entity joins a sequence, its **Position** and **Rotation** tracks turn up on their own. You're free to work the **Position** and **Rotation** properties for that component entity inside a sequence. Toss in the **Scale** track as well if you want a handle on the component entity's overall size.

Each of these tracks holds an **XYZ** subtrack, letting you animate each axis on its own.

Drop in as many keys per track as the job needs, and shape the transitions with the ****Curve Editor****.

For more information, see [Using Animation Curves](cinematics-track-view-editor-animation-curves.md).

For moving component entities, the workflows below are what we suggest:
+ Position the component entity in the level, then lay down your animation keys by hand.

For more information, see [Adding and Removing Animation Keys on Tracks](adding-removing-animation-keys-on-tracks.md)
+ Lean on record mode to lay down your keys. For more information, see [Using Record Mode](cinematics-using-record-mode.md).

**To set transform keys with record mode**

1. Inside the Track View, make or pick a sequence and add a component entity. See [Adding Component Entities](cinematics-adding-component-entities.md).

1. By default, the entity's **Transform** component drops the **Position** and **Rotation** tracks into the sequence automatically.

1. To hold the game object's present position and rotation, drop an animation key on both tracks at `0` on the timeline.

1. Grab the playhead and drag it to another spot on the timeline.

1. Slide the Track View window aside or dock it so it stays open without blocking the viewport for the level you have open.

1. Click the **Start Animation Recording** icon to switch into record mode.

1. From the viewport or the **Entity Outliner**, pick the component entity.

1. Reach for the translation tool to push the entity deeper into the level. Entering values in the **Transform** component properties works too.

1. Glance at the sequence timeline. Fresh keys turn up on the **Position** track at the `1` second mark.

1. Slide the playhead to wherever the next animation key should sit, then adjust the property values once more.

1. Once you're done, click the **Start Animation Recording** icon again to leave record mode.

## Using the Track View Editor

### Using the Track View Editor

The Track View is your principal tool for building and managing cinematic sequences. A *[sequence]* is whatever the Track View produces for cutscenes or other scripted animation triggers. Creating a sequence spawns a component entity in the level, and that component entity holds all of the animation key data you laid out in the Track View.

To produce game cutscenes, or to script a trigger for an animation, you can drive cameras, component entities, a level's global variables, and so forth from the Track View.

**To create a sequence in the Track View**

1. Do one of the following:
   + In Lumberyard Editor, choose **Tools**, **Track View**.
   + Press **T**.

1. To create a sequence, do one of the following:
   + Choose **Sequences**, **New Sequence**.
   + Click the **Add Sequence** icon ![[Add track view sequence icon]].

1. Type a sequence name, say *Example Sequence*, and click **OK**.

1. Over in the **Entity Outliner**, a component entity shows up bearing the same name as your sequence. That component entity holds a **Sequence** component, which stores your Track View sequence data.

Having created a sequence, you can begin adding properties to it. Any piece of the sequence counts as a *node*. A node may point at an existing component entity or be one you add to a sequence. To include a live camera for your sequence, for instance, add the **Director** node. Each node carries one or more tracks, the number turning on your animation sequence. A *track* lays animation keys on a timeline against the property being animated on a node.

**To add a node to a sequence**

1. Within the Track View, right-click the sequence or the node browser and pick **Add *Name* Node**.

1. Pick the node to edit its properties.

For more information, see [Track View Editor Nodes](cinematics-trackview-nodes.md).

**Topics**
+ [Track View Editor Toolbars](cinematics-track-view-editor-toolbars.md)
+ [Track View Editor Nodes](cinematics-trackview-nodes.md)
+ [Adding and Removing Animation Keys on Tracks](adding-removing-animation-keys-on-tracks.md)
+ [Controlling the Playhead](cinematics-controlling-the-playhead.md)
+ [Using Record Mode](cinematics-using-record-mode.md)
+ [Using Animation Curves](cinematics-track-view-editor-animation-curves.md)
