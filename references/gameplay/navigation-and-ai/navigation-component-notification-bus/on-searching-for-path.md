# NavigationComponentNotificationBus

<a id="source-navigationcomponentnotificationbus"></a> <a id="source-onsearchingforpath"></a> <a id="source-ontraversalstarted"></a> <a id="source-ontraversalinprogress"></a> <a id="source-ontraversalcomplete"></a>

Notifications dispatched by the Navigation component.

### OnSearchingForPath

Signals that the pathfinding request has gone to the navigation system.

**Syntax**

```
void OnSearchingForPath(PathfindRequest::NavigationRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request for the path that is being searched. |

### OnTraversalStarted

Signals that traversal for the given request has begun.

**Syntax**

```
void OnTraversalStarted(PathfindRequest::NavigationRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request for which traversal has started. |

### OnTraversalInProgress

Signals that traversal for the given request has begun.

**Syntax**

```
void OnTraversalInProgress(PathfindRequest::NavigationRequestId requestId, float distanceRemaining)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request for which traversal is in progress. |
| distanceRemaining | float | The remaining distance in the current path. |

### OnTraversalComplete

Signals that traversal for the given request finished successfully.

**Syntax**

```
void OnTraversalComplete(PathfindRequest::NavigationRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request for which traversal has finished. |
