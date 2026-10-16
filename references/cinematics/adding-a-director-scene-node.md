# Adding a Director \(Scene\) Node: Adding a Director \(Scene\) Node, Adding a Director (Scene) Node

<a id="source-adding-a-director-scene-node"></a> <a id="source-adding-a-director-scene-node-1"></a>

Settling which camera your sequence draws from means you have to add a [Director (Scene) Node](director-scene-node.md).

**To add a Director node in the Track View**

1. From Lumberyard Editor, open **Tools**, **Track View**.

1. Within the Track View, pick an existing sequence or make a new one.

1. Do one of the following:
   + Right-click your sequence and choose **Add Director (Scene) Node**.
   + Click the **Add Director Node** icon.

By default, a **Camera** track shows up on the **Director (Scene) Node**, governing which camera is live for the sequence. Assigning and swapping cameras needs only this one track.

To read up on the other tracks available to you, see the [Director (Scene) Node](director-scene-node.md).

Once you place an animation key on the **Camera** track, selecting that key lets you pick the camera that should be live from the **Key Properties** pane. With a camera assigned, its name shows up on the track.

For a string of jump cuts hopping from one camera to another across a sequence, drop animation keys onto the **Camera** track of the **Director** node. The **Director** node reads the key properties on the **Camera** track to decide which camera to switch to.
