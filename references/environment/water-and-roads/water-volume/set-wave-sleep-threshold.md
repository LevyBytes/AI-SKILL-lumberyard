# Water Volume: SetWaveSleepThreshold, GetWaveSleepThreshold, SetWaveDepthCellSize, GetWaveDepthCellSize, SetWaveHeightLimit, GetWaveHeightLimit

<a id="source-setwavesleepthreshold"></a> <a id="source-getwavesleepthreshold"></a> <a id="source-setwavedepthcellsize"></a> <a id="source-getwavedepthcellsize"></a> <a id="source-setwaveheightlimit"></a> <a id="source-getwaveheightlimit"></a>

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


Prerequisites: [owning Water Volume context](overview.md).
