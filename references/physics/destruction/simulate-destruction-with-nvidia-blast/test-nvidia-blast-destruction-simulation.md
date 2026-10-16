# Simulate destruction with NVIDIA Blast: Test NVIDIA Blast destruction simulation

<a id="source-test-nvidia-blast-destruction-simulation"></a>

Since the blast asset left Houdini with **Static root** disabled, and a **PhysX Terrain** level component sits in the level, you can verify destruction just by letting the object fall onto the terrain.

**To test the destruction simulation**

1. Keep the entity selected and tap the **2** key to switch on the move tool.

1. Grab the **Z** axis on the move gizmo and drag to lift the entity a few units off the terrain.

1. Hit **Control + P** to watch the simulation. On impact with the terrain the entity falls and breaks apart.

1. Hit **Control + P** again to stop the simulation.

Illustration: Add the blast slice asset to the Blast Family Mesh Data component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-simulate.md)).


Prerequisites: [owning Simulate destruction with NVIDIA Blast context](create-an-entity-for-nvidia-blast.md).
