# Creating Character Animations with the Simple Motion Component

<a id="source-creating-character-animations-with-the-simple-motion-component-debugging-issues-common-tasks-ebuses-and-handlers-direct-access-to-ebus-handlers"></a> <a id="source-overview"></a> <a id="source-creating-character-animations-with-the-simple-motion-component"></a> <a id="source-creating-character-animations-with-the-simple-motion-component-1"></a>

You can drive character animation through the Track View by attaching the **Simple Motion** component along with the **Actor** component to an entity. After that, drop the entity into a track view sequence and pick the motions you want the character to play. Adding a motion track to the sequence lets the Track View animate the **Simple Motion** component through these properties:
+ **Motion**
+ **Play speed**
+ **Play time**
+ **Blend in time**
+ **Blend out time**

For details, see the **[Simple Motion](../components/simple-motion.md)** component.

**Note**
The **Play speed** property stays fixed at `0.0`. That happens because the Track View writes a fresh **Play time** value every frame to drive how the motion plays back. As a result, you can scrub and play in the Track View and still get playback in the game.
Dropping the **Simple Motion** component into a track view sequence turns on the **Preview in Editor** property automatically.

The procedure that follows is built around [Starter Game](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-starter-game.md).

**To add the Simple Motion component in the Track View editor**

1. Right-click inside the viewport in Lumberyard Editor and pick **Create entity**.

1. Give the entity a name.

1. From the **Entity Inspector**, click **Add Component** and pick the **Simple Motion** component.

1. Attach the **[Actor](../components/actor.md)** component.

1. On the **Actor** component, set **Actor asset** to an actor file — the `Jack.fbx` file works as an example.
**Example**

Your entity should resemble the following.
Illustration: Components for the entity to add to the track view sequence. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/create-cinematics-with-simple-motion-animations-in-track-view-editor.md)).

1. From Lumberyard Editor's **Tools** menu, open **Track View**.

1. Press the **Add Sequence** icon Illustration: Add track view sequence icon ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/create-cinematics-with-simple-motion-animations-in-track-view-editor.md))., type a sequence name, and confirm with **OK**.

1. With the entity selected in the viewport, right-click the sequence and pick **Add Selected Entity**.

The entity, together with its components, is now part of the track view sequence.
Illustration: Entity and components added to the track view sequence. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/create-cinematics-with-simple-motion-animations-in-track-view-editor.md)).

1. Right-click **Simple Motion**, pick **Add Track**, and then pick the **Motion** option.

1. On the timeline, under **Simple Motion**, double-click to drop a key.

1. Select the key, and in the **Key Properties** dialog box fill in the following:

1. For **Motion**, press the folder icon and point to the motion file, for instance `jack_idle_to_walk.motion`.

1. Set whichever parameters you need, such as **Start Time** and **End Time**.
**Note**
Turning on the **Loop** parameter keeps the motion playing for as long as the track view sequence runs.
**Example**
Illustration: Key properties for the first motion. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/create-cinematics-with-simple-motion-animations-in-track-view-editor.md)).

1. Press the play icon Illustration: Play the track view sequence ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/create-cinematics-with-simple-motion-animations-in-track-view-editor.md)). to watch the animation play in the sequence. Dragging the Track View needle along the timeline works too.
**Example**

Below, the actor plays the idle-to-walk motion.
Illustration: Example animation of a single motion in the track view sequence. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/create-cinematics-with-simple-motion-animations-in-track-view-editor.md)).

**Note**
Editing properties in the Track View overwrites the entity's original property values without restoring them. For instance, setting **Start time** to `3.0` in the Track View pushes that change into the **Simple Motion** component properties shown in the **Entity Inspector**. If you plan to reuse an entity that carries a **Simple Motion** component once a sequence is finished, update the **Play speed** parameter — it always snaps back to zero in the Track View. Alternatively, just avoid reusing entities this way.
