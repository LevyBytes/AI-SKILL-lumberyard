# Water Volume: SetSpillableVolume, GetSpillableVolume, SetVolumeAccuracy, GetVolumeAccuracy, SetExtrudeBorder, GetExtrudeBorder

<a id="source-setspillablevolume"></a> <a id="source-getspillablevolume"></a> <a id="source-setvolumeaccuracy"></a> <a id="source-getvolumeaccuracy"></a> <a id="source-setextrudeborder"></a> <a id="source-getextrudeborder"></a>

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


Prerequisites: [owning Water Volume context](overview.md).
