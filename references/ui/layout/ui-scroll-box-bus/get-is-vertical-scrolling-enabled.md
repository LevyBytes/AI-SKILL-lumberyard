# UiScrollBoxBus

<a id="source-getisverticalscrollingenabled"></a> <a id="source-getnormalizedscrollvalue"></a> <a id="source-getscrolloffset"></a> <a id="source-getscrolloffsetchangedactionname"></a> <a id="source-getscrolloffsetchangingactionname"></a> <a id="source-getsnapgrid"></a> <a id="source-getsnapmode"></a>

Gives back whether the scroll box permits vertical scrolling.

**Syntax**

```
bool GetIsVerticalScrollingEnabled()
```

### GetNormalizedScrollValue

Gives back the scroll value across the range 0 – 1.

**Syntax**

```
AZ::Vector2 GetNormalizedScrollValue()
```

### GetScrollOffset

Gives back the scroll box's scroll offset, which is the distance from the content element's anchor point to its pivot.

**Syntax**

```
AZ::Vector2 GetScrollOffset()
```

### GetScrollOffsetChangedActionName

Gives back the action fired once a scroll box drag finishes.

**Syntax**

```
const AZStd::string& GetScrollOffsetChangedActionName()
```

### GetScrollOffsetChangingActionName

Gives back the action fired throughout a scroll box drag.

**Syntax**

```
AZStd::string& GetScrollOffsetChangingActionName() 
```

### GetSnapGrid

Gives back the scroll box's snapping grid.

**Syntax**

```
AZ::Vector2 GetSnapGrid()
```

### GetSnapMode

Gives back the scroll box's snap mode.

**Syntax**

```
eUiScrollBoxSnapMode GetSnapMode()
```

These are the choices for `eUiScrollBoxSnapMode`.

```
enum eUiScrollBoxSnapMode
    {
        eUiScrollBoxSnapMode_None,
        eUiScrollBoxSnapMode_Children,
        eUiScrollBoxSnapMode_Grid
    };
```


Prerequisites: [owning command, object or section context](find-closest-content-child-element.md).
