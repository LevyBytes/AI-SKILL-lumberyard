# Creating Rivers: Creating Rivers

<a id="source-creating-rivers"></a> <a id="source-creating-rivers-1"></a>

For your environment level, you can give the terrain believable rivers, waterfalls included.

Keep the following best practices and guidelines in mind as you build rivers.
+ Because rivers are 2D objects, they can't be made to run down steep slopes. To get a river flowing down a gentle slope, though, you can tilt it slightly along the z-axis (Z=0.5 to 1.0).
+ For rivers that look like they tumble down steep slopes, build several rivers and join them with waterfalls.
+ Placing more points along the river geometry gives you finer control over its direction and curvature.
+ The wider a river is, the further apart its points should sit to keep sharp corners from clipping.
+ For extra realism, paint a different texture along the river bottom and add vegetation.
+ For extra realism, layer in particle effects.

For details on the river entity, see [River Entity].

**Topics**
+ [Preparing the River Terrain](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-rivers-prep-terrain.md)
+ [Creating the River Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-rivers-entity.md)
+ [Applying a River Material](../../rendering/materials-and-textures/applying-a-river-material.md)
+ [Adjusting River Spline Geometry](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-rivers-spline-geometry.md)
+ [Splitting and Merging Rivers](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-rivers-split-merge.md)
