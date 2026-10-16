# Using the Curve Editor in the UI Animation Editor\.

<a id="source-using-the-curve-editor-in-the-ui-animation-editor"></a> <a id="source-using-the-curve-editor-in-the-ui-animation-editor-1"></a>

The ****Curve Editor**** presents animations in the form of function curves. The curves on each track stand for the animation of a property value (anchor, offset, color, or any UI-element property).

**The elements of a curve**

1. Curve or spline

1. Spline key

1. Tangent handles

Illustration: Example elements of a curve in the Curve Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animation-curve-editor.md)).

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
