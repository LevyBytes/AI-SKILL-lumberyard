# FBX Settings PhysX tab: Decomposition properties, PhysX modifiers, Comment modifier, Origin modifier

<a id="source-decomposition-properties"></a> <a id="source-physx-modifiers"></a> <a id="source-comment-modifier-1"></a> <a id="source-origin-modifier"></a>

Exporting a PhysX mesh as a convex or primitive collider may fall short when the mesh is concave or doesn't sit neatly inside one of the primitive shapes. Exporting it as a triangle mesh collider gives an accurate match to the original but won't run on a dynamic entity. Lumberyard handles these cases with approximate convex decomposition: arbitrary meshes get split into roughly convex pieces, and each piece is run through the asset pipeline on its own.

The payoff of decomposing is that each nearly convex piece exports more faithfully as a convex or primitive. And because the finished asset holds no triangle meshes, it can live on dynamic entities.

For more information and worked-out result examples, see the [V-HACD library on GitHub].

![The FBX Settings PhysX tab Decomposition properties.]

**Maximum Hulls**
Set the ceiling on how many hulls to produce. Permitted values run from **1** up to **1024**.

**Maximum Vertices Per Hull**
Sets the cap on triangles per convex hull. Permitted values run from **4** up to **1024**.

**Concavity**
Set the ceiling on each approximate convex hull's concavity. Permitted values run from **0** up to **1**.

**Resolution**
The largest voxel count produced during the voxelization stage. Permitted values run from **10000** up to **64000000**.

**Mode**
Pick either voxel-based or tetrahedron-based approximate convex decomposition.

**Alpha**
Set the bias toward clipping along symmetry planes. Permitted values run from **0** up to **1**.

**Beta**
Set the bias toward clipping along revolution axes. Permitted values run from **0** up to **1**.

**Minimum Volume Per Hull**
Set the adaptive sampling of the generated convex hulls. Permitted values run from **0** up to **0.01**.

**Plane Downsampling**
Set how finely the search for the *best* clipping plane proceeds. Permitted values run from **1** up to **16**.

**Hull Downsampling**
Set the precision of convex hull generation during the clipping-plane selection stage. Permitted values run from **1** up to **16**.

**Enable PCA**
With this on, the mesh is normalized before convex decomposition runs.

**Project Hull Vertices**
With this on, the resulting convex hull vertices are projected back onto the original source mesh to raise the floating-point accuracy of the output.

### PhysX modifiers

To add a modifier to a **PhysX mesh group**, click the **Add Modifier** button and pick a modifier from the list.

### Comment modifier

![The FBX Settings PhysX tab Comment modifier.]

Attach a note to the file. For instance, you might record what changed in the `.fbx` for tracking, or jot down export-option reminders. Notes have no bearing on how the file gets processed, and a mesh group can carry several comment modifiers.

### Origin modifier

![The FBX Settings Meshes tab Origin modifier.]

Adjust a mesh's position (translation), orientation (rotation), and scale away from how it was originally authored.

****Relative Origin Node****
Choose the transform the mesh is processed against. Out of the box, the mesh origin lands at scene position `0`, `0`, `0` from the `.fbx` file.

****Translation****
Applies a position offset to the processed mesh.

****Rotation****
Applies an orientation offset, in degrees, to the processed mesh.

****Scale****
Applies a scale offset to the processed mesh.

Prerequisites: [owning FBX Settings PhysX tab context](phys-x-tab-properties.md).
