# Water Volume

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

### Water Volume

| --- |
| This feature is in [preview] release and is subject to change.  |

The **Water Volume** component lets you place small and medium bodies of water into your level. The properties below let you tune the water volume's physical behavior, look, and intricate interactions.

Before the **Water Volume** component will work, enable the Water gem for your game project and rebuild it. See [Enabling Gems](gems-system-using-project-configurator.md) for more.

**Topics**
+ [Water Volume Component Properties](#component-water-volume-properties)
+ [EBus Request Bus Interface](#component-water-volume-request-bus-interface)
+ [Setting up Volume to Spill](#water-volume-setup-spill)
+ [Setting up Wave Simulation](#water-volume-setup-wave-simulation)

### Water Volume Component Properties

Below are the properties on the **Water Volume** component:

**Material**
Names the water material to apply. That material needs the **Water** shader attached.

**Minimum Spec**
Sets the lowest engine specification at which the volume will render.
Default: Low

**Surface U Scale**
Controls how much the water surface texture tiles along the u-axis.
Default: `1.0`
Range: `0.0` to `∞` (infinity)

**Surface V Scale**
Controls how much the water surface texture tiles along the v-axis.
Default: `1.0`
Range: `0.0` to `∞`

**View Distance Multiplier**
Tunes the maximum view distance. Its default is 1.0. For a maximum view distance 10% beyond the default, use 1.1.
Default: `1.0`
Range: `0.0` to `∞`Fog

**Density**
Controls how dense the water fog is.
Default: `0.5`
Range: `0.0` to `∞`

**Color**
Controls the water fog's color.
Default: Deep blue (RGB 0.005, 0.01, 0.02)

**Color Multiplier**
Scales the **Color** parameter by this value to yield the final fog color.
Default: `1.0`
Range: `0.0` to `∞`

**Color Affected by Sun**
Sets whether the sky's color influences the water fog color. Handy for outdoor water volumes.
Default: True

**Shadowing**
Controls how strongly shadows influence the water fog color.
Default: `0.5`
Range: `0.0` to `1`

**Cap at Volume Depth**
Sets whether fog renders while the player is beneath the volume.
Default: FalseCaustics

**Enabled**
Switches on water caustics.
Default: True

**Intensity**
Drives how bright and visible the caustics are.
Default: `1.0`
Range: `0.0` to `∞`

**Tiling**
Drives how many caustics get rendered.
Default: `1.0`
Range: `0.0` to `∞`

**Height**
Sets how high above the surface caustics are drawn.
Default: `0.5`
Range: `0.0` to `∞`Advanced

**Spillable Volume**
Sets how much volume is allowed to spill into a container underneath.
Default: `0.0`
Range: `0.0` to `∞`

**Volume Accuracy**
Sets how precise the surface level of the spilled volume is.
Default: `0.001`
Range: `0.0` to `∞`

**Extrude Border**
Sets the amount of border to add onto the spilled volume.
Default: `0.0`
Range: `0.0` to `∞`

**Convex Border**
Sets whether the container's convex hull is taken into account.
Default: false

**Object Size Limit**
Sets the smallest volume an object needs to affect the water surface.
Default: `0.001`
Range: `0.0` to `∞`Wave Simulation

**Surface Cell Size**
Sets the dimensions of the wave simulation cells.
Default: `0.0`
Range: `0.0` to `∞`

**Speed**
Sets how quickly each wave travels.
Default: `100.0`
Range: `0.0` to `∞`

**Dampening**
Sets how much dampening force the simulation applies.
Default: `0.2`
Range: `0.0` to `∞`

**Timestep**
Sets how often wave simulation ticks occur.
Default: `0.02`
Range: `0.0` to `∞`

**Sleep Threshold**
Sets the slowest velocity at which a cell comes to rest.
Default: `0.01`
Range: `0.0` to `∞`

**Depth Cell Size**
Sets the dimensions of the depth cell.
Default: `8.0`
Range: `0.0` to `∞`

**Height Limit**
Sets the maximum and minimum heights the surface may be deformed to.
Default: `7.0`
Range: `0.0` to `∞`

**Force**
Sets how strong the wave force is.
Default: `10.0`
Range: `0.0` to `∞`

**Simulation Area Growth**
Adds extra space when the water simulation grows beyond its bounds.
Default: `0.0f`
Range: `0.0` to `∞`

### EBus Request Bus Interface

The request functions below, used through the EBus interface, let you communicate with other components in your game. This EBus talks to an entity that has a **Water Volume** component attached. It's reachable both at game time and while editing, from C++, Lua, and the **Script Canvas** editor.

For more on using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### SetSurfaceUScale

Sets how much the surface texture tiles horizontally (along the UV map's u-axis). That surface texture is commonly a bump or normal map.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetSurfaceUScale

Returns how much the surface texture tiles horizontally (along the UV map's u-axis).

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetSurfaceVScale

Sets how much the surface texture tiles vertically (along the UV map's v-axis). That surface texture is commonly a bump or normal map.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetSurfaceVScale

Returns how much the surface texture tiles vertically.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetFogDensity

Sets how dense the underwater fog inside the volume is. Lower values give clearer water; higher values give murkier water.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetFogDensity

Returns the fog density within the water volume.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetFogColor

Sets the color of the underwater fog inside the volume. The **FogColorMultiplier** parameter adjusts that color before it renders.

**Parameters**
`AZ::Color`

**Return**
None

**Scriptable**
Yes

### GetFogColor

Returns the color of the underwater fog inside the volume. The **FogColorMultiplier** parameter has no bearing on the returned value.

**Parameters**
None

**Return**
`AZ::Color`

**Scriptable**
Yes

### SetFogColorMultiplier

Sets the value multiplied with the **FogColor** parameter before rendering. Higher values yield brighter underwater fog.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetFogColorMultiplier

Returns the value multiplied with the **FogColor** parameter before rendering.

**Parameters**
None

**Return**
Type: float

**Scriptable**
Yes

### SetFogColorAffectedBySun

Sets whether the sun influences the underwater fog inside the volume. When true, the **SunColor** value influences the fog color. You can configure **SunColor** in the **Time of Day Editor**. Use true for outdoor water volumes and false for indoor ones.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### GetFogColorAffectedBySun

Returns whether the sun influences the underwater fog inside the volume.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### SetFogShadowing

Sets how strong the shadows cast onto the water volume are. At 0.0, shadows leave the water volume untouched. At 1.0, a dark shadow lands on the water volume. The parameter only takes effect once you set `r_FogShadowsWater` to 1.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

**Valid values**
`0.0` to `1.0`

### GetFogShadowing

Returns how strong the shadows cast onto the water volume are. Valid values run from 0.0 to 1.0. This property, though, returns whatever the **FogShadowing** parameter holds, even outside that valid range.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetCapFogAtVolumeDepth

Sets whether the underwater fog effect is capped at the volume's depth. When false, underwater fog keeps rendering no matter how far below the water volume the camera goes.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### GetCapFogAtVolumeDepth

Returns whether the underwater fog effect is capped at the volume's depth.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### SetCausticsEnabled

Sets whether the water volume generates caustics. The water caustic settings only take effect once `r_WaterVolumeCaustics` is set to 1. For caustics to show, give the water volume a world height of 1 or more.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### GetCausticsEnabled

Returns whether the water volume generates caustics.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### SetCausticIntensity

Sets the caustic intensity for the water volume. This property scales the normal map as it renders into the caustic map, yielding a stronger caustic effect.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetCausticIntensity

Returns the caustic intensity for the water volume.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetCausticTiling

Sets a multiplier for tiling the water volume's caustics. It multiplies against the tiling applied to the surface normals, letting you scale caustic tiling apart from the material.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetCausticTiling

Returns the value multiplied against the surface's normal tiling while caustics are generated.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetCausticHeight

Sets how high above the water's surface caustics may be cast. At 0.0, caustics render only below the surface. With a value above 0, caustics can land on nearby surfaces that lie outside the water volume.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetCausticHeight

Returns how high above the water's surface caustics may be cast.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetSpillableVolume

Sets how much volume is allowed to spill. Volumes can spill into a container but never onto terrain. Higher values let more of the container volume fill with water. Above 0, the water volume raycasts onto nearby geometry and tries to spill into it. That geometry needs a concave mesh on a mesh component.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetSpillableVolume

Returns how much volume is allowed to spill.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetVolumeAccuracy

Sets how accurate the water level is for the spilled water volume. The spilled volume's water level is computed iteratively until it falls within the expected distance to the water volume's water level. Higher values take more iterations to compute the level. At 0.0, the iterations hit a hard-coded ceiling of 100.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetVolumeAccuracy

Returns how accurate the water level is for the spilled water volume.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetExtrudeBorder

Sets how far to extend the water volume's border when it spills. At 0, wave simulation can leave the open edges of the water volume's surface exposed. This helps with wave simulation.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetExtrudeBorder

Returns how far the water volume's border is extended when it spills.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetConvexBorder

Sets whether the water volume hunts for a convex border while spilling. Useful when the volume spills into a container with several contours. Since water volumes don't support multiple contours, this property applies logic that splits the volume into several volumes able to match the contoured container.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### GetConvexBorder

Sets whether the water volume hunts for a convex border while spilling.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### SetObjectSizeLimit

Sets the smallest volume an object must have before it can displace the surface. Objects whose volume is below this value won't deform it.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetObjectSizeLimit

Returns the smallest volume an object must have before it can experience volume displacement.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetWaveSurfaceCellSize

Sets the dimensions of each wave simulation cell. The count of wave simulation cells follows from the volume's size and the size of the individual cells. This shapes the water surface mesh.
+ A large water volume paired with a small cell size yields many cells and a big, complex surface mesh. A mesh like that can make wave simulation hard to assess unless you adjust other parameters.
+ A small water volume paired with a large cell size yields few cells and a small, simple surface mesh.

Use the `p_draw_helpers a_g` console variable to view the tessellated surface mesh. You may have to bring the editor's viewport camera nearer the volume before the mesh renders.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetWaveSurfaceCellSize

Returns the dimensions of each wave simulation cell.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetWaveSpeed

Sets how quickly the waves travel.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetWaveSpeed

Returns how quickly the waves travel.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetWaveDampening

Sets how heavily the wave simulation is dampened. Higher values make waves shed velocity faster.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetWaveDampening

Returns how heavily the wave simulation is dampened.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetWaveTimestep

Sets how frequently the wave simulation ticks. Lower values produce more frequent ticks, which settle a simulation quickly.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetWaveTimestep

Returns how frequently the wave simulation ticks.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetWaveSleepThreshold

Sets the lowest velocity a cell needs before it sleeps. A cell rests and stops exerting force on its neighbors once its velocity drops to this threshold.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetWaveSleepThreshold

Returns the lowest velocity a cell needs before it sleeps.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetWaveDepthCellSize

Sets the dimensions of each depth cell in a wave simulation. The count of wave simulation cells follows from the volume's size and the size of the individual cells. A smaller cell size yields more depth cells and a heavier wave simulation.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetWaveDepthCellSize

Returns the dimensions of each depth cell in a wave simulation.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetWaveHeightLimit

Sets the height and depth ceiling for generated waves. A height limit of 3 lets the cell deform three units up and three units down.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetWaveHeightLimit

Returns the height and depth ceiling for generated waves.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetWaveForce

Sets how much force wave simulation cells exert on one another. A low wave force makes cells resist each other strongly. A high wave force lowers resistance and passes more energy between cells. More transmitted energy gives larger, more pronounced waves.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetWaveForce

Returns how much force wave simulation cells exert on one another.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetWaveSimulationAreaGrowth

Sets the size margin added to a simulation area. This governs where the water volume simulation may move and expand outside its initially defined area. Raise the variable to add the margin onto the simulation area. The `p_draw_helpers a_gj` console variable renders the wave simulation area as a checkerboard height field.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### GetWaveSimulationAreaGrowth

Returns the size margin added to a simulation area.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Example Water Volume Component Request Bus

```
function example:OnActivate
    local waveForce = WaterVolumeComponentRequestBus.Event.GetWaveForce(self.entityId)
    WaterVolumeComponentRequestBus.Event.SetWaveForce(self.entityId, waveForce * 10)
end
```

### Setting up Volume to Spill

Water volumes can be configured to spill into container volumes. When the **Spillable Volume** parameter holds a value over 0, the volume raycasts downward looking for a fitting container to spill into. Any mesh component with a concavity qualifies. A larger **Spillable Volume** value drives the water level in the receiving container higher.

The spilled water volume acts much like its source and can simulate waves too. That spilled volume is worked out iteratively, with the **Volume Accuracy** parameter governing how precise the water level is. Spilled water volumes are computed a single time, so they shouldn't add a per-frame performance cost from volume calculation.

The image below shows a water volume above a pool with spilling turned off.

The next image shows the water volume spilling 100 units into the pool.

The following image shows the water volume spilling 1000 units into the pool.

### Setting up Wave Simulation

Wave simulation makes the water surface look like it's responding to physical forces. It does not model ocean waves. Since wave simulation is a costly operation, weigh its performance impact before turning it on.

Turn on wave simulation for a water volume by giving the **Surface Cell Size** parameter a value over 0. For smaller water volumes, 2 or 3 is a workable value. The smaller the cell size, the more cells you get and the longer each simulation pass takes to evaluate.

Even with wave simulation off, the **Water** shader still deforms the surface mesh so the water appears to move.
