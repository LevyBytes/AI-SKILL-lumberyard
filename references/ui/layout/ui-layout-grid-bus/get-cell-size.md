# UiLayoutGridBus: UiLayoutGridBus, GetCellSize, GetHorizontalOrder, GetPadding, GetSpacing

<a id="source-uilayoutgridbus"></a> <a id="source-getcellsize"></a> <a id="source-gethorizontalorder"></a> <a id="source-getpadding"></a> <a id="source-getspacing"></a>

Handles message servicing for the `UiLayoutGridComponent`.

### GetCellSize

Gives back, measured in pixels, how large a child element is.

**Syntax**

```
AZ::Vector2 GetCellSize()
```

### GetHorizontalOrder

Gives back the layout's horizontal order.

**Syntax**

```
eUiHorizontalOrder GetHorizontalOrder()
```

These are the choices for `eUiHorizontalOrder`.

```
enum eUiHorizontalOrder
    {
        eUiHorizontalOrder_LeftToRight,
        eUiHorizontalOrder_RightToLeft
    };
```

### GetPadding

Gives back, measured in pixels, the padding kept inside the element's edges.

**Syntax**

```
UiPadding GetPadding()
```

These are the attributes of `UiPadding`.

```
class UiPadding
{
     int left;
     int right;
     int top;
     int bottom;
};
```

### GetSpacing

Gives back, measured in pixels, the gap between child elements.

**Syntax**

```
AZ::Vector2 GetSpacing()
```
