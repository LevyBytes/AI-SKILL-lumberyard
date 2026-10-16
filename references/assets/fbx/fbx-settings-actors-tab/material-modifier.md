# Fbx Settings Actors Tab: Material modifier, Mesh modifier, Scale actor modifier, Skeleton optimization modifier, Skin modifier

<a id="source-material-modifier"></a> <a id="source-mesh-modifier"></a> <a id="source-scale-actor-modifier"></a> <a id="source-skeleton-optimization-modifier"></a> <a id="source-skin-modifier"></a>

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


Prerequisites: [owning Fbx Settings Actors Tab context](actors-tab-properties.md).
