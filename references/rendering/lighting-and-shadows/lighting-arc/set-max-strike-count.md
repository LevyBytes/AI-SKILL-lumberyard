# Lighting Arc: SetMaxStrikeCount, GetMaxStrikeCount, SetBeamSize, GetBeamSize, SetBeamTexTiling, GetBeamTexTiling

<a id="source-setmaxstrikecount"></a> <a id="source-getmaxstrikecount"></a> <a id="source-setbeamsize"></a> <a id="source-getbeamsize"></a> <a id="source-setbeamtextiling"></a> <a id="source-getbeamtextiling"></a>

Assigns how many arcs this **Lightning Arc** component can keep alive at once, counting both parent and branch arcs.

**Parameters**
Type: `AZ::u32`

**Return**
None

**Scriptable**
Yes

### GetMaxStrikeCount

Yields the largest number of arcs this **Lightning Arc** component can keep alive at once.

**Parameters**
None

**Return**
Type: `AZ::u32`

**Scriptable**
Yes

### SetBeamSize

Assigns the width of the generated arcs. Branch arcs come out at half this width.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBeamSize

Yields the width of the generated arcs.

**Parameters**
None

**Return**
Float

**Scriptable**
Yes

### SetBeamTexTiling

Assigns the texture tiling derived from the arc beam's world size.
+ A value of `2.0` wraps the texture around twice per meter.
+ A value of `0.25` wraps the texture around four times per meter.

**Note**
This parameter affects only the texture map's U coordinate.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBeamTexTiling

Yields the texture tiling parameter for the arc beam.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes


Prerequisites: [owning Lighting Arc context](lightning-arc-component-properties.md).
