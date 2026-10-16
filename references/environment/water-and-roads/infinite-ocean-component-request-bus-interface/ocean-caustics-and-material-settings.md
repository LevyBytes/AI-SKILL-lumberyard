# Infinite Ocean Component Request Bus Interface: CausticsDepth, CausticsIntensity, CausticsTiling, CausticsDistanceAttenuation, OceanMaterialName

<a id="source-causticsdepth-causticsintensity-causticstiling-causticsdistanceattenuation"></a> <a id="source-oceanmaterialname"></a>

Sets the caustics parameters belonging to the **Infinite Ocean** component.

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetCausticsDepth(float)
OceanEnvironmentRequestBus.Broadcast.GetCausticsDepth()
OceanEnvironmentRequestBus.Broadcast.SetCausticsIntensity(float)
OceanEnvironmentRequestBus.Broadcast.GetCausticsIntensity()
OceanEnvironmentRequestBus.Broadcast.SetCausticsTiling(float)
OceanEnvironmentRequestBus.Broadcast.GetCausticsTiling()
OceanEnvironmentRequestBus.Broadcast.SetCausticsDistanceAttenuation(float)
OceanEnvironmentRequestBus.Broadcast.GetCausticsDistanceAttenuation()
```

### OceanMaterialName

Draws the ocean using the material you assign.

The stock material sits in the `lumberyard_version/dev/Engine/EngineAssets/Materials/Water/ocean_default.mtl` directory.

**Parameters**
The path pointing to the ocean material file.
Type: String

**Return**
Type: String

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetOceanMaterialName(string)
OceanEnvironmentRequestBus.Broadcast.GetOceanMaterialName()
```


Prerequisites: [owning Infinite Ocean Component Request Bus Interface context](lua-scripting.md).
