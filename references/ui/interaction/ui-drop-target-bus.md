# UiDropTargetBus: UiDropTargetBus, GetDropState, GetOnDropAction, SetDropState, SetOnDropAction

<a id="source-uidroptargetbus"></a> <a id="source-getdropstate"></a> <a id="source-getondropaction"></a> <a id="source-setdropstate"></a> <a id="source-setondropaction"></a>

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

To see the values `eUiDropState` may take, refer to [GetDropState](ui-drop-target-bus.md).

### SetOnDropAction

Defines the action that fires when a draggable component lands on this drop target.

**Syntax**

```
void SetOnDropAction(const AZStd::string& actionName)
```

**Tip**
For a more flexible way to learn when a drop happens, turn to the [UiDropTargetNotificationBus](ui-drop-target-notification-bus.md).
