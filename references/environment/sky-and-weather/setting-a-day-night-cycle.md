# Setting a Day\-Night Cycle: Setting a Day\-Night Cycle, Setting a Day-Night Cycle

<a id="source-setting-a-day-night-cycle"></a> <a id="source-setting-a-day-night-cycle-1"></a>

The Time of Day Editor lets you schedule how environment parameters change over time so they imitate a day-night lighting cycle. It works off a 24-hour timeline graph plus a recording function that saves the shifting environment parameter values into an XML file.

Whatever environment parameter values you alter in the **Parameters** panel of the **Time of Day Editor** apply to the time currently selected.

The Time of Day graph plots how the selected parameter changes over time. Changing a parameter value updates the graph curve at the currently selected time. You can also reshape the curve directly by dragging it up or down between the keyframe points. Yellow dots mark the keyframe points. Add new keyframe points by double-clicking the curve; delete existing ones by double-clicking the keyframes (the yellow dots) themselves. For times falling between keyframe points, Lumberyard interpolates the parameter values.

**Example**
Below is a sample graph from the **Time of Day Editor**.

Illustration: Use the Time of Day Editor to manage a day and night cycle for your game in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sky-tod-day-night-cycle.md)).

**To configure a day-night cycle**

1. From Lumberyard Editor, open **Tools**, **Other**, **Time Of Day**.

1. Within the **Parameters** pane, set the parameter value for each cycle you intend to build, then do the following:

1. Click the red button to begin recording.

1. In the **Time of Day Tasks** pane, beneath **Time**, set **Current Time** to apply the parameter value. The graph then shows the new value at that time.

1. Define another parameter-value-and-current-time pair. Repeat as often as needed to get a believable change over time for the parameter.

1. Click the red button to halt recording.

1. In the **Time of Day Tasks** pane, carry out the tasks below as needed to export, import, and play a time-of-day (day–night) cycle.

   | Parameter | Description |
   | --- | --- |
   | **Import From File** | Loads cycle settings from an `.xml` file. |
   | **Export To File** | Saves cycle settings to an `.xml` file. |
   | **Reset Values** | Returns every parameter to its default. |
   | **Expand All** | Expands every parameter. |
   | **Collapse All** | Collapses every parameter. |
   | **Current Time** | The time shown in the **Time of Day** editor. |
   | **Start Time** | The time of day when the game starts, which is separate from the current time. |
   | **End Time** | The time of day when the game ends. An end time of `23.59` wraps around and starts the next cycle once the day is over. |
   | **Play Speed** | How fast time advances through the cycle. |
   | **Play** | Starts or resumes cycle playback in the **Time of Day** editor; when the current time lies outside the start and end times, playback begins at the start time. |
   | **Stop** | Stops cycle playback in the **Time of Day** editor. |
   | **Force Sky Update** | Recalculates sky lighting every frame. When cleared, the work spreads over several frames, so changes can take a while to show. |

1. Close the **Time of Day** editor.
