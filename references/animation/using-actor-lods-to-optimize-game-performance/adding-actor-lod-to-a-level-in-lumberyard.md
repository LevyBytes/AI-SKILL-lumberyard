# Using Actor LODs to Optimize Game Performance: Adding Actor LOD to a Level in Lumberyard, Notes, Adding the Simple LOD Distance Component

<a id="source-adding-actor-lod-to-a-level-in-lumberyard"></a> <a id="source-notes"></a> <a id="source-adding-the-simple-lod-distance-component"></a>

Once your LODs are imported into Lumberyard Editor, an actor LOD can be placed into a level.

**To add an actor LOD to a level in Lumberyard**

1. From Lumberyard Editor, choose **Tools**, **Asset Browser**.

1. Drag the exported `.fbx` file into the viewport after selecting it. Within the **[Actor](../components/actor.md)** component that shows up in the **Entity Inspector**, the LOD asset lives in a shared material file holding several materials.

1. Preview the LODs by changing the **LOD Level** number on the **Actor** component.

**Example**

Illustration: LOD material file in the Actor component in the Entity Inspector. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/using-actor-LODs-optimize-game-performance.md)).

### Notes
+ Only a single material group per actor is supported in Lumberyard.
+ Write the material definition (`.mtl`) file so that every actor LOD submaterial sits inside that one `.mtl` file.
+ When authoring in Maya, you're free to give each LOD mesh its own shader or to reuse one shader across all of them.

### Adding the Simple LOD Distance Component

For Lumberyard to render levels of detail, the **Simple LOD Distance** component has to be added to your level. What this component does is run a basic LOD distance check. The LOD distance marks how far the active level of detail has to extend before it swaps to the next LOD, and each distance has to exceed the one before it.

**To add the Simple LOD Distance component to your level**

1. From Lumberyard Editor, choose **Tools**, **Entity Inspector**.

1. Inside **Entity Inspector**, click **Add Component**.

1. Within the **Animation** section, select the **Simple LOD Distance** component.

1. Either enter an LOD distance or accept the default.

1. Zoom out in the viewport. Watch the actor mesh shift at each level of detail as the configured LOD distance is hit.


Prerequisites: [owning Using Actor LODs to Optimize Game Performance context](using-actor-lods-in-lumberyard.md).
