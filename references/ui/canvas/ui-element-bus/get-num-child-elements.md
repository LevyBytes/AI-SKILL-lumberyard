# UiElementBus: GetNumChildElements, GetParent, IsAncestor, IsEnabled, Reparent, SetIsEnabled

<a id="source-getnumchildelements"></a> <a id="source-getparent"></a> <a id="source-isancestor"></a> <a id="source-isenabled"></a> <a id="source-reparent"></a> <a id="source-setisenabled"></a>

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

Prerequisites: [owning section or bus context](destroy-element.md).
