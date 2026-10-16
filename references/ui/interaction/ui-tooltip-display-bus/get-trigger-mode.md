# UiTooltipDisplayBus: GetTriggerMode, SetAutoPosition, SetAutoPositionMode, SetAutoSize, SetDelayTime, SetDisplayTime

<a id="source-gettriggermode"></a> <a id="source-setautoposition"></a> <a id="source-setautopositionmode"></a> <a id="source-setautosize"></a> <a id="source-setdelaytime"></a> <a id="source-setdisplaytime"></a>

Gives back the trigger mode, which spells out the condition that brings up the tooltip.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
TriggerMode GetTriggerMode()
```

These are the choices for `TriggerMode`.

```
enum TriggerMode
    {
        OnHover,
        OnPress,
        OnClick
    };
```

### SetAutoPosition

Assigns whether the tooltip display element positions itself automatically.

**Syntax**

```
void SetAutoPosition(bool autoPosition)
```

### SetAutoPositionMode

Assigns the auto position mode.

**Syntax**

```
void SetAutoPositionMode(AutoPositionMode autoPositionMode)
```

These are the choices for `AutoPositionMode`.

```
enum AutoPositionMode
    {
        OffsetFromMouse,
        OffsetFromElement
    };
```

### SetAutoSize

Assigns whether the tooltip display element resizes so the text element matches the size of the string.

**Syntax**

```
void SetAutoSize(bool autoSize)
```

### SetDelayTime

Assigns how long to hold off before showing the tooltip display element once the trigger condition fires.

**Syntax**

```
void SetDelayTime(float delayTime)
```

### SetDisplayTime

Assigns how long the tooltip display element stays visible.

**Syntax**

```
void SetDisplayTime(float displayTime)
```


Prerequisites: [owning section or bus context](get-auto-position.md).
