# Trail Emitter Cpu, Using The Preview Panel, Comment Attribute, Configuration Attribute ...

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Trail Emitter \(CPU\); Using the Preview Panel; Comment Attribute; Configuration Attribute; Emitter Attribute; Lighting Attribute; Movement Attribute; Rotation Attribute; Size Attribute; Visibility Attribute; Using Particle Editor Keyboard Shortcuts; Creating and Managing Particle Emitters; Creating Child Emitters; Organizing Emitters in a Library.

## Trail Emitter \(CPU\)

### Trail Emitter (CPU)

The **Trail** emitter links particles to one another so a trailing streak forms as the system travels through space.

These are the parameters available for the **Trail** emitter.

**Trail Emitter Parameters**

| Parameter Function | Description |
| --- | --- |
| Connect to Origin | Ties a freshly spawned particle back to the origin. Default value: false |
| Texture Mirror | Flips alternating texture tiles. Default value: true |
| Texture Frequency | Sets how many texture wraps occur per trail emitter sequence, according to the Texture Mapping type. Valid values: 0+Default value: 1 |
| Lock Anchor Points | Pins the texture's UV anchor points in place instead of letting them track the emitter location. Default value: false |
| Texture Mapping | Maps the chosen texture either onto each particle quad or across the whole trail stream. Default value: **Per Particle** |

**Note**
With only one light source present, some or all particles on **Trail** emitters may render unlit (black). This shows up most clearly when the sun is the lone light source and the time of day is set to noon. To work around it:
Drop an Environment Probe into the scene so it produces indirect lighting. For details, see Environment Probe.
Switch on Environment Probe Lighting for the particle system by giving the Environment Probe Lighting parameter a value. As an example, `0.5` applies the Environment Probe's light at half intensity. For details, see Lighting Attribute.

### Particle Trail Visibility

A trail segment is drawn once the gap between its start and end grows past the **Min visible distance** value. You can opt to have trails that aren't moving, or moving too slowly, stop drawing on their own. That comes in handy for particle trail effects that should only appear while the emitter is in motion.

These are the movement parameters available for the **Trail** emitter.

**Related Movement Attributes**

| Parameter | Description |
| --- | --- |
| Min visible segment length | (Trail Emitter (CPU) only) Tail particles show only after they have traveled the set distance. Default value: false |
| Min visible distance | (Trail Emitter (CPU) only) Sets the smallest gap between a trail segment's start and end. Any segment shorter than this turns transparent. Valid values: 0+Default value: 0 |

## Using the Preview Panel

### Using the Preview Panel

The **Preview** panel inside the **Particle Editor** lets you watch your particle effects play.

This panel offers these features:

1. Show content within the viewport

1. Show the main menu

1. Pick which emitter hierarchies appear in the viewport

1. Restore the viewport to its default settings

1. Switch time-of-day visibility to approximate the time of day

1. Switch the particles wireframe display on or off

1. Run the timeline playback

1. Play, pause, and step forward

1. Restart emitter playback

1. Loop the playback

The following **Preview** panel options are reachable from both the main menu and the context menu.

| Option | Description |
| --- | --- |
| Import Mesh | Brings in a game mesh to view. |
| Play | Switches playback on or off. |
| Pause | Halts playback. |
| Step forward | Advances by a single frame. |
| Play loop | Switches playback between play-once and looping. |
| Reset | Returns playback to the start. |
| Reset camera position | Returns the preview camera to its default placement. |
| Show/Hide overdraw | Switches overdraw display in the editor on or off. |
| Wireframe view | Switches the particles wireframe display on or off. |
| Show/Hide particle count | Switches the particle count display on or off. |
| Show/Hide bounding box | Switches the emitter bounding box display on or off. |
| Show/Hide gizmo | Switches the preview window transform gizmo display on or off. |
| Show/Hide playback controls | Switches the preview playback controls display on or off. |
| Show/Hide grid | Switches the preview grid display on or off. |
| Show/Hide emitter shape | Switches on or off the visualization of shape emitters and their relative coordinates. |
| Background color | Brings up the color picker so you can set the preview background color. |
| Grid color | Brings up the color picker so you can set the preview grid color. |
| Reset colors | Returns the background and grid to their default colors. |
| Move on spline | Shows a spline in the Preview panel for the emitter to travel along. This is handy for previewing the emitter motion. |
| Reset spline settings | Turns off every spline setting. |
| Reset to default | Returns the preview window to its default configuration. |
| Close | Shuts the Preview panel. |

