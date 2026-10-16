# Simulated destruction with NVIDIA Blast: Simulated destruction with NVIDIA Blast, NVIDIA Blast features, Using NVIDIA Blast, NVIDIA Blast references

<a id="source-simulated-destruction-with-nvidia-blast"></a> <a id="source-simulated-destruction-with-nvidia-blast-1"></a> <a id="source-nvidia-blast-features"></a> <a id="source-using-nvidia-blast"></a> <a id="source-nvidia-blast-references"></a>

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Using **NVIDIA Blast** in Amazon Lumberyard, you simulate destruction by authoring blast assets in SideFX Houdini and building entities that carry the **Blast Family** and **Blast Family Mesh Data** components.

Before you can use **NVIDIA Blast**, the [NVIDIA Blast gem](nvidia-blast-gem.md) has to be enabled.

**Note**
Creating assets with NVIDIA Blast for Lumberyard calls for a SideFX Houdini commercial or indie license; an apprentice license won't do. See [SideFX's home page] for more about Houdini.
Houdini 18.0 is required by the precompiled Houdini plug-ins that come with the **NVIDIA Blast** gem.

### NVIDIA Blast features

Here are the features NVIDIA Blast brings:
+ Fracture geometry and author blast assets in SideFX Houdini using the bundled Houdini plug-ins and Houdini Digital Assets (HDAs).
+ Build several levels of destruction for simulation.
+ Process and stand up assets quickly and automatically with the bundled Python Asset Builder for NVIDIA Blast.
+ Author blast materials that define how much force it takes to set off destruction simulation on blast assets.
+ Attach NVIDIA Blast assets to entities via the **Blast Family** and **Blast Family Mesh Data** components.
+ Script destruction using the bundled **Script Canvas** nodes for NVIDIA Blast.
+ Debug NVIDIA Blast simulations through real-time debug visualizations.

### Using NVIDIA Blast

For in-depth information on NVIDIA Blast, consult the topics below.

[Blast Family component](blast-family-component.md) - Blast Family component reference.

[Blast Family Mesh Data component](blast-family-mesh-data-component.md) - Blast Family Mesh Data component reference.

[Install NVIDIA Blast plug-ins](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-install-houdini-plugin.md#nvidia-blast-plugin-install) - Install the NVIDIA Blast plug-ins and Houdini Digital Assets.

[Create assets for NVIDIA Blast](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-create-blast-asset.md) - Fracture meshes in Houdini and export assets for NVIDIA Blast.

[Processing assets for NVIDIA Blast](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-process-blast-asset.md) - Process NVIDIA Blast assets for Lumberyard.

[Simulate destruction with NVIDIA Blast](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-simulate.md) - Create entities with NVIDIA Blast assets and simulate destruction.

[Partial destruction with NVIDIA Blast](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-static-chunks.md) - Use attributes to create partial destruction.

[Specify destruction properties with Blast materials](specify-destruction-properties-with-blast-materials/create-blast-materials.md) - Use a blast material to define the force required to trigger destruction.

[NVIDIA Blast visual debugger](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-debug.md) - Use the visual debugger for NVIDIA Blast.

[Script Canvas nodes for NVIDIA Blast](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-script-canvas.md) - Script destruction simulation in Script Canvas.

### NVIDIA Blast references

[NVIDIA Blast documentation] at the NVIDIA GAMEWORKS developer portal.
