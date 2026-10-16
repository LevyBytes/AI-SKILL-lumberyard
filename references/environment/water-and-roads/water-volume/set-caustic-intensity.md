# Water Volume: SetCausticIntensity, GetCausticIntensity, SetCausticTiling, GetCausticTiling, SetCausticHeight, GetCausticHeight

<a id="source-setcausticintensity"></a> <a id="source-getcausticintensity"></a> <a id="source-setcaustictiling"></a> <a id="source-getcaustictiling"></a> <a id="source-setcausticheight"></a> <a id="source-getcausticheight"></a>

Sets the caustic intensity for the water volume. This property scales the normal map as it renders into the caustic map, yielding a stronger caustic effect.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetCausticIntensity

Returns the caustic intensity for the water volume.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetCausticTiling

Sets a multiplier for tiling the water volume's caustics. It multiplies against the tiling applied to the surface normals, letting you scale caustic tiling apart from the material.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetCausticTiling

Returns the value multiplied against the surface's normal tiling while caustics are generated.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetCausticHeight

Sets how high above the water's surface caustics may be cast. At 0.0, caustics render only below the surface. With a value above 0, caustics can land on nearby surfaces that lie outside the water volume.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetCausticHeight

Returns how high above the water's surface caustics may be cast.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes


Prerequisites: [owning Water Volume context](overview.md).
