# Using the Track View Editor: Using the Track View Editor

<a id="source-using-the-track-view-editor"></a> <a id="source-using-the-track-view-editor-1"></a>

The Track View is your principal tool for building and managing cinematic sequences. A *[sequence]* is whatever the Track View produces for cutscenes or other scripted animation triggers. Creating a sequence spawns a component entity in the level, and that component entity holds all of the animation key data you laid out in the Track View.

To produce game cutscenes, or to script a trigger for an animation, you can drive cameras, component entities, a level's global variables, and so forth from the Track View.

**To create a sequence in the Track View**

1. Do one of the following:
   + In Lumberyard Editor, choose **Tools**, **Track View**.
   + Press **T**.

1. To create a sequence, do one of the following:
   + Choose **Sequences**, **New Sequence**.
   + Click the **Add Sequence** icon Illustration: Add track view sequence icon ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-track-view-editor.md))..

1. Type a sequence name, say *Example Sequence*, and click **OK**.

1. Over in the **Entity Outliner**, a component entity shows up bearing the same name as your sequence. That component entity holds a **Sequence** component, which stores your Track View sequence data.

Having created a sequence, you can begin adding properties to it. Any piece of the sequence counts as a *node*. A node may point at an existing component entity or be one you add to a sequence. To include a live camera for your sequence, for instance, add the **Director** node. Each node carries one or more tracks, the number turning on your animation sequence. A *track* lays animation keys on a timeline against the property being animated on a node.

**To add a node to a sequence**

1. Within the Track View, right-click the sequence or the node browser and pick **Add *Name* Node**.

1. Pick the node to edit its properties.

For more information, see [Track View Editor Nodes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-trackview-nodes.md).

**Topics**
+ [Track View Editor Toolbars](track-view-editor-toolbars.md)
+ [Track View Editor Nodes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-trackview-nodes.md)
+ [Adding and Removing Animation Keys on Tracks](adding-and-removing-animation-keys-on-tracks.md)
+ [Controlling the Playhead](controlling-the-playhead.md)
+ [Using Record Mode](using-record-mode.md)
+ [Using Animation Curves](using-animation-curves.md)
