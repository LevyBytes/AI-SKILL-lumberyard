# UiCanvasBus

<a id="source-settooltipdisplayelement"></a> <a id="source-uicanvasinputnotifications"></a> <a id="source-oncanvasenterpressed"></a> <a id="source-oncanvasenterreleased"></a> <a id="source-oncanvashoverend"></a> <a id="source-oncanvashoverstart"></a> <a id="source-oncanvasprimarypressed"></a> <a id="source-oncanvasprimaryreleased"></a>

Defines the element to show once the pointer rests over an interactable element.

**Syntax**

```
void SetTooltipDisplayElement(AZ::EntityId entityId)
```

### UiCanvasInputNotifications

Handles notifications for the `UiCanvasComponent`.

### OnCanvasEnterPressed

Runs when the "enter" key goes down. Hands along whichever entity got the press, or an invalid id should no element have been pressed.

**Syntax**

```
OnCanvasEnterPressed(AZ::EntityId entityId)
```

### OnCanvasEnterReleased

Runs when the enter key comes back up. Hands along whichever entity got the press, or an invalid id should no element have been pressed.

**Syntax**

```
OnCanvasEnterReleased(AZ::EntityId entityId)
```

### OnCanvasHoverEnd

Runs once an element stops being hovered.

**Syntax**

```
OnCanvasHoverEnd(AZ::EntityId entityId)
```

### OnCanvasHoverStart

Runs once an element begins being hovered.

**Syntax**

```
OnCanvasHoverStart(AZ::EntityId entityId)
```

### OnCanvasPrimaryPressed

Runs on a positional input press. Hands along whichever entity got the press, or an invalid id should no element have been pressed.

**Syntax**

```
void OnCanvasPrimaryPressed(AZ::EntityId entityId)
```

### OnCanvasPrimaryReleased

Runs on a positional input release. Hands along whichever entity got the press, or an invalid id should no element have been pressed.

**Syntax**

```
OnCanvasPrimaryReleased(AZ::EntityId entityId)
```


Prerequisites: [owning UiCanvasBus context](find-element-by-name.md).
