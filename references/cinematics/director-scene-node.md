# Director \(Scene\) Node: Director \(Scene\) Node, Director (Scene) Node

<a id="source-director-scene-node"></a> <a id="source-director-scene-node-1"></a>

The **Director (Scene)** node carries a camera track that names the live camera for a track view sequence. Beneath the **Director** node you can place sequence-specific nodes — **Depth of Field** or **Comment**, for instance — that override the matching nodes set at the sequence level.

**To add a Director node in the Track View**

1. From Lumberyard Editor, open **Tools**, **Track View**.

1. Within the Track View, click the **Add Sequence** [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-track-view-nodes-director.md) icon.

1. In the **Add New Sequence** dialog box, type a name for your sequence and click **OK**.

1. Right-click your sequence and choose **Add Director (Scene) Node**.

1. Right-click the **Director** node and click **Add Track**.

1. Pick the track and double-click to drop the key onto its highlighted timeline row.

1. Double-click the green marker and, beneath **Key Properties**, type a value into **Value**.

The tracks below can be added to the **Director** node, after which you set their key properties.
**Director Node Tracks and Key Properties**

| Track | Key property | Description |
| --- | --- | --- |
| **Camera** | Camera | The camera the sequence uses. The `mov_overrideCam` console variable can override it: for component entity sequences, set it to the entity ID (a string) of an entity with a **Camera** component. See Using the Console Window. |
| **Camera** | Blend time | Seconds spent blending between consecutive cameras on the track. |
| **Capture** | Duration | Length of the capture, in seconds. |
| **Capture** | Time Step | A fixed time step, in seconds, that locks the frame rate: time step = 1/number of frames, so `.0333` gives a game frame rate of 30 fps. |
| **Capture** | Output Format | Image file format: **jpg**, **tga** or **tif**. |
| **Capture** | Output Prefix | Text placed before each image file name; reusing the sequence name keeps the files easy to identify. |
| **Capture** | Output Folder | Folder that receives the image files. |
| **Capture** | Buffer(s) to capture | What each image holds: **Color** (RGB pixels) or **Color+Alpha** (RGB pixels plus the alpha channel). Capturing alpha requires **Output Format** set to **tga**. |
| **Capture** | Just one frame? | Captures a single frame instead of a series. |
| **Console** | Command | The console variable command to run. |
| **Event** | Event | The event to fire in the **Director** node's Lua script. |
| **Event** | Value | A custom value that your Script Canvas graph nodes or code can read. |
| **Event** | No trigger in scrubbing. | Keeps the event from firing while you scrub through the Track View sequence timeline. |
| **FixedTimeStep** | Value | A fixed time step that changes game speed; `.0333` gives a game frame rate of 30 fps. |
| **GoTo** | Goto Time | Moves sequence time ahead or backward, for keyframed time shifts or for looping a section. Animations already playing in the sequence are blended automatically. |
| **Sequence** | Sequence | The Track View sequence to play at this keyframe. |
| **Sequence** | Override Start/End Times | Replaces the sequence's own start and end times. |
| **Sequence** | Start Time | The replacement start time. |
| **Sequence** | End Time | The replacement end time. |
| **Sound** | StartTrigger | The trigger that starts the audio. |
| **Sound** | StopTrigger | The trigger that stops the audio. |
| **Sound** | Duration | How long the audio plays. |
| **Sound** | Custom Color | The color of the audio on the timeline. |
| **Timewarp** | Value | Scales movie playback speed along a curve for slow motion: `1.0` is normal speed, lower values slow time, higher values speed it up, and `0` halts playback. It affects visuals only; sound keeps its normal speed. |

**Note**
Several **Director** nodes can live in one scene, yet only a single **Director** node is live at a time.
To switch the live **Director** node, right-click the node and choose **Set as Active Director**. Deactivating a **Director** node shuts off every child node animation under it. That's handy when you want to flip animation on and off for particular objects inside the same track view sequence.
