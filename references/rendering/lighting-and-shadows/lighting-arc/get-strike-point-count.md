# Lighting Arc: GetStrikePointCount, SetLightningDeviation, GetLightningDeviation, SetLightningFuzziness, GetLightningFuzziness, SetLightningVelocity

<a id="source-getstrikepointcount"></a> <a id="source-setlightningdeviation"></a> <a id="source-getlightningdeviation"></a> <a id="source-setlightningfuzziness"></a> <a id="source-getlightningfuzziness"></a> <a id="source-setlightningvelocity"></a>

Yields how many points each segment of an arc has.

**Parameters**
None

**Return**
Type: `AZ::u32`

**Scriptable**
Yes

### SetLightningDeviation

Assigns how much deviation the arcs receive.

**Note**
Lower the value to give the arc a smoother look.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetLightningDeviation

Yields how much deviation the arcs receive.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetLightningFuzziness

Assigns how much noise the arcs receive.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetLightningFuzziness

Yields how much noise the arcs receive.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetLightningVelocity

Assigns how quickly an arc rises after it fires.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes


Prerequisites: [owning Lighting Arc context](lightning-arc-component-properties.md).
