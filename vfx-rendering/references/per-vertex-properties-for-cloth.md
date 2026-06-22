# Per Vertex Properties For Cloth, Particle Effects Best Practices, Adding Particle Libraries, Creating Custom Attribute Panels ...

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Per vertex properties for cloth; Particle Effects Best Practices; Adding Particle Libraries; Creating Custom Attribute Panels; Using the Particle Editor; Using the Color Picker; Customizing the Particle Editor UI; Angle Emitter \(CPU and GPU\); Box Emitter \(CPU and GPU\); Circle Emitter \(CPU and GPU\); Point Emitter \(CPU and GPU\); Working with Emitter Shape Types; Sphere Emitter \(CPU and GPU\).

## Per vertex properties for cloth

### Per vertex properties for cloth

This feature is in preview release and is subject to change.

Using your content tool's vertex color features, you can dial in cloth properties one particle at a time. Within the **Cloth** modifier in **FBX Settings**, you pick which vertex color stream and which color channel inside it stands for each property. You can dedicate a separate stream to each property, or pack several properties into one vertex color stream by storing them across different color channels.

**Inverse Mass**
**Inverse Mass** works out a per-cloth-particle mass value. With no vertex color stream supplied, **Inverse Mass** defaults to **1.0** on every vertex. The valid range for **Inverse Mass** runs from **0.0** to **1.0**.
An **Inverse Mass** of **0.0** drops the vertex out of the cloth simulation, so vertices set to **0.0** stay static.
Each particle's mass follows `VertexMass = 1.0/InverseMass`. So an **Inverse Mass** of **0.3** in the color channel yields a particle mass of `3.33`. A smaller **Inverse Mass** therefore means a heavier cloth particle.

**Motion Constraints**
**Motion constraints** confine a simulated cloth particle to a sphere-shaped region whose position is relative to the matching unsimulated vertex. For a detailed explanation of **Motion Constraints**, see [Cloth simulation constraints](nvidia-cloth-constraints.md).
This per-vertex **Motion Constraints** property sets the sphere's radius. **Motion Constraints** accept values from **0.0** to **1.0**.
A **Motion Constraints** value of **0.0** locks the cloth particle onto its matching unsimulated vertex.

**Backstop**
**Backstop** keeps a simulated cloth particle out of a sphere-shaped region whose position is relative to the matching unsimulated vertex. Two **Backstop** properties are definable per vertex: **Backstop Offset** and **Backstop Radius**. For a detailed explanation of **Backstop**, see [Cloth simulation constraints](nvidia-cloth-constraints.md).

**Backstop Offset**
**Backstop Offset** sets how far the backstop sphere sits along the normal of the matching unsimulated vertex. Its **0.0**-to-**1.0** range is remapped onto a span between **-1.0** and **1.0**.
A **Backstop Offset** of **0.0** remaps to **-1.0** and parks the backstop sphere in front of the unsimulated vertex.
A **Backstop Offset** of **1.0** parks the backstop sphere behind the unsimulated vertex.
A **Backstop Offset** of **0.5** remaps to **0.0** and parks the backstop sphere on the unsimulated vertex.

**Backstop Radius**
**Backstop Radius** works out the radius of the backstop sphere. **Backstop Radius** accepts values from **0.0** to **1.0**.
A **Backstop Radius** of **0.0** switches off the backstop for that vertex.

## Particle Effects Best Practices

### Particle Effects Best Practices

When weighing particle best practices, the scene's total particle count isn't the make-or-break factor. Total fill-rate, physics, and — to a degree — spawn rate carry more weight. Here are some best practices for working with particles:
+ Restrict soft particles to subemitters that sit near the ground and carry only small particles. Build matching subemitters higher up whose particles never touch the ground and therefore don't need to be soft.
+ When sharp detail isn't needed, reach for low-resolution textures and texture compression.
+ Favor an alpha texture at high or average opacity over additive blending.
+ Every second-generation effect spins up an emitter for each particle in the parent effect. Lean on this sparingly, since it can get expensive.
+ Use physicalized particles sparingly because they are expensive. Split an effect into subeffects so only a handful of large particles carry physics for looks, while the rest drop through the ground or fade out fast.
+ Rather than stacking many overlaid sprites for chaotic glow, run just two particles at once. Tune their lifetime and rotation rate with care, and set **Alpha**, **Color**, and **Size** curves that combine chaotically. Or bump up the **Emissive Lighting** parameter.
+ For large, full-screen particles, set a **Fill Rate Cost** value of 1 or higher.
+ For small particles like sparks, set a maximum distance so they don't render as tiny single-pixel dots. Use the lowest **Config spec** setting to disable small particles used in collisions.

