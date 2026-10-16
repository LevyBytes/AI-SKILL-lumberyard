# Fog Volume: Fog Volume, Fog Volume Properties

<a id="source-fog-volume"></a> <a id="source-fog-volume-1"></a> <a id="source-fog-volume-properties"></a>

****

| --- |
| This feature is in [preview] release and is subject to change.  |

Building fog effects into your game is what the **Fog Volume** component is for. For details, see [Volumetric Fog](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-fog-volumetric.md).

Out of the box, the **Fog Volume** component draws in nonvolumetric mode. Turning on volumetric rendering requires you to set the `e_VolumetricFog` console variable. For details, see [Console Variables for Volumetric Fog](../console-variables-for-volumetric-fog.md) and [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md).

**Note**
A **[Box Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)** component has to be attached to the same entity as the **Fog Volume** component. That **Box Shape** component is what the entity relies on to define where the fog sits.

Global fog properties can also be adjusted from the **Time of Day** editor. For details, see [Setting Global (Time of Day) Fog](../setting-global-time-of-day-fog.md).

![Fog Volume component example.]

**Contents**
+ [Fog Volume Properties](properties.md)
  + [Rendering General](rendering-general.md)
  + [Fall Off Settings](rendering-general.md)
  + [Ramp (Volumetric Fog Only)](rendering-general.md)
  + [Density Noise (Volumetric Fog Only)](density-noise-volumetric-fog-only.md)
  + [Light Component Fog Properties](density-noise-volumetric-fog-only.md)
+ [Volumetric Fog Examples](density-noise-volumetric-fog-only.md)

### Fog Volume Properties

These are the properties on the **Fog Volume** component:

**Volume type**
Pick the shape of the volume, either an ellipsoid or a cuboid. For either shape, the boundaries come from a **[Box Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)** component attached to the entity.

**Color**
Color of the fog. Pick a color from the **Color Picker**.
Default: `255`, `255`, `255`

**HDR Dynamic (Nonvolumetric fog only)**
Sets how bright the fog color appears.
Default: `0`
Valid values: `0` – `20`

**Use global fog color**
When `true`, the **Color** property is disregarded and the global fog color takes over instead. Within the **Time of Day** editor, the global fog color comes from the **Color (bottom)** parameter. For details, see [Setting Global (Time of Day) Fog](../setting-global-time-of-day-fog.md).
Default: `False`

**Soft edges**
Sets a factor that softens the fog volume's edges. As you look at the fog volume, the fog tapers off gradually into what surrounds it.
Default: `1`
Valid values: `0` to `1`

**Wind influence (Volumetric fog only)**
Sets how much the global wind pushes on the fog volume.
Default: `1`
Valid values: `0` to `20`

**Fog Density**
Sets how dense the fog volume is.
Default: `1`
Valid values: `0` to `1000`

**Density offset**
Sets the offset for the fog volume's density. Larger values thin out the fog near the edges.
Default: `0`
Valid values: `-1000` to `1000`

**Near cutoff**
Halts rendering of the fog volume based on how far the camera sits from the object, measured in meters.
Default: `0`
Valid values: `0` to `2`
