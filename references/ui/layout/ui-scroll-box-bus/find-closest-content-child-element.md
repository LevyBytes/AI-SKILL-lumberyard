# UiScrollBoxBus

<a id="source-uiscrollboxbus"></a> <a id="source-findclosestcontentchildelement"></a> <a id="source-getcontententity"></a> <a id="source-gethorizontalscrollbarentity"></a> <a id="source-gethorizontalscrollbarvisibility"></a> <a id="source-getishorizontalscrollingenabled"></a> <a id="source-getisscrollingconstrained"></a>

Handles message servicing for the `UiScrollBoxComponent`.

### FindClosestContentChildElement

Locates which child of the content element sits nearest the content anchors at the present scroll offset (that is, the child currently selected).

**Syntax**

```
AZ::EntityId FindClosestContentChildElement()
```

### GetContentEntity

Gives back the scroll box's content element.

**Syntax**

```
AZ::EntityId GetContentEntity()
```

### GetHorizontalScrollBarEntity

Gives back the scroll box's horizontal scroll bar element.

**Syntax**

```
AZ::EntityId GetHorizontalScrollBarEntity()
```

### GetHorizontalScrollBarVisibility

Gives back the visibility behavior set for the scroll box's horizontal scroll bar.

**Syntax**

```
eUiScrollBoxScrollBarVisibility GetHorizontalScrollBarVisibility()
```

These are the choices for `eUiScrollBoxScrollBarVisibility`.

```
enum eUiScrollBoxScrollBarVisibility
    {
        eUiScrollBoxScrollBarVisibility_AlwaysShow,
        eUiScrollBoxScrollBarVisibility_AutoHide,
        eUiScrollBoxScrollBarVisibility_AutoHideAndResizeViewport
    };
```

### GetIsHorizontalScrollingEnabled

Gives back whether the scroll box permits horizontal scrolling.

**Syntax**

```
bool GetIsHorizontalScrollingEnabled()
```

### GetIsScrollingConstrained

Gives back whether the scroll box keeps scrolling confined to the content area.

**Syntax**

```
bool GetIsScrollingConstrained()
```
