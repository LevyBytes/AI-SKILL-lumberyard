# Using Animation Curves

<a id="source-using-animation-curves-track-view-editor-toolbars-radial-blur-node-component-entities-and-component-nodes-"></a> <a id="source-overview"></a> <a id="source-using-animation-curves"></a> <a id="source-using-animation-curves-1"></a>

The **Curve Editor** renders animations as function curves. Every track's curves trace how one property value animates — anchor, offset, color, or any property on a UI element.

**To open the **Curve Editor****

1. Do one of the following:
   + In the Track View, choose **View**, **Curve Editor**.
   + In the **View** toolbar, choose the **Curve Editor** icon Illustration: Curve editor button ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-track-view-editor-animation-curves.md))..

1. Pick a keyframe on the timeline to bring it up in the **Curve Editor**.

**Note**
If you'd rather reach both tools at once, the Track View and **Curve Editor** can stay open together.

A curve breaks down into these three parts:

1. Curve or spline.

1. Keys on the curve/spline.

1. Tangent handles for the keys.

**To edit elements in a curve**

1. Pick a key to bring up its tangent handles, then drag the boxes on the keys or the tips of the tangent handles — unify tangents and automatic tangents included — to reshape them.

1. As you move keyframes, hold **Shift** to lock the motion to time alone.

1. Hold **Alt** to scale the chosen keyframes around the playhead's position.

The curve's path shows how the value travels between keyframes. Should the value run straight from one keyframe to the next (linear), the transitions between keyframes lose their smoothness. The default curve eases the value smoothly in and out. An in tangent plus an out tangent belong to each key. Whichever effect you're chasing, the toolbar icons flip the tangents to auto, zero, step, or linear, and you can also drag the tangent handles by hand.

Out of the box, animation tracks record with a smooth transition. To reshape a curve's behavior to either side of your chosen key, work the buttons along the top of the **Curve Editor** toolbar; spline keys can also be dragged to a new spot on the timeline.

Below are some tips for working in the **Curve Editor**:
+ Scroll the mouse wheel to push the zoom in or pull it out
+ Hold and drag the middle mouse wheel to pan around
+ Drag a box across several spline keys to grab them at once
+

**To adjust a spline key**

1. Within the **Node Pane**, pick a track. That track's curves come up in the **Curve Editor**.

1. Within the **Curve Editor**, pick a spline key.

1. Do one of the following:
     + Drag the spline key to a different point on the timeline.
     + Use the toolbar buttons to select a preset: auto, zero, step, or linear.
+

**To edit multiple elements at once**

1. Within the **Node** browser, pick the parent track or sub-track.

1. Drag the spline key to a different point on the timeline.

1. Use the toolbar buttons to select a preset: auto, zero, step, or linear.
