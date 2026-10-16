# Water Volume: SetConvexBorder, GetConvexBorder, SetObjectSizeLimit, GetObjectSizeLimit, SetWaveSurfaceCellSize, GetWaveSurfaceCellSize

<a id="source-setconvexborder"></a> <a id="source-getconvexborder"></a> <a id="source-setobjectsizelimit"></a> <a id="source-getobjectsizelimit"></a> <a id="source-setwavesurfacecellsize"></a> <a id="source-getwavesurfacecellsize"></a>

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


Prerequisites: [owning Water Volume context](overview.md).
