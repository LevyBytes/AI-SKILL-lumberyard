# UiDropTargetNotificationBus: UiDropTargetNotificationBus, OnDrop, OnDropHoverEnd, OnDropHoverStart

<a id="source-uidroptargetnotificationbus"></a> <a id="source-ondrop"></a> <a id="source-ondrophoverend"></a> <a id="source-ondrophoverstart"></a>

Handles notifications for the `UiDropTargetComponent`.

### OnDrop

Happens when a draggable component lands on this drop target. That draggable component is passed in. Put the game logic for what a drag-and-drop should do right here.

**Syntax**

```
void OnDrop(AZ::EntityId draggable)
```

### OnDropHoverEnd

Happens when the focus leaves this drop target during a drag. The draggable component being dragged is passed into this function.

**Syntax**

```
void OnDropHoverEnd(AZ::EntityId draggable)
```

### OnDropHoverStart

Happens when the focus arrives on this drop target during a drag. The draggable component being dragged is passed into this function.

**Syntax**

```
void OnDropHoverStart(AZ::EntityId draggable)
```