## Comment Attribute

### Comment Attribute

Store or change notes about an emitter in the **Comment** text box.

## Configuration Attribute

### Configuration Attribute

The **Configuration** attribute is where you set the minimum and maximum specs for your particle emitters.

**Configuration Attribute Parameters for CPU Emitters**

| Name | Description |
| --- | --- |
| Config Min | Sets the lowest system configuration level at which the effect plays. When the configuration falls below this value, the item won't show. Pick from Low, Medium, High, or VeryHigh. Default value: **Low** |
| Config Max | Sets the highest system configuration level at which the effect plays. When the configuration rises above this value, the item won't show. Pick from Low, Medium, High, or VeryHigh. Default value: **VeryHigh** |
| Platforms | Sets which platform the effect runs on. Default value: all selected (true) |

## Emitter Attribute

### Emitter Attribute

The **Emitter** attribute is where you set how the location and spawning behavior of the particle and emitter shape are controlled. The parameters refresh according to the type you pick.

**Emitter Attribute Parameters**

| Name | Description |
| --- | --- |
| Particle Type | Sets whether the emitter is a CPU or GPU type. |
| Emitter Shape Type | Sets the emitter shape type. |
| Relative Particle Movement | Sets how the particle moves within the emitter's space. Below is an example of particles emitted upward from an emitter: Default value: **No** |
| Parameter Inheritance | Sets the source for the default (starting) effect parameters. The chosen source brings these consequences:To return parameters to the default values found in the `DefaultParticleEmitters.xml` file, right-click the parameter and pick **Reset to default**. You can adjust the project's default values through that same file. Saving effects to `.xml` libraries writes out only the non-default values. Loading effects back from those `.xml` libraries uses whatever default values currently apply to the effect's inheritance as the base.When you change a parent effect's parameters, the unchanged parameters of every child (and descendant) that has **Parent** selected refresh right away. |
| Spawn Indirection | This parameter takes the following values: This parameter works only within the same CPU or GPU particle type. |
| Attach Type | Sets where emission occurs when the parent emitter carries geometry. Default value: **None** |
| Attach Form | Sets which elements of the geometry particles emit from. Default value: **Vertices** |
| Count | Sets the total count of particles active at once and thereby fixes the emission rate (Count/Particle Lifetime). You can set a Random value and the Strength Over Emitter Life curve. Valid values: `0+` |
| Maintain Density | Raises the emission rate (and particle count) as an emitter moves, so it holds the same spatial density it had when still. You can scale that increase from 0 to 1. Valid values: `0+` |
| Continuous | When false, releases every particle at once and then dies. When true, releases particles steadily across the emitter lifetime. When true with Emitter Lifetime = 0, releases particles steadily at a rate of Count/Particle Lifetime per second, with no end. Default value: false |
| Spawn Delay | Holds back the emitter's start for the set time. This is handy for delaying subeffects relative to the overall emitter creation time. A Random value is available.Valid values: `0+`Default value: `0` |
| Emitter Lifetime | When Continuous = true, sets the emitter's lifetime. Emitter lifetime has no bearing on noncontinuous effects, which always vanish as soon as they finish emitting their particles. A Random value is available.Valid values: `0+`Default value: `0` (infinite lifetime) |
| Pulse Period | When greater than 0 and Continuous = false, restarts the emitter over and over at this interval. A Random value is available.Valid values: anyDefault value: `0` |
| Orient to Velocity | Locks the particle x-axis to the velocity direction. You can still apply Rotation parameters to turn the particle further. Default value: false |
| Position Offset | The XYZ entries set where particles spawn relative to the emitter itself, measured in emitter space. Valid values: any Default values: `0`, `0`, `0` |
| Random Offset | The XYZ entries set the extent of a random spawning box in either direction, out from the position offset. Valid values: any Default values: `0`, `0`, `0` |
| Offset Roundness | Sets what fraction of the spawning volume's corners are rounded. Valid values: `0` (box shape) to `1` (ellipsoid shape)Default value: `0` |
| Offset Inner Fraction | Sets the ratio of inner to outer spawning volume. Valid values: `0` (spawn throughout the whole volume) to `1` (spawn only at the surface)Default value: `0` |

## Lighting Attribute

### Lighting Attribute

The **Lighting** attribute is where you set how the particle lighting is controlled.

