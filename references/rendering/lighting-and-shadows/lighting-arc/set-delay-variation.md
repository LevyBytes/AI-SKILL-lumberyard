# Lighting Arc: SetDelayVariation, GetDelayVariation, SetStrikeTimeMin, GetStrikeTimeMin, SetStrikeTimeMax, GetStrikeTimeMax

<a id="source-setdelayvariation"></a> <a id="source-getdelayvariation"></a> <a id="source-setstriketimemin"></a> <a id="source-getstriketimemin"></a> <a id="source-setstriketimemax"></a> <a id="source-getstriketimemax"></a>

Assigns the variation in time between fired arcs.

A random range is layered onto the **Delay** parameter to work out when the next arc fires.

The random variation falls within this range: [delay variation * `0.5`, delay variation].

So if the delay is `2.0` and the delay variation is `1.0`, the gap between arc emissions ranges over [`2.5` and `3.0`].

**Parameters**
Type: Double

**Return**
None

**Scriptable**
Yes

### GetDelayVariation

Yields the variation in time between fired arcs.

**Parameters**
None

**Return**
Type: Double

**Scriptable**
Yes

### SetStrikeTimeMin

Assigns the shortest time that an arc stays alive.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetStrikeTimeMin

Yields the shortest time that an arc stays alive.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetStrikeTimeMax

Assigns the longest time that an arc stays alive.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetStrikeTimeMax

Yields the longest time that an arc stays alive.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes


Prerequisites: [owning Lighting Arc context](lightning-arc-component-properties.md).
