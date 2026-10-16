# Infinite Ocean Component Request Bus Interface: Infinite Ocean Component Request Bus Interface, Lua Scripting, OceanLevel, WaterTessellationAmount

<a id="source-infinite-ocean-component-request-bus-interface"></a> <a id="source-infinite-ocean-component-request-bus-interface-1"></a> <a id="source-lua-scripting"></a> <a id="source-oceanlevel"></a> <a id="source-watertessellationamount"></a>

The request functions below ride the EBus interface to talk with the other components in your game.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### Lua Scripting

For the most part, the **Infinite Ocean** component's Lua scripting API lines up one-to-one with the component properties through the **Get*** and **Set*** functions. A few cases break that pattern, offering only a **Get** function where you can't write a value directly, the ocean height being one.

**Note**
Most functions accept float numbers, though a handful expect an enumeration and/or a boolean value.

**Example**

```
function example:OnActivate()
    OceanEnvironmentRequestBus.Broadcast.SetFogDensity(2)
    OceanEnvironmentRequestBus.Broadcast.GetFogDensity()
end
```

### OceanLevel

Hands back the ocean's height along the world z-axis.

**Note**
No function exists to set the ocean level, because the **Transform** component owns that parameter.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.GetOceanLevel()
```

### WaterTessellationAmount

Dials in how much geometry tessellation goes into rendering the ocean surface.

**Parameters**
Type: Int

**Return**
Type: Int

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetWaterTessellationAmount(int)
OceanEnvironmentRequestBus.Broadcast.GetWaterTessellationAmount()
```
