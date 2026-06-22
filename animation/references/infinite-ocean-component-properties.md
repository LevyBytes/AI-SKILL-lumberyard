# Infinite Ocean Component Properties, Infinite Ocean Component Request Bus Interface, Using The Infinite Ocean Component With Script Canvas

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Infinite Ocean Component Properties; Infinite Ocean Component Request Bus Interface; Using the Infinite Ocean Component with Script Canvas.

## Infinite Ocean Component Properties

### Infinite Ocean Component Properties

The parameters below let you reshape how the ocean looks for the **Infinite Ocean** component.

**Contents**
+ [General](#infinite-ocean-component-properties-general)
+ [Animation](#infinite-ocean-component-properties-animation)
+ [Fog](#infinite-ocean-component-properties-fog)
+ [Caustic](#infinite-ocean-component-properties-caustic)
+ [Reflection](#infinite-ocean-component-properties-reflection)
+ [Advanced](#infinite-ocean-component-properties-advanced)
+ [Tessellation Examples](#infinite-ocean-component-tessellation-examples)

### General

The general parameters are described below.

**Enable Ocean Bottom**
Switches the endless plane beneath the ocean on or off.
Default value: `True`

**Water Material**
Draws the ocean using the material you assign here, which has to be a water shader.
The stock material sits in the `lumberyard_version/dev/Engine/EngineAssets/Materials/Water/ocean_default.mtl` directory.
Default value: `ocean_default.mtl`

### Animation

These animation parameters drive wave motion and the scrolling of the water texture, together with wind speed and direction.

**Waves Amount**
Sets how frequent the ocean waves are. Raising the value yields waves that look smaller and more tightly packed.
Default value: `0.75`
Valid values: `0.20` to `5.0`

**Waves Size**
Sets how tall the ocean waves stand.
With **Wave Size**, larger values pair better with smaller **Waves Amount** settings.
Default value: `1.25`
Valid values: `0` to `3.0`

**Waves Speed**
Sets how fast the ocean waves travel.
Default value: `1.0`
Valid values: `0` to `5.0`

**Wind Direction**
Sets the heading of the ocean wind, given in radians.
Default value: `1.0`
Valid values: `0` to `6.28`

**Wind Speed**
Sets how fast the ocean wind blows.
Default value: `40.0`
Valid values: `0` to `1000`

### Fog

These fog parameters govern the thickness and tint of the ocean's underwater fog, modeling how light reflects off, gets absorbed by, and scatters through particulate matter suspended in the water.

**Color**
Sets the tint used to draw the underwater fog.
Default value: `5`, `36`, `32`

**Color Multiplier**
Scales how strong the underwater fog color reads, via this multiplier.
Default value: `0.15`
Valid values: `0` to `1.0`

**Density**
Sets how thick the underwater fog is. Larger values make transparency drop off sooner.
Default value: `0.07`
Valid values: `0` to `1.0`

**Near Fog Color**
Fades the underwater fog tint toward this color in shallow areas.
Stick with the default or pick a near-black color.
Default value: `1`, `7`, `5`

**Example Low Density**
Here the **Density** parameter sits low, leaving the water clearer so the pier's legs and the sand stay visible.

![[Example Infinite Ocean component with low fog density.]]

**Example High Density**
Here the **Density** parameter sits high, turning the water cloudier and hiding detail such as the pier's legs and the sand.

![[Example Infinite Ocean component with high fog density.]]

### Caustic

The caustic parameters below shape how refracted light rays animate and cast onto objects sitting beneath the ocean surface.

**Enable Caustics**
Casts the ocean's caustic effect onto geometry under the ocean surface.
Default value: `True`

**Depth**
The deepest point below the ocean height, in meters, where caustic effects still show.
Default value: `8`
Valid values: `0` to `100.0`

**Intensity**
Sets how bright the light is in the ocean caustic effect. At `0` caustics switch off. Values just above zero read strongly, so jumping from `0` to `0.01` is an abrupt change, for example.
Default value: `1`
Valid values: `0` to `10.0`

**Tiling**
Sets how much the ocean caustic effect tiles. Smaller values stretch it out while larger ones pack the detail tighter.
Default value: `2`
Valid values: `0.10` to `10.0`

**Distance Attenuation**
Sets the falloff distance, measured from the camera, over which the ocean's caustic effects apply.
Smaller values keep caustics nearer the camera.
Bigger values push caustics out away from the camera.
Default value: `10`.
Valid values: `0` to `100.0`

**Example Caustics**
Below is a sample of how light plays across the water under the surface.

![[Example Infinite Ocean component with the caustic parameters.]]

### Reflection

The reflection parameters below cover the reflection texture map's resolution (derived from screen size times resolution scale) plus a group of flags the reflection system applies whenever the camera sits above the ocean.

**Resolution Scale**
How much of the screen resolution feeds rendering of the ocean reflections.
Default value: `0.50`
Valid values: `0` to `1.0`

**Reflect Entities**
Chooses whether entities show up when the ocean's reflections are drawn.
Default value: `True`

**Reflect Objects**
Chooses whether entities that carry the **Mesh** component show up when the ocean's reflections are drawn.
Default value: `True`

**Reflect Terrain**
Chooses whether terrain detail materials show up when the ocean's reflections are drawn.
Default value: `True`

**Reflect Particles**
Chooses whether particles show up when the ocean's reflections are drawn. Picture a torch in your level lit by a flame particle effect: set this to `false` and that flame stops reflecting into the ocean.
Default value: `True`

### Advanced

You'll seldom need to touch the advanced parameters. The **Tessellation** parameter, for one, should be set a single time rather than updated during runtime.

**Tessellation**
Sets how much the ocean water surface geometry is tessellated. For more information, see [Tessellation Examples](#infinite-ocean-component-tessellation-examples).
The **Tessellation** parameter shapes the 3D mesh of the ocean triangles. Bumping it up adds polygons and smooths the ocean surface, at a steeper performance cost.
Default value: `85`
Valid values: `10` to `500`

**Godrays Enabled**
Switches on god rays (sun beams) showing up beneath the ocean surface.
Default value: `True`

**Underwater Distortion**
Sets how much of the scene gets distorted as it renders while the camera is underwater. As a best practice, keep the value under `10`.
Default value: `1`
Valid values: `0` to ∞

### Tessellation Examples

The **Infinite Ocean** component exposes controls for the tessellation level (the count of vertices and polygons) of the generated mesh that forms the ocean surface.

**Note**
The recommendation is to set and tune the **Tessellation** parameter just once to nail the look you want for your level. You can change it at run time, but that makes Lumberyard rebuild the mesh and can throw an unwanted performance hitch. If a run-time change is unavoidable, do it under controlled conditions where the change stays hidden.

**Example Tessellation = 10, low setting**

![[Example Infinite Ocean component with low value for tessellation.]]
Dropping to lower settings takes a clear toll on visual quality.

![[Example Infinite Ocean component with low value for tessellation as it renders in-game.]]
Below, that drop in quality stands out more once **Waves Size** is raised. With fewer vertices left to displace in the simulation, the waves lose their definition.

![[ExampleInfinite Ocean component with low tessellation and waves.]]

**Example Tessellation = 85, default setting**

![[Example Infinite Ocean component with default value for tessellation.]]
For most situations, the default **Tessellation** parameter does the job.

![[Example Infinite Ocean component with default value for tessellation as it renders in-game.]]
Smaller **Waves Amount** values go better with larger **Waves Size** values, while the added tessellation evens out the ocean surface.

![[Example Infinite Ocean component with default values for tessellation and waves.]]

**Example Tessellation = 500, high setting**

![[Example Infinite Ocean component with high value for tessellation.]]
In the case below, pushing **Tessellation** higher barely moves the visual quality.

![[Example Infinite Ocean component with high value for tessellation as it renders in-game.]]
A high **Waves Amount** value makes for a choppier ocean surface, which is why raising the **Tessellation** value helps.

![[Example Infinite Ocean component with high value for tessellation and waves.]]

## Infinite Ocean Component Request Bus Interface

### Infinite Ocean Component Request Bus Interface

The request functions below ride the EBus interface to talk with the other components in your game.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### Lua Scripting

For the most part, the **Infinite Ocean** component's Lua scripting API lines up one-to-one with the component properties through the **Get*** and **Set*** functions. A few cases break that pattern, offering only a **Get** function where you can't write a value directly, the ocean height being one.

**Note**
Most functions accept float numbers, though a handful expect an enumeration and/or a boolean value.

**Example**

```
function example:OnActivate()
    OceanEnvironmentRequestBus.Broadcast.SetFogDensity(2)
    OceanEnvironmentRequestBus.Broadcast.GetFogDensity()
end
```

### OceanLevel

Hands back the ocean's height along the world z-axis.

**Note**
No function exists to set the ocean level, because the **Transform** component owns that parameter.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.GetOceanLevel()
```

### WaterTessellationAmount

Dials in how much geometry tessellation goes into rendering the ocean surface.

**Parameters**
Type: Int

**Return**
Type: Int

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetWaterTessellationAmount(int)
OceanEnvironmentRequestBus.Broadcast.GetWaterTessellationAmount()
```

### AnimationWindDirection and AnimationWindSpeed

Dials in the ocean wind's heading and speed.

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetAnimationWindDirection(float)
OceanEnvironmentRequestBus.Broadcast.GetAnimationWindDirection()
OceanEnvironmentRequestBus.Broadcast.SetAnimationWindSpeed(float)
OceanEnvironmentRequestBus.Broadcast.GetAnimationWindSpeed()
```

### AnimationWavesSpeed, AnimationWavesSize, and AnimationWavesAmount

Sets the ocean waves' animation parameters, including speed, size, and amount.

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetAnimationWavesSpeed(float)
OceanEnvironmentRequestBus.Broadcast.GetAnimationWavesSpeed()
OceanEnvironmentRequestBus.Broadcast.SetAnimationWavesSize(float)
OceanEnvironmentRequestBus.Broadcast.GetAnimationWavesSize()
OceanEnvironmentRequestBus.Broadcast.SetAnimationWavesAmount(float)
OceanEnvironmentRequestBus.Broadcast.GetAnimationWavesAmount()
```

### ReflectResolutionScale

Sets how much of the screen resolution goes toward rendering ocean reflections.

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetReflectResolutionScale(float)
OceanEnvironmentRequestBus.Broadcast.GetReflectResolutionScale()
```

### ReflectionAnisotropic

Switches on the anisotropic filter for the ocean reflections that get rendered.

**Parameters**
Type: Boolean

**Return**
Type: Boolean

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetReflectionAnisotropic(boolean)
OceanEnvironmentRequestBus.Broadcast.GetReflectionAnisotropic()
```

### ReflectRenderFlag

You can dictate, per reflection flag, the way the ocean draws reflections.

The flags available to you are:
+ `ReflectionFlags.TerrainDetailMaterials`
+ `ReflectionFlags.StaticObjects`
+ `ReflectionFlags.Particles`
+ `ReflectionFlags.Entities`

**Parameters**
Type: Enum flag and boolean

**Return**
Type: Boolean

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetReflectRenderFlag(ReflectionFlags.TerrainDetailMaterials, boolean)
OceanEnvironmentRequestBus.Broadcast.GetReflectRenderFlag(ReflectionFlags.TerrainDetailMaterials))
```

### UseOceanBottom

Switches the endless plane beneath the ocean on or off.

**Parameters**
Type: Boolean

**Return**
Type: Boolean

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetUseOceanBottom(boolean)
OceanEnvironmentRequestBus.Broadcast.GetUseOceanBottom()
```

### GodRaysEnabled

Switches on god rays (sun beams) beneath the ocean.

**Parameters**
Type: Boolean

**Return**
Type: Boolean

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetGodRaysEnabled(boolean)
OceanEnvironmentRequestBus.Broadcast.GetGodRaysEnabled()
```

### UnderwaterDistortion

Sets how much of the scene gets distorted as it renders while the camera sits underwater.

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetUnderwaterDistortion(float)
OceanEnvironmentRequestBus.Broadcast.GetUnderwaterDistortion()
```

### FogColor, FogColorMultiplier, and NearFogColor

Sets the tint for the ocean's underwater fog.

Build a color value such as `Color(1.0,2.0,3.0,1.0)` and hand it in as an argument, like so: `SetFogColor(Color(1.0,2.0,3.0,1.0))`

The ocean's fog color runs through the `FogColorPremultiplied` function. Calling `GetFogColorPremultiplied` returns the product of **Fog Color** * **Fog Color Multiplier**.

**Note**
For now, you can't assign values to the `FogColorPremultiplied` function directly.

For `SetFogColorMultiplier` and `GetFogColorMultiplier` functions:

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

For `SetFogColor`, `GetFogColor`, `SetNearFogColor`, and `GetNearFogColor` functions:

**Parameters**
Type: Color

**Return**
Type: Color

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetFogColor(Color)
OceanEnvironmentRequestBus.Broadcast.GetFogColor()
OceanEnvironmentRequestBus.Broadcast.SetFogColorMultiplier(float)
OceanEnvironmentRequestBus.Broadcast.GetFogColorMultiplier()
OceanEnvironmentRequestBus.Broadcast.SetNearFogColor(Color)
OceanEnvironmentRequestBus.Broadcast.GetNearFogColor()
OceanEnvironmentRequestBus.Broadcast.GetFogColorPremultiplied()
```

### CausticsEnabled

Casts the ocean's caustics effect onto geometry under the ocean surface.

**Parameters**
Type: Boolean

**Return**
Type: Boolean

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetCausticsEnabled(boolean)
OceanEnvironmentRequestBus.Broadcast.GetCausticsEnabled()
```

### CausticsDepth, CausticsIntensity, CausticsTiling, CausticsDistanceAttenuation

Sets the caustics parameters belonging to the **Infinite Ocean** component.

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetCausticsDepth(float)
OceanEnvironmentRequestBus.Broadcast.GetCausticsDepth()
OceanEnvironmentRequestBus.Broadcast.SetCausticsIntensity(float)
OceanEnvironmentRequestBus.Broadcast.GetCausticsIntensity()
OceanEnvironmentRequestBus.Broadcast.SetCausticsTiling(float)
OceanEnvironmentRequestBus.Broadcast.GetCausticsTiling()
OceanEnvironmentRequestBus.Broadcast.SetCausticsDistanceAttenuation(float)
OceanEnvironmentRequestBus.Broadcast.GetCausticsDistanceAttenuation()
```

### OceanMaterialName

Draws the ocean using the material you assign.

The stock material sits in the `lumberyard_version/dev/Engine/EngineAssets/Materials/Water/ocean_default.mtl` directory.

**Parameters**
The path pointing to the ocean material file.
Type: String

**Return**
Type: String

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetOceanMaterialName(string)
OceanEnvironmentRequestBus.Broadcast.GetOceanMaterialName()
```

## Using the Infinite Ocean Component with Script Canvas

### Using the Infinite Ocean Component with Script Canvas

Paired with the **Script Canvas** editor, the **Infinite Ocean** component lets you tweak its parameters at run time through a visual scripting workflow. The example that follows builds a Script Canvas script that grows and shrinks the ocean waves over time.

**To use the **Infinite Ocean** component with the Script Canvas editor**

1. Inside Lumberyard Editor, [create an entity](creating-entity.md) and add the **Infinite Ocean** component to it, making sure the component sits where it should in your level.

1. Within the Entity Inspector, set **Wave Size** to `0`. That flattens the ocean so the interaction between the **Script Canvas** editor and the component is easy to see.

1. Press **Add Component**, then pick the **[Script Canvas](component-script-canvas.md)** component.

1. From the **Script Canvas** component, click its icon to bring up the **Script Canvas** editor.

1. Grab the entity that holds the **Infinite Ocean** component and drop it onto the **Script Canvas** editor.

1. Inside the **Script Canvas** editor, save the file under the name `oceanscript.scriptcanvas`.

1. Within the **Node Palette**, look up the **On Entity Activated** node and drop it onto the canvas.

1. On the canvas, take **Get** from the **Ocean EntityRef** node and wire it into the **Source** pin on the **Game Entity** node.

1. Within the **Node Palette**, look up the **Timer** node and drop it onto the canvas.

1. On the canvas, run the **Out** pin of the **Game Entity** node into the **Start** pin of the **Timer** node.

1. Within the **Node Palette**, look up the **Sin** node and drop it onto the canvas. This node hands back a value that rises and falls.

1. On the canvas, run the **Out** pin of the **Timer** node into the **In** pin of the **Sin** node.

1. Wire the **Seconds** pin into the **Angle** pin on the **Sin** node.
**Note**
Values returned by the **Sin** node swing –/+. Negative numbers break the **Wave Size** parameter, so add the **Add** node to guarantee only positive values come through.

1. Within the **Node Palette**, look up the **Add** node and drop it onto the canvas.

1. On the canvas, run the **Out** pin of the **Sin** node into the **In** pin of the **Add** node.

1. Wire the **Angle** pin into the **Value A** pin on the **Add** node.

1. On the **Add** node, set **Value B** to `1.0`. Doing so slides the sine wave from (`-1.0` to `1.0`) up to (`0.00` to `2.00`).

1. Within the **Node Palette**, look up the **SetAnimationWavesSize** node and drop it onto the canvas.

1. On the canvas, run the **Out** pin of the **Add** node into the **In** pin of the **SetAnimationWavesSize** node.

1. Wire the **Result** pin into the **Number:0** pin on the **SetAnimationWavesSize** node.

Your finished script should resemble this:
![[Example Script Canvas script for working with the Infinite Ocean component.]]

1. Save your script.

1. Within the **Entity Inspector**, choose the entity carrying the **Script Canvas** component. Hit the browse (**...**) button, browse to the `oceanscript.scriptcanvas` file, select `oceanscript.scriptcanvas`, then click **OK**.

1. Launch the game by pressing **Ctrl+G**. Watch the ocean waves swell and shrink over time.