**Lighting Attribute Parameters**

| Name | Description |
| --- | --- |
| Light Source | (CPU only) Makes each particle generate a deferred light whose color matches the Color value.Valid values: `0+`Default value: false, `0`, `0` |
| Diffuse Lighting | Scales the particle color for dynamic (diffuse) lighting. Valid values: `0+`Default value: `1` |
| Diffuse Backlighting | Sets what fraction of diffuse lighting reaches the particle's unlit directions.Valid values: `0` (standard diffuse, where normals facing the light are lit most) to `1` (omnidirectional diffuse, where light reaches all normals equally).Default value: `0` |
| Emissive Lighting | Scales the particle color for steadily emitted light. Add a value to give a particle a glowing look. Valid values: `0+`Default value: `0` |
| Environment Probe Lighting | (CPU only) Sets how much diffuse lighting comes in from environment probes.Valid values: `0` to `1`Default value: `0` |
| Receive Shadows | (CPU only) Lets shadows fall on the particles. Default value: false |
| Cast Shadows | (GPU and geometry particles only) Lets particles throw shadows. Default value: false |
| Not Affected by Fog | (CPU only) Makes particles disregard scene fog. Default value: false |

**Note**
With only one light source present, some or all particles may render unlit (black). To work around it:
Drop an environment probe into the scene so it produces indirect lighting. For details, see the **Environment Probe** component.
Give the **Environment Probe Lighting** parameter a value to switch on environment probe lighting for the particle system. As an example, `0.5` applies the environment probe's light at half intensity.

## Movement Attribute

### Movement Attribute

The **Movement** attribute is where you set how the particle's movement is controlled.

For the **Air Resistance**, **Gravity Scale**, **Turbulence 3D Speed**, **Turbulence Size**, and **Turbulence Speed** parameters, a **Random** value plus **Strength Over Emitter Lifetime** and **Strength Over Particle Lifetime** curves are available.

**Movement Attribute Parameters**

| Name | Description |
| --- | --- |
| Min visible segment length | (Trail Emitter (CPU) only) Tail particles show only after they have traveled the set distance. Default value: false |
| Min visible distance | (Trail Emitter (CPU) only) Sets the smallest gap between a trail segment's start and end. Any segment shorter than this turns transparent. Valid values: `0+`Default value: `0` |
| Speed | Sets the starting speed of particles. A Random value plus a Strength Over Emitter Lifetime curve are available. Valid values: anyDefault value: `5` |
| Acceleration | The XYZ entries fix a constant acceleration that world space applies to the particles. Valid values: anyDefault value: `0`, `0`, `0` |
| Inherit Velocity | Sets how much of the starting velocity carries over from the particle's parent. For indirect particles that source is the parent particle's velocity; for direct particles it is the emitter's velocity. Valid values: anyDefault value: `0` |
| Bind Emitter to Camera | (CPU only) Snaps the emitter onto the main camera's position. Together with Space Loop, it's handy for a rain or snow effect the player can't outrun. Default value: false |
| Space Loop | (CPU only) Cycles particles within a region around the camera, bounded by Camera Min/Max Distance (under the Visibility tab). This is handy for a rain or snow effect with an effectively endless spawning area. Default value: false |
| Air Resistance | Particles act as though pushing against resistance and lose speed over time. Valid values: `0+`Default value: `0` |
| Gravity Scale | Scales world gravity by a multiple before applying it to particles. For most physicalized particles, use 1 (and rely on air resistance for drag). Buoyant particles such as smoke take a negative value. Valid values: anyDefault value: `0`, `0`, `0` |
| Turbulence 3D Speed | Adds a 3D, random, turbulent motion to the particle at the set average speed. Valid values: `0+`Default value: `0` |
| Turbulence Size | Adds a spiral motion to the particle at the set radius. The spiral's axis comes from the particle's velocity. Valid values: `0+` |
| Turbulence Speed | When Turbulence Size is above 0, sets the angular speed of the spiral motion, in degrees/second. Valid values: anyDefault value: `0` |
| Target Attraction | Sets how particles act when the emitter is tied to a target. By default, every particle is drawn toward any target the emitter links to; these parameters tailor that behavior.Valid values: anyDefault value: `0` |

## Rotation Attribute

### Rotation Attribute

The **Rotation** attribute is where you set how the particle's rotation is controlled.

**Rotation Attribute Parameters**

