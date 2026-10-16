# Cloth for Mesh components: Cloth for Mesh components, Add Cloth to Mesh components, View the Cloth Simulation

<a id="source-cloth-for-mesh-components"></a> <a id="source-cloth-for-mesh-components-1"></a> <a id="source-add-cloth-to-mesh-components"></a> <a id="source-view-the-cloth-simulation"></a>

This feature is in preview release and is subject to change.

**Cloth** depends on the **NVIDIA Cloth** gem being enabled. For more information, see the [NVIDIA Cloth gem](nvidia-cloth-gem.md) documentation.

Cloth assets for **Mesh**-component entities can be authored in whatever content creation tool you prefer and brought into Lumberyard through an `.fbx` file. Such a mesh asset is expected to include:
+ A cloth mesh that Lumberyard will simulate and render.
  + Per-vertex mass and constraint data can be painted onto the cloth using your content tool's vertex color feature. For more information see [Per vertex properties for cloth](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-vertex-data.md).
+ **Optional** - Any other static mesh. For instance, if a flag is simulated as cloth, you might add a separate mesh for its pole.

**Note**
Sample **Mesh** component cloth assets ship inside the **NVIDIA Cloth** gem directory, at `/dev/Gems/NvCloth/Assets/Objects/cloth/Environment/`.

For imformation on exporting mesh assets, see [FBX Settings mesh export](../../assets/fbx/fbx-settings-mesh-export.md)

### Add Cloth to Mesh components

You make cloth by attaching a **Cloth** component to an entity that already carries a **Mesh** component, then tuning that **Cloth** component's properties.

1. Within Lumberyard Editor, drop a new entity into the level.

1. Attach a **Mesh** component to the entity and point it at the mesh asset and material.

1. Attach a **Cloth** component to the entity.

1. Configure the cloth data on the mesh asset.

1. Use the button next to the **Mesh node** property to bring up the **FBX Settings** window.
Illustration: Amazon Lumberyard cloth component mesh node select. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-meshes.md)).

1. In the **FBX Settings** window, go to the **Meshes** tab and pick **Add Modifier**, **Cloth**.

1. Within the **Cloth** modifier area:

1. Pick the cloth mesh from the drop-down list.

1. Where it applies, pick the vertex color stream and channel holding the **Inverse Masses** data. Absent that data, every vertex falls back to an inverse mass of 1.0.

1. Where it applies, pick the vertex color stream and channel holding the **Motion Constraints** data. Absent that data, every vertex falls back to a motion constraint of 1.0.

1. Where it applies, pick the vertex color streams and channels holding the **Backstop Offset** and **Backstop Radius** data. Absent that data, the simulation applies no backstop constraints at all.
Illustration: Amazon Lumberyard cloth modifier setup. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-meshes.md)).

1. Pick the **Update** button. **Asset Processor** then reprocesses the asset so it carries the cloth data.

1. Set up the cloth component.

1. From the drop-down list, choose the cloth mesh node.
Illustration: Amazon Lumberyard cloth component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-meshes.md)).

1. Tune the cloth properties until the cloth behaves the way you want. For more information, see [Cloth Component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-cloth.md).

### View the Cloth Simulation

Within Lumberyard Editor, hit Ctrl+G or click the **Play** button to launch your project.

Illustration: Amazon Lumberyard cloth simulation with the NVIDIA Cloth gem. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-meshes.md)).
