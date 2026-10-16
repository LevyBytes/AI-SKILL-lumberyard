# Water Volume: SetFogShadowing, GetFogShadowing, SetCapFogAtVolumeDepth, GetCapFogAtVolumeDepth, SetCausticsEnabled, GetCausticsEnabled

<a id="source-setfogshadowing"></a> <a id="source-getfogshadowing"></a> <a id="source-setcapfogatvolumedepth"></a> <a id="source-getcapfogatvolumedepth"></a> <a id="source-setcausticsenabled"></a> <a id="source-getcausticsenabled"></a>

Sets how strong the shadows cast onto the water volume are. At 0.0, shadows leave the water volume untouched. At 1.0, a dark shadow lands on the water volume. The parameter only takes effect once you set `r_FogShadowsWater` to 1.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

**Valid values**
`0.0` to `1.0`

### GetFogShadowing

Returns how strong the shadows cast onto the water volume are. Valid values run from 0.0 to 1.0. This property, though, returns whatever the **FogShadowing** parameter holds, even outside that valid range.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetCapFogAtVolumeDepth

Sets whether the underwater fog effect is capped at the volume's depth. When false, underwater fog keeps rendering no matter how far below the water volume the camera goes.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### GetCapFogAtVolumeDepth

Returns whether the underwater fog effect is capped at the volume's depth.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### SetCausticsEnabled

Sets whether the water volume generates caustics. The water caustic settings only take effect once `r_WaterVolumeCaustics` is set to 1. For caustics to show, give the water volume a world height of 1 or more.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### GetCausticsEnabled

Returns whether the water volume generates caustics.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes


Prerequisites: [owning Water Volume context](overview.md).
