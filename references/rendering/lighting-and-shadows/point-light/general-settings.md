# Point Light: Point Light, General Settings, Point Light Settings, Options

<a id="source-point-light"></a> <a id="source-point-light-1"></a> <a id="source-general-settings"></a> <a id="source-point-light-settings"></a> <a id="source-options"></a>

Put the **Point Light** component on an entity to make a point of light.

These are the settings on the **Point Light** component:

**Visible**
Reveals the light.

**On initially**
Sets whether the light is on at creation.

### General Settings

Here are the general settings:

**Color**
The light's color.
Default value: 0xFFFFFFFF

**Diffuse multiplier**
Drives how strong the diffuse color is.
Default value: 1

**Specular multiplier**
Drives how strong the specular brightness is.
Default value: 1

**Ambient**
The light serves as a multiplier on cubemap values.

### Point Light Settings

Here are the point light settings:

**Max Distance**
The farthest radius at which this light can be seen.
Default value: 2

**Attenuation bulb size**
The radius, in meters, before light falloff sets in.
Default value: 0

### Options

Here are the options:

**View distance multiplier**
Tunes the maximum view distance. For instance, **1.0** keeps the default and **1.1** reaches 10% beyond it.
Default value: 1

**Minimum spec**
The lowest specification value at which this light turns on.
Default value: Low

**Cast shadow spec**
The lowest specification at which shadows are cast.
Default value: Never

**Voxel GI mode**
How the light works with voxel global illumination (GI). Choose **None**, **Static**, or **Dynamic**.

**Use VisAreas**
Visible areas affect the light. Leave it off and the light pays no attention to visible areas.

**Indoor only**
The light renders indoors only.

**Affects this area only**
The light reaches only its immediate area.

**Volumetric fog only**
The light touches volumetric fog only.

**Volumetric fog**
The light touches volumetric fog plus the area around it.
