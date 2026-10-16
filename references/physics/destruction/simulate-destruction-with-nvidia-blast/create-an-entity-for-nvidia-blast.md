# Simulate destruction with NVIDIA Blast

<a id="source-simulate-destruction-with-nvidia-blast"></a> <a id="source-simulate-destruction-with-nvidia-blast-1"></a> <a id="source-create-an-entity-for-nvidia-blast"></a> <a id="source-add-automatically-processed-mesh-assets-to-a-nvidia-blast-entity"></a> <a id="source-add-manually-created-mesh-assets-to-a-nvidia-blast-entity"></a>

This feature is an experimental release and is subject to change.

Bringing NVIDIA Blast assets into Lumberyard follows a short sequence: make an entity, attach a **Blast Family** component, attach a **Blast Family Mesh Data** component, and finally point those components at your blast assets.

**Note**
The steps that follow assume, for a fast test of NVIDIA Blast, that your assets were exported from Houdini with **Static root** turned off in the **Blast Export** SOP. When **Static root** is off the asset behaves dynamically, so you can trigger destruction simply by letting the entity fall onto a PhysX collision surface like **PhysX Terrain**. Turn **Static root** on instead and the root stays static, meaning some outside force — a projectile strike, say — is needed to break it.
For more information, see [Create assets for NVIDIA Blast](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-create-blast-asset.md).

**Contents**
+ [Create an entity for NVIDIA Blast](create-an-entity-for-nvidia-blast.md)
+ [Add automatically processed mesh assets to a NVIDIA Blast entity](create-an-entity-for-nvidia-blast.md)
+ [Add manually created mesh assets to a NVIDIA Blast entity](create-an-entity-for-nvidia-blast.md)
+ [Test NVIDIA Blast destruction simulation](test-nvidia-blast-destruction-simulation.md)

### Create an entity for NVIDIA Blast

Building the entity is where you attach the NVIDIA Blast behavior and decide how the asset comes apart.

**To create an entity for NVIDIA Blast**

1. Confirm the terrain carries a **PhysX Terrain** level component. Within **Level inspector**, pick **Add Component** and choose **PhysX Terrain** from the listed components.

1. Make a fresh entity by right-clicking inside **Perspective** and picking **Create entity** from the menu that appears.

1. Attach a **Blast Family** component to the entity. From **Entity Inspector**, pick **Add Component** and choose **Blast Family** in the component list. This component is what gives the entity its NVIDIA Blast behavior. For more information, see [Blast Family component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-blast-family.md).

1. Assign the **Blast asset** on the **Blast Family** component. Use the **Folder** button next to the **Blast asset** property and pick your `.blast` asset from the Blast Asset selection window.
Illustration: Add the .blast asset to the Blast Family component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-simulate.md)).

1. Assign the **Blast Material** on the **Blast Family** component. A Blast material governs how various forces erode the bonds binding the fractured asset, and the damage threshold at which it breaks apart. For more information see [Specify destruction properties with Blast materials](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-materials.md).

1. Attach a **Blast Family Mesh Data** component to the entity. From **Entity Inspector**, pick **Add Component** and choose **Blast Family Mesh Data** in the component list. This component supplies the NVIDIA Blast meshes to the entity. For more information, see [Blast Family Mesh Data component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-blast-family-mesh-data.md).

If your mesh assets went through **Python Asset Builder**, work through the steps in: [Add automatically processed mesh assets to a NVIDIA Blast entity](create-an-entity-for-nvidia-blast.md).

If instead you hand-tuned your mesh assets through **FBX Settings**, work through the steps in: [Add manually created mesh assets to a NVIDIA Blast entity](create-an-entity-for-nvidia-blast.md).

### Add automatically processed mesh assets to a NVIDIA Blast entity

While processing your NVIDIA Blast assets, **Python Asset Builder** produces a `blast_slice` asset. That blast slice wires the mesh assets and material into the **Blast Family Mesh Data** component on its own.

**To add automatically processed mesh assets**

1. On the **Blast Family Mesh Data** component, give the Blast mesh a material. Use the **Folder** button beside the **Material** property and pick a material in the material selection window.

1. On the **Blast Family Mesh Data** component, fill in the **Blast Slice** property. Use the **Folder** button beside the **Blast Slice** property and pick the asset in the Blast Slice selection window.

Turn on the **Show mesh assets** property when you want the mesh list visible.
Illustration: Add the blast slice asset to the Blast Family Mesh Data component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-simulate.md)).

1. Your entity is now ready to simulate destruction. Move on to: [Test NVIDIA Blast destruction simulation](test-nvidia-blast-destruction-simulation.md).

### Add manually created mesh assets to a NVIDIA Blast entity

When your NVIDIA Blast mesh assets were hand-edited in **FBX Settings**, follow the steps below to attach them to the entity.

**To add manually processed assets**

1. On the **Blast Family Mesh Data** component, give the Blast mesh a material. Use the **Folder** button beside the **Material** property and pick a material in the material selection window.

1. On the **Blast family mesh data** component, turn on the **Show mesh assets** property so the mesh asset list appears.

1. Create a mesh slot in the list. Pick the **+** button beside **Mesh assets** to drop a new slot into the **Mesh assets** list.

1. Populate the slot with a mesh. Use the **Folder** button beside the numbered mesh slot property and pick a mesh asset from the **Static Mesh** selection window.

1. Keep repeating steps **3** and **4** until every mesh belonging to the blast asset is present in the **Blast family mesh data** component.
Illustration: Add mesh assets manually to the Blast Family Mesh Data component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-simulate.md)).

1. Your entity is now ready to simulate destruction. Move on to: [Test NVIDIA Blast destruction simulation](test-nvidia-blast-destruction-simulation.md).
