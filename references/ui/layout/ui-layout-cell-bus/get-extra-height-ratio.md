# UiLayoutCellBus

<a id="source-uilayoutcellbus"></a> <a id="source-getextraheightratio"></a> <a id="source-getextrawidthratio"></a> <a id="source-getminheight"></a> <a id="source-getminwidth"></a> <a id="source-gettargetheight"></a> <a id="source-gettargetwidth"></a> <a id="source-setextraheightratio"></a> <a id="source-setextrawidthratio"></a>

Handles message servicing for the `UiLayoutCellComponent`.

### GetExtraHeightRatio

Gives back the element's overridden extra height ratio. When this reads –1, the ratio is left un-overridden.

**Syntax**

```
float GetExtraHeightRatio()
```

### GetExtraWidthRatio

Gives back the element's overridden extra width ratio. When this reads –1, the ratio is left un-overridden.

**Syntax**

```
float GetExtraWidthRatio()
```

### GetMinHeight

Gives back the element's overridden minimum height. When this reads –1, the height is left un-overridden.

**Syntax**

```
float GetMinHeight()
```

### GetMinWidth

Gives back the element's overridden minimum width. When this reads –1, it is left un-overridden.

**Syntax**

```
float GetMinWidth()
```

### GetTargetHeight

Gives back the element's overridden target height. When this reads –1, the height is left un-overridden.

**Syntax**

```
float GetTargetHeight()
```

### GetTargetWidth

Gives back the element's overridden target width. A reading of -1 leaves it un-overridden.

**Syntax**

```
float GetTargetWidth()
```

### SetExtraHeightRatio

Assigns the element's overridden extra height ratio. Pass –1 to skip overriding.

**Syntax**

```
void SetExtraHeightRatio(float height)
```

### SetExtraWidthRatio

Assigns the element's overridden extra width ratio. Pass –1 to skip overriding.

**Syntax**

```
void SetExtraWidthRatio(float width)
```
