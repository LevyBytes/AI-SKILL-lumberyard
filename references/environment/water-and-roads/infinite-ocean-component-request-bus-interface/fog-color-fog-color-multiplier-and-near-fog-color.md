# Infinite Ocean Component Request Bus Interface: FogColor, FogColorMultiplier, and NearFogColor, CausticsEnabled

<a id="source-fogcolor-fogcolormultiplier-and-nearfogcolor"></a> <a id="source-causticsenabled"></a>

Sets the tint for the ocean's underwater fog.

Build a color value such as `Color(1.0,2.0,3.0,1.0)` and hand it in as an argument, like so: `SetFogColor(Color(1.0,2.0,3.0,1.0))`

The ocean's fog color runs through the `FogColorPremultiplied` function. Calling `GetFogColorPremultiplied` returns the product of **Fog Color** * **Fog Color Multiplier**.

**Note**
For now, you can't assign values to the `FogColorPremultiplied` function directly.

For `SetFogColorMultiplier` and `GetFogColorMultiplier` functions:

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

For `SetFogColor`, `GetFogColor`, `SetNearFogColor`, and `GetNearFogColor` functions:

**Parameters**
Type: Color

**Return**
Type: Color

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetFogColor(Color)
OceanEnvironmentRequestBus.Broadcast.GetFogColor()
OceanEnvironmentRequestBus.Broadcast.SetFogColorMultiplier(float)
OceanEnvironmentRequestBus.Broadcast.GetFogColorMultiplier()
OceanEnvironmentRequestBus.Broadcast.SetNearFogColor(Color)
OceanEnvironmentRequestBus.Broadcast.GetNearFogColor()
OceanEnvironmentRequestBus.Broadcast.GetFogColorPremultiplied()
```

### CausticsEnabled

Casts the ocean's caustics effect onto geometry under the ocean surface.

**Parameters**
Type: Boolean

**Return**
Type: Boolean

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetCausticsEnabled(boolean)
OceanEnvironmentRequestBus.Broadcast.GetCausticsEnabled()
```


Prerequisites: [owning Infinite Ocean Component Request Bus Interface context](lua-scripting.md).
