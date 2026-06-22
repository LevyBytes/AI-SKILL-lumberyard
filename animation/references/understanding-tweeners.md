# Understanding Tweeners, Supported Tweener Easing Types, Ui Animation Editor, Using The Curve Editor In The Ui Animation Editor ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Understanding Tweeners; Supported Tweener Easing Types; UI Animation Editor; Using the Curve Editor in the UI Animation Editor\.; Editing Animation Data; Playing Animation Sequences; Recording Animation Data; Using the Track Editor; Using the Node Pane.

## Understanding Tweeners

### Understanding Tweeners

A *tweener* fills in the transition between two images, so it reads as a smooth progression from one frame to the next. In its plainest form, a tweener makes a linear transition. Take a circle that begins at the top of the screen and finishes at the bottom: it moves at one steady, unchanging pace between the two spots, much like something carried along a conveyor belt. To imitate gravity, reach for a quadratic tweener, which starts off accelerating gently and then ramps up sharply toward the end — like dropping an object that does not bounce.

For simulating bounce or elasticity, the bounce and elastic tweeners give you room to maneuver. The animation below demonstrates a bouncing tweener. The ball begins off screen and settles at the bottom, appearing to bounce somewhere between the first and last frames.

![[Ball with bouncing tweener from off-screen to the bottom of the UI screen]]

Tweeners apply to more than just position. The animation below pairs a linear tweener on opacity with a bouncing tweener on scale.

![[Linear tweener for opacity (transparent to opaque) and bouncing tweener for scale (small to large)]]

There is a lot you can tune on a tweener. Parameters let you change properties like duration, the delay before it starts, how many times it plays, whether it runs from the given value to the current one or the reverse, and more.

To learn what parameters exist and how to apply them, see [Tweener Supported Components](ui-animating-tweener-components.md). You can likewise [create a timeline](ui-animating-tweener-timeline.md) to string animations together using different tween types.

## Supported Tweener Easing Types

### Supported Tweener Easing Types

The simplest way to picture Scripted Entity Tweener easing types is to plot them on a graph of position against time. You can read the resulting line as speed, even if that is not strictly what it represents.

Real-world objects seldom move uniformly. A rocket lifting off the ground builds momentum slowly at first, then accelerates hard as it climbs toward the sky; charted on a position-versus-time graph, that motion would resemble a quartic or quintic easing-in function. Picture instead a bouncy ball let go from some height: it speeds up toward the floor and strikes it at a given velocity, rebounds upward at that same velocity, slows as it nears the peak of its arc, and then gravity hauls it back down for another bounce; on a position-versus-time graph that resembles the bounce easing-out function.

