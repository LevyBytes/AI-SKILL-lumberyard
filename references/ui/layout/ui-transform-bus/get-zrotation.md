# UiTransformBus

<a id="source-getzrotation"></a> <a id="source-movecanvaspositionby"></a> <a id="source-movelocalpositionby"></a> <a id="source-moveviewportpositionby"></a> <a id="source-setcanvasposition"></a> <a id="source-setlocalposition"></a> <a id="source-setpivot"></a> <a id="source-setscale"></a>

Gives back the rotation around the z-axis.

**Syntax**

```
float GetZRotation()
```

### MoveCanvasPositionBy

Shifts this element within canvas space.

**Syntax**

```
void MoveCanvasPositionBy(const AZ::Vector2& offset)
```

### MoveLocalPositionBy

Shifts this element relative to the center of its anchors.

**Syntax**

```
void MoveLocalPositionBy(const AZ::Vector2& offset)
```

### MoveViewportPositionBy

Shifts this element within viewport space.

**Syntax**

```
void MoveViewportPositionBy(const AZ::Vector2& offset)
```

### SetCanvasPosition

Assigns this element's position within canvas space.

**Syntax**

```
void SetCanvasPosition(const AZ::Vector2& position)
```

### SetLocalPosition

Assigns this element's position relative to the center of its anchors.

**Syntax**

```
void SetLocalPosition(const AZ::Vector2& position)
```

### SetPivot

Assigns the pivot point.

**Syntax**

```
void SetPivot(AZ::Vector2 pivot)
```

### SetScale

Assigns the scale.

**Syntax**

```
void SetScale(AZ::Vector2 scale)
```


Prerequisites: [owning command, object or section context](get-canvas-position.md).
