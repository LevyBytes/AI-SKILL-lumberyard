# Using the Gradient Editor: Using the Gradient Editor, Gradient Editor UI Options, Working with Color Gradients

<a id="source-using-the-gradient-editor"></a> <a id="source-using-the-gradient-editor-1"></a> <a id="source-gradient-editor-ui-options"></a> <a id="source-working-with-color-gradients"></a>

Reach for the **Gradient Editor** to lay color ranges onto an emitter and to set up extra subparameters.

**To use the Gradient Editor**

1. From Lumberyard Editor, open **Tools**, **Particle Editor**.

1. Within the **Libraries** panel, pick an emitter.

1. Within the **Attributes** panel, under **Particles**, expand **Color**.

1. Click the color swatch next to the **Strength Over Emitter Lifetime** or **Strength Over Particle Lifetime** parameter.

### Gradient Editor UI Options

These elements make up the **Gradient Editor**:
+ **Location** – Sets the location value range, from 0% – 100%.
+ **Color** – Brings up the **Color Picker**.
+ **Gradient box** – Lays down the gradient and alpha together.
+ Gradient viewport
  + Along the x-axis sits the gradient generator that drives the color change over the entire gradient.
  + Along the y-axis runs the 0 – 100% alpha of the gradient color.
+ **Default Library**, alpha curve – Supplies alpha curves you can use as a starting point.
+ **Default Library**, gradient – Supplies gradients you can use as a starting point.

### Working with Color Gradients

Pick a gradient from the **Default Library** and it appears alongside the alpha curve in the **Gradient Editor** viewport. With a gradient selected, you can do the following:

**To change the gradient color**
+ Click a triangle keyframe, then pick a new color out of the **Color Picker**.

**To add a color to the gradient**
+ A double-click on the X-axis drops a color keyframe. Whatever color sits in the color thumbnail then appears in the gradient viewport, and any edit you make to the gradient is mirrored there.

**To display the RGBA values**
+ Hover over the color keyframe.

**To delete a color keyframe**
+ Highlight the keyframe (an orange outline marks it) and hit **Delete**.

**To adjust the alpha curve**
+ Grab the circle (alpha keyframe) within the gradient viewport and drag it. Moving it upward (toward 100%) or downward (toward 0%) sets the alpha percentage; sliding it sideways reshapes the curve relative to its endpoints.

**To display the alpha curve context menu**
+ A right-click on the alpha curve keyframe brings up a menu with these choices: **Delete selected keys**, **Create flat or linear curves**, **Adjust the in-and-out tangent of the curve to be linear or flat**, **Add a created curve to the library or preset list**, and **Reset the curve to defaults**.

**To add an alpha key**
+ Double-click the curve inside the gradient viewport.

**To delete an alpha key**
+ Highlight the circle key, then hit **Delete**.

**To add a generated alpha curve to the preset list**
+ Press the **+** button.

**To add a generated gradient to the gradient preset list**
+ Use the **+** button.

**To delete a curve or gradient preset**
+ Bring up the context menu on the gradient or curve and choose **Remove**.
