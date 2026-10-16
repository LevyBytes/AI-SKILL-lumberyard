# UiTransformBus: UiTransformBus, GetCanvasPosition, GetLocalPosition, GetPivot, GetScale, GetScaleToDeviceMode, GetViewportPosition

<a id="source-uitransformbus"></a> <a id="source-getcanvasposition"></a> <a id="source-getlocalposition"></a> <a id="source-getpivot"></a> <a id="source-getscale"></a> <a id="source-getscaletodevicemode"></a> <a id="source-getviewportposition"></a>

Handles message servicing for the `UiTransform2dComponent`.

### GetCanvasPosition

Gives back this element's position within canvas space.

**Syntax**

```
AZ::Vector2 GetCanvasPosition()
```

### GetLocalPosition

Gives back this element's position relative to the center of its anchors.

**Syntax**

```
AZ::Vector2 GetLocalPosition()
```

### GetPivot

Gives back the pivot point.

**Syntax**

```
AZ::Vector2 GetPivot()
```

### GetScale

Gives back the scale.

**Syntax**

```
AZ::Vector2 GetScale()
```

### GetScaleToDeviceMode

Gives back how this element together with all its child elements scales to make up for the gap between the authored canvas size and the real viewport size.

**Syntax**

```
ScaleToDeviceMode GetScaleToDeviceMode()
```

These are the choices for `ScaleToDeviceMode`.

```
enum ScaleToDeviceMode
    {
        None
        UniformScaleToFit,
        UniformScaleToFill,
        UniformScaleToFitX,
        UniformScaleToFitY,
        NonUniformScale,
        ScaleXOnly,
        ScaleYOnly
    };
```

### GetViewportPosition

Gives back this element's position within viewport space.

**Syntax**

```
AZ::Vector2 GetViewportPosition()
```
