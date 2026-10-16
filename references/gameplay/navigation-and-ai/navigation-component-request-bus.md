# NavigationComponentRequestBus: NavigationComponentRequestBus, FindPathToEntity, Stop

<a id="source-navigationcomponentrequestbus"></a> <a id="source-findpathtoentity"></a> <a id="source-stop"></a>

Requests handled by the navigation component.

### FindPathToEntity

Builds a pathfinding request to head toward the named entity.

**Syntax**

```
PathfindRequest::NavigationRequestId FindPathToEntity(AZ::EntityId entityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| entityId | AZ::EntityId | Request EntityId of the entity we want to navigate towards. |

**Returns:** A unique identifier to the pathfinding request.

**Return Type:** `PathfindRequest::NavigationRequestId`

**Default Return:** `PathfindResponse::kInvalidRequestId`

### Stop

Cancels every pathfinding operation for the given `requestId`. That ID confirms the request being cancelled is the one currently in progress. When the supplied `requestId` doesn't match the active request's ID, the stop command can be ignored without harm.

**Syntax**

```
void Stop(PathfindRequest::NavigationRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request that is being cancelled. |
