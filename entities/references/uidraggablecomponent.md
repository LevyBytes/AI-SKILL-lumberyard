# Uidraggablecomponent, Uidroptargetcomponent, Uidynamicscrollboxcomponent, Uielementcomponent

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: UIDraggableComponent; UIDropTargetComponent; UIDynamicScrollBoxComponent; UIElementComponent.

## UIDraggableComponent

### UIDraggableComponent

A draggable component lets you make an element draggable, for drag-and-drop behavior.

### UiDraggableBus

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

### SetAsProxy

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

To see the values `eUiDragState` may take, refer to [GetDragState](#lua-scripting-ces-api-ui-uidraggable-uidraggablebus-getdragstate).

### UiDraggableNotificationBus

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

## UIDropTargetComponent

### UIDropTargetComponent

A drop target component lets you turn an element into a target for drag-and-drop behavior.

### UiDropTargetBus

Handles messages for the `UiDropTargetComponent`.

### GetDropState

Hands back the drop target component's present drop state.

**Syntax**

```
eUiDropState GetDropState()
```

The values `eUiDropState` may take follow.

```
enum eUiDropState
    {
        eUiDropState_Normal,
        eUiDropState_Valid,
        eUiDropState_Invalid
    };
```

### GetOnDropAction

Hands back the action that fires when a draggable component lands on this drop target.

**Syntax**

```
const AZStd::string& GetOnDropAction()
```

### SetDropState

Defines the drop target component's present drop state.

**Syntax**

```
Void SetDropState(eUiDropState dragState)
```

To see the values `eUiDropState` may take, refer to [GetDropState](#lua-scripting-ces-api-ui-uidroptarget-uidroptargetbus-getdropstate).

### SetOnDropAction

Defines the action that fires when a draggable component lands on this drop target.

**Syntax**

```
void SetOnDropAction(const AZStd::string& actionName)
```

**Tip**
For a more flexible way to learn when a drop happens, turn to the [UiDropTargetNotificationBus](#lua-scripting-ces-api-ui-uidroptarget-uidroptargetnotificationbus).

### UiDropTargetNotificationBus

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

## UIDynamicScrollBoxComponent

### UIDynamicScrollBoxComponent

Builds scrollbox content as a horizontal or vertical list whose elements are duplicated from a prototype element. To keep scrolling efficient, no more than the necessary number of elements is created.

### UiDynamicScrollBoxBus

Handles messages for the `UiDynamicScrollBoxComponent`.

### GetChildElementAtLocationIndex

Hands back the child element found at the given location index.

**Syntax**

```
AZ::EntityId GetChildElementAtLocationIndex(int index)
```

### GetLocationIndexOfChild

Hands back the location index for the given child element. Returns -1 when none is found.

**Syntax**

```
int GetLocationIndexOfChild(AZ::EntityId childElement)
```

### RefreshContent

Refreshes the content. Call this once the list size or the content of an element has changed.

**Syntax**

```
void RefreshContent()
```

### UiDynamicScrollBoxDataBus

Build this handler to tell a dynamic scrollbox how many elements it should show.

### GetNumElements

Hands back the full count of elements the dynamic scrollbox should show.

**Syntax**

```
int GetNumElements()
```

### UiDynamicScrollBoxElementNotificationBus

Build this handler to be notified of changes to a dynamic scrollbox element's state, such as when an element is on the verge of scrolling into view.

### OnElementBecomingVisible

An element is on the verge of appearing. Take this chance to fill the element with the data it will display. Passes the entity ID of the element about to appear together with its location index.

**Syntax**

```
void OnElementBecomingVisible(AZ::EntityId entityId, int index)
```

## UIElementComponent

### UIElementComponent

Supplies the functionality behind UI elements.

### UiElementBus

Handles messages for the `UiElementComponent`.

### DestroyElement

Removes this element and unhooks it from its parent element.

**Syntax**

```
void DestroyElement()
```

### FindChildByName

Hands back the first immediate child carrying the given name. Returns `AZ::InvalidEntityId` when no match turns up.

**Syntax**

```
AZ::EntityId FindChildByName(const AZStd::string & name)
```

### FindDescendantByName

Hands back the first descendant entity carrying the given name. Returns `AZ::InvalidEntityId` when no match turns up.

**Syntax**

```
AZ::EntityId FindDescendantByName(const AZStd::string & name)
```

### GetCanvas

Hands back the canvas this element belongs to. Returns `AZ::InvalidEntityId` when the element has no canvas.

**Syntax**

```
AZ::EntityId GetCanvas()
```

### GetChild

Hands back the child entity ID at the given index. That index has to be below `GetNumChildElements()`.

**Syntax**

```
AZ::EntityId GetChild(int index)
```

### GetChildren

Hands back this element's child entity IDs.

**Syntax**

```
AZStd::vector<AZ::EntityId> GetChildren()
```

### GetIndexOfChildByEntityId

Hands back the index of the given child element.

**Syntax**

```
int GetIndexOfChildByEntityId(AZ::EntityId childId)
```

### GetName

Hands back this element's name.

**Syntax**

```
AZStd::string GetName()
```

### GetNumChildElements

Hands back how many child elements this element has.

**Syntax**

```
int GetNumChildElements()
```

### GetParent

Hands back this element's parent entity ID. Returns an invalid entity ID when the element has no parent.

**Syntax**

```
AZ::EntityId GetParent()
```

### IsAncestor

Hands back whether a given element is an ancestor of this one.

**Syntax**

```
bool IsAncestor(AZ::EntityId id)
```

### IsEnabled

Hands back true when the element is enabled; false otherwise.

**Syntax**

```
bool IsEnabled()
```

### Reparent

Moves this element under a different parent. The element is pulled out from its present parent and added beneath the parent named by `newParent`.

**Syntax**

```
void Reparent(AZ::EntityId newParent, AZ::EntityId insertBefore)
```

****

| Parameter | Description |
| --- | --- |
| newParent | The entity ID of the new parent element. When newParent is invalid, the element turns into a top-level element (meaning the canvas becomes its parent). |
| insertBefore | Which child of the new parent to slot this element ahead of. When null, the element is appended to the end of the child list. |

### SetIsEnabled

Defines the element's enabled state.

**Syntax**

```
void SetIsEnabled(bool isEnabled)
```
