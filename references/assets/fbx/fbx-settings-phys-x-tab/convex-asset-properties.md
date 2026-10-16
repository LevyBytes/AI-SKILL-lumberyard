# FBX Settings PhysX tab: Convex asset properties, Primitive asset properties

<a id="source-convex-asset-properties"></a> <a id="source-primitive-asset-properties"></a>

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
Quantizes the input vertices through [k-means clustering](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#kmeansclustering).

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


Prerequisites: [owning FBX Settings PhysX tab context](phys-x-tab-properties.md).
