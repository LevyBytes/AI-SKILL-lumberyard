# Navigation: FindPathToEntity, FindPathToPosition, Stop, GetAgentSpeed, SetAgentSpeed, GetAgentMovementMethod

<a id="source-findpathtoentity"></a> <a id="source-findpathtoposition"></a> <a id="source-stop"></a> <a id="source-getagentspeed"></a> <a id="source-setagentspeed"></a> <a id="source-getagentmovementmethod"></a>

Builds a pathfinding request that heads toward the specified entity.

**Parameters**
`EntityId` – ID of the entity you want to head toward.

**Return**
A unique identifier for the pathfinding request.

**Scriptable**
Yes

### FindPathToPosition

Builds a pathfinding request that heads toward the specified world position. Although this looks like the obvious simple pick for pathing, FindPathToEntity with a dummy entity is often handier, since the pathing then re-routes on its own if you relocate the dummy entity before pathing finishes.

**Parameters**
`Destination` – World position you want to navigate to.

**Return**
A unique identifier for the pathfinding request.

**Scriptable**
Yes

### Stop

Halts every pathfinding operation tied to the given `requestId`. Pass the ID so that the request you mean to cancel is the one currently running. When the supplied `requestId` doesn't match the current request's ID, the Stop command does nothing.

**Parameters**
`requestId` – ID of the request to cancel.

**Return**
None

**Scriptable**
Yes

### GetAgentSpeed

Yields the current AI Agent's speed.

**Parameters**
None

**Return**
Hands back the current agent's speed as a float.

**Scriptable**
Yes

### SetAgentSpeed

Changes the AI Agent's speed.

**Parameters**
`agentSpeed` – The new agent speed, given as a float.

**Return**
None

**Scriptable**
Yes

### GetAgentMovementMethod

Yields the current AI Agent's movement method.

**Parameters**
None

**Return**
Hands back the current agent's movement method.

**Scriptable**
Yes


Prerequisites: [owning Navigation context](component-properties.md).
