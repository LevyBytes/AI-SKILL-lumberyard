# Fbx Settings Motions Tab, Fbx Settings Physx Tab

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: FBX Settings Motions tab; FBX Settings PhysX tab.

## FBX Settings Motions tab

### FBX Settings Motions tab

****

| --- |
| This capability ships as a preview release and may change. |

Animation sequences inside one `.fbx` file can be turned into **Motions**. Every **Motion** yields its own `.motion` file, and the processed runtime assets appear beneath the `.fbx` file in the **Asset Browser**.

**Important**
The animation in your `.fbx` ought to be *baked* — in other words, every animated channel keyed on each frame. Third-party animation tools sometimes rely on functions and simulations to interpolate across keyframes, and those results don't make it out of your `.fbx` unless the animation has been baked down into the channels.

To learn more, refer to [Animation Editor File Types](char-animation-editor-file-types.md).

**Contents**
+ [Motions tab properties](#fbx-settings-motions-tab-properties)
+ [Additive motion modifier](#w31aac11b9c11c15c15)
+ [Comment modifier](#w31aac11b9c11c15c17)
+ [Compression Settings modifier](#w31aac11b9c11c15c19)
+ [Coordinate system change modifier](#w31aac11b9c11c15c21)
+ [Motion range modifier](#w31aac11b9c11c15c23)
+ [Scale motion modifier](#w31aac11b9c11c15c25)

### Motions tab properties

![The FBX Settings Motions tab.]

****Add another motion****
Adds an animation to be exported as a `.motion` from the `.fbx` file.

****Name motion****
Type a label for the motion. This becomes the name of the `.motion` file that appears beneath the `.fbx` file in the **Asset Browse**.

****Select root bone****
Choose the root bone of the animated skeleton's hierarchy. By default, the skeleton's topmost parent bone serves as the root bone.

****Add Modifier****
Modifiers expose extra, specialized processing controls. Click the **Add Modifier** button to bring up the modifiers you can choose from:
+ **Additive motion**
+ **Comment**
+ **Compression settings**
+ **Coordinate system change**
+ **Motion range**
+ **Scale motion**

### Additive motion modifier

![The FBX Settings Motion tab Additive motion modifier.]

Exports the animation as an additive motion. Such motions can be stacked over base motions while leaving the base motion's behavior intact.

****Base Frame****
Identifies the frame number holding the reference pose.

For more information, see

### Comment modifier

![The FBX Settings Motion tab Comment modifier.]

Attach a note to the file. For instance, you might record what changed in the `.fbx` for tracking, or jot down export-option reminders. Notes have no bearing on how the file gets processed, and a mesh group can carry several comment modifiers.

### Compression Settings modifier

![The FBX Settings Motions tab Compression settings modifier.]

Shrink asset size by compressing the animation. The **Compression settings** modifier defines per-transform-type tolerances for keyframe values. Whenever a keyframe's value differs from the one before it by less than the tolerance you set here, that keyframe is dropped.

****Max translation error tolerance****
Set the largest allowed error tolerance for translation. Permitted values run from **0** up to **0.1**.

****Max rotation error tolerance****
Set the largest allowed error tolerance for rotation. Permitted values run from **0** up to **0.001**.

****Max scale error tolerance****
Set the largest allowed error tolerance for scale. Permitted values run from **0** up to **0.01**.

### Coordinate system change modifier

![The FBX Settings Motions tab Coordinate system change modifier.]

Alter the motion's coordinate system. Different third-party content tools and game engines adopt different coordinate systems, and content applications often spin the forward axis around. Setting the **Facing direction** property turns the motion 180 degrees about its up axis to reconcile that mismatch. The rotation takes effect during processing while the `.fbx` file itself stays untouched.

### Motion range modifier

![The FBX Settings Motions tab Motion range modifier.]

Define which span of the animation gets exported from the `.fbx` file.

****Start frame****
Set the first keyframe of the animation to export.

****End frame****
Set the last keyframe of the animation to export.

### Scale motion modifier

![The FBX Settings Motions tab Scale motion modifier.]

The **Scale factor** modifier applies a uniform scale to the **Motion**. It comes in handy when your assets originate in a tool whose base unit of measurement differs from Lumberyard's.

## FBX Settings PhysX tab

### FBX Settings PhysX tab

****

| --- |
| This capability ships as a preview release and may change. |

The **PhysX** tab is where you build **PhysX Mesh groups** that process collider assets for PhysX. Those colliders may be triangle meshes, or they can be generated as primitives or convex meshes derived from meshes in the `.fbx` file. A single `.fbx` can yield several **PhysX Mesh groups**, and each one emits its own `.pxmesh` file. The processed runtime assets show up in Asset Browser beneath the `.fbx` file.

**Important**
PhysX collider assets can be created in many ways, and which choice is *best* in a given case hinges on factors like mesh complexity, the collider's intended use, and whether its host entity is static (never moves), kinematic (animated), or dynamic (carries a rigid body component). Primitive colliders usually win on simulation performance, but where you need a collider closely tracking the visible render mesh, you may decide to trade some performance for accuracy.

**Contents**
+ [PhysX tab properties](#fbx-importer-physx-tab-base-properties)
+ [Triangle mesh asset properties](#fbx-importer-physx-tab-triangle-properties)
+ [Convex asset properties](#fbx-importer-physx-tab-convex-properties)
+ [Primitive asset properties](#fbx-importer-physx-tab-primitive-properties)
+ [Decomposition properties](#fbx-importer-physx-tab-decomposition-properties)
+ [PhysX modifiers](#fbx-settings-physx-modifiers)
+ [Comment modifier](#w31aac11b9c11c17c23)
+ [Origin modifier](#w31aac11b9c11c17c25)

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

### Convex asset properties

Convex hulls are generated colliders that loosely match the shape of the selected meshes. They work with static, kinematic, and dynamic entities and show up often on interactive items such as weapons, which need rigid body physics together with a collider that echoes the visible render mesh.

![The FBX Settings PhysX tab Convex asset properties.]

**Area Test Epsilon**
A hull triangle whose area falls under this figure is discarded. The check runs only when **Check Zero Area Triangles** is set. Permitted values run from **0** up to **100**.

**Plane Tolerance**
Hull construction uses this value: a freshly added point is discarded when it sits nearer to the hull than the **Plane Tolerance** figure. That figure scales up along with the hull's size.
Setting **Plane Tolerance** to **0.0** means every point is accepted as the convex hull forms. That can surface edge cases where new points fold into an existing polygon, nudging its plane equation just enough to break the polygon-merging stage of hull computation.
The default is recommended. That said, if you truly need every point accepted or want large, thin convex hulls, a lower value works. Permitted values run from **0** up to **100**.

**Use 16-bit Indices**
With this on, 16-bit triangle or polygon indices are produced; otherwise the output uses 32-bit vertex indices.

**Check Zero Area Triangles**
Finds and discards triangles whose area is smaller than the figure given in **Area Test Epsilon**.

**Quantize Input**
Quantizes the input vertices through [k-means clustering](ly-glos-chap.md#kmeansclustering).

**Use Plane Shifting**
Switches on the plane-shifting vertex-limit algorithm. For details, consult the [ NVIDIA PhysX Geometry documentation].

**Shift Vertices**
With this on, the convex hull's input vertices are moved to sit around the origin for steadier computation. Feeding in vertices already centered on the origin is preferred; otherwise turn this on to firm up numerical stability.

**Gauss Map Limit**
Sets the vertex count above which extra acceleration structures get built for each convex mesh. Raise it to trim memory use. Building those structures is no guarantee of better performance — every platform has a break-even point under which they can actually hurt. Permitted values run from **0** to infinity.

**Build GPU Data**
With this on, the extra data needed for GPU-accelerated rigid body simulation is produced. This can grow memory use and cooking time for both convex and triangle meshes. Convex hulls are then generated within GPU simulation constraints, with the vertex limit pinned at 64 and the per-face vertex limit at 32.

**Decompose Meshes**
With this on, the V-HACD algorithm splits each node into roughly convex pieces, and every piece is exported as a convex collider using the settings above. Turning on **Decompose Meshes** activates **Decomposition Properties**, which steer how the selected meshes get broken into roughly convex pieces.

### Primitive asset properties

Primitive colliders are plain parametric primitives (box, capsule, sphere) fitted to the selected meshes and usable with static, kinematic, and dynamic entities. They typically give the strongest simulation performance though they may not hug the visible render mesh's shape. They suit dynamic entities built from simple meshes — crates and barrels, for example — along with projectiles, triggers, and any entity where an exact match to the render mesh isn't called for.

![The FBX Settings PhysX tab Primitive asset properties.]

**Target Shape**
Pick the shape to fit to the mesh: **Box**, **Capsule**, or **Sphere**. Choosing **Automatic** lets the algorithm settle on the best-fitting shape itself.

**Volume Term Coefficient**
Controls how hard the fitting algorithm works to minimize the fitted primitive's volume. Permitted values run from **0** up to **0.002**.
A value of **0** does no volume minimization and is the recommendation for most meshes, particularly those with moderate to high vertex counts.
On meshes with low vertex counts, or vertices clustered mainly along edges, the algorithm can occasionally produce weak results where the primitive grazes the mesh edges yet misses its faces. Raising the **Volume Term Coefficient** improves the fit by shrinking the primitive's volume while holding down its drift from the mesh. Push the **Volume Term Coefficient** too high, though, and the primitive collider can shrink until the mesh hides it.

**Decompose Meshes**
With this on, the V-HACD algorithm splits each node into roughly convex pieces, and every piece is exported as a primitive collider using the settings above. Turning on **Decompose Meshes** activates **Decomposition Properties**, which steer how the selected meshes get broken into roughly convex pieces.

### Decomposition properties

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
