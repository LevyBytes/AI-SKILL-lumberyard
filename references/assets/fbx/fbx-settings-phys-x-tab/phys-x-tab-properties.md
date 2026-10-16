# FBX Settings PhysX tab: FBX Settings PhysX tab, PhysX tab properties, Triangle mesh asset properties

<a id="source-fbx-settings-physx-tab"></a> <a id="source-fbx-settings-physx-tab-1"></a> <a id="source-physx-tab-properties"></a> <a id="source-triangle-mesh-asset-properties"></a>

****

| --- |
| This capability ships as a preview release and may change. |

The **PhysX** tab is where you build **PhysX Mesh groups** that process collider assets for PhysX. Those colliders may be triangle meshes, or they can be generated as primitives or convex meshes derived from meshes in the `.fbx` file. A single `.fbx` can yield several **PhysX Mesh groups**, and each one emits its own `.pxmesh` file. The processed runtime assets show up in Asset Browser beneath the `.fbx` file.

**Important**
PhysX collider assets can be created in many ways, and which choice is *best* in a given case hinges on factors like mesh complexity, the collider's intended use, and whether its host entity is static (never moves), kinematic (animated), or dynamic (carries a rigid body component). Primitive colliders usually win on simulation performance, but where you need a collider closely tracking the visible render mesh, you may decide to trade some performance for accuracy.

**Contents**
+ [PhysX tab properties](phys-x-tab-properties.md)
+ [Triangle mesh asset properties](phys-x-tab-properties.md)
+ [Convex asset properties](convex-asset-properties.md)
+ [Primitive asset properties](convex-asset-properties.md)
+ [Decomposition properties](decomposition-properties.md)
+ [PhysX modifiers](decomposition-properties.md)
+ [Comment modifier](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-physx-tab.md#w31aac11b9c11c17c23)
+ [Origin modifier](decomposition-properties.md)

### PhysX tab properties

![The FBX Settings PhysX tab.]

****Add another physxmesh****
Creates a **PhysX mesh group** to be processed into a PhysX collider asset (`.pxmesh`) from the `.fbx` file.

****Name PhysX Mesh****
Type a label for the PhysX mesh. This becomes the name of the `.pxmesh` file shown beneath the `.fbx` file in the **Asset Browser**.

****Select meshes****
Pick which meshes from the `.fbx` file belong to this **PhysX mesh group**. Click the **Hierarchy** icon to list every mesh found in the `.fbx`, then tick the ones to fold into the **PhysX mesh group** and process as PhysX collider assets.
When your `.fbx` file carries mesh nodes ending in `_phys`, those meshes get selected for the **PhysX mesh group** automatically.

****Export As****
The cooking method applied to this **PhysX mesh group**. Picking a method here surfaces the properties tied to it. There are three choices:
+ Triangle - Build colliders made of triangles from the selected meshes.
+ Convex - Build convex hull colliders from the selected meshes.
+ Primitive - Fit primitive colliders to the selected meshes.
A triangle mesh collider works only with static and kinematic entities. To pair the PhysX collider asset with dynamic entities (those carrying a **PhysX Rigid Body** component), set the **Export as** property to **Convex** or **Primitive**.

### Triangle mesh asset properties

A triangle mesh collider faithfully mirrors the shape of the selected meshes but can't ride on dynamic entities. It fits best on static environment entities with intricate shapes that need a collider closely matching the visible render mesh.

![The FBX Settings PhysX tab Triangle mesh asset properties.]

**Merge Meshes**
With this on, every selected mesh node is fused into one collider mesh; with it off, each selected node ships as a separate shape. A single collider mesh is generally the more efficient option.

**Weld Vertices**
With this on, the mesh undergoes vertex welding. **Disable clean mesh** has to be off while **Weld Vertices** is on, or no welding happens.

**Disable Clean Mesh**
With this on, mesh cleaning is skipped, which speeds up cooking. **Disable clean mesh** has to be off while **Weld Vertices** is on, or no welding happens.

**Force 32-bit Indices**
With this on, the collider asset gets 32-bit indices no matter how many triangles it has.

**Suppress Triangle Mesh Remap Table**
With this on, the face remap table is skipped. That saves a good deal of memory, but the SDK then can't report remap information for internal mesh triangles surfaced by collisions, sweeps, or raycast hits.

**Build Triangle Adjacencies**
With this on, triangle adjacency data is generated, letting you retrieve a triangle's neighbors via `getTriangle`.

**Mesh Weld Tolerance**
While **Weld Vertices** is on, this is the distance inside which vertices get welded; while it's off, this value sets the acceptance distance used for mesh validation.
A clean, welded mesh is what delivers top performance. **Weld Vertices** relies on a snap-to-grid technique that truncates every vertex to an integer using **Mesh Weld Tolerance**. With those snapped vertices in hand, all vertices landing on the same grid point are remapped to one shared vertex, after which all triangle indices are remapped onto that trimmed vertex set. The vertices keep their actual positions; snapping is only a means of spotting near neighbors.
Mesh validation applies that same snap-to-grid trick to find nearby vertices. Whenever more than one vertex falls on a grid coordinate, their separation is measured to confirm it exceeds **Mesh Weld Tolerance**; if they sit within that tolerance, a warning is raised.

**Number of Triangles Per Leaf**
Provide the cooking hint for the maximum triangles per leaf. A lower count slows cooking and yields larger meshes that run faster at runtime, while a higher count speeds cooking and yields smaller meshes that run slower.
