# UiScrollBoxBus

<a id="source-setisscrollingconstrained"></a> <a id="source-setisverticalscrollingenabled"></a> <a id="source-setscrolloffset"></a> <a id="source-setscrolloffsetchangedactionname"></a> <a id="source-setscrolloffsetchangingactionname"></a> <a id="source-setsnapgrid"></a> <a id="source-setsnapmode"></a> <a id="source-setverticalscrollbarentity"></a>

Assigns whether the scroll box keeps scrolling confined to the content area.

**Syntax**

```
void SetIsScrollingConstrained(bool isConstrained)
```

### SetIsVerticalScrollingEnabled

Assigns whether the scroll box permits vertical scrolling.

**Syntax**

```
void SetIsVerticalScrollingEnabled(bool isEnabled)
```

### SetScrollOffset

Assigns the scroll box's scroll offset.

**Syntax**

```
void SetScrollOffset(AZ::Vector2 scrollOffset)
```

### SetScrollOffsetChangedActionName

Assigns the action fired once a scroll box drag finishes.

**Syntax**

```
void SetScrollOffsetChangedActionName(const AZStd::string& actionName)
```

### SetScrollOffsetChangingActionName

Assigns the action fired throughout a scroll box drag.

**Syntax**

```
void SetScrollOffsetChangingActionName(const AZStd::string& actionName)
```

### SetSnapGrid

Assigns the scroll box's snapping grid.

**Syntax**

```
void SetSnapGrid(AZ::Vector2 snapGrid)
```

### SetSnapMode

Assigns the scroll box's snap mode.

**Syntax**

```
void SetSnapMode(eUiScrollBoxSnapMode snapMode) 
```

For the `eUiScrollBoxSnapMode` choices, refer to [GetSnapMode](get-is-vertical-scrolling-enabled.md).

### SetVerticalScrollBarEntity

Assigns the scroll box's vertical scroll bar element.

**Syntax**

```
void SetVerticalScrollBarEntity(AZ::EntityId entityId) 
```


Prerequisites: [owning command, object or section context](find-closest-content-child-element.md).