## Adding Particle Libraries

### Adding Particle Libraries

An XML-based library file is where particle effect data lives.

**To add a particle library**

1. Within the **Particle Editor**, do any one of these:
   + Choose **Create new library**.
   + Choose **File**, **Add library**.
   + Open the drop-down arrow on the **Libraries** panel and choose **Add library**.
   + Click the ![[Particle Editor library]] icon to the right of the search bar.

![[Create libraries in the Particle Editor.]]

1. In **Libraries**, with the default name highlighted, type a name for the library.

1. Choose **Add Particle** or **Add Folder**, then type a name for the new particle or folder.

## Creating Custom Attribute Panels

### Creating Custom Attribute Panels

Build a custom particle attribute panel to keep the parameters you use most within easy reach. Dragging parameters out of an existing standard panel copies them into the custom panel, while dragging them out of a custom panel moves them into the new one. To grab several parameters together, hold **Ctrl** as you select them.

As you reposition a panel, an indicator previews each valid drop spot. With no indicator showing, the parameter goes to the end of the panel. The example below shows a custom panel with its drop indicators.

![[Image NOT FOUND]]

**To create a custom attribute panel**

1. From Lumberyard Editor, open **Tools**, **Particle Editor**.

1. Inside the **Particle Editor**, click the menu found on the **Attributes** title bar.

1. Do one of these:
   + Choose **Custom attributes**, **New attribute**.
   + Choose **Custom attributes**, **Import attribute**.
![[Image NOT FOUND]]

1. Name your custom attribute, or browse to the attribute you'd like to import.

1. After it's created, right-click the attribute title bar to rename, empty, or export custom attribute panels.
![[Image NOT FOUND]]

### Custom Attributes Panel Menu Options

The menu options below let you modify your custom attribute panel.

| Option | Description |
| --- | --- |
| New attribute | Adds an empty, custom panel to the Attributes panel. |
| Import attribute | Loads an existing custom attribute panel. The panel is also added to the panel preset list. |
| Panel preset list | Lists the custom panel presets. |
| Reset list | Resets the preset list. |
| Rename | Renames the custom panel. |
| Remove all | Removes all attributes in the panel. |
| Export | Exports the selected custom panel as a .custom_attribute file. The panel is also added to the panel preset list. |
| Close | Closes the custom panel. |

## Using the Particle Editor

### Using the Particle Editor

The tools and features covered here are legacy. To make legacy tools available again inside Lumberyard Editor, switch off the CryEntity Removal gem — either from the Project Configurator or via the command line. The Lumberyard Legacy Reference goes deeper on legacy features.

Turn to the **Particle Editor** to create, edit, preview, and save the particle libraries and emitters used by entities throughout your levels.

**To open the Particle Editor**
+ Within Lumberyard Editor, choose **Tools**, **Particle Editor**. The particle editor icon on the Lumberyard Editor toolbar works too.

![[Particle Editor interface]]

These UI elements make up the **Particle Editor**:
+ **Libraries** panel – Lists the particle art assets. Several libraries can be viewed and worked with at the same time.
+ **Preview** panel – Shows the active, selected particle effect. Its camera moves on its own to frame the whole particle. Pan, zoom, and rotate that camera using the **W**, **A**, **S**, and **D** keys plus the mouse.
+ **Attributes** panel – Shows the property set belonging to whichever particle is selected.
+ **Level of Detail** panel – Shows level of detail (LOD) data for the particles you've added. For more information, see [Managing Particle Level of Detail (LOD)](particle-lod.md).

### Adding a Particle Component

**To add a particle component to your level**
+ Do one of these:
  + Pull a particle emitter out of the **Particle Editor** library and let it drop onto the **Lumberyard Editor** viewport.
  + Pull a particle effect asset out of the **Asset Browser** into your scene, then choose the emitter you'd like from the **Entity Inspector** properties. For more information, see [Entity Inspector](component-entity-inspector.md).
  + Create a **Particle** component entity and point its **Particle effect library** parameter at the effect. For more information, see the **[Particle](component-particle.md)** component and [Adding Components to an Entity](component-working-adding.md).

