# FBX Settings Meshes tab: Mesh (Advanced) modifier, Origin modifier, Touch Bending modifier, CryPhysics Proxy modifier

<a id="source-mesh-advanced-modifier"></a> <a id="source-origin-modifier"></a> <a id="source-touch-bending-modifier"></a> <a id="source-cryphysics-proxy-modifier"></a>

![The FBX Settings Meshes tab Mesh (Advanced) modifier.]

The **Mesh (Advanced)** modifier unlocks deeper mesh-processing controls, among them a vertex-precision setting that can cut memory use and a control for picking which vertex color stream rides along into the processed mesh.

****Vertex Precision****
Set how precise the vertex data is for the mesh group. **16-bit** floats span -65,500 to 65,500 with three significant decimal digits. Choosing **16-bit** shrinks processed meshes considerably, though vertices in the resulting `.cgf` may drift a little from where they sat in the `.fbx`. That drift can become visible on large meshes, finely detailed meshes, or meshes positioned well away from the origin. If vertices look like they've moved in the runtime asset, switch to **32-bit** for a wider range of values and extra decimal precision.
Vertices at 32-bit precision draw more resources and can slow performance on certain platforms. A few platforms support 16-bit precision natively and run faster with it, so review your target hardware to decide which precision serves you best.

****Merge Meshes****
With this on, all sub-meshes within the group are fused into one mesh as an optimization.

****Use Custom Normals****
Turn this on to keep custom normals; leave it off and **Asset Processor** computes averaged normals instead.
Normals are per-vertex attributes describing which way a surface faces. Artists can tailor them in third-party modeling software to give a mesh a faceted look, carve hard edges between surfaces, or soften how a surface reads. Custom normals can travel inside `.fbx` files.

****Vertex color stream****
When the mesh for this **Mesh group** holds a vertex color stream, you can select it from this list for processing.
A vertex color stream carries per-vertex color values that materials can read. Such streams also frequently tag meshes with arbitrary data, like the inverse mass figure used in cloth simulation, which is why a mesh may have more than one. If several exist, be sure to select the stream meant to feed your materials.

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

### Touch Bending modifier

![The FBX Settings Meshes tab Touch Bending modifier.]

The **Touch Bending** modifier prepares mesh assets for touch bending. As a collision effect most commonly applied to vegetation like plants or tall grass, touch bending makes an asset bend away from any entity brushing past it. With this modifier you could, say, build a wheat field that parts and sways as a player walks through it.

A touch-bendable asset needs a rig much like an actor's. For guidance on building them, see [Adding Touch (Collision) Bending Effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-touch-intro.md).

****Select root bone****
Identify the root bone of the touch-bendable mesh.

****Proximity Trigger Mesh(es)****
Click the **Hierarchy** button to pick the collision meshes that set off the touch bending effect. You can select more than one trigger mesh, but each extra one costs performance. A fresh PhysicsNoDraw material with a NoCollide type gets generated for the mesh(es).

****Stiffness****
Choose a stiffness from **0.0** to **1.0** across all branches to govern how readily the asset bends.

****Damping****
Choose a damping value from **0.0** to **1.0** across all branches to govern how fast the asset settles back to rest once a collision ends.

****Thickness****
Choose a thickness across all branches to govern the degree of bending. Thickness is read as a cylinder radius in meters, usually a small fraction under **1.0**. Permitted values run from **0.00001** up to infinity.

### CryPhysics Proxy modifier

![The FBX Settings Meshes tab CryPhysics Proxy modifier.]

**Important**
A coming Lumberyard release will retire the legacy physics system, so use the PhysX system instead.

Pick meshes to serve as proxy physics meshes under the legacy physics system.

****Physics meshes****
Click the **Hierarchy** icon to choose, from the `.fbx` file, the meshes that act as physics proxies. A physics proxy wraps render geometry (for tasks such as hit detection or physics collision) and stays lean with a low polygon count for performance. Simple primitives like a cube, sphere, or capsule give the best physics results.
When your `.fbx` file holds a mesh node ending in `_phys`, that node automatically gains a new **Physics Proxy** modifier.


Prerequisites: [owning FBX Settings Meshes tab context](meshes-tab-properties.md).
