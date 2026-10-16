# FBX Settings Meshes tab: Cloth modifier, Comment modifier, Level of Detail modifier, Material modifier

<a id="source-cloth-modifier"></a> <a id="source-comment-modifier"></a> <a id="source-level-of-detail-modifier"></a> <a id="source-material-modifier"></a>

![The FBX Settings Meshes tab Cloth modifier.]

Attach NVIDIA Cloth data to a chosen mesh so it behaves under cloth physics.

**Note**
Every mesh in the **Mesh group** that you want simulated as cloth must carry its own **Cloth** modifier.
Adding a **Cloth** modifier to a mesh group forces the **Merge Meshes** property of the **Mesh (Advanced)** modifier to be disregarded and treated as off. Because a cloth mesh has to be handled on its own, it can't be combined with other meshes.

To learn more, refer to [Simulate cloth with NVIDIA Cloth](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-intro.md).

****Select Cloth Mesh****
Choose which mesh gets cloth data and is simulated as a cloth object.

**Note**
Details on the **Inverse Masses**, **Motion Conrstraints**, and **Backstop** properties that follow are covered in [Per vertex properties for cloth](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-vertex-data.md).

****Inverse Masses****
Pick a vertex color stream that supplies per-vertex inverse mass values for the cloth solve. When no stream is chosen, every vertex of the cloth mesh receives an inverse mass of **1.0**.

****Inverse Masses Channel****
Choose which channel within the vertex color stream holds the inverse mass values.

****Motion Constraints****
Pick a vertex color stream that supplies per-vertex motion constraint values for the cloth solve. When no stream is chosen, each vertex of the cloth mesh receives a motion constraint of **1.0**.

****Motion Constraints Channel****
Choose which channel within the vertex color stream holds the motion constraint values.

****Backstop****
Pick a vertex color stream that supplies per-vertex backstop values for the cloth solve. When no stream is chosen, backstop is turned off for the cloth mesh.

****Backstop Offset Channel****
Choose which channel within the vertex color stream holds the backstop offset values.

****Backstop Radius Channel****
Choose which channel within the vertex color stream holds the backstop radius values.

### Comment modifier

![The FBX Settings Meshes tab Comment modifier.]

Attach a note to the file. For instance, you might record what changed in the `.fbx` for tracking, or jot down export-option reminders. Notes have no bearing on how the file gets processed, and a mesh group can carry several comment modifiers.

### Level of Detail modifier

![The FBX Settings Meshes tab Level of Detail modifier.]

Attach level of detail (LoD) meshes to the **Mesh group**.

1. Click the **+** button to add an LoD.

1. Click the **Trash Can** button to delete an LoD.

1. Click the **Hierarchy** button to choose which meshes go into the LoD.

An LoD is a streamlined mesh carrying fewer polygons, smaller and fewer textures, and pared-down materials. Less geometric detail is needed the farther an entity sits from the camera, so as that distance grows the entity drops to a lower LoD.

Beyond the base static mesh, as many as five LoDs can be defined, labeled [`1`] through [`5`], where [`1`] holds the *highest* detail. Moving away from the camera, the entity first steps from the base mesh to LoD 1 and keeps stepping down through the LoDs as distance increases. Although LoDs are optional, building them is encouraged, since they help maintain strong performance and visuals across hardware of differing capability.

**Note**
While authoring the mesh in your 3D package, appending `_lod1`, `_lod2`, `_lod3`, `_lod4`, `_lod5` to mesh names automatically attaches a **Level of Detail** modifier and slots the meshes into the matching LoDs. The mapping runs `_lod1` to [`0`], `_lod2` to [`1`], and onward.

### Material modifier

![The FBX Settings Meshes tab Material modifier.]

The **Material** modifier keeps the `.mtl` file tied to a mesh group in sync automatically whenever the mesh assets change.

Think of a material as shaders plus properties that describe a mesh's surface. It bundles shader and texture assignments, shader-property settings (smoothness, opacity, emissive color, and so on), and, where needed, a physics-material assignment specifying physical traits like friction. A mesh group output as `myfile.cgf` carries a matching material file called `myfile.mtl`.

After a mesh group runs through processing, **Asset Processor** produces a material file (`.mtl`) that enumerates the group's materials along with their properties. Since one mesh may carry several materials and a group may hold several meshes, the `.mtl` can list quite a few materials even when the asset looks plain.

****Update materials****
With this on, the texture map file names in the `.mtl` are rewritten to match the texture map names declared inside the `.fbx` file.

****Remove unused materials****
With this on, any material found in the `.mtl` that isn't declared in the `.fbx` file is stripped out.


Prerequisites: [owning FBX Settings Meshes tab context](meshes-tab-properties.md).
