# Partial destruction with NVIDIA Blast: Partial destruction with NVIDIA Blast, Make non-root chunks static in NVIDIA Blast

<a id="source-partial-destruction-with-nvidia-blast"></a> <a id="source-partial-destruction-with-nvidia-blast-1"></a> <a id="source-make-non-root-chunks-static-in-nvidia-blast"></a>

This feature is an experimental release and is subject to change.

There are cases where destroying only part of an entity is what you want. Picture a breakable wall whose lower portion should stay put as a static mesh with colliders even after a projectile blows away the upper portion. To get that behavior, append **static** to the `name` primitive attribute on the non-root mesh chunks back in Houdini.

### Make non-root chunks static in NVIDIA Blast

Marking non-root chunks as static inside Houdini is what produces partial destruction of the asset.

**To make non-root chunks static**

1. Within Houdini, drop an **Attribute String Edit** SOP into the network.

1. Wire the **Attribute String Edit** SOP into the network.

1. Run the **Merge** SOP output into the **Attribute String Edit** SOP input.

1. Run the **Attribute String Edit** SOP output into the **Blast Export** SOP input.

1. On the **Attribute String Edit** SOP, open the **Attributes** tab, switch on the **Primitives** parameter, and pick the **name** attribute from its list.

1. On the **Attribute String Edit** SOP, open the **Filter** tab and point the **From** parameter at the path name of whatever chunk should become static, for instance **root/chunk5**.

1. On the **Attribute String Edit** SOP, in the **Filter** tab, give the **To** parameter that same path but with **static** appended — for example **root/chunk5static**.
**Important**
Once a chunk is fractured, marking it static also makes all of its descendants static when the asset reaches Lumberyard.

1. More chunks can be added to the **Attribute String Edit** SOP. Pick the **+** icon beside the **Number of filters** parameter to create another filter, then redo steps **4** and **5** for the next chunk you want static.

In the picture below the chunks forming the rabbit's back half have been turned static. Notice that 12 filters now populate the filter list of the **Attribute String Edit** SOP. The renamed chunks show up in the groups-and-attributes overlay inside the perspective viewport.
Illustration: Create static chunks in Houdini for NVIDIA Blast. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-static-chunks.md)).

1. Switch on the **Static root** parameter in the **Blast Export** SOP before you export the asset.

The resulting Lumberyard simulation is shown below. A big invisible PhysX rigid body collider lands on the rabbit, the front half breaks apart and its chunks behave as dynamic rigid bodies, while the rabbit's back half stays put.

Illustration: Create static chunks in Houdini for NVIDIA Blast. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-static-chunks.md)).
