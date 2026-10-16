# UIImageComponent: GetCornerFillOrigin, SetCornerFillOrigin, GetEdgeFillOrigin, SetEdgeFillOrigin, GetFillClockwise

<a id="source-getcornerfillorigin"></a> <a id="source-setcornerfillorigin"></a> <a id="source-getedgefillorigin"></a> <a id="source-setedgefillorigin"></a> <a id="source-getfillclockwise"></a>

Retrieves the image's **Corner Fill** origin.

**Syntax**

```
eUiFillCornerOrigin GetCornerFillOrigin()
```

The choices available for `eUiFillCornerOrigin` are listed here.

```
enum eUiFillCornerOrigin
    {
        eUiFillCornerOrigin_TopLeft,
        eUiFillCornerOrigin_TopRight,
        eUiFillCornerOrigin_BottomRight,
        eUiFillCornerOrigin_BottomLeft
    };
```

### SetCornerFillOrigin

Assigns the image's **Corner Fill** origin.

**Syntax**

```
void SetCornerFillOrigin(eUiFillCornerOrigin cornerFillOrigin)
```

For the `eUiFillCornerOrigin` choices, refer to [GetCornerFillOrigin](get-corner-fill-origin.md).

### GetEdgeFillOrigin

Retrieves the image's **Edge Fill** origin.

**Syntax**

```
eUiFillEdgeOrigin GetEdgeFillOrigin()
```

The choices available for `eUiFillEdgeOrigin` are listed here.

```
enum eUiFillEdgeOrigin
    {
        eUiFillEdgeOrigin_Left,
        eUiFillEdgeOrigin_Top,
        eUiFillEdgeOrigin_Right,
        eUiFillEdgeOrigin_Bottom
    };
```

### SetEdgeFillOrigin

Assigns the image's **Edge Fill** origin.

**Syntax**

```
void SetEdgeFillOrigin(eUiFillEdgeOrigin edgeFillOrigin)
```

For the `eUiFillEdgeOrigin` choices, refer to [GetEdgeFillOrigin](get-corner-fill-origin.md).

### GetFillClockwise

Retrieves whether radial fill runs clockwise on the image.

**Syntax**

```
bool GetFillClockwise() 
```


Prerequisites: [owning UIImageComponent context](ui-image-bus.md).
