# UiLayoutColumnBus: UiLayoutColumnBus, GetOrder, GetPadding, GetSpacing, SetOrder, SetPadding

<a id="source-uilayoutcolumnbus"></a> <a id="source-getorder"></a> <a id="source-getpadding"></a> <a id="source-getspacing"></a> <a id="source-setorder"></a> <a id="source-setpadding"></a>

Handles message servicing for the `UiLayoutColumnComponent`.

### GetOrder

Gives back this layout's vertical order.

**Syntax**

```
eUiVerticalOrder GetOrder()
```

These are the choices for `eUiVerticalOrder`.

```
enum eUiVerticalOrder
    {
        eUiVerticalOrder_TopToBottom,
        eUiVerticalOrder_BottomToTop
    };
```

### GetPadding

Gives back, measured in pixels, the padding kept inside the element's edges.

**Syntax**

```
UiPadding GetPadding()
```

These are the choices for `UiPadding`.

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
float GetSpacing()
```

### SetOrder

Assigns this layout's vertical order.

**Syntax**

```
void SetOrder(eUiVerticalOrder order)
```

For the `eUiVerticalOrder` choices, refer to [GetOrder](get-order.md#source-getorder).

### SetPadding

Assigns, in the pixel value given, the padding kept inside the element's edges.

**Syntax**

```
void SetPadding(UiPadding padding)
```

For the `UiPadding` choices, refer to [GetPadding](get-order.md#source-getpadding).
