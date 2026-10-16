# Advanced Water Volume Parameters: Advanced Water Volume Parameters

<a id="source-advanced-water-volume-parameters"></a> <a id="source-advanced-water-volume-parameters-1"></a>

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Water volumes carry the advanced parameters listed below.

**To set advanced Water Volume parameters**

1. On the **Objects** tab of the Rollup Bar, choose **Area**.

1. Beneath **Object Type**, choose **WaterVolume**.

1. Beneath **WaterVolume Params\Advanced**, adjust these parameter values as needed:
**FixedVolume**
Sends a ray straight down to find a 'vessel' entity, then 'spills' however much water you asked for into that vessel. With static entities, it tries to boolean-merge any nearby static that overlaps the first vessel (flag brushes that don't need this with **No Dynamic Water**).
**VolumeAccuracy**
The water level keeps solving until the resulting volume falls within this (relative) difference of the target volume (a value of 0 lets it run to a hardcoded iteration cap).
**ExtrudeBorder**
Pushes the border out by this distance. It helps especially when wave simulation is on, since waves can lift the surface and expose open edges that sit right on the vessel geometry.
**ConvexBorder**
Takes the convex hull of the border. Useful when the border would otherwise form multiple contours, which areas can't handle.
**ObjectSizeLimit**
Only objects whose volume tops this number join in water displacement (given as fractions of FixedVolume).
**WaveSimCell**
The cell size for wave simulation (0 means no waves). It can be switched on whether or not FixedVolume is in use.
**WaveSpeed**
Controls how "fast" the water looks.
**WaveDamping**
The standard damping.
**WaveTimestep**
You may have to lower this to keep things stable when you push speed to more aggressive values.
**MinWaveVel**
The sleep threshold for the simulation.
**DepthCells**
Sets how deep the moving water layer is (in WaveSimCell units). Bigger values make the waves more dramatic.
**HeightLimit**
Puts a hard ceiling on wave height (in WaveSimCell units).
**Resistance**
Controls how forcefully moving objects pass their velocity into the water.
**SimAreaGrowth**
When a shifting water level is likely to expand the area, the wave simulation grid should account for that from the start. This sets the expected growth as a fraction of the original size. With wave simulation off, the setting does nothing.
