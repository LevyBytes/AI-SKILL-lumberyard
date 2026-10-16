# Lighting Attribute: Lighting Attribute

<a id="source-lighting-attribute"></a> <a id="source-lighting-attribute-1"></a>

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
