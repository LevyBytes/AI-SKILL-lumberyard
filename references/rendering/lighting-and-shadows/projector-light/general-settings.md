# Projector Light: Projector Light, General Settings, Project Light Settings

<a id="source-projector-light"></a> <a id="source-projector-light-1"></a> <a id="source-general-settings-1"></a> <a id="source-project-light-settings"></a>

Put the **Projector Light** component on an entity to cast a projected light.

These are the settings on the **Projector Light** component:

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
When selected, the light serves as a multiplier on cubemap values.

### Project Light Settings

Here are the point light settings:

**Max Distance**
How far the projector light reaches, in meters.
Default value: 5

**Attenuation bulb size**
The radius, in meters, before light starts to fade.
Default value: 0

**FOV**
The projector light's field of view (FOV), in degrees.
Default value: 90

**Near plane**
The near plane's distance from the projector light, in meters. Objects sitting behind this plane go untouched by the projector light.

**Texture**
The projector light's texture file. With no texture, no light shines.

**Material**
The projector light's material file.
