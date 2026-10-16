# Advanced Attribute: Advanced Attribute

<a id="source-advanced-attribute"></a> <a id="source-advanced-attribute-1"></a>

The **Advanced** attribute is where you set advanced appearance and optimization options.

**Advanced Attribute Parameters**

| Name | Description |
| --- | --- |
| Force Generation | (CPU only) Adds a force produced by the emitter. |
| Fill Rate Cost | (CPU only) Scales how much the emitter adds to the overall fill rate. This influences the automatic culling of large particles once the global limit is hit. Use a value above 1 when the effect is comparatively costly or unimportant. Use a value at or below 0 when the effect is important; you shouldn't then run into automatic culling. Valid values: `0`+Default value: `1` |
| Heat Scale | (CPU only) Scales thermal vision. Valid values: `0` to `4`Default value: `0` |
| Sort Quality | (CPU only) Provides more precise sorting of new particles within the emitter's list. To prevent the popping caused by reordering the render particle order, particles are never re-sorted once emitted. Instead, sorting happens only at emission time, relative to the main camera's position. Valid values: `0` to `2`Default value: `0` |
| Half Res | Draws particles through a separate pass at half resolution, trimming rendering cost. Enable it by setting the `r_ParticlesHalfRes` console variable to `1`. For details, see Using the Console Window. Default value: false |
| Streamable | (CPU only) Lets texture or geometry assets stream from storage normally. Default value: true |
| Particle Size Discard | (GPU only) Drops particles smaller than the set screen-space pixel size. Valid values: `0` to `255`Default value: `0` |
| Depth of Field Blur | (GPU only) Blurs particles against depth-of-field full-screen effects. Geometry and decal types are left out. Default value: false |
| Spherical Volume | (CPU only) Mimics adding spherical volume to the particle, scaling particle size to set the volume. Default value: `1` |
