# Controlling the Playhead: Controlling the Playhead, Setting the In and Out Markers

<a id="source-controlling-the-playhead"></a> <a id="source-controlling-the-playhead-1"></a> <a id="source-setting-the-in-and-out-markers"></a>

The main controls for driving the sequence timeline's playhead live on the Track View's **Play** toolbar.

The **Play** toolbar carries the controls below.

****

| Toolbar Options | Description |
| --- | --- |
| **Go to start of sequence** | Sends the playhead to your sequence's **In** marker. For more information, see [Setting the In and Out Markers](controlling-the-playhead.md). |
| **Play** | Kicks off play mode and runs the playhead forward along the sequence timeline. Use the drop-down menu to govern play speed.  **1x** is the default. The remaining choices are **2x**, **1/2x**, **1/4x**, and **1/8x**. |
| **Stop** | Halts the playhead. From the drop-down menu, pick the default **Stop** or **Stop with Hard Reset**, the latter sending the playhead back to the sequence's start. |
| **Pause** | Within play mode, freezes the playhead at its current spot in the timeline. Selecting it again resumes playback. |
| **Go to end of sequence** | Sends the playhead to the sequence's **Out** marker.  For more information, see [Setting the In and Out Markers](controlling-the-playhead.md). |
| **Start Animation Recording** | Better known as record mode, this lets you manipulate level objects while animation keys land in the sequence on their own.  For more information, see [Using Record Mode](using-record-mode.md). |
| **Start Auto Recording** | Selecting this also turns on record mode. The playhead advances through the timeline on its own according to the drop-down menu setting.  **1 sec** is the default. The rest are **1/2 sec**, **1/5 sec**, **1/10 sec**, **1/25** sec, **1/50** sec, and **1/100** sec. |
| Loop | Within play mode, once the playhead hits the **End** marker it loops back to the sequence's **In** marker and replays the sequence. |
| **Playhead Location** | Reports where the playhead currently sits in the timeline along with the assigned frame rate. |
| **Frame Rate** | Sets the sequence's frame rate. That same number also drives frame snapping. |
| **Active Camera/Camera Name** | The camera name refreshes to show which camera the **Director Node** has live, but only when the **Editor Viewport Camera** is set to **Sequence Camera**. |
| **Undo** | Rolls back the prior action. |
| **Redo** | Reapplies the prior action. |

**Note**
The playhead can also be dragged by hand along the timeline. Up top on the sequence timeline, grab the playhead and drag it wherever you like.

### Setting the In and Out Markers

The **In** and **Out** markers show up as small red triangles atop the sequence timeline. Out of the box, the **In** and **Out** markers sit at the sequence's start and end. Shift a marker by right-clicking up top on the timeline along the frames/seconds ruler. Wherever you right-click, the Track View figures out which marker is nearest the cursor and slides that one.

So, on a 300-frame sequence, right-clicking at the 50 frame tick drops the **In** marker there. Right-click at the 200 frame tick and the **Out** marker lands there instead.

**Note**
Moving the **In** and **Out** markers pushes the new range onto the **Go to start of sequence**, **Play**, **Go to end of Sequence**, and **Loop** settings. For instance, shift the **In** marker to the two second mark and the **Go to start of sequence** icon now sends the playhead to the two second mark.