The [tweener ease methods](ui-animating-tweener-parameters.md#ui-animating-tweener-easemethod) that Lumberyard supports work as [easing in, easing out, and easing in-out](ui-animating-tweener-parameters.md#ui-animating-tweener-easetype) functions (ease type).

**Note**
The images that follow are taken from .

**Linear**
No easing in or out at all. Nothing accelerates or decelerates. Movement stays constant, like a conveyor belt running.

![[Linear easing function]]

**Quadratic**
The easing-in function begins from zero velocity and then speeds up.
The easing-out function begins at some velocity and slows to zero.
The easing-in-out function begins at zero velocity, accelerates to the midpoint, and then slows back to zero.
The graphs below depict quadratic ease in, quadratic ease out, and quadratic ease in-out functions.

![[Quadratic easing in, out, and in-out functions]]

**Cubic**
Resembles quadratic but with a steeper curve, meaning a gentler rate of acceleration or deceleration up front followed by a swift one.
The graphs below depict cubic ease in, cubic ease out, and cubic ease in-out functions.

![[Cubic easing in, out, and in-out functions]]

**Quart**
Resembles cubic but with an even gentler rate of acceleration or deceleration followed by an even quicker one.
The graphs below depict quartic ease in, quartic ease out, and quartic ease in-out functions.

![[Quartic easing in, out, and in-out functions]]

**Quint**
Resembles quart but with an even gentler rate of acceleration or deceleration followed by an even quicker one.
The graphs below depict quintic ease in, quintic ease out, and quintic ease in-out functions.

![[Quintic easing in, out, and in-out functions]]

**Sine**
Built on a sine or cosine function. Eases in or out gently, holding a nearly steady speed much like the linear function.
The graphs below depict sinusoidal ease in, sinusoidal ease out, and sinusoidal ease in-out functions.

![[Sinusoidal easing in, out, and in-out functions]]

**Exponential**
Resembles cubic.
The graphs below depict exponential ease in, exponential ease out, and exponential ease in-out functions.

![[Exponential easing in, out, and in-out functions]]

**Circular**
Built on the equation for half a circle. The graph in the image below is stretched vertically so you can make out how it traces part of a circle.
The graphs below depict circular ease in, circular ease out, and circular ease in-out functions.

![[Circular easing in, out, and in-out functions]]

**Elastic**
Think of an elastic easing-out function as a plucked guitar string. The string oscillates up and down with shrinking frequency until it settles. Easing in is that same motion run in reverse.
The graphs below depict elastic ease in, elastic ease out, and elastic ease in-out functions.

![[Elastic easing in, out, and in-out functions]]

**Back**
Picture a back easing-in function as a toy car dragged backward to wind up its springs and then let go.
The graphs below depict back ease in, back ease out, and back ease in-out functions.

![[Back easing in, out, and in-out functions]]

**Bounce**
Portrays a bouncing motion. A rubber ball dropped from height, for instance, follows a bounce easing-out function as it bounces and finally settles.
The graphs below depict bounce ease in, bounce ease out, and bounce ease in out functions.

![[Bounce easing in, out, and in-out functions]]

## UI Animation Editor

### UI Animation Editor

Animation sequences let you bring your game's UI elements to life. A single UI canvas can hold many named animation sequences.

These are the features of the UI **Animation Editor**:
+ **Menu** – Operations for creating new animation sequences and switching between the **Track Editor** and **Curve Editor**.
+ **Toolbar** – Tools for the editing and playback of animations. The **Curve Editor** displays an additional toolbar at the top of the pane.
+ **Node pane** – Area for showing the active sequence and all of the elements that it is animating. A track for each animated property appears underneath the related element.
+ **Editor pane** – Area for either the **Track Editor**, the **Curve Editor**, or both.

**To show the **Animation Editor** if it is not already visible**
+ From the [**UI Editor**](ui-editor-using.md) menu, choose **View**, **Animation Editor**.
![[Image NOT FOUND]]

Building an animation sequence starts with creating a new sequence, attaching one or more UI elements to it, and then recording the edits you make to those element(s) — and that recording is the animation sequence. From there you can refine the sequence(s) inside the **Animation Editor**. The sections that follow go into these processes in more depth.

## Using the Curve Editor in the UI Animation Editor\.

### Using the **Curve Editor** in the UI Animation Editor.

The ****Curve Editor**** presents animations in the form of function curves. The curves on each track stand for the animation of a property value (anchor, offset, color, or any UI-element property).

**The elements of a curve**

1. Curve or spline

1. Spline key

1. Tangent handles

![[Example elements of a curve in the Curve Editor.]]

The shape of the curve traces how the value moves between keyframes. When the value runs in a straight line from one keyframe to the next (linear), the transitions between keyframes come out abrupt rather than smooth. The default curve makes the value ease in and ease out gently. Every key carries an in tangent and an out tangent. Toolbar icons let you flip the tangents to auto, zero, step, or linear depending on the look you are after, and you can drag the tangent handles by hand as well.

Animation tracks are recorded with a smooth transition by default. The buttons in the toolbar atop the ****Curve Editor**** let you alter how the curves behave to either side of the selected key. Spline keys can also be dragged to a new spot on the timeline.

**To display the **Curve Editor****
+ In the **UI Animation** editor, choose **View**, ****Curve Editor**** or **View**, **Both**.

**To zoom in or out**
+ Scroll the mouse wheel

**To pan the view**
+ With the mouse in the ****Curve Editor****, drag using the middle mouse button

**To adjust a spline key**

1. From the **Node Pane**, select a track. The track's curves then show up in the ****Curve Editor****.

1. In the ****Curve Editor****, select a spline key.

1. Do one or more of the following:
   + Drag the spline key to a different point on the timeline.
   + Use the toolbar buttons to select a preset: auto, zero, step, or linear.

You can select several spline keys and edit them together. With them selected, moving the whole group at once, adjusting their in and out tangents, and the like all become possible.

**To select multiple spline keys**
+ In the ****Curve Editor****, drag a selection box over all the spline keys you want to select.

**To edit multiple elements at once**

1. From the **Animation Editor**'s node pane, select the track holding the subtracks you want to edit.

1. Drag a selection box over the spline keys that you want to select.

1. Drag spline keys to edit their position.

## Editing Animation Data

### Editing Animation Data

Once your sequence(s) exist and you have recorded animation data into them, the **Node Pane**, **Track Editor**, and **Curve Editor** within the **Animation Editor** let you reshape those sequences.
+ The **Node Pane** is where you add UI elements to an animation sequence or take them away, edit sequences, and handle keys. For more, see [Using the Node Pane](ui-animation-using-node-pane.md).
+ The **Track Editor** is where you bound your animation preview, work with keys, and reshape your animation's timeline. For more, see [Using the Track Editor](ui-animation-track-editor.md).
+ The **Curve Editor** is where you adjust splines to reshape how transitions between keys behave. For more, see [Using the **Curve Editor** in the UI Animation Editor.](ui-animation-curve-editor.md).

Use the toolbar to pick which sequence you want to display and edit.

**To select an animation sequence to edit**
+ In **Animation Editor**, choose the arrow beside the current sequence's name on the toolbar to bring up a list of the active sequences you can edit.
![[Image NOT FOUND]]

**Topics**
+ [Using the Node Pane](ui-animation-using-node-pane.md)
+ [Using the Track Editor](ui-animation-track-editor.md)
+ [Using the **Curve Editor** in the UI Animation Editor.](ui-animation-curve-editor.md)

## Playing Animation Sequences

### Playing Animation Sequences

Playing the animation back in the **Animation Editor** lets you preview how it will appear in your game. As the animation sequence plays, the UI elements over in the **UI Editor** animate along with it.

**To control playback of animation in the UI Editor**
+ Within the **Play** toolbar of the **Animation Editor**, reach for the **Play**, **Pause**, **Stop**, **Go to start of sequence**, and **Go to end of sequence** buttons.

## Recording Animation Data

### Recording Animation Data

Recording animation generally breaks down into three steps:

1. Create a new animation sequence.

1. Add a UI element to that sequence.

1. Turn on animation recording to capture changes in the element properties.

Adding a UI element brings a node into the sequence as well. From then on, whenever you enter record mode, a track is added to your animation automatically for every change you make to that UI element — you never have to add tracks by hand. For more, see [Using the Node Pane](ui-animation-using-node-pane.md).

A new animation sequence can be created from the **Animation Editor** menu or its toolbar.

**To create a new animation sequence**
In the [**Animation Editor**](ui-animation.md), do one of the following:
+ From the **Sequence** menu, choose **New Sequence**.
+ Click the **Add Sequence** icon on the toolbar.

**To add a UI element to the sequence**

1. From the [**UI Editor**](ui-editor-using.md), select the UI element you want to animate.

1. Over in the **Animation Editor**, right-click the sequence you created and choose **Add Selected UI Element(s)**.

**To record an animation sequence**

1. On the **Animation Editor** toolbar, click the **Record** icon.

1. Within the **UI Editor**, use either the **Properties** pane or the viewport pane to alter the selected UI element.

1. Once every change is made, click the **Stop** icon on the **Animation Editor** toolbar.

**Note**
As of the current release, not every component property is recordable. Enumerated values, such as an image component's image type, for example, cannot be animated.

Once a track is recorded, it shows up beneath its UI element. Your current animation sequences are listed in the node pane. For more on the **Node Pane**, see [Using the Node Pane](ui-animation-using-node-pane.md)

## Using the Track Editor

### Using the Track Editor

Every track that belongs to the animation sequence you currently have open is shown in the **Track Editor**. From this view you can:
+ Move, delete, copy, and paste keys
+ Change the timeline of the animation
+ Control the animation preview range

**To display the Track Editor**
+ Inside the [**Animation Editor**](ui-animation.md), pick **View**, **Track Editor**, or alternatively **View**, **Both**.

**To zoom in or out**
+ Scroll the mouse wheel

**To pan the view**
+ Hold the middle mouse button down and drag while your cursor sits in the **Track Editor**

**Topics**
+ [Working with Keys in the Track Editor](#ui-animation-track-editor-keys)
+ [Moving the Play or Record Point in the Track Editor](#ui-animation-track-editor-play-record)
+ [Previewing in the Track Editor](#ui-animation-track-editor-preview)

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

A vertical magenta slider on the timeline marks where the sequence's play or record point sits. As you move it, the UI element properties in the [**Animation Editor**](ui-animation.md) update to whatever values the animation tracks specify at that moment.

**To move the play or record point in the Track Editor**
+ Click or drag the vertical magenta slider in the timeline.

### Previewing in the Track Editor

Across its top edge, the **Track Editor** carries a timeline. Click the **Play** button to run the whole animation at normal speed and preview it. To change the preview speed, click the arrow next to the play button and pick 2, 1, ½, ¼, or ⅛. You can also confine the preview, while it runs, to one particular span of time.

**To limit play preview in the Track Editor**

1. Right-click in the timeline at the point where you want your preview span to begin; a red triangle marks it.

1. Right-click again in the timeline where you want the preview span to end, marking that spot with a red triangle.

1. Press the **Play** button to watch the animation within the span you defined.

**Note**
Previewing an animation or dragging the playback position along the timeline shifts the UI elements over in the **UI Editor**. So if you save the canvas afterward, those UI elements are stored in that shifted position.
Before saving the canvas, move the timeline back or preview a different sequence so the UI elements sit where you want them to load.

## Using the Node Pane

### Using the Node Pane

Within the [Animation Editor](ui-animation.md), the **Node Pane** lists every node found in the animation sequence you have selected. Although they stand for different parts of the sequence, each entry in the **Node Pane** counts as a node. The **Node Pane** is where you add or remove UI element nodes. After you record a track, its track node shows up under the matching UI element.

At the top level sits the animation sequence node, which holds a list of its UI element nodes. Each of those UI element nodes in turn holds a list of its track nodes.

1. **Animation Sequence** node

1. **UI Element** nodes

1. **Track** nodes

![Image not found]

**To add a new UI element node**

1. Within the [**UI Editor**](ui-editor-using.md), pick one or more elements.

1. Back in the **Animation Editor**, right-click anywhere in the node pane and pick **Add Selected UI Element(s)**.

**To remove a UI element node**
+ In the **Animation Editor**'s node pane, right-click the element node and choose **Delete**.

**To edit a track**

1. Within the **Animation Editor**'s node pane, click a track node to select it.

1. Right-click that track node and pick any of these:
   + **Copy Keys**
   + **Copy Selected Keys**
   + **Paste Keys**
   + **Disable the track**

The **Edit Sequence** tool is another way to adjust the sequence's properties directly. Through it you can set things like the start and end time, whether the sequence loops, and more.

**To open the Edit Sequence tool**
+ In the **Animation Editor**, click the **Edit Sequence** icon.

![Image not found]
