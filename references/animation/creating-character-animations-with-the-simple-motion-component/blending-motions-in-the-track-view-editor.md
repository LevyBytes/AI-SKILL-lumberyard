# Creating Character Animations with the Simple Motion Component: Blending Motions in the Track View Editor

<a id="source-blending-motions-in-the-track-view-editor"></a>

For blending, the **Simple Motion** component handles two motions at once: the one currently playing and the one played just before it. This lets your actor transition smoothly between motions — say, easing from a walk into a run.

Simple animation blending comes from the **Blend In Time** and **Blend Out Time** properties.
+ **Blend In Time** – Sets the duration, from zero up to one second, over which the chosen motion eases fully in.
+ **Blend Out Time** – Sets the duration, from one second down to zero, over which a motion eases fully out.

To blend a pair of motions, line them up so they overlap, then set the outgoing motion's **Blend Out Time** to `0.33` seconds and the incoming motion's **Blend In Time** to `0.33` seconds. The two motions then chain together cleanly within the track view sequence.

**Note**
To have your animation begin the moment the game starts, click the **Edit Sequence** icon Illustration: Edit track view sequence icon ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/create-cinematics-with-simple-motion-animations-in-track-view-editor.md))., then in the **Edit Sequence** dialog box turn on **Autostart** and confirm with **OK**. For details, see [Setting Sequence Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-sequence-props.md).
The **Blend In Time** and **Blend Out Time** parameters act on the bone weights you defined in your DCC.

**To blend motions in the Track View Editor**

1. Double-click the first key and, for **Blend Out Time**, type `0.33`. The first motion, `jack_idle_to_walk.motion`, can now blend into the next one.
**Example**
Illustration: Key properties for the first motion for blending. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/create-cinematics-with-simple-motion-animations-in-track-view-editor.md)).

1. On the **Simple Motion** track, double-click the timeline to drop a second key.

1. Double-click that key again, and in the **Key Properties** dialog box set the following:

1. For **Motion**, press the folder icon and point to the next motion, such as the `jack_strafe_run_forwards.motion` file.

1. Fill in whichever parameters you need, such as **Start Time** and **End Time**. For **Blend In Time**, type `0.33`. That leaves enough room to overlap the previous motion.
**Example**

Illustration: Key properties for the second motion for blending. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/create-cinematics-with-simple-motion-animations-in-track-view-editor.md)).

1. Drag the second key so that it overlaps the first motion track.

1. Repeat steps 2 through 4 to layer in more motions. For a motion that is winding down, enter `0.33` in **Blend Out Time**; for the motion that picks up next, enter `0.33` in **Blend In Time**.
**Example**

Below is a timeline that blends four motions together.
Illustration: Timeline in a track view sequence with four motions. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/create-cinematics-with-simple-motion-animations-in-track-view-editor.md)).

1. Press the play icon to watch the track view sequence. You can also drag the Track View needle along the timeline. The motions blend into one another across the sequence.
**Example**
Illustration: Example of blending motions together in the track view sequence. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/create-cinematics-with-simple-motion-animations-in-track-view-editor.md)).


Prerequisites: [owning Creating Character Animations with the Simple Motion Component context](overview.md).
