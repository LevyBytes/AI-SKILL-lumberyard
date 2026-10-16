# Environment Probe: Environment Probe, General Settings, Environment Probe Settings

<a id="source-environment-probe"></a> <a id="source-environment-probe-1"></a> <a id="source-general-settings"></a> <a id="source-environment-probe-settings"></a>

Reach for the **Environment Probe** component when you want a space to hit the right level of visual quality. These probes assist in working out accurate reflections, ambient diffuse values, particle diffuse values, and shadow colors.

To learn how to blend environment probes for a seamless transition, such as day shifting into night, see [Blending Environment Probes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-blending-environment-probe.md).

These are the settings on the **Environment Probe** component:

**Visible**
Displays the light.

**On initially**
Sets whether the light starts out on at creation time.

### General Settings

These are the general settings:

**Color**
The color of the light.

**Diffuse multiplier**
Controls how strong the diffuse color is.

**Specular multiplier**
Controls how strong the specular brightness is.

### Environment Probe Settings

These are the environment probe settings:

**Area dimensions**
The effective area of the environment probe, given as width, height, and depth in meters.

**Sort priority**
The rendering priority number for the probe. Probes with lower numbers (such as **0** or **1**) draw over those with higher numbers (such as **100**).

**Resolution**
The cubemap resolution, in pixels, that this probe produces.

**Box projected**
Turns on box projection. The cubemap need not be regenerated for this.

**Box height**
How tall the box projection is.

**Box length**
How long the box projection is.

**Box width**
How wide the box projection is.

**Attenuation falloff**
The point at which the light starts to fall off. As an example, a value of 1.0 means the falloff begins at 1.0 meter.