| Name | Description |
| --- | --- |
| Init Angles | The XYZ entries set the spawn-time starting angle of particles, in degrees. With Facing = Camera particles, only the y-axis counts, standing for screen-space rotation. With 3D particles, every axis counts, standing for emitter local space. Valid values: anyDefault value: `0` |
| Random Angles | The XYZ entries set the random variation (bidirectional), in degrees, on Init Angles. Valid values: `0+`Default value: `0` |
| Rotation Rate X, Y, Z | Sets the constant particle rotation in degrees/second. The axes match Init Angles. A Random value plus Strength Over Emitter Lifetime and Strength Over Particle Lifetime curves are available. Valid values: anyDefault value: `0` |

## Size Attribute

### Size Attribute

The **Size** attribute is where you set how the particle's size and shape are controlled.

For the **Size**, **Pivot**, and **Stretch** parameters, a **Random** value plus **Strength Over Emitter Lifetime** and **Strength Over Particle Lifetime** curves are available.

**Size Attribute Parameters**

| Name | Description |
| --- | --- |
| Lock Aspect Ratio | Holds the particle aspect ratio steady.Default value: false |
| Size X, Y, Z | Sets the world particle size. For 2D sprite particles, only **X** and **Y** apply. For geometry particles, **X**, **Y**, and **Z** apply. For details, see the Geometry parameter. Valid values: `0`+ Default value: `1` |
| Pivot X, Y, Z | Relocates the sprite's pivot. On 2D sprite particles only **X** and **Y** are used; on geometry particles **X**, **Y**, and **Z** are all used. For details, see the Geometry parameter. Valid values: `-1` to `+1` Default value: `0` (texture center) |
| Stretch | Sets how much stretch, in seconds, is applied to the particle along its direction of travel. It builds on the current velocity and by default stretches in both directions. **Offset Ratio** – Shifts the center of stretching. `0` = stretch both directions `1` = stretch backward only –1 = stretch forward only.Valid values: `0+`Default value: `0` |
| Tail Length | (CPU only) How long the particle's tail runs, in seconds. The particle texture is stretched along the tail. **Tail Steps** – The number of tail segments. A higher count yields smoother tail curves for nonlinear, moving particles.Valid values: `0+`Default value: `0` |
| Min Pixels | (CPU only) Pads the particle's actual rendered size by the set pixel count. It comes in handy for key effects that ought to remain visible even far off. Valid values: `0+`Default value: `0` |

## Visibility Attribute

### Visibility Attribute

The **Visibility** attribute is where you set how the particle's visibility is controlled.

**Visibility Attribute Parameters**

| Name | Description |
| --- | --- |
| Camera Non Facing Fade | When on, this parameter tunes each particle's transparency by its angle to the camera. You can set it to fade out particles at steep angles, which masks the look of thin polygons. Use the **Fade Curve** tool to dial the fade against the angle. Default value: false |
| View Distance Adjust | Scales the automatically computed fade-out camera distance. Valid values: `0`+Default value: `1` |
| Camera Min/Max Distance | Sets the camera range across which particles render. A default of 0 means an unlimited range. Valid values: `0`+Default value: `0` |
| Camera Distance Offset | Pushes the emitter away from the camera. Valid values: anyDefault value: `0` |
| Fade Strength Min/Max Distance | (GPU only) Sets the camera distance at which particles fade. Default value: `0`, `0` |
| Sort Offset | Biases the distance used for sorting, which lets you tailor the sort order inside an emitter tree. Out of the box, subemitters draw in their listed order within the effect; once the bias reaches 0.01 or above, that order is overridden. Bump the bias higher to position the emitter against other transparent objects in the level. Valid values: anyDefault value: `0` |
| Sort Bounds Scale | Sets the emitter point used for sorting. `1` = bounds nearest `0` = origin `-1` = bounds farthestValid values: anyDefault value: `0` |
| Draw Near | Renders particles in a near first-person space (with weapons). Default value: false |
| Draw on Top | Renders particles over everything else (no depth test). Default value: false |
| Visible Indoors | For use in vis areas. Default value: Both |
| Visible Underwater | For use with ocean and water volumes. Default value: Both |

## Using Particle Editor Keyboard Shortcuts

### Using Particle Editor Keyboard Shortcuts

