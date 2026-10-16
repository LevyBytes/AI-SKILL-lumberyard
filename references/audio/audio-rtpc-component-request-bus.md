# AudioRtpcComponentRequestBus: AudioRtpcComponentRequestBus, SetValue, SetRtpcValue

<a id="source-audiortpccomponentrequestbus"></a> <a id="source-setvalue"></a> <a id="source-setrtpcvalue"></a>

Messages handled through this EBus interface are serviced by `AudioRtpcComponent` instances. RTPC is short for Real-Time Parameter Control. The game uses the `AudioRtpcComponent` to set parameters within the audio engine. See `AudioRtpcComponent.cpp` for details.

### SetValue

Assigns an RTPC value to the RTPC name that was serialized with the component.

**Syntax**

```
void SetValue(float value)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The RTPC value to set. |

### SetRtpcValue

Use this to spell out an RTPC name and value by hand at run time for scripting.

**Syntax**

```
void SetRtpcValue(const char* rtpcName, float value)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| rtpcName | char | Specifies an RTPC name to use. |
| value | float | Specifies a value for the RTPC name supplied. |
