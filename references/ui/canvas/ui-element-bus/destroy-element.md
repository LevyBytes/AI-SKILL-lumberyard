# UiElementBus

<a id="source-uielementbus"></a> <a id="source-destroyelement"></a> <a id="source-findchildbyname"></a> <a id="source-finddescendantbyname"></a> <a id="source-getcanvas"></a> <a id="source-getchild"></a> <a id="source-getchildren"></a> <a id="source-getindexofchildbyentityid"></a> <a id="source-getname"></a>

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