Nearly every command in the **Particle Editor** menus also has a keyboard shortcut. To change those shortcuts, click **Edit**, **Edit Hotkeys**, then adjust them as you like in the **HotKey Configuration** window.Hotkey Configuration

**Export**
Writes the keyboard shortcut (hotkey) list out to a file.

**Import**
Loads a keyboard shortcut (hotkey) list in from a file.

**Reset to Default**
Returns every keyboard shortcut (hotkey) to the editor's default settings.

**Click to assign**
Captures a new keyboard shortcut when you click the shortcut. Right-clicking the shortcut clears it. Click **OK** to keep your changes.

The **Particle Editor** relies on the keyboard shortcuts that follow.

## Creating and Managing Particle Emitters

### Creating and Managing Particle Emitters

The **Particle Editor** is where you create, edit, and manage emitters for particle effects. For more on the emitter attributes and parameters shown in the **Attributes** panel, see Particles Attributes Reference.

You need a particle library in place before you can create or edit emitters. For more, see Adding Particle Libraries.

### Creating Emitters

Follow these steps to create an emitter. A library must already exist.

**To create new emitters**

1. From Lumberyard Editor, open **Tools**, **Particle Editor**.

1. Within the **Libraries** panel, under your chosen library, click **Add Particle**. As an alternative, right-click the library name and pick **Add New**, **Add Particle**.

1. Type a name for the emitter and press **Enter**. Keep special characters out of the name.

1. Within the **Attributes** panel, change the attributes and parameters however you need.

### Editing Emitters

Follow these steps to edit an emitter's attributes and parameters.

**To edit emitter attributes and parameters**

1. From Lumberyard Editor, click **Tools**, **Particle Editor**.

1. Within the **Libraries** panel, pick an emitter.

1. Within the **Attributes** panel, tune the attribute and parameter settings and values until you get the effect you want.

### Duplicating Emitters

Follow these steps to duplicate an emitter. Any child emitters tied to it are duplicated as well.

**To duplicate emitters**

1. From Lumberyard Editor, click **Tools**, **Particle Editor**.

1. Within the **Libraries** panel, choose the emitter you want to duplicate. Right-click it and pick **Duplicate**. As an alternative, press **Ctrl+D**.

1. Within the dialog box, give the emitter a name and click **OK**.

**Topics**
+ Creating Emitters
+ Editing Emitters
+ Duplicating Emitters
+ Creating Child Emitters
+ Organizing Emitters in a Library
+ Reverting Changes to Emitter Attributes

## Creating Child Emitters

### Creating Child Emitters

Building a child emitter means first setting the parent effect, then attaching the child emitter onto the parent particles. You can hang several child emitters off a single parent particle. A particle effect may carry any number of child effects (also called subeffects), and you nest them within a library by dragging and dropping them where you want.

**To create child emitters**

1. From Lumberyard Editor, open **Tools**, **Particle Editor**.

1. Within the **Libraries** panel, right-click the emitter you want to give a child emitter. Pick **Add New**, **Add Particle**.

1. Give the child emitter a name, then press **Enter**.

**To assign an existing emitter to be a child**
+ Release one emitter on top of another, and it tucks beneath as a child.

**To remove a child emitter from a parent**
+ Move the child emitter to wherever you prefer. Dropping it on the library name instead detaches it from its parent, and it then lands at the foot of the emitter stack.

Lumberyard offers two kinds of child effects:
+ **Regular child effects** – These act as standalone effects, even though they spawn with and attach to their parent. Each carries its own parameters and lifetime, so the overall effect can be built from several parts.
+ **Second-generation child effects** – These attach to the parent effect's individual particles. One separate emitter spawns per parent particle, and those emitters ride along with their parent particles. That opens the door to more elaborate effects. You can nest second-generation effects repeatedly to reach third-generation (and beyond) effects.

One example of a child effect is hanging an emitter on a parent particle so it leaves trailing particles behind. You pull this off with the **Spawn Indirection** attribute.

## Organizing Emitters in a Library

### Organizing Emitters in a Library

Every particle emitter shows up in the **Libraries** panel. You can arrange your emitters and form relationships among them — for instance, keeping single emitters or emitters with assorted child hierarchies. You can also build directories and groups inside each library to organize your particle effects. The **Libraries** panel renders that relationship as a tree hierarchy.

A visual cue marks where an emitter will land based on where your cursor sits. For example, when you drop an emitter onto another emitter or onto a folder for grouping, the folder row lights up with a blue stroke.
