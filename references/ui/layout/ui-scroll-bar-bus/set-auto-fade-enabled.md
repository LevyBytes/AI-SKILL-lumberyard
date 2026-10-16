# UiScrollBarBus: SetAutoFadeEnabled, SetAutoFadeSpeed, SetHandleEntity, SetHandleSize, SetMinHandlePixelSize

<a id="source-setautofadeenabled"></a> <a id="source-setautofadespeed"></a> <a id="source-sethandleentity"></a> <a id="source-sethandlesize"></a> <a id="source-setminhandlepixelsize"></a>

Assigns whether auto fade is turned on.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
void SetAutoFadeEnabled(bool isEnabled)
```

### SetAutoFadeSpeed

Assigns the fade speed, in seconds.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
void SetAutoFadeSpeed(float speed)
```

### SetHandleEntity

Assigns the handle entity.

**Syntax**

```
void SetHandleEntity(AZ::EntityId entityId)
```

### SetHandleSize

Assigns the handle's size relative to the scroll bar (0 - 1).

**Syntax**

```
void SetHandleSize(float size)
```

### SetMinHandlePixelSize

Assigns the smallest handle size, in pixels.

**Syntax**

```
void SetMinHandlePixelSize(float size)
```


Prerequisites: [owning section or bus context](get-auto-fade-delay.md).
