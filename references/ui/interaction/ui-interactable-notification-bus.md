# UiInteractableNotificationBus

<a id="source-uiinteractablenotificationbus"></a> <a id="source-onhoverend"></a> <a id="source-onhoverstart"></a> <a id="source-onpressed"></a> <a id="source-onreleased"></a> <a id="source-onreceivedhoverbynavigatingfromdescendant"></a>

Handles notification servicing for the `UIInteractableComponent`.

### OnHoverEnd

Invoked when a hover ends.

**Syntax**

```
void OnHoverEnd()
```

### OnHoverStart

Invoked when a hover begins.

**Syntax**

```
void OnHoverStart()
```

### OnPressed

Invoked once an element has been pressed.

**Syntax**

```
void OnPressed()
```

### OnReleased

Invoked once an element has been released.

**Syntax**

```
void OnReleased()
```

### OnReceivedHoverByNavigatingFromDescendant

Invoked once the element gains the hover through navigation arriving from a descendant.

**Syntax**

```
void OnReceivedHoverByNavigatingFromDescendant(AZ::EntityId descendantEntityId)
```
