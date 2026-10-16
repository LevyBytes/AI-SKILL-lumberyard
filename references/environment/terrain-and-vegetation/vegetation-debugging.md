# Vegetation Debugging: Vegetation Debugging

<a id="source-vegetation-debugging"></a> <a id="source-vegetation-debugging-1"></a>

A collision can snap branches and tree trunks.

**e_vegetation 1 | 0**
Turns vegetation rendering on or off. 1 = on, 0 = off.

**e_MergedMeshesDebug 1**
Shows statistics covering the total memory that vegetation objects in the level consume.

**e_MergedMeshesDebug 2**
Renders the vegetation inside the cells that make up the merged meshes, color-coded by distance. Only the cells around the player should appear red—the cell the player occupies plus its eight neighbors—while every cell past that should be green.
Each cell is labeled above with its current LOD step and the cell's memory consumption, which refreshes as you move nearer or farther.
