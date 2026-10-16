# UiLayoutGridBus: GetStartingDirection, GetVerticalOrder, SetCellSize, SetHorizontalOrder, SetPadding, SetSpacing

<a id="source-getstartingdirection"></a> <a id="source-getverticalorder"></a> <a id="source-setcellsize"></a> <a id="source-sethorizontalorder"></a> <a id="source-setpadding"></a> <a id="source-setspacing"></a>

Gives back the layout's starting direction.

**Syntax**

```
eUiLayoutGridStartingDirection GetStartingDirection() 
```

These are the choices for `eUiLayoutGridStartingDirection`.

```
enum eUiLayoutGridStartingDirection
    {
        eUiLayoutGridStartingDirection_HorizontalOrder,
        eUiLayoutGridStartingDirection_VerticalOrder
    };
```

### GetVerticalOrder

Gives back the layout's vertical order.

**Syntax**

```
eUiVerticalOrder GetVerticalOrder()
```

These are the choices for `eUiVerticalOrder`.

```
enum eUiVerticalOrder
    {
        eUiVerticalOrder_TopToBottom,
        eUiVerticalOrder_BottomToTop
    };
```

### SetCellSize

Assigns a child element's size to the pixel count given.

**Syntax**

```
void SetCellSize(AZ::Vector2 size)
```

### SetHorizontalOrder

Assigns the layout's horizontal order.

**Syntax**

```
void SetHorizontalOrder(eUiHorizontalOrder order) 
```

For the `eUiHorizontalOrder` choices, refer to [GetHorizontalOrder](get-cell-size.md).

### SetPadding

Assigns the padding inside the element's edges to the pixel count given.

**Syntax**

```
void SetPadding(UiPadding padding)
```

For the `UiPadding` choices, refer to [GetPadding](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-ces-api-ui-uilayoutgridcomponent.md#lua-scripting-ces-api-ui-uilayoutgridcomponent-uilayoutgridbus-getpadding).

### SetSpacing

Assigns the gap between child elements to the pixel count given.

**Syntax**

```
void SetSpacing(AZ::Vector2 spacing)
```


Prerequisites: [owning command, object or section context](get-cell-size.md).
