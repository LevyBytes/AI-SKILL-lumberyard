# TickBus: TickBus, OnTick

<a id="source-tickbus"></a> <a id="source-ontick"></a>

Tick events run on the primary game thread or the component thread.

**Note**
Warning: In most situations, adding a mutex to the tick bus hurts performance.

### OnTick

Reports the delta time, where the delta from the prior tick (in seconds) and the time point is given as its absolute value.

**Syntax**

```
void OnTick(float deltaTime, ScriptTimePoint time)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| deltaTime | float | The most recent span between ticks. |
| time | ScriptTimePoint | The moment of the current tick. |
