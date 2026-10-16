# Animating Depth of Field: Animating Depth of Field

<a id="source-animating-depth-of-field"></a> <a id="source-animating-depth-of-field-1"></a>

Camera focus — depth of field (DoF) — lends scenes realism by mimicking how an actual camera behaves. A broad DoF holds the whole scene sharp, while a shallow DoF keeps only objects at one chosen distance from the camera crisp.

Below are the guidelines and best practices for dialing in camera focus:
+ Hold your characters sharp at all times.
+ Move focus in a slow, measured way.
+ Go easy with camera focus
+ Steer DoF away from distant scenes. It shines when it separates a close subject from its background.
+ Let your own eyes focus across various distances and notice what reads sharp versus blurred. Your thumb makes a handy reference. That gives you a feel for how the scene ought to look.

DoF renders only under the single view pane layout — the default — in the Lumberyard Editor viewport. Run a multiple view pane layout with the sequence camera outside the active pane, and DoF won't render. To handle that, do the following.

**To set the viewport for a single view pane layout**

1. From Lumberyard Editor, right-click the **Perspective** title bar in the viewport and pick **Configure Layout**

1. Within the **Layout Configuration** dialog box, choose the single view pane, then click **OK**.

1. Right-click the **Perspective** title bar once more and pick **Sequence Camera**.

**To add a Depth of Field node**

1. Inside the Track View, pick or create whichever sequence you want.

1. From the node browser, right-click the **Director** node or any **Camera** node and choose **Add Depth of Field Node**.

**Camera** nodes win out over the **Director** node. Reach for the **Director** DoF node when the same DoF setup should cover several cameras. Most of the time, though, giving each camera its own DoF setup buys you tighter control.

Add as many keys as you like, and lean on the ****Curve Editor**** to refine how DoF settings shift over time.

For more information, see [Using Animation Curves](using-animation-curves.md).
