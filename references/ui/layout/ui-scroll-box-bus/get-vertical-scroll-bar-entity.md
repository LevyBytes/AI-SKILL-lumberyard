# UiScrollBoxBus

<a id="source-getverticalscrollbarentity"></a> <a id="source-getverticalscrollbarvisibility"></a> <a id="source-hashorizontalcontenttoscroll"></a> <a id="source-hasverticalcontenttoscroll"></a> <a id="source-setcontententity"></a> <a id="source-sethorizontalscrollbarentity"></a> <a id="source-sethorizontalscrollbarvisibility"></a> <a id="source-setishorizontalscrollingenabled"></a>

Gives back the scroll box's vertical scroll bar element.

**Syntax**

```
AZ::EntityId GetVerticalScrollBarEntity()
```

### GetVerticalScrollBarVisibility

Gives back the visibility behavior set for the scroll box's vertical scroll bar.

**Syntax**

```
eUiScrollBoxScrollBarVisibility GetVerticalScrollBarVisibility()
```

### HasHorizontalContentToScroll

Gives back whether any content exists to scroll horizontally.

**Syntax**

```
bool HasHorizontalContentToScroll()
```

### HasVerticalContentToScroll

Gives back whether any content exists to scroll vertically.

**Syntax**

```
bool HasVerticalContentToScroll()
```

### SetContentEntity

Assigns the scroll box's content element.

**Syntax**

```
void SetContentEntity(AZ::EntityId entityId)
```

### SetHorizontalScrollBarEntity

Assigns the scroll box's horizontal scroll bar element.

**Syntax**

```
void SetHorizontalScrollBarEntity(AZ::EntityId entityId)
```

### SetHorizontalScrollBarVisibility

Assigns the visibility behavior for the scroll box's horizontal scroll bar.

**Syntax**

```
void SetHorizontalScrollBarVisibility(eUiScrollBoxScrollBarVisibility visibility)
```

For the `eUiScrollBoxScrollBarVisibility` choices, refer to [GetHorizontalScrollBarVisibility](find-closest-content-child-element.md).

### SetIsHorizontalScrollingEnabled

Assigns whether the scroll box permits horizontal scrolling.

**Syntax**

```
void SetIsHorizontalScrollingEnabled(bool isEnabled) 
```


Prerequisites: [owning command, object or section context](find-closest-content-child-element.md).
