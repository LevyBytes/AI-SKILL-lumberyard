# UiLayoutBus

<a id="source-uilayoutbus"></a> <a id="source-gethorizontalchildalignment"></a> <a id="source-getignoredefaultlayoutcells"></a> <a id="source-getverticalchildalignment"></a> <a id="source-sethorizontalchildalignment"></a> <a id="source-setignoredefaultlayoutcells"></a>

Handles message servicing for the `UILayout` components.

### GetHorizontalChildAlignment

Gives back how children are aligned horizontally.

**Syntax**

```
eUiHAlign GetHorizontalChildAlignment()
```

These are the choices for `eUiHAlign`.

```
enum eUiHAlign
    {
        eUiHAlign_Left,
        eUiHAlign_Center,
        eUiHAlign_Right
    };
```

### GetIgnoreDefaultLayoutCells

Gives back whether the default layout cell values that other components compute on the child get ignored.

**Syntax**

```
bool GetIgnoreDefaultLayoutCells()
```

### GetVerticalChildAlignment

Gives back how children are aligned vertically.

**Syntax**

```
eUiVAlign GetVerticalChildAlignment()
```

These are the choices for `eUiVAlign`.

```
enum eUiVAlign
    {
        eUiVAlign_Top,
        eUiVAlign_Center,
        eUiVAlign_Bottom
    };
```

### SetHorizontalChildAlignment

Assigns how children are aligned horizontally.

**Syntax**

```
void SetHorizontalChildAlignment(eUiHAlign hAlign)
```

For the `eUiHAlign` choices, refer to [GetHorizontalChildAlignment](get-horizontal-child-alignment.md).

### SetIgnoreDefaultLayoutCells

Assigns whether the default layout cell values that other components compute on the child get ignored.

**Syntax**

```
void SetIgnoreDefaultLayoutCells (bool ignore)
```