## Using the Color Picker

### Using the Color Picker

Reach for the color picker to tint your particles with a color and an alpha (opacity) value. Your palette libraries can be saved and shared with others.

**To use the Color Picker**

1. From Lumberyard Editor, open **Tools**, **Particle Editor**.

1. Within the **Libraries** panel, pick an emitter.

1. Open the **Attributes** panel, and under **Particles** click the **Color** parameter's color swatch.
![[Image NOT FOUND]]

These pieces make up the **Color Picker**:

1. **Eye dropper** – Picks a color anywhere on your screen, with magnification.

1. **Current** and **New** color – Shows the color you have now alongside the one you're choosing.

1. **HTML and RGB values** – Takes the color value inputs.

1. Color window – Browse the available colors to choose from.

1. **Channels** – Narrows the hue range using RGB and CMY color sets.

1. Hue, Saturation, Value, and Alpha – Sliders for choosing a new color.

1. **Default Library** palette – Shows the active library palette as a list or grid.

1. Help icon – Opens the online help topic for the **Color Picker**.

### Using the Palette Libraries

Set up a palette library to hold your collection of custom colors. You can keep more than one palette library.

![[Image NOT FOUND]]

The palette library menu offers the following actions.

| Option | Description |
| --- | --- |
| List | Displays a list view with name or RGBA values. |
| Grid | Displays the palette as a grid of color swatches. |
| Preset preview size | Changes the palette swatch size. |
| Create New Library | Creates a blank palette library. |
| Libraries | Displays a list of imported palette libraries. |
| Load Library | Imports a saved palette library. |
| Export | Exports the current palette library to a file. |
| Rename Library | Renames the current palette library. |
| Remove Library | Removes the current palette library. |
| Reset to default | Resets the current library to the default palette. |
| Remove All Libraries | Removes all palette libraries from the libraries list. This does not delete exported library palettes. |

## Customizing the Particle Editor UI

### Customizing the Particle Editor UI

A customizable interface lets you arrange the **Particle Editor** workspace into whatever layout suits you. Every panel can be moved: undock a panel to float it as its own window, or dock it somewhere new to rework the overall layout. Save your custom arrangements to reopen later or pass along to others.

You can customize the **Particle Editor** in these ways:

**Floating panels**
Drag a panel's title bar to pull it off the editor and turn it into a floating window.

**Docking panels**
Dock panels along the window edges or wherever an orange highlight shows up. To dock a floating panel, drag its title bar back into the **Particle Editor** window.

**Tabbing panels**
Docking one panel inside another creates a tabbed view. Switch tabs to reveal one panel while hiding the other. This keeps fewer panels onscreen at once.

**Showing or hiding panels**
Decide which panels stay on screen through **View**, where each panel can be toggled visible or hidden.

**Resetting the layout**
Send the **Particle Editor** back to its starting arrangement via **View**, **Reset to Default Layout**. That seats **Libraries** top-left, **Preview** middle-left, **Level of detail** bottom-left, with **Attributes** along the right side.

**Exporting a layout**
Custom layouts can be exported and shared. Once you've built a layout, click **View**, **Export layout**, then go to wherever you want the layout file saved.

**Importing a layout**
To bring in custom layouts, click **View**, **Import layout**, then find and select the layout file.

## Angle Emitter \(CPU and GPU\)

### Angle Emitter (CPU and GPU)

Driven by its parameters, the **Angle** emitter sends particles out in a directional pattern. This governs the angle at which they leave the source.

Below are the **Angle** emitter parameters (CPU).

![[Image NOT FOUND]]

**Angle Emitter Parameters for CPU Attributes**

