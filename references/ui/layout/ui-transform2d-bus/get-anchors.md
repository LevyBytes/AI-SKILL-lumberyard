# UiTransform2dBus: UiTransform2dBus, GetAnchors, GetOffsets, SetAnchors, SetOffsets

<a id="source-uitransform2dbus"></a> <a id="source-getanchors"></a> <a id="source-getoffsets"></a> <a id="source-setanchors"></a> <a id="source-setoffsets"></a>

Handles anchor and offset servicing for the `UITransform2dComponent`.

### GetAnchors

Gives back the UI anchors.

**Syntax**

```
UiAnchors GetAnchors()
```

These are the choices for `UiAnchors`.

```
class UiAnchors
{
    float left;
    float top;
    float right;
    float bottom;
};
```

### GetOffsets

Gives back the UI offsets.

**Syntax**

```
UiOffsets GetOffsets()
```

These are the choices for `UiOffsets`.

```
class UiOffsets
{
    float left;
    float top;
    float right;
    float bottom;
};
```

### SetAnchors

Assigns the anchors.

**Syntax**

```
void SetAnchors(UiAnchors anchors, bool adjustOffsets, bool allowPush)
```

For the `UiAnchors` choices, refer to [GetAnchors](get-anchors.md).

****

| **Parameter** | **Description** |
| --- | --- |
| adjustOffsets | When true, the offsets shift so the rectangle keeps the same position. |
| allowPush | Comes into play only when the anchors are invalid. When true, changing an anchor so it overlaps the opposite anchor pushes that opposite anchor along. |

### SetOffsets

Assigns UI offsets.

**Syntax**

```
void SetOffsets(UiOffsets offsets)
```

For the `UiOffsets` choices, refer to [GetOffsets](get-anchors.md).
