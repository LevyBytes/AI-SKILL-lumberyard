# Water Volume: Water Volume Component Properties

<a id="source-water-volume-component-properties"></a>

Below are the properties on the **Water Volume** component:

**Material**
Names the water material to apply. That material needs the **Water** shader attached.

**Minimum Spec**
Sets the lowest engine specification at which the volume will render.
Default: Low

**Surface U Scale**
Controls how much the water surface texture tiles along the u-axis.
Default: `1.0`
Range: `0.0` to `∞` (infinity)

**Surface V Scale**
Controls how much the water surface texture tiles along the v-axis.
Default: `1.0`
Range: `0.0` to `∞`

**View Distance Multiplier**
Tunes the maximum view distance. Its default is 1.0. For a maximum view distance 10% beyond the default, use 1.1.
Default: `1.0`
Range: `0.0` to `∞`Fog

**Density**
Controls how dense the water fog is.
Default: `0.5`
Range: `0.0` to `∞`

**Color**
Controls the water fog's color.
Default: Deep blue (RGB 0.005, 0.01, 0.02)

**Color Multiplier**
Scales the **Color** parameter by this value to yield the final fog color.
Default: `1.0`
Range: `0.0` to `∞`

**Color Affected by Sun**
Sets whether the sky's color influences the water fog color. Handy for outdoor water volumes.
Default: True

**Shadowing**
Controls how strongly shadows influence the water fog color.
Default: `0.5`
Range: `0.0` to `1`

**Cap at Volume Depth**
Sets whether fog renders while the player is beneath the volume.
Default: FalseCaustics

**Enabled**
Switches on water caustics.
Default: True

**Intensity**
Drives how bright and visible the caustics are.
Default: `1.0`
Range: `0.0` to `∞`

**Tiling**
Drives how many caustics get rendered.
Default: `1.0`
Range: `0.0` to `∞`

**Height**
Sets how high above the surface caustics are drawn.
Default: `0.5`
Range: `0.0` to `∞`Advanced


Prerequisites: [owning Water Volume context](overview.md).
