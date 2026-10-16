# Lighting Arc: SetBeamTexShift, GetBeamTexShift, SetBeamTexFrames, GetBeamTexFrames, SetBeamTexFPS, GetBeamTexFPS

<a id="source-setbeamtexshift"></a> <a id="source-getbeamtexshift"></a> <a id="source-setbeamtexframes"></a> <a id="source-getbeamtexframes"></a> <a id="source-setbeamtexfps"></a> <a id="source-getbeamtexfps"></a>

Assigns how quickly the arc's animation moves through textures.

**Note**
The texture coordinate's U value advances at the rate you set. The V value is computed automatically to pick the right frame.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBeamTexShift

Yields how quickly the arc's animation moves through textures.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetBeamTexFrames

Assigns how many frames make up an arc's animation.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBeamTexFrames

Yields how many frames make up an arc's animation.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetBeamTexFPS

Assigns how many frames per second an arc's animation runs at.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBeamTexFPS

Yields how many frames per second an arc's animation runs at.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes


Prerequisites: [owning Lighting Arc context](lightning-arc-component-properties.md).
