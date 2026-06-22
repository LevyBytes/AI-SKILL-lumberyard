# Fbx Settings Actors Tab

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

### FBX Settings Actors tab

****

| --- |
| This feature is in [preview](ly-glos-chap.html#preview) release and is subject to change.  |

Actors are assets carrying at least one bone and possibly several skinned meshes. By default every actor in the `.fbx` file gets processed, though you can leave out individual actors by hand. A single `.fbx` file can also yield several actors at once. Each **Actor group** writes its own `.actor` file, and the resulting runtime assets appear beneath the `.fbx` file as children in **Asset Browser**.

**Contents**
+ [Actors tab properties](#fbx-settings-actors-tab-properties)
+ [Cloth modifier](#w31aac11b9c11c13c11)
+ [Comment modifier](#w31aac11b9c11c13c13)
+ [Coordinate system change modifier](#w31aac11b9c11c13c15)
+ [Level of Detail modifier](#w31aac11b9c11c13c17)
+ [Material modifier](#w31aac11b9c11c13c19)
+ [Mesh modifier](#w31aac11b9c11c13c21)
+ [Scale actor modifier](#w31aac11b9c11c13c23)
+ [Skeleton optimization modifier](#w31aac11b9c11c13c25)
+ [Skin modifier](#w31aac11b9c11c13c27)
+ [Tangents modifier](#w31aac11b9c11c13c29)

### Actors tab properties

(Figure: The FBX Settings Actors tab.)

****Add another actor****
Adds an **Actor group** for processing. Each **Actor group** writes a `.actor` file.

****Name actor****
Give the **Actor** a name. This becomes the name of the `.actor` file shown beneath the `.fbx` file as a child in **Asset Browser**.

****Select root bone****
Choose the skeleton hierarchy's root bone. The skeleton's top parent bone is picked as the default automatically, and every bone descending from the root bone gets processed.

****Select base meshes****
Choose which meshes from the `.fbx` file this **Actor group** should process. Click the **Hierarchy** icon to view the meshes found in the `.fbx` file. Tick meshes in the list to fold them into the **Actor group** and process them as visible render meshes. If the `.fbx` carries meshes meant as PhysX collider meshes, or meshes not skinned to the skeleton hierarchy you're processing, leave them out of the **Actor group** by unticking them here.
Should you have set up level-of-detail meshes for your actor by tacking `_lod0` through `_lod5` onto mesh names in the `.fbx` file, the `_lod0` meshes are picked automatically for the **Select base meshes** property.

****Add Modifier****
Modifiers layer on extra specialized options for processing assets. Click the **Add Modifier** button to view the modifiers on offer:
+ **Cloth**
+ **Comment**
+ **Coordinate system change**
+ **Material**
+ **Mesh**
+ **Scale actor**
+ **Skeleton optimization**
+ **Skin**
+ **Tangents**
A modifier may be unavailable until the gem that supplies it is enabled in your project.

### Cloth modifier

(Figure: The FBX Settings Actors tab Cloth modifier.)

Attach NVIDIA Cloth data to a chosen mesh so it simulates cloth physics.

**Note**
Every mesh in the **Actor group** that should behave as cloth needs its own **Cloth** modifier.

For more information, see [Simulate cloth with NVIDIA Cloth](nvidia-cloth-intro.md).

****Select Cloth Mesh****
Pick the mesh that should receive cloth data and simulate as a cloth object.

**Note**
For details on the **Inverse Masses**, **Motion Constraints**, and **Backstop** properties below, see [Per vertex properties for cloth](nvidia-cloth-vertex-data.md).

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

For more information, see [Using Actor LODs to Optimize Game Performance](using-actor-LODs-optimize-game-performance.md).

### Material modifier

(Figure: The FBX Settings Actors tab Material modifier.)

When actor assets update, the **Material** modifier takes care of automatically keeping the matching `.mtl` file's contents in order for the **Actor group**.

A material pairs shaders with properties that describe a mesh's surface. Materials carry shader and texture assignments, settings for shader properties like smoothness, opacity, and emissive color, and where needed a physics material assignment spelling out physical traits such as friction. An **Actor group** processed into a file called `myfile.actor` gets a matching material file named `myfile.mtl`.

As an **Actor group** is processed, **Asset Browser** writes a material file (`.mtl`) listing the materials and their property settings for the mesh group. Since one mesh can carry several materials and an **Actor group** can hold several meshes, the `.mtl` file may end up with multiple materials even when the asset looks plain.

****Update materials****
Once enabled, refreshes the texture map file names in the `.mtl` file so they match the texture map names declared in the `.fbx` file.

****Remove unused materials****
Once enabled, strips out materials present in the `.mtl` file that aren't declared in the `.fbx` file.

### Mesh modifier

(Figure: The FBX Settings Actors tab Mesh modifier.)

Pick the vertex color stream, and its precision, used for the Actor's visible render mesh.

****Vertex color stream****
When the mesh for this **Actor group** has a vertex color stream, pick it from this list to have it processed.
A vertex color stream carries per-vertex color data that materials can reference. These streams also commonly tag meshes with arbitrary data, such as the inverse mass value cloth simulation uses, so one mesh may hold several of them. If multiple streams exist, be sure to pick the one meant for materials to reference.

****Vertex color mode****
Set vertex color precision to 32 bit (8 bits per channel) or 128 bit (32 bits per channel).
A vertex color stream has four channels: red, green, blue, and alpha. Choosing 32 bit precision saves a lot of memory over 128 bit at the cost of dynamic range. On a memory-constrained platform, 32 bit is a worthwhile optimization, while on a platform that supports high dynamic range (HDR) display, 128 bit delivers far richer color fidelity.

### Scale actor modifier

(Figure: The FBX Settings Actors tab Scale actor modifier.)

The **Scale factor** modifier applies a uniform scale to the **Actor group**. It comes in handy when your assets were built in an application whose base standard unit of measurement differs from Lumberyard's.

### Skeleton optimization modifier

(Figure: The FBX Settings Actors tab Skeleton optimization modifier.)

The **Skeleton optimization** modifier streamlines Actor skeletons automatically for both client and server scenarios.

**Auto Skeleton LoD**
Once enabled, unskinned bones — those not weighted to any vertices — are trimmed from the client-side skeleton hierarchy.

**Server Skeleton Optimize**
Once enabled, bones without attached colliders are trimmed from the server-side skeleton hierarchy.

**Critical bones**
Click the **Hierarchy** button to mark bones that must stay in the hierarchy. Your actor may have unweighted bones — attachment bones for weapons and accessories, say — that you don't want trimmed away.

### Skin modifier

(Figure: The FBX Settings Actors tab Skin modifier.)

The **Skin** modifier governs the maximum bones and minimum weight per vertex.

**Max weights per vertex**
How many bones can sway a single vertex. Values run from a low of **1** to a high of **4**.

**Weight threshold**
The smallest bone weight allowed per vertex. Weights under this threshold are dropped at export. Values run from a low of **0** to a high of **0.01**.

### Tangents modifier

(Figure: The FBX Settings Actors tab Tangents modifier.)

The **Tangents** modifier produces or exports tangents and bitangents from your `.fbx` file. For the look you want in Lumberyard, work in the same tangent space you used to generate your normal maps.

Normal maps can lend a surface the appearance of more geometric detail than the mesh actually holds. A map's normals sit in tangent space, which faces the positive Z direction. Tangent space is local to the surface and serves to transform the map's normals into world space, so the material lights and renders correctly on a deforming surface like a character mesh. You can author tangents and bitangents in your third-party content application and store them as vertex attributes, then export them with the **Tangents** modifier — or have the **Tangents** modifier generate tangents while this **Actor group**'s mesh is processed.

**Tangent space**
Sets the tangent space Lumberyard uses for an actor. Pick from these options:
+ **MikkT** – Generates the tangents with MikkT, a widely adopted tangent-space solution that aims for consistency no matter how the source mesh is changed or optimized. This is the default.
+ **From FBX** – Exports the tangents straight from the FBX file.
+ **EMotion FX** – Calculates the tangents using EMotion FX.
**Warning**
The **EMotion FX** option exists only for backward compatibility and isn't recommended.

**Bitangents**
Sets how the bitangents are generated or read.
+ **Use from source** – Takes the bitangents from the FBX file or from whatever tangent generator was used (MikkT).
+ **Orthogonal** – Builds the bitangents orthogonal to the tangent and normal. This is the default.

****Normalize****
Once enabled, tangents and bitangents are normalized. **Normalize** is on by default.

****UV set****
Which UV set's index to generate tangents from. The default is **0**, the first UV set.
