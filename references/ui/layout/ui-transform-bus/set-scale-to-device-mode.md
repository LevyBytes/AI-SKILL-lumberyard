# UiTransformBus: SetScaleToDeviceMode, SetViewportPosition, SetZRotation

<a id="source-setscaletodevicemode"></a> <a id="source-setviewportposition"></a> <a id="source-setzrotation"></a>

Assigns how this element together with all its child elements scales to make up for the gap between the authored canvas size and the real viewport size.

**Syntax**

```
void SetScaleToDeviceMode(ScaleToDeviceMode scaleToDeviceMode)
```

These are the choices for `scaleToDeviceMode`.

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

### SetViewportPosition

Assigns this element's position within viewport space.

**Syntax**

```
void SetViewportPosition(const AZ::Vector2& position)
```

### SetZRotation

Assigns the rotation around the z-axis.

**Syntax**

```
void SetZRotation(float rotation)
```


Prerequisites: [owning command, object or section context](get-canvas-position.md).
