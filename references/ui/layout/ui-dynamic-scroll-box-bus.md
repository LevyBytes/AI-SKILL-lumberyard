# UiDynamicScrollBoxBus: UiDynamicScrollBoxBus, GetChildElementAtLocationIndex, GetLocationIndexOfChild, RefreshContent

<a id="source-uidynamicscrollboxbus"></a> <a id="source-getchildelementatlocationindex"></a> <a id="source-getlocationindexofchild"></a> <a id="source-refreshcontent"></a>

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
