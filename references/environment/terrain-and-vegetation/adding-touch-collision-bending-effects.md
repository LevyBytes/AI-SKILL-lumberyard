# Adding Touch \(Collision\) Bending Effects

<a id="source-adding-touch-collision-bending-effects"></a> <a id="source-adding-touch-collision-bending-effects-1"></a> <a id="source-vegetation-fbx-mesh"></a> <a id="source-cube-collision-proxy-mesh"></a> <a id="source-vegetation-skeleton"></a> <a id="source-debugging-and-performance-tips"></a>

Touch bending mimics a player making contact with, brushing past, and otherwise interacting with vegetation. Reach for it on bushes, branches, bendy trees, and the larger stemmed leaves.

To get going with touch bending vegetation in your game, you need mesh assets for your vegetative pieces in FBX format. Most 3D modeling software packages can export FBX files.

Each individual vegetation element requires:
+ The FBX file that represents the vegetation asset as a mesh
+ A cube-shaped proxy mesh standing in as the collision "trigger volume"
+ A skeleton (a tree of joints) that lays out the branches along with the skinning data

How these 3 pieces show up in the Lumberyard interface after the main vegetation object mesh (as FBX) is imported is shown in the figure below.

Illustration: How touch bending vegetation is managed within Lumberyard ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-touch-intro.md)).

**Topics**
+ [Vegetation FBX Mesh](adding-touch-collision-bending-effects.md)
+ [Cube Collision Proxy Mesh](adding-touch-collision-bending-effects.md)
+ [Vegetation Skeleton](adding-touch-collision-bending-effects.md)
+ [Debugging and Performance Tips](adding-touch-collision-bending-effects.md)

### Vegetation FBX Mesh

Plenty of the usual digital content creation tools can push an FBX mesh into Lumberyard, and an existing .fbx asset file works as a source too.

To dig deeper into handling FBX meshes inside Lumberyard, read [Customize FBX asset export with FBX Settings](../../assets/fbx/customize-fbx-asset-export-with-fbx-settings.md).

### Cube Collision Proxy Mesh

A plain primitive, the cube proxy mesh marks when a collision (a "touch") happens between the vegetation object and another physical entity. Import it as an FBX mesh, and naming that mesh ***_touchbend** (for example, **proxy_touchbend**) lets the FBX pipeline recognize it automatically as the trigger volume.

Cube-shaped and large enough to enclose the main mesh, this mesh serves as a trigger volume at runtime. Any time a physical entity steps into that volume during your game's inner loop, the Lumberyard engine spawns a "skeleton" structure built from dynamic rigid bodies (segments) linked together through joints (D6Joints in PhysX, specifically). That structure acts like a terrain-anchored skeleton that passively responds to physical entities shoving through it.

### Vegetation Skeleton

To anyone using standard digital content creation (DCC) tools such as Maya, 3D Studio, or Blender, this portion of the asset is simply joints arranged in a parent-child relationship. The skeleton skins the main mesh and gives it a binding pose.

**Limitations:**

A skeleton is capped at 128 joints.

**Naming Convention Requirements:**

Joints have to obey the naming convention "**branch`N_M`", with N and M being positive integers that begin at 1. Below is an example of the joint structure and its naming:

Illustration: Defining and managing a tree of joints for touch bending behaviors ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-touch-intro.md)).

**Note**
As a convenience, the root joint's name may carry a "_touchbend" postfix (for example, "branch1_touchbend") to signal the FBX pipeline that the asset serves touch bending rather than a conventional animated character.

### Debugging and Performance Tips

Within Lumberyard Editor, the Rollup Bar (LEGACY) UI lets you instantiate or paint static touch-bendable vegetation.

Illustration: Painting Touch Bendable Vegetation with Lumberyard ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-touch-intro.md)).

What's shown above works exactly like painting any other vegetation object. Just confirm that the CGF file you pick originates from an FBX asset exported as Touch Bendable Geometry.

As an alternative, Dynamic Vegetation planting is available with help from the Vegetation Gem.

**Improving performance**

A handful of CVARs exist for tuning the performance of touch-bendable vegetation.

****

| CVAR | Description |
| --- | --- |
| **e_CullVegActivation** | Maximum distance, in meters, from the camera for a touch bendable vegetation node to be considered for bending. The default value is 50 meters. In many cases, this value can be reduced to 12m and still provide good results and higher performance. Setting this value to 0 indicates that there is no activation limit. |
| **e_FoliageBranchesTimeout** | Lifetime, in seconds, of touch bending physics simulation after the last time a vegetation object was touched by another physical entity. The default value is 4 seconds. |
| **physx_Debug** | Set this CVAR to 1 to enable the drawing of PhysX rigid bodies and trigger volumes when debugging. This allows you to view the interactions during run time and check for unexpected behaviors during object interactions. The example pictures below show the trigger volume at the time it is first touched by a spherical collider. In the next frame, a tree of capsules is created dynamically and its realtime movement is fed into the renderer for skinning. This tree of capsules will remain alive in PhysX memory for **e_FoliageBranchesTimeout** seconds unless another collision occurs during that window, in which case the window will reset. |

Illustration: Enabling PhysX rigid bodies and trigger volumes for debugging ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-touch-intro.md)).
