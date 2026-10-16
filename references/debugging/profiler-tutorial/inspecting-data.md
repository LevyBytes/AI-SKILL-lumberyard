# Profiler Tutorial: Inspecting Data, Playing Back Data

<a id="source-inspecting-data"></a> <a id="source-playing-back-data"></a>

Profiler lets you go through the data you've captured.

**To inspect captured data**

1. In Profiler, click **File**, **Open Data**, or press **Ctrl+O**:
Illustration: Open Data ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

1. Browse to the `.drl` file holding your saved data and open it.

On its main screen, Profiler lays out the system-information channels at a glance. The file behind this example holds 1162 frames of data:
Illustration: Profiler main screen ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

Use this main view to spot anomalies across channels or to survey particular areas of interest from a high level.

On opening the main window, the scroll box at the bottom sits to the right because playback halted at the end of the captured data.

Note the red vertical line over on the right.

1. Click within the window's channels area.
Illustration: Click the window ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

The red vertical line jumps to your click point, and the frame indicator reports the line's new spot. This red line — the *scrubber* — can be dropped on whichever frame you'd like to study closely. For finer placement of the scrubber, type a number into the **Frame** indicator.
Illustration: Frame indicator ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

The scrubber shifts to match.

1. To pull up detailed information on the frame the scrubber sits on, click the **Detailed Profiling Information** icon next to whichever profiler instance's data you want:
Illustration: Detailed Profiling Information ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

A detail window opens with the Profiler instance's information.
Illustration: Detail window ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

Because each profiler lays out its details differently, those detail windows can vary in appearance. For information on system-specific detail windows in Profiler, see [Using Profiler for Networking](../../networking/using-profiler-for-networking/prerequisites.md), [Using the Profiler for CPU Usage](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-cpu.md), and [Using Profiler for VRAM](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-vram.md).

1. Head back to capture mode from inspection mode by clicking the **LIVE** tab.
Illustration: Click LIVE to return to capture mode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

### Playing Back Data

A portion of your captured data can be marked off and played back.

You'll have noticed that the first time you moved the scrubber, a yellow vertical line showed up on the right at the data's end:

Illustration: Yellow marker at the end ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

That yellow marker can be moved and sets the end of the playback range you want. It defaults to the data's end but the red scrubber may hide it.

1. Scroll the window fully left, to where the capture range begins.
Illustration: Yellow marker at beginning ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

A yellow marker now appears at the data's start as well. These two yellow markers — which default to the beginning and end of the capture range — let you fence playback off to the stretch of data you're interested in. You'll put them to use shortly.

With a large number of frames (as here), the opening view won't display every frame by default.

1. View all frames together by clicking the **Frame Count Selector**, which sets how many frames are visible, and choosing **All frames**:
Illustration: Choose all frames ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

The full span of captured data is now visible, with the yellow markers bracketing the start and end:
Illustration: All frames ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

1. Drag both yellow markers onto the stretch of data you'd like to play back. Where the scrubber sits doesn't matter for now.
Illustration:  ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

1. Hit **Play** to begin playback:
Illustration: Play recorded data ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

During playback the scrubber travels from the first yellow marker to the second, then loops back to the first.

A few things worth remembering:
   + Should playback run too quickly (60 is the default), use the **Playback Speed** option to set it anywhere from 1 through 60.
   + Clicking somewhere in the playback window mid-playback halts playback and drops the scrubber on your click point.
   + You can park the scrubber on a frame of interest and click a profiler instance's detail button to bring up that frame's detail window.
   + For added convenience and visibility, keep the profiler instance detail window open so its data updates as the scrubber loops between markers.
Illustration: Detail window and main window open ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

1. Hit **Stop** to halt playback.


Prerequisites: [owning section or bus context](registering-your-application.md).
