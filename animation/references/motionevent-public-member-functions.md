# Motionevent Public Member Functions, Animation Editor File Types

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: MotionEvent Public Member Functions; Animation Editor File Types.

## MotionEvent Public Member Functions

### MotionEvent Public Member Functions

The public member functions below belong to the `MotionEvent` class.

**Topics**
+ [MotionEvent](#char-animation-editor-custom-events-parameters-motionevent)
+ [SetStartTime](#char-animation-editor-custom-events-parameters-setstarttime)
+ [SetEndTime](#char-animation-editor-custom-events-parameters-setendtime)
+ [GetStartTime](#char-animation-editor-custom-events-parameters-getstarttime)
+ [GetEndTime](#char-animation-editor-custom-events-parameters-getendtime)
+ [GetIsTickEvent](#char-animation-editor-custom-events-parameters-getistickevent)
+ [ConvertToTickEvent](#char-animation-editor-custom-events-parameters-converttotickevent)
+ [GetIsSyncEvent](#char-animation-editor-custom-events-parameters-getissyncevent)
+ [SetIsSyncEvent](#char-animation-editor-custom-events-parameters-setissyncevent)
+ [HashForSyncing](#char-animation-editor-custom-events-parameters-hashforsyncing)

### MotionEvent

Reach for the `MotionEvent` function to fire an event at one precise moment (a tick event) or across a given time range (a range event). The data the event emits can be supplied through pointers or datasets.

**Syntax**

```
MotionEvent (float timeValue, EventDataPtr &&data)
```

Creates a tick event and uses a data pointer.

****

| Parameter | Description |
| --- | --- |
| timeValue | The time value, in seconds, when the motion event should occur. |
| data | The values to emit when the event is triggered. |

**Syntax**

```
MotionEvent (float startTimeValue, float endTimeValue, EventDataPtr &&data)
```

Creates a ranged event and uses a data pointer.

****

| `Parameter` | Description |
| --- | --- |
| startTimeValue | The start time value, in seconds, when the motion event should start. |
| endTimeValue | The end time value, in seconds, when the motion event should end. When equal to the start time value, a start event is triggered, but no end event occurs. |
| data | The values to emit when the event is triggered. |

**Syntax**

```
MotionEvent (float timeValue, EventDataSet &&datas)
```

Creates a tick event and uses a dataset.

****

| Parameter | Description |
| --- | --- |
| timeValue | The time value, in seconds, when the motion event should occur. |
| datas | The values to emit when the event is triggered. |

**Syntax**

```
MotionEvent (float startTimeValue, float endTimeValue, EventDataSet &&datas)
```

Creates a ranged event and uses a dataset.

****

| `Parameter` | Description |
| --- | --- |
| startTimeValue | The start time value, in seconds, when the motion event should start. |
| endTimeValue | The end time value, in seconds, when the motion event should end. When equal to the start time value, a start event is triggered, but no end event occurs. |
| datas | The values to emit when the event is triggered. |

### SetStartTime

Sets the event's start time value, marking when the event ought to be processed.

**Syntax**

```
void SetStartTime (float timeValue)
```

### SetEndTime

Sets the event's end time value, marking when the event ought to be processed.

**Syntax**

```
void SetEndTime (float timeValue)
```

### GetStartTime

Gets this event's start time value, marking when the event ought to run.

**Syntax**

```
float GetStartTime () const
```

### GetEndTime

Gets this event's end time value, marking when the event ought to stop.

**Syntax**

```
float GetEndTime () const
```

### GetIsTickEvent

Reports whether this is a tick event.

**Syntax**

```
bool GetIsTickEvent () const
```

### ConvertToTickEvent

Turns this event into a tick event.

**Syntax**

```
void ConvertToTickEvent ()
```

### GetIsSyncEvent

Reports whether this event is a sync event.

**Syntax**

```
bool GetIsSyncEvent () const
```

### SetIsSyncEvent

Sets whether this event is a sync event.

**Syntax**

```
void SetIsSyncEvent (bool newValue)
```

### HashForSyncing

Produces a hash on a motion's sync track.

**Syntax**

```
size_t HashForSyncing (bool isMirror) const
```

For the `MotionEvent` class source code, see `lumberyard_version\dev\Gems\EMotionFX\Code\EMotionFX\Source\MotionEvent.*`.

## Animation Editor File Types

### Animation Editor File Types

As you bring `.fbx` files in from your DCC into Lumberyard Editor, Asset Processor produces the files you'll use within the **Animation Editor**. The walkthrough below illustrates how these file types come to be created and modified. For more on processing files for characters and animations, see [Customize FBX asset export with FBX Settings](fbx-intro.md).

![[See an overview of how Animation Editor files are created and processed in Lumberyard.]](animation-editor-asset-processor-files.png)

These are the file types the **Animation Editor** uses:

### Files Types

As `.fbx` files are imported into Lumberyard, Asset Processor produces these file types for the **Animation Editor**:
+ `.actor` files appear whenever the `.fbx` file carries at least one bone. Your character's skinned mesh is what you'll want as your `.actor` file, since the `.actor` file is the character that shows the animation.
+ `.motion` files appear whenever a boned `.fbx` file carries at least one keyframe. If animation keyframes exist in your `.fbx` file, a `.motion` file results. Your `.motion` files hold the animations you add to a motion set before building your animation graph.
+ `.mtl` files appear whenever the `.fbx` file carries at least one material, which holds for most DCC tools. Should you edit the material in the **Material Editor**, the `.mtl` file stops being a child of the `.fbx` file and instead sits as a sibling in the `.fbx` file's source directory. Further edits to the `.mtl` file are possible through a text editor or the **Material Editor**.

Whenever a `.motion` file gets created, an `.actor` file is created right along with it. Typically the `.actor` file you'll reach for in the **Animation Editor** is your DCC's exported bind-pose skinned mesh. Stay aware of which skinned mesh is destined to serve as your `.actor` file inside the editor. Heading into the **FBX Settings** tool lets you delete whichever actor files are surplus.

### File Types Required for Animation Graphs

As you build an animation graph in the **Animation Editor**, that graph must include these files:
+ `.actor`
+ `.motion`
+ `.motionset`
+ `.animgraph`

### Saving Animation Editor Files

When you save your project inside the **Animation Editor**, a `.workspace` file is produced. The workspace captures the actor, motion, motion set and animation graphs currently in play. Reopening a workspace has the **Animation Editor** load those files so you can resume right where you stopped.

**To save your workspace**
+ In the **Animation Editor**, choose **File**, and then choose one of the following:
  + **Save Workspace**
  + **Save Workspace As**

As `.actor` and `.motion` files are saved, the **Animation Editor** writes an `.assetinfo` file beside the source `.fbx` file. Within that `.assetinfo` file live the configuration and settings tied to those `.actor` and `.motion` files.

For `.actor` files, the saved settings cover the actor name, motion extraction node, excluded bounds, collision mesh setup, and mirror setup.

For `.motion` files, the saved settings cover the motion extraction capture height option and motion events.

**To save `.actor` and `.motion` files:**
+ In the **Animation Editor**, do one of the following:
  + Click **Save All** to saves any changes made to the `.actor`, `.motion`, `.motionset`, and `.animgraph` files. A dialog box prompts you to choose which files to save.
  + Click **Save Workspace** to saves your current workspace. If you don't have a workspace saved, a dialog box appears so that you can name your workspace and save it to your preferred directory.
  + Click **Save Workspace As** to saves your workspace with a different name or to another directory.
  + To save motion files individually, click the save icon in the **Motions** pane.
  + To save actor files individually, click the save icon in the **Actor Manager** pane.
