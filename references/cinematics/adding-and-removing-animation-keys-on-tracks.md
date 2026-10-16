# Adding and Removing Animation Keys on Tracks

<a id="source-adding-and-removing-animation-keys-on-tracks-actions-anim-graph-interface-blend-n-node-"></a> <a id="source-overview"></a> <a id="source-adding-and-removing-animation-keys-on-tracks"></a> <a id="source-adding-and-removing-animation-keys-on-tracks-1"></a>

A keyframe goes onto a timeline track through any one of these methods:

**Double-click the track**
This is the speediest way to drop an animation key onto a track. The key lands precisely where your pointer is, capturing the data at that exact timeline spot.

**Add Keys**
On the **Keys** toolbar, hit the **Add Keys** icon `Illustration: Add Keys button ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/adding-removing-animation-keys-on-tracks.md)).(images/cinematics/cinematic-add-keys-track-view-editor.png)`, then click within the timeline. It's the handy choice when many keys have to go down. To exit, pick the move, scale, or slide icon `Illustration: Move, scale, and slide buttons ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/adding-removing-animation-keys-on-tracks.md)).(images/cinematics/cinematics-move-scale-slide-keys-icon-track-view-editor.png)`.

**Record Mode**
On the **Play** toolbar, click the **Record Mode** icon `Illustration: Record button ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/adding-removing-animation-keys-on-tracks.md)).(images/cinematics/cinematics-record-icon-track-view-editor.png)`, then go ahead and edit your components directly.
Once record mode is on, any component entity that belongs to the sequence is yours to update in the viewport. Animation keys drop onto the right node tracks automatically, anchored to wherever the timeline playhead currently rests.
For instance, assign the **Transform** component a fresh value at three seconds and that change's key turns up in the timeline.
Want an animation that unfolds over time? Slide the playhead to assorted points along the timeline first. Skip that and each edit to the level's component entities just overwrites whatever keys already sit at the playhead's position.
To finish recording, click the **Record Mode** icon once more.
For more information, see [Using Record Mode](using-record-mode.md).

Keys come off one by one, or you can click and drag a marquee to grab several at once.

**To delete keys from your timeline**

1. In the timeline, select a key.

1. Do one of the following:
   + Right-click the key and choose **Delete**.
   + Press **Delete** on your keyboard.
   + In the **Keys** toolbar, click the **Delete Keys** icon `Illustration: Delete keys button ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/adding-removing-animation-keys-on-tracks.md)).(images/cinematics/cinematics-delete-keys-icon-track-view-editor.png)`.
