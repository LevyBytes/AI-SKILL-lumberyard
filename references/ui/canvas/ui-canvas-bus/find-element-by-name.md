# UiCanvasBus

<a id="source-uicanvasbus"></a> <a id="source-findelementbyname"></a> <a id="source-forceenterinputeventoninteractable"></a> <a id="source-forcehoverinteractable"></a> <a id="source-getchildelement"></a> <a id="source-getchildelements"></a> <a id="source-getdraworder"></a> <a id="source-getenabled"></a> <a id="source-gethoverinteractable"></a>

Handles messages for the `UiCanvasComponent`.

### FindElementByName

Hands back the entity ID of the first UI element on this canvas that carries the given name.

**Syntax**

```
AZ::EntityId FindElementByName(const AZStd::string& name)
```

### ForceEnterInputEventOnInteractable

Pushes an Enter press/release navigation event onto a given interactive element. This comes in handy for script-driven automated testing, for instance to simulate clicking a button.

**Syntax**

```
void ForceEnterInputEventOnInteractable(AZ::EntityId entityId)
```

### ForceHoverInteractable

Pushes the hover onto a given interactive element.

**Syntax**

```
void ForceHoverInteractable(AZ::EntityId entityId) 
```

### GetChildElement

Hands back the entity ID of the child element sitting at the given index.

**Syntax**

```
AZ::EntityId GetChildElement(int index)
```

### GetChildElements

Hands back the entity IDs for the canvas's child elements as a list.

**Syntax**

```
AZStd::vector<AZ::EntityId> GetChildElements() 
```

### GetDrawOrder

Hands back the canvas's draw order.

**Syntax**

```
int GetDrawOrder()
```

### GetEnabled

Hands back the canvas's enabled flag. True when the canvas is enabled; false otherwise. Enabled canvases get updated and drawn every frame.

**Syntax**

```
bool GetEnabled()
```

### GetHoverInteractable

Hands back the entity ID of whichever interactive element currently holds the hover.

**Syntax**

```
AZ::EntityId GetHoverInteractable()
```
