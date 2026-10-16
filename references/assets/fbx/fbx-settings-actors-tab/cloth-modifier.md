# Fbx Settings Actors Tab: Cloth modifier, Comment modifier, Coordinate system change modifier, Level of Detail modifier

<a id="source-cloth-modifier"></a> <a id="source-comment-modifier"></a> <a id="source-coordinate-system-change-modifier"></a> <a id="source-level-of-detail-modifier"></a>

(Figure: The FBX Settings Actors tab Cloth modifier.)

Attach NVIDIA Cloth data to a chosen mesh so it simulates cloth physics.

**Note**
Every mesh in the **Actor group** that should behave as cloth needs its own **Cloth** modifier.

For more information, see [Simulate cloth with NVIDIA Cloth](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-intro.md).

****Select Cloth Mesh****
Pick the mesh that should receive cloth data and simulate as a cloth object.

**Note**
For details on the **Inverse Masses**, **Motion Constraints**, and **Backstop** properties below, see [Per vertex properties for cloth](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-vertex-data.md).

****Inverse Masses****
Pick a vertex color stream to supply per-vertex inverse mass data for the cloth simulation. With no vertex color stream chosen, every vertex in the cloth mesh is given an inverse mass of **1.0**.

****Inverse Masses Channel****
Pick which channel of the vertex color stream holds the inverse mass data.

****Motion Constraints****
Pick a vertex color stream to supply per-vertex motion constraints data for the cloth simulation. With no vertex color stream chosen, every vertex in the cloth mesh is given a motion constraint of **1.0**.

****Motion Constraints Channel****
Pick which channel of the vertex color stream holds the motion constraints data.

****Backstop****
Pick a vertex color stream to supply per-vertex backstop data for the cloth simulation. With no vertex color stream chosen, backstop is turned off for the cloth mesh.

****Backstop Offset Channel****
Pick which channel of the vertex color stream holds the backstop offset data.

****Backstop Radius Channel****
Pick which channel of the vertex color stream holds the backstop radius data.

### Comment modifier

(Figure: The FBX Settings Actors tab Comment modifier.)

Attach a comment to the file. You might jot down what changed in the `.fbx` file for tracking, or notes about export options, for instance. Comments have no bearing on how files process, and a mesh group can carry several comment modifiers.

### Coordinate system change modifier

(Figure: The FBX Settings Actors tab Coordinate system change modifier.)

Change the actor's coordinate system. Third-party content creation applications run on differing coordinate systems, frequently flipping which way the forward axis points. Setting the **Facing direction** property spins the actor 180 degrees about its up axis to make up for the difference. That rotation happens at processing time, leaving the `.fbx` file unchanged.

### Level of Detail modifier

(Figure: The FBX Settings Actor tab Level of Detail modifier.)

The **Level of detail** (LoD) modifier gets added to the **Actor group** automatically whenever LoDs turn up in the `.fbx` file. Click the **Hierarchy** button to confirm or change which meshes and bones go with each LoD. On top of the base mesh(es), actors handle as many as 5 levels of detail.

**Note**
The **Level of detail** modifier for **Actor groups** can't be added or removed by hand and won't appear in the modifier list. It is added and set up automatically once actor LoDs are detected in an `.fbx` file.

A LoD is an optimized asset with steadily fewer polygons, fewer and smaller textures, and simplified materials. An Actor LoD may also use a trimmed skeleton with some leaf bones stripped out. The farther an entity sits from the camera, the less detail its actor needs, so as the entity recedes it swaps down to a lower actor LoD.

Beyond the base actor mesh, you can build as many as five actor LoDs, numbered [`1`] through [`5`], where [`1`] is the *highest* detail. As the actor pulls away from the camera, it shifts from the base mesh to LoD 1 and then steps down through the LoDs the farther it goes. LoDs aren't mandatory, but making them is encouraged since they help you get the best performance and visual fidelity across hardware of varying capability.

**Note**
When authoring the actor in your 3D application, append `_lod1`, `_lod2`, `_lod3`, `_lod4`, `_lod5` to your mesh names so a **Level of Detail** modifier is added automatically and the meshes land in the right LoDs. `_lod1` maps to **LOD 1**, `_lod2` maps to **LOD 2**, and onward.

**Important**
The base mesh's meshes and matching skeleton are filled into the **Actor group**'s **Select base meshes** and **Select root bone** properties automatically. Meshes tagged `_lod1` through `_lod5`, along with their skeleton hierarchies, are slotted into the matching LoDs in the **Level of Detail** modifier.

For more information, see [Using Actor LODs to Optimize Game Performance](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/using-actor-LODs-optimize-game-performance.md).


Prerequisites: [owning Fbx Settings Actors Tab context](actors-tab-properties.md).
