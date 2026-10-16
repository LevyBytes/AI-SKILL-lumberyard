# Size Attribute: Size Attribute

<a id="source-size-attribute"></a> <a id="source-size-attribute-1"></a>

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
