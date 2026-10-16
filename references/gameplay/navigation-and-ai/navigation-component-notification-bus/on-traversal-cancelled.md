# NavigationComponentNotificationBus: OnTraversalCancelled

<a id="source-ontraversalcancelled"></a>

Signals that traversal for the given request was cancelled before it could finish successfully.

**Syntax**

```
void OnTraversalCancelled(PathfindRequest::NavigationRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request for which traversal was cancelled. |


Prerequisites: [owning NavigationComponentNotificationBus context](on-searching-for-path.md).
