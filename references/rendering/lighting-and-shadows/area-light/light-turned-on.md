# Area Light: LightTurnedOn, LightTurnedOff

<a id="source-lightturnedon"></a> <a id="source-lightturnedoff"></a>

Sends a signal when the light is turned on.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### LightTurnedOff

Sends a signal when the light is turned off.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

The following is an example of script using the **Request Bus Interface**.

```
function example:OnActivate()
    LightComponentRequestBus.Event.TurnOnLight(self.entityId)
    LightComponentRequestBus.Event.TurnOffLight(self.entityId)
    LightComponentRequestBus.Event.ToggleLight(self.entityId)
end
```


Prerequisites: [owning Area Light context](general-settings.md).
