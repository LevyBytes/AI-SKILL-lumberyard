# Water Volume

<a id="source-setwaveforce"></a> <a id="source-getwaveforce"></a> <a id="source-setwavesimulationareagrowth"></a> <a id="source-getwavesimulationareagrowth"></a> <a id="source-example-water-volume-component-request-bus"></a> <a id="source-setting-up-volume-to-spill"></a> <a id="source-setting-up-wave-simulation"></a>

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
function example:OnActivate()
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

Prerequisites: [owning Water Volume context](overview.md).
