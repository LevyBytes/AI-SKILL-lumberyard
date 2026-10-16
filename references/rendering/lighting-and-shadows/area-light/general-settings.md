# Area Light: Area Light, General Settings, Area Light Settings, Options, Shadow Settings

<a id="source-area-light"></a> <a id="source-area-light-1"></a> <a id="source-general-settings"></a> <a id="source-area-light-settings"></a> <a id="source-options"></a> <a id="source-shadow-settings"></a>

Add the **Area Light** component to an entity to illuminate an area.

The **Area Light** component has the following settings:

**Visible**
Shows the light.

**On initially**
The light starts out on by default once created.

### General Settings

See the following general settings:

**Color**
The color of the light.

**Diffuse multiplier**
Controls the intensity of the diffuse color.

**Specular multiplier**
Controls the intensity of the specular highlight.

**Ambient**
The light works as a multiplier applied to cubemap values.

### Area Light Settings

See the following area light settings:

**Area width**
Width of the area light in meters.

**Area Height**
Height of the area light in meters.

**Max Distance**
The farthest distance, in meters, that the area light reaches.

**FOV**
Field of View (FOV) in degrees.

### Options

See the following options:

**View distance multiplier**
Tunes the maximum view distance. For instance, **1.0** keeps the default while **1.1** reaches 10% beyond it.

**Minimum spec**
The lowest specification value at which the light turns on.

**Cast shadow spec**
The lowest specification at which shadows are cast.

**Voxel GI mode**
How the light interacts with voxel global illumination (GI). Pick **None**, **Static**, or **Dynamic**.

**Use VisAreas**
The light respects visible areas. Leave it unselected and the light disregards them.

**Indoor only**
The light renders indoors only.

**Affects this area only**
The light reaches only the immediate area.

**Volumetric fog only**
The light touches only volumetric fog.

**Volumetric fog**
The light touches both volumetric fog and the surrounding area.

### Shadow Settings

See the following shadow settings:

**Terrain Shadows**
Adds the terrain to this light's shadow casters.
