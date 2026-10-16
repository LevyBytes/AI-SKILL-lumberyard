# Lighting Arc: Toggle, IsEnabled, SetTargets, GetTargets, SetDelay, GetDelay

<a id="source-toggle"></a> <a id="source-isenabled"></a> <a id="source-settargets"></a> <a id="source-gettargets"></a> <a id="source-setdelay"></a> <a id="source-getdelay"></a>

Flips lightning arc emission on or off.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### IsEnabled

Reports whether the **Lightning Arc** component is emitting lightning arcs.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### SetTargets

Assigns the target entities that the **Lightning Arc** component fires arcs toward.

**Parameters**
`AZStd::vector<AZ::EntityId>`
Type: Vector of entity IDs.

**Return**
None

**Scriptable**
Yes

### GetTargets

Yields the target entities that the **Lightning Arc** component fires arcs toward.

**Parameters**
None

**Return**
`AZStd::vector<AZ::EntityId>`
Type: Vector of entity IDs.

**Scriptable**
Yes

### SetDelay

Assigns the time, in seconds, between fired arcs.

**Parameters**
Type: Double

**Return**
None

**Scriptable**
Yes

### GetDelay

Yields the time, in seconds, between fired arcs.

**Parameters**
None

**Return**
Type: Double

**Scriptable**
Yes


Prerequisites: [owning Lighting Arc context](lightning-arc-component-properties.md).
