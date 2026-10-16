# Navigation

<a id="source-setagentmovementmethod"></a> <a id="source-navigationcomponentnotificationbus-ebus-interface"></a> <a id="source-onsearchingforpath"></a> <a id="source-onpathfound"></a> <a id="source-ontraversalstarted"></a> <a id="source-ontraversalinprogress"></a>

Changes the AI Agent's movement method.

**Parameters**
`movementMethod` – The new agent movement method (Transform, Physics or Custom).

**Return**
None

**Scriptable**
Yes

### NavigationComponentNotificationBus EBus Interface

To talk to the other components in your game, use the notification functions below over the `NavigationComponentNotificationBus` event bus (EBus) interface.

To read more about the EBus interface, refer to [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### OnSearchingForPath

Signals that the pathfinding request has gone to the navigation system.

**Parameters**
`requestId` – ID of the request whose path is being searched.

**Return**
None

**Scriptable**
Yes

### OnPathFound

Signals that a path turned up for the named request.

**Parameters**
`requestID` – ID of the request whose path was found.
`currentPath` – The path the pathfinder produced.

**Return**
Hands back a boolean stating whether this path should be traversed.

**Scriptable**
No

### OnTraversalStarted

Signals that traversal for the named request has begun.

**Parameters**
`requestId` – ID of the request whose traversal has begun.

**Return**
None

**Scriptable**
Yes

### OnTraversalInProgress

Signals that traversal for the named request is underway.

**Parameters**
`requestId` – ID of the request whose traversal is underway.
`distanceRemaining` – How much distance is left on this path.

**Return**
None

**Scriptable**
Yes


Prerequisites: [owning Navigation context](component-properties.md).