| Parameter | Description |
| --- | --- |
| Focus Angle | Specifies the number of degrees to rotate from the y-axis. Valid values: 0 (up) – 180 (down)Default value: 0 |
| Focus Azimuth | Specifies the number of degrees to rotate the new axis about the y-axis. Valid values: any (0, 360 = North, 90 = West, 180 = South, 270 = East)Default value: 0 |
| Focus Camera Direction | Sets the focus direction to face the camera. You can set a Random value and the Strength over Emitter Lifetime curve. Valid values: 0 – 1Default value: 0 |
| Focus Gravity Direction | Ignores the emitter rotation and focuses gravity on world Z. Default value: false |
| Focus Rotates Emitter | Default value: false |
| Emit Offset Direction | If true, changes each particle's emission direction to align with its offset from the origin. Default value: false |
| Emit Angle | Sets the angle deviation of an emitted particle from the default focus (+Y) axis. 0 = up, 90 = horizontal, 180 = down. This is the maximum angle from the focus. You can set a Random value (determines minimum angle) and the Strength over Emitter Lifetime curve. Valid values: 0 – 180Default value: 0 |
| Curvature | Sets how far to bend the vertex normals for Facing=Camera particles into a spherical shape. This affects lighting. Valid values: 0 (flat) – 1 (hemispherical shape)Default value: 1 |

Below are the **Angle** emitter parameters (GPU).

![[Image NOT FOUND]]

**Angle Emitter Parameters for GPU Attributes**

| Parameter | Description |
| --- | --- |
| Focus Angle | Specifies the number of degrees to rotate from the y-axisValid values: 0 (up) – 180 (down)Default value: 0 |
| Focus Azimuth | Specifies the number of degrees to rotate the new axis about the y-axis. Valid values: any (0, 360 = North, 90 = West, 180 = South, 270 = East)Default value: 0 |
| Emit Angle | Sets the angle deviation of an emitted particle from the default focus (+Y) axis. 0 = up, 90 = horizontal, 180 = down. This is the maximum angle from the focus. You can set a Random value (determines minimum angle) and the Strength over Emitter Lifetime curveValid values: 0 – 180Default value: 0 |

## Box Emitter \(CPU and GPU\)

### Box Emitter (CPU and GPU)

With the **Box** emitter, particles are released across the shape's axial coordinate system. That makes it well suited for building elaborate planar and rectangular effects.

Below is how the **Box** emitter looks inside the **Preview** viewport.

These are the parameters available for the **Box** emitter.

**Box Emitter Parameters**

| Parameter | Description |
| --- | --- |
| Emitter Size XYZ | Sets the size of the box emitter in meters. Valid values: 0+ (radius)Default value: 5 |
| Confine XYZ | Keeps the particles rendering inside the box dimensions on every axis. Default value: false |
| Spawn Pos XYZ | The XYZ entries set where particles spawn relative to the emitter, measured in emitter space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: any Default value: 0, 0, 0 |
| Spawn Pos XYZ Random | Adds an extra random layer: the XYZ entries set how far random spawning can reach in either direction from the spawn position. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
| Velocity XYZ | The XYZ entries set the velocity given to particles in world space. The direction of that velocity also fixes the axis the velocity spread wraps around. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault values: 0, 0, 0 |
| Velocity XYZ Random | Adds an extra random layer: the XYZ entries set the random velocity given to particles in world space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |

## Circle Emitter \(CPU and GPU\)

### Circle Emitter (CPU and GPU)

The **Circle** emitter releases particles across the shape's axial coordinate system (refer to the diagram below). That makes it well suited for building elaborate circular and cylindrical effects.

Below is how the **Circle** emitter looks inside the **Preview** viewport.

These are the parameters available for the **Circle** emitter.

**Circle Emitter Parameters**

| Parameter | Description |
| --- | --- |
| Emitter Size | Sets the size of the circle emitter in meters. Valid values: 0+ (radius)Default value: 5 |
| Spawn Pos XYZ | The XYZ entries set where particles spawn relative to the emitter itself, measured in emitter space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: any Default value: 0, 0, 0 |
| Spawn Pos XYZ Random | Adds an extra random layer: the XYZ entries set how far random spawning can reach in either direction from the spawn position. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
| Spawn Pos Increment XYZ | Each following particle spawns at stepped positions along the axis across the emitter size, driven by a percentage. As an example, a value of 20 means one particle spawns at every 20% step along the axis, so 5 particles fill the axis to reach 100%. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: any (percentage)Default value: 0 |
| Spawn Pos Increment XYZ Random | Supplies a further randomization layer so each particle spawns at percentages across the axis, on its own apart from the Spawn Pos Increment parameter. A Random value plus a Strength Over Emitter Lifetime curve are available. Valid values: any (percentage)Default value: 0 |
| Velocity XYZ | The XYZ entries set the velocity given to particles in world space. The direction of that velocity also fixes the axis that velocity spread wraps around. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault values: 0, 0, 0 |
| Velocity XYZ Random | Adds an extra random layer: the XYZ entries set the random velocity given to particles in world space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |

