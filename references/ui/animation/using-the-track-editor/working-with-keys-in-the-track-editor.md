# Using the Track Editor: Using the Track Editor, Working with Keys in the Track Editor, Moving the Play or Record Point in the Track Editor

<a id="source-using-the-track-editor"></a> <a id="source-using-the-track-editor-1"></a> <a id="source-working-with-keys-in-the-track-editor"></a> <a id="source-moving-the-play-or-record-point-in-the-track-editor"></a>

Every track that belongs to the animation sequence you currently have open is shown in the **Track Editor**. From this view you can:
+ Move, delete, copy, and paste keys
+ Change the timeline of the animation
+ Control the animation preview range

**To display the Track Editor**
+ Inside the [**Animation Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animation.md), pick **View**, **Track Editor**, or alternatively **View**, **Both**.

**To zoom in or out**
+ Scroll the mouse wheel

**To pan the view**
+ Hold the middle mouse button down and drag while your cursor sits in the **Track Editor**

**Topics**
+ [Working with Keys in the Track Editor](working-with-keys-in-the-track-editor.md)
+ [Moving the Play or Record Point in the Track Editor](working-with-keys-in-the-track-editor.md)
+ [Previewing in the Track Editor](previewing-in-the-track-editor.md)

### Working with Keys in the Track Editor

Key values get captured for you automatically as you build an animation. The **Track Editor** lets you reposition, remove, copy, and paste those keys. On the timeline of each track, a key shows up as a green circle.

**To move a key**
+ Grab a key and drag it to whatever time you want along the timeline.

**To constrain movement to time only**
+ Keep **Shift** held while dragging the key to its new time on the timeline.

**To scale the selected keyframes while moving a key**
+ Keep **Alt** held while dragging the key to its new time on the timeline.

**To delete a key**
+ Right-click a key, then click **Delete**.

**To copy a key**
+ Right-click a key, then click **Copy**.

**To paste a key**
+ Right-click in the timeline and choose **Paste**. Drag the key to the spot you want on the timeline, then click to drop it.

A range of tools sits in the **Track Editor**'s toolbar to speed up how you edit tracks. Hover over any icon and its tooltip appears.

A few of the toolbar functions only work once you have several keys selected.

**To select multiple keys**
+ Within the **Track Editor**, drag a box to grab several keys at once. Keys you select turn into white circles.

The Track Editor toolbar also handles selecting, moving, and snapping keys. As you move keys, you can have them snap to other keys, to frames, or to second ticks.

**Working with Keys in the Track Editor Toolbar**

| Toolbar icon | Function |
| --- | --- |
| Go to previous key | Selects the key directly before the currently selected key. |
| Go to next key | Selects the key directly after the currently selected key. |
| Slide keys | Shifts the selected key plus everything after it to a new timeline spot, keeping the original gaps between them. |
| Move keys | Relocates only the selected key(s) to a new timeline position, leaving the rest untouched. |
| Scale keys | Available only with several keys selected; widens or narrows the gap between them proportionally. |
| Magnet Snapping | As you approach keys in other tracks, marks the snap candidate with a red circle while still letting you drop the key anywhere. |
| Frame Snapping | Snaps to frames. |
| Tick Snapping | Snaps to second ticks. |

### Moving the Play or Record Point in the Track Editor

A vertical magenta slider on the timeline marks where the sequence's play or record point sits. As you move it, the UI element properties in the [**Animation Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animation.md) update to whatever values the animation tracks specify at that moment.

**To move the play or record point in the Track Editor**
+ Click or drag the vertical magenta slider in the timeline.
