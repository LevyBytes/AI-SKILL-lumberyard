# UiScrollBarBus

<a id="source-uiscrollbarbus"></a> <a id="source-getautofadedelay"></a> <a id="source-getautofadespeed"></a> <a id="source-gethandleentity"></a> <a id="source-gethandlesize"></a> <a id="source-getminhandlepixelsize"></a> <a id="source-isautofadeenabled"></a> <a id="source-setautofadedelay"></a>

Handles message servicing for the `UiScrollBarComponent`.

### GetAutoFadeDelay

Gives back the fade delay, in seconds.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
float GetAutoFadeDelay()
```

### GetAutoFadeSpeed

Gives back the fade speed, in seconds.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
float GetAutoFadeSpeed()
```

### GetHandleEntity

Gives back the handle entity.

**Syntax**

```
AZ::EntityId GetHandleEntity()
```

### GetHandleSize

Gives back the handle's size relative to the scroll bar (0 - 1).

**Syntax**

```
float GetHandleSize()
```

### GetMinHandlePixelSize

Gives back the smallest handle size, in pixels.

**Syntax**

```
float GetMinHandlePixelSize()
```

### IsAutoFadeEnabled

Gives back whether auto fade is turned on.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
bool IsAutoFadeEnabled()
```

### SetAutoFadeDelay

Assigns the fade delay, in seconds.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
void SetAutoFadeDelay(float delay)
```
