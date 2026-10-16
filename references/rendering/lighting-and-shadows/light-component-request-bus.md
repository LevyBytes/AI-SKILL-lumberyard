# LightComponentRequestBus: LightComponentRequestBus, SetLightState, TurnOnLight, TurnOffLight, ToggleLight

<a id="source-lightcomponentrequestbus"></a> <a id="source-setlightstate"></a> <a id="source-turnonlight"></a> <a id="source-turnofflight"></a> <a id="source-togglelight"></a>

Messages handled by the light component are routed through this EBus interface.

### SetLightState

Drives the state of the light.

**Syntax**

```
void SetLightState(State state)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| state | State | Pass On to switch the light on; pass Off to switch it off. |

### TurnOnLight

Switches the light on.

**Syntax**

```
void TurnOnLight()
```

### TurnOffLight

Switches the light off.

**Syntax**

```
void TurnOffLight()
```

### ToggleLight

Flips the light between on and off.

**Syntax**

```
void ToggleLight()
```
