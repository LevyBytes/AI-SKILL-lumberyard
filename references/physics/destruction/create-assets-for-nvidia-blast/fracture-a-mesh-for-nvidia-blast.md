# Create assets for NVIDIA Blast

<a id="source-create-assets-for-nvidia-blast-processing-assets-for-nvidia-blast-script-canvas-nodes-for-nvidia-blast-cloth-visual-debugger-"></a> <a id="source-overview"></a> <a id="source-create-assets-for-nvidia-blast"></a> <a id="source-create-assets-for-nvidia-blast-1"></a> <a id="source-fracture-a-mesh-for-nvidia-blast"></a>

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

You author assets for NVIDIA Blast in Houdini using the supplied tools and plug-ins. Work through the steps below to create blast assets for Lumberyard and export them.

**Note**
Any mesh can go through these steps. You'll get the best results with a fully enclosed mesh. The root mesh and the chunks it yields can both carry custom normals, UV sets, and vertex color streams.

**Contents**
+ [Fracture a mesh for NVIDIA Blast](fracture-a-mesh-for-nvidia-blast.md)
+ [Export an asset for NVIDIA Blast](export-an-asset-for-nvidia-blast.md)

### Fracture a mesh for NVIDIA Blast

**To fracture a mesh**

1. In Houdini, make an object that holds a mesh. So that runtime asset generation doesn't throw warnings and errors, be sure the mesh has UV and Normal attributes.

1. Down at the **SOP** level, append a **Name** SOP onto the geometry you want fractured.

1. Into the **Name** SOP's **Name** parameter, type **root**. Doing so stamps a `name` primitive attribute of value **root** onto the geometry, which marks the root mesh so it can be identified.

1. The **Fracture Selection** tool can wire up a fracture network for you automatically. First, though, it helps to grasp the two Houdini Digital Assets the NVIDIA Blast gem supplies for fracturing geometry, **Fracture Single** and **Fracture Hierarchy**:
   + **Fracture Single** breaks the supplied geometry into the chunk count you ask for. Append a **Fracture Single** SOP onto already-fractured geometry to build extra fracture levels.
   + **Fracture Hierarchy** breaks the supplied geometry apart, then breaks the resulting chunks again for every additional level set by the **Fracture levels** parameter. Specify **2** **Fracture levels** and **10** **Fractures per level**, and the root geometry splits into ten chunks while each of those splits into ten more.
**Warning**
**Fracture Hierarchy** produces chunk counts that climb exponentially. Push **Fracture levels** and **Fractures per level** too far and you can wind up with assets too big for NVIDIA Blast to load and simulate. When you want fine control across several fracture levels, reach for multiple **Fracture Single** SOPs.
**Note**
Standard Houdini SOPs are what both the **Fracture Single** and **Fracture Hierarchy** Houdini Digital Assets (HDAs) are built from. Open these HDAs to inspect their network contents and to use them as a starting point for your own custom fracture SOPs.

What the supplied **Fracture Selection** tool does is add a **Fracture Single** SOP and route the root mesh together with the chunks the fracture yields into a **Merge** SOP.

With the **Name** SOP still selected, pick **Fracture Selection** off the **Fracture tools for Blast** shelf. That appends a **Fracture Single** SOP to the network and feeds it, along with the root mesh, into a **Merge** SOP. Notice that the **Fracture Single** SOP names **root** as the **Group to fracture** and **chunk** as the **Chunk name prefix**.

1. To see the fracture:

1. Confirm the **Display** flag is on for the **Merge** SOP.

1. From the **Display options** toolbar on the right side of the **Perspective** viewport, pick the **Display groups and attribute list** toggle. That switches on the groups and attributes overlay inside the **Perspective** viewport.

1. Within the groups and attributes overlay, pick the **Gear** button to bring up the list options.

1. Among the list options, pick **Attributes** and check **name** so the geometry shows by its name attribute. The list reveals the geometry hierarchy, and in the perspective viewport the mesh chunks are tinted by their name primitive attribute.
**Note**
With Houdini's geometry select mode on primitive, hit the **S** key to enter select mode and click any chunk, at any level, in the groups and attributes overlay to grab that chunk plus its descendants.

1. Spotting where the mesh fractured can be tricky when the root geometry is complex. **Exploded View** helps you inspect the fracture result more closely. To get an exploded view of the fractured mesh:

1. Append a **Partition** SOP onto the **Merge** SOP.

1. Append an **Exploded View** SOP onto the **Partition** SOP.

1. Switch on the **Display** flag for the **Exploded View** SOP.

1. Fractures can nest — that is, a fracture chunk can itself be fractured further. To tack on another fracture level:

1. Add a **Fracture Single** SOP into the network.

1. Wire the output of the **Fracture_root** SOP to the input of the freshly added **Fracture Single** SOP.

1. Wire the output of the freshly added **Fracture Single** SOP to the input of the **Merge** SOP.

1. Within the **Fracture Single** SOP, point it at a chunk you want fractured. Below, the **Group to fracture** parameter receives **chunk1** — the rabbit's face — through the path **root/chunk1**.
