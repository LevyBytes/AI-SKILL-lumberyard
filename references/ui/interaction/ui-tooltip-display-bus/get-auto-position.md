# UiTooltipDisplayBus: UiTooltipDisplayBus, GetAutoPosition, GetAutoPositionMode, GetAutoSize, GetDelayTime, GetDisplayTime, GetOffset, GetTextEntity

<a id="source-uitooltipdisplaybus"></a> <a id="source-getautoposition"></a> <a id="source-getautopositionmode"></a> <a id="source-getautosize"></a> <a id="source-getdelaytime"></a> <a id="source-getdisplaytime"></a> <a id="source-getoffset"></a> <a id="source-gettextentity-1"></a>

Handles message servicing for the `UiTooltipDisplayComponent`.

### GetAutoPosition

Gives back whether the tooltip display element positions itself automatically.

**Syntax**

```
bool GetAutoPosition()
```

### GetAutoPositionMode

Gives back the auto position mode.

**Syntax**

```
AutoPositionMode GetAutoPositionMode()
```

These are the choices for `AutoPositionMode`.

```
enum AutoPositionMode
    {
        OffsetFromMouse,
        OffsetFromElement
    };
```

### GetAutoSize

Gives back whether the tooltip display element resizes so the text element matches the size of the string.

**Syntax**

```
bool GetAutoSize()
```

### GetDelayTime

Gives back how long to hold off before showing the tooltip display element once the trigger condition fires.

**Syntax**

```
float GetDelayTime()
```

### GetDisplayTime

Gives back how long the tooltip display element stays visible.

**Syntax**

```
float GetDisplayTime()
```

### GetOffset

Gives back the offset from the tooltip display element's pivot to the mouse position.

**Syntax**

```
const AZ::Vector2& GetOffset()
```

### GetTextEntity

Gives back the entity ID of the text element used for resizing.

**Syntax**

```
AZ::EntityId GetTextEntity()
```
