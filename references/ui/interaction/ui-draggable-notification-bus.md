# UiDraggableNotificationBus: UiDraggableNotificationBus, OnDrag, OnDragEnd, OnDragStart

<a id="source-uidraggablenotificationbus"></a> <a id="source-ondrag"></a> <a id="source-ondragend"></a> <a id="source-ondragstart"></a>

Handles notifications for the `UiDraggableComponent`.

### OnDrag

Happens each time the drag position shifts while dragging. `OnDrag` events fire only in between the `OnDragStart` and `OnDragEnd` events.

**Syntax**

```
void OnDrag(AZ::Vector2 position)
```

### OnDragEnd

Happens when dragging finishes, on the release input event. The `OnDragEnd` notification arrives ahead of the `OnDrop` drop target notification.

**Syntax**

```
void OnDragEnd(AZ::Vector2 position)
```

### OnDragStart

Happens once dragging is sensed on the draggable component. With mouse or touch input, this occurs after movement is detected following the press or touch.

**Syntax**

```
void OnDragStart(AZ::Vector2 position)
```
