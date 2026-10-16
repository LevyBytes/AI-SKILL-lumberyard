# Water Volume: SetFogColor, GetFogColor, SetFogColorMultiplier, GetFogColorMultiplier, SetFogColorAffectedBySun, GetFogColorAffectedBySun

<a id="source-setfogcolor"></a> <a id="source-getfogcolor"></a> <a id="source-setfogcolormultiplier"></a> <a id="source-getfogcolormultiplier"></a> <a id="source-setfogcoloraffectedbysun"></a> <a id="source-getfogcoloraffectedbysun"></a>

Sets the color of the underwater fog inside the volume. The **FogColorMultiplier** parameter adjusts that color before it renders.

**Parameters**
`AZ::Color`

**Return**
None

**Scriptable**
Yes

### GetFogColor

Returns the color of the underwater fog inside the volume. The **FogColorMultiplier** parameter has no bearing on the returned value.

**Parameters**
None

**Return**
`AZ::Color`

**Scriptable**
Yes

### SetFogColorMultiplier

Sets the value multiplied with the **FogColor** parameter before rendering. Higher values yield brighter underwater fog.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetFogColorMultiplier

Returns the value multiplied with the **FogColor** parameter before rendering.

**Parameters**
None

**Return**
Type: float

**Scriptable**
Yes

### SetFogColorAffectedBySun

Sets whether the sun influences the underwater fog inside the volume. When true, the **SunColor** value influences the fog color. You can configure **SunColor** in the **Time of Day Editor**. Use true for outdoor water volumes and false for indoor ones.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### GetFogColorAffectedBySun

Returns whether the sun influences the underwater fog inside the volume.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes


Prerequisites: [owning Water Volume context](overview.md).
