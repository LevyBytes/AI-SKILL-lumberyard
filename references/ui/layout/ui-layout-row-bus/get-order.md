# UiLayoutRowBus: UiLayoutRowBus, GetOrder, GetPadding, GetSpacing, SetOrder, SetPadding

<a id="source-uilayoutrowbus"></a> <a id="source-getorder"></a> <a id="source-getpadding-1"></a> <a id="source-getspacing-1"></a> <a id="source-setorder"></a> <a id="source-setpadding-1"></a>

Messages that the `UiLayoutRowComponent` services.

### GetOrder

Gives back this layout's horizontal order.

**Syntax**

```
eUiHorizontalOrder GetOrder()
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

Assigns this layout's horizontal order.

**Syntax**

```
void SetOrder(eUiHorizontalOrder order)
```

For the `eUiHorizontalOrder` choices, refer to [GetOrder](get-order.md#source-getorder).

### SetPadding

Assigns the padding inside the element's edges to the pixel count given.

**Syntax**

```
void SetPadding(UiPadding padding)
```

For the `UiPadding` choices, refer to [GetPadding](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-ces-api-ui-uilayoutrowcomponent.md#lua-scripting-ces-api-ui-uilayoutrowcomponent-uilayoutrowbus-getpadding).
