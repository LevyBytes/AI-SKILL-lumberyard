# UiDraggableBus: SetAsProxy, SetCanDropOnAnyCanvas, SetDragState

<a id="source-setasproxy"></a> <a id="source-setcandroponanycanvas"></a> <a id="source-setdragstate"></a>

Has one draggable component act as a proxy for another and begins dragging it from the given point. A proxy helps when you want the visible dragged element to sit on a different canvas than the one where the source draggable component is selected. It also helps when you would rather not move the source draggable component at all.

**Syntax**

```
void SetAsProxy(AZ::EntityId originalDraggableId, AZ::Vector2 point)
```

### SetCanDropOnAnyCanvas

Writes the flag that says whether a draggable may be dropped onto this canvas or onto any loaded canvas.

**Syntax**

```
void SetCanDropOnAnyCanvas(bool anyCanvas)
```

### SetDragState

Defines the draggable component's present drag state.

**Syntax**

```
void SetDragState(eUiDragState dragState)
```

To see the values `eUiDragState` may take, refer to [GetDragState](get-can-drop-on-any-canvas.md).


Prerequisites: [owning section or bus context](get-can-drop-on-any-canvas.md).
