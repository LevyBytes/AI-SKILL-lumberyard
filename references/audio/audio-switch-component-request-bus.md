# AudioSwitchComponentRequestBus: AudioSwitchComponentRequestBus, SetState, SetSwitchState

<a id="source-audioswitchcomponentrequestbus"></a> <a id="source-setstate"></a> <a id="source-setswitchstate"></a>

Messages handled through this EBus interface are serviced by `AudioSwitchComponent` instances. A `Switch` is an object that holds one `State` at a time, though its `State` value can be swapped at run time. For instance, a `Switch called` `SurfaceMaterial` could carry states like 'Grass', 'Snow', 'Metal', or 'Wood'. See `AudioSwitchComponent.h` for details.

### SetState

Assigns the state name on the switch that's assigned by default.

**Syntax**

```
void SetState(const char* stateName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| stateName | char | Specifies the name of the state to set. |

### SetSwitchState

Puts the given switch into the given state.

**Syntax**

```
void SetSwitchState(const char* switchName, const char* stateName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| switchName | char | The name of the switch to set. |
| stateName | char | The name of the state to set on the specified switch. |
