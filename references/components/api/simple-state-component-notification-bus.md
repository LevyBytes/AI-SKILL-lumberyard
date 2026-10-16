# SimpleStateComponentNotificationBus: SimpleStateComponentNotificationBus, OnStateChanged

<a id="source-simplestatecomponentnotificationbus"></a> <a id="source-onstatechanged"></a>

The events dispatched by the Simple State component travel over this EBus interface.

### OnStateChanged

Signals a transition from `oldState` across to `newState`.

**Syntax**

```
void OnStateChanged(const char* oldState, const char* newState)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| oldState | char | What the prior state was named. |
| newState | char | What the incoming state is named. |
