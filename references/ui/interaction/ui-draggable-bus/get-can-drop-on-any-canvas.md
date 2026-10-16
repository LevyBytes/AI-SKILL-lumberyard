# UiDraggableBus: UiDraggableBus, GetCanDropOnAnyCanvas, GetDragState, GetOriginalFromProxy, IsProxy, ProxyDragEnd, RedoDrag

<a id="source-uidraggablebus"></a> <a id="source-getcandroponanycanvas"></a> <a id="source-getdragstate"></a> <a id="source-getoriginalfromproxy"></a> <a id="source-isproxy"></a> <a id="source-proxydragend"></a> <a id="source-redodrag"></a>

Handles messages for the `UiDraggableComponent`.

### GetCanDropOnAnyCanvas

Reads the flag that says whether this draggable may be dropped onto this canvas or onto any loaded canvas.

**Syntax**

```
bool GetCanDropOnAnyCanvas()
```

### GetDragState

Hands back the draggable component's present drag state.

**Syntax**

```
eUiDragState GetDragState()
```

The values `eUiDragState` may take follow.

```
enum eUiDragState
    {
        eUiDragState_Normal,
        eUiDragState_Valid,
        eUiDragState_Invalid
    };
```

### GetOriginalFromProxy

Retrieves the source draggable component behind a draggable component that is serving as a proxy.

**Syntax**

```
AZ::EntityId GetOriginalFromProxy()
```

### IsProxy

Tests whether a draggable component is serving as a proxy for some other draggable component.

**Syntax**

```
bool IsProxy()
```

### ProxyDragEnd

Wraps up the drag of a proxy. Invoke `ProxyDragEnd` when a drag finishes if `SetAsProxy` was used for it. Call `ProxyDragEnd` from the proxy element's `OnDragEnd` handler. Doing so triggers `OnDragEnd` for the source draggable component.

**Syntax**

```
void ProxyDragEnd(AZ::Vector2 point)
```

### RedoDrag

Has the draggable component re-detect the drop targets beneath the pointer and, where needed, re-send `OnDropHoverStart` or `OnDropHoverEnd` messages. You can invoke `RedoDrag` from a script once that script has moved drop targets to new positions. It is most useful for keyboard or gamepad navigation.

**Syntax**

```
void RedoDrag(AZ::Vector2 point)
```
