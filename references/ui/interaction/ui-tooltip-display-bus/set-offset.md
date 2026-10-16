# UiTooltipDisplayBus: SetOffset, SetTextEntity, SetTriggerMode

<a id="source-setoffset"></a> <a id="source-settextentity-1"></a> <a id="source-settriggermode"></a>

Assigns the offset from the tooltip display element's pivot to the mouse position.

**Syntax**

```
void SetOffset(const AZ::Vector2& offset)
```

### SetTextEntity

Assigns the entity ID of the text element used for resizing. That text element has to be a child of this entity.

**Syntax**

```
void SetTextEntity(AZ::EntityId textEntity)
```

### SetTriggerMode

Assigns the trigger condition under which the tooltip appears after the configured delay time runs out.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
void SetTriggerMode(TriggerMode triggerMode)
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


Prerequisites: [owning section or bus context](get-auto-position.md).
