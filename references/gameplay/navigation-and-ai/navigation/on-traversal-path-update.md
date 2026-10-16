# Navigation: OnTraversalPathUpdate, OnTraversalComplete, OnTraversalCancelled, Navigation Pathing Cvars

<a id="source-ontraversalpathupdate"></a> <a id="source-ontraversalcomplete"></a> <a id="source-ontraversalcancelled"></a> <a id="source-navigation-pathing-cvars"></a>

Signals that the traversal's path has changed. When `nextPathPosition` and `inflectionPosition` match, they mark the path's end.

**Parameters**
`requestId` – ID of the request whose traversal is underway.
`nextPathPosition` – The farthest point along the path we can advance to without hitting anything.
`inflectionPosition` – The next point past `nextPathPosition` where the path bends away from a straight line.

**Return**
None

**Scriptable**
Yes

### OnTraversalComplete

Signals that traversal for the named request finished successfully.

**Parameters**
`requestId` – ID of the request whose traversal has finished.

**Return**
None

**Scriptable**
Yes

### OnTraversalCancelled

Signals that traversal for the named request was called off before it could finish. A path request can be cancelled when no path is found or when the game stops it.

**Parameters**
`requestId` – ID of the request whose traversal was cancelled.

**Return**
None

**Scriptable**
Yes

### Navigation Pathing Cvars

**ai_DrawPathFollower**
Switches on PathFollower debug drawing, which shows agent paths and the safe follow target.
`0` – Off
`1` – On


Prerequisites: [owning Navigation context](component-properties.md).
