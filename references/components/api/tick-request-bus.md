# TickRequestBus: TickRequestBus, GetTickDeltaTime, GetTimeAtCurrentTick

<a id="source-tickrequestbus"></a> <a id="source-gettickdeltatime"></a> <a id="source-gettimeatcurrenttick"></a>

Use this bus to request the frame time or to read the current time in seconds.

### GetTickDeltaTime

Fetches the most recent span between ticks.

**Syntax**

```
float GetTickDeltaTime()
```

**Returns:** The most recent span between ticks.

**Return Type:** `float`

**Default Return:** `0.f`

### GetTimeAtCurrentTick

Fetches the current tick's time in seconds.

**Syntax**

```
ScriptTimePoint GetTimeAtCurrentTick()
```

**Returns:** The current tick's time in seconds.

**Return Type:** `ScriptTimePoint`

**Default Return:** `ScriptTimePoint`()
