# Infinite Ocean Component Request Bus Interface: GodRaysEnabled, UnderwaterDistortion

<a id="source-godraysenabled"></a> <a id="source-underwaterdistortion"></a>

Switches on god rays (sun beams) beneath the ocean.

**Parameters**
Type: Boolean

**Return**
Type: Boolean

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetGodRaysEnabled(boolean)
OceanEnvironmentRequestBus.Broadcast.GetGodRaysEnabled()
```

### UnderwaterDistortion

Sets how much of the scene gets distorted as it renders while the camera sits underwater.

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetUnderwaterDistortion(float)
OceanEnvironmentRequestBus.Broadcast.GetUnderwaterDistortion()
```


Prerequisites: [owning Infinite Ocean Component Request Bus Interface context](lua-scripting.md).
