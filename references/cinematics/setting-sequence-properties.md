# Setting Sequence Properties: Setting Sequence Properties

<a id="source-setting-sequence-properties"></a> <a id="source-setting-sequence-properties-1"></a>

The Track View lets you set properties that govern how the track view sequence behaves. You might, for example, switch on **Autostart** so the track view sequence begins playing the instant the game launches.

**To set sequence properties**

1. Within the Track View, pick the sequence in question and click the **Edit Sequence** [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-sequence-props.md) icon.

1. The **Sequence Properties** dialog box lets you set the properties below.
**Scene Properties**

| Property | Description | When to use |
| --- | --- | --- |
| **Autostart** | Plays the scene when the game starts. | Testing only. A scene that must always play at game start should use triggers instead. |
| **NoSeek** | Blocks random seeks within the scene, such as jumping to a given time. | |
| **Cut-Scene** | Turns on a set of scene options: **Non-Skippable** sets the `IAnimSequence::eSeqFlags_NoAbort` bit flag to `1`, giving the UI a way to mark whether the sequence can be skipped (your game code must supply the input handling and logic that skips it; read the sequence's bit flags in C++ with `IAnimSequence::GetFlags()`); **Disable Player** turns the player off, which every camera-controlled scene needs; **Disable Sound** silences every sound outside the scene. | Required for every camera-controlled scene. |
| **Update Movie System First** | Swaps the update order; normally the movie system updates after the entity system. | Fixes entities attached to bones that trail their parent's movement, which usually happens when the parent locator's position is animated in the Track View. |
| **Timing** | Sets the sequence's **Start Time** and **End Time**. | |
| **Display Start/End Time As:** | Shows the start and end times as **Frames** or **Seconds**. Only the display changes; times are always stored in seconds. | |
| **Out of Range** | What movie time does after the sequence ends: **Once** keeps running past the end, **Constant** holds at the end, **Loop** returns to the start. | |
| **Move/Scale Keys** | Stretches or compresses animation curves along the timeline when the start or end time changes. | Lengthening or shortening a sequence while the animations slow down or speed up to cover the same share of the timeline. |

1. Once you're finished, click **OK**.