## Point Emitter \(CPU and GPU\)

### Point Emitter (CPU and GPU)

The **Point** emitter releases particles in a spherical spread out from the origin. That lets you tune the spread angle to build elaborate conical and spherical effects.

These are the parameters available for the **Point** emitter.

**Point Emitter Parameters**

| Parameter | Description |
| --- | --- |
| Spawn Offset | Pushes the spawning of particles spherically outward at a distance from the emitter origin. Valid values: 0+ (radius)Default value: 0 |
| Spawn Pos XYZ | The XYZ entries set where particles spawn relative to the emitter itself, measured in emitter space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
| Spawn Pos XYZ Random | Adds an extra random layer: the XYZ entries set how far random spawning can reach in either direction from the spawn position. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
| Velocity XYZ | The XYZ entries set the velocity given to particles in world space. The direction of that velocity also fixes the axis that velocity spread wraps around. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault values: 0, 0, 0 |
| Velocity XYZ Random | Adds an extra random layer: the XYZ entries set the random velocity given to particles in world space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
| Velocity Spread | Limits the angle of the spherical spread along the direction of the velocity XYZ vector. For instance, 360 = Sphere, 180 = Hemisphere, and so forth. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: 0 – 360Default value: 360 |

## Working with Emitter Shape Types

### Working with Emitter Shape Types

The Particle Editor offers a set of emitter shape types you can apply for a range of effects — for example, reaching for the **Beam** emitter when you want fire effects.

**To choose the emitter shape type**

1. From Lumberyard Editor, open **Tools**, **Particle Editor**.

1. Within the **Libraries** panel, pick an emitter.

1. Within the **Attributes** panel, pick **Emitter**.

1. At **Emitter Shape Type**, select the shape type. These are the emitter shape types that are supported:
   + **Angle**
   + **Beam**
   + **Box**
   + **Circle**
   + **Point**
   + **Sphere**
   + **Trail**

Most emitters come in both CPU and GPU particle flavors. Whether a given emitter's velocity runs on world or shape axial coordinates depends on its type. To see the shape XYZ coordinates, right-click the **Preview** viewport and pick **Show Emitter Shape**.

**Topics**
+ Angle Emitter (CPU and GPU)
+ Beam Emitter (CPU)
+ Box Emitter (CPU and GPU)
+ Circle Emitter (CPU and GPU)
+ Point Emitter (CPU and GPU)
+ Sphere Emitter (CPU and GPU)
+ Trail Emitter (CPU)

## Sphere Emitter \(CPU and GPU\)

### Sphere Emitter (CPU and GPU)

The **Sphere** emitter releases particles across the shape's axial coordinate system (refer to the diagram below). That makes it well suited for building elaborate spherical effects.

Below is how the **Sphere** emitter looks inside the **Preview** viewport.

These are the parameters available for the **Sphere** emitter.

**Sphere Emitter Parameters**

| Parameter | Description |
| --- | --- |
| Emitter Size | Sets the size of the sphere emitter in meters. Valid values: 0+ (radius)Default value: 5 |
| Spawn Pos XYZ | The XYZ entries set where particles spawn relative to the emitter itself, measured in emitter space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: any Default value: 0, 0, 0 |
| Spawn Pos XYZ Random | Adds an extra random layer: the XYZ entries set how far random spawning can reach in either direction from the spawn position. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
| Spawn Pos Increment XYZ | Each following particle spawns at stepped positions along the axis across the emitter size, driven by a percentage. As an example, a value of 20 means one particle spawns at every 20% step along the axis, so 5 particles fill the axis to reach 100%. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: any (percentage)Default value: 0 |
| Spawn Pos Increment XYZ Random | Supplies a further randomization layer so each particle spawns at percentages across the axis, on its own apart from the Spawn Pos Increment parameter. A Random value plus a Strength Over Emitter Lifetime curve are available. Valid values: any (percentage)Default value: 0 |
| Velocity XYZ | The XYZ entries set the velocity given to particles in world space. The direction of that velocity also fixes the axis that velocity spread wraps around. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault values: 0, 0, 0 |
| Velocity XYZ Random | Adds an extra random layer: the XYZ entries set the random velocity given to particles in world space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
