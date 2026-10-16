# Infinite Ocean Component Request Bus Interface: ReflectionAnisotropic, ReflectRenderFlag, UseOceanBottom

<a id="source-reflectionanisotropic"></a> <a id="source-reflectrenderflag"></a> <a id="source-useoceanbottom"></a>

Switches on the anisotropic filter for the ocean reflections that get rendered.

**Parameters**
Type: Boolean

**Return**
Type: Boolean

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetReflectionAnisotropic(boolean)
OceanEnvironmentRequestBus.Broadcast.GetReflectionAnisotropic()
```

### ReflectRenderFlag

You can dictate, per reflection flag, the way the ocean draws reflections.

The flags available to you are:
+ `ReflectionFlags.TerrainDetailMaterials`
+ `ReflectionFlags.StaticObjects`
+ `ReflectionFlags.Particles`
+ `ReflectionFlags.Entities`

**Parameters**
Type: Enum flag and boolean

**Return**
Type: Boolean

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetReflectRenderFlag(ReflectionFlags.TerrainDetailMaterials, boolean)
OceanEnvironmentRequestBus.Broadcast.GetReflectRenderFlag(ReflectionFlags.TerrainDetailMaterials))
```

### UseOceanBottom

Switches the endless plane beneath the ocean on or off.

**Parameters**
Type: Boolean

**Return**
Type: Boolean

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetUseOceanBottom(boolean)
OceanEnvironmentRequestBus.Broadcast.GetUseOceanBottom()
```


Prerequisites: [owning Infinite Ocean Component Request Bus Interface context](lua-scripting.md).
