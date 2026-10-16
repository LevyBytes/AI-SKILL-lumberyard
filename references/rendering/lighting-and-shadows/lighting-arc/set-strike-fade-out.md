# Lighting Arc: SetStrikeFadeOut, GetStrikeFadeOut, SetStrikeSegmentCount, GetStrikeSegmentCount, SetStrikePointCount

<a id="source-setstrikefadeout"></a> <a id="source-getstrikefadeout"></a> <a id="source-setstrikesegmentcount"></a> <a id="source-getstrikesegmentcount"></a> <a id="source-setstrikepointcount"></a>

Assigns how long an arc takes to fade away.

**Note**
Lumberyard handles this fade internally by shrinking the size toward `0` rather than altering transparency.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetStrikeFadeOut

Yields how long an arc takes to fade away.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetStrikeSegmentCount

Assigns how many segments make up an arc.

Add more segments to give the arcs a more winding look. A **Lightning arc** component needs at least `1` segment. Supplying `0` triggers a warning and `1` is substituted.

**Parameters**
Type: `AZ::u32`

**Return**
None

**Scriptable**
Yes

### GetStrikeSegmentCount

Yields how many segments make up an arc.

**Parameters**
None

**Return**
Type: `AZ::u32`

**Scriptable**
Yes

### SetStrikePointCount

Assigns how many points each segment has.

**Note**
Add more points to amplify the noise effect set by the **Fuzziness** parameter. A **Lightning arc** component needs at least `1` point. Supplying `0` triggers a warning and `1` is substituted.

**Parameters**
Type: `AZ::u32`

**Return**
None

**Scriptable**
Yes


Prerequisites: [owning Lighting Arc context](lightning-arc-component-properties.md).
