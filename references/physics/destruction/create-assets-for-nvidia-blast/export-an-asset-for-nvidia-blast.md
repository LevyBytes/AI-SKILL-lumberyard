# Create assets for NVIDIA Blast: Export an asset for NVIDIA Blast

<a id="source-export-an-asset-for-nvidia-blast"></a>

With the fracturing done, export both `.fbx` and `.blast` assets so that **Asset Processor** can prepare them for Amazon Lumberyard.

**To export an asset**

1. Add a **Blast Export** SOP into the network.

1. Run a wire from the **Merge** SOP's output into the **Blast Export** SOP's input.

1. Confirm the **Root Name** and **Chunk name prefix** parameters are set correctly.

1. Give the **Object name** parameter the name you want. This parameter's value is what names the exported `.fbx` and `.blast` files.

1. Set the **Output Directory** parameter. Left at its default, the `.fbx` and `.blast` files go to wherever the Houdini scene file lives.

1. Turn off the **Static root** parameter.
   + With **Static root** enabled, the root mesh is a static rigid body that gravity doesn't affect. Enough force fractures the root mesh, after which the chunks simulate dynamically.
   + With **Static root** disabled, the root mesh is dynamic, behaves like a rigid body, and is affected by gravity. Enough force fractures the root mesh, after which the chunks simulate dynamically.
**Note**
Every chunk simulates as a dynamic rigid body. To make a non-root chunk behave as a static rigid body instead, append the word **static** onto that non-root chunk's name primitive attribute. This comes in handy when you mean to destroy one part of an entity while the rest of it stays put.
For more, see [Partial destruction with NVIDIA Blast](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-static-chunks.md).

1. Pick **Export Blast Asset** to produce a `.blast` asset.

1. Pick **Export FBX** to produce a `.fbx` asset.


Prerequisites: [owning section or bus context](fracture-a-mesh-for-nvidia-blast.md).
