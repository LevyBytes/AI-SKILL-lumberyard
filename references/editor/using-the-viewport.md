# Using the Viewport: Using the Viewport, Changing the Field of View (FOV), Changing the Camera View

<a id="source-using-the-viewport"></a> <a id="source-using-the-viewport-1"></a> <a id="source-changing-the-field-of-view-fov"></a> <a id="source-changing-the-camera-view"></a>

What the engine renders for your scene shows up in the viewport window, which Lumberyard Editor labels **Perspective**. Most level-building happens right here in the viewport: placing objects, shaping terrain, play-testing inside the editor, and building or interacting with assets. On top of that, flexible and dynamic tools are on hand to help you read the 3D relationships between a level's objects.

Across the **Perspective** header you'll find a search box, the field of view (FOV), screen ratio details, and toggles for showing or hiding debug information.

**Topics**
+ [Changing the Field of View (FOV)](using-the-viewport.md)
+ [Changing the Camera View](using-the-viewport.md)

**To customize the viewport**

1. Inside Lumberyard Editor, right-click **Perspective** on the viewport title bar and pick **Configure Layout**.

1. Pick whichever layout you prefer from the **Layout Configuration** dialog box.

1. Commit your changes by clicking **OK**.

### Changing the Field of View (FOV)

The default camera's FOV is adjustable both for the Lumberyard Editor viewport and for your game's own camera. The steps below cover the default camera's FOV; for your game camera's FOV, refer to Camera.

**To change the default camera's FOV**

1. From Lumberyard Editor, open **Edit**, **Editor Settings**, **Global Preferences**.

1. Within the **Preferences** window, look under **Viewports** and click **General**.

1. Over in the right pane, locate **General Viewport Settings**, and for **Perspective View FOV** enter the value you want in degrees.

1. Commit your changes by clicking **OK**.

### Changing the Camera View

Positioning and orienting a camera in your game is quick with the **Viewport Camera Selector**. It lets you switch among all of your in-game cameras as well as the editor camera. Once you possess a camera, the editor's controls drive it.

**To possess the camera and move around**

1. Within Lumberyard Editor's **Perspective** viewport, pick an entity that has a **Camera** component, or add one if none exists.

1. Over in the **Entity Inspector**, beneath **Camera**, pick **Be this camera**. The editor then renders from that camera's point of view.
**Note**
Once you've chosen **Be this camera**, any view movement you make in the editor rewrites the camera entity's transform. While you possess a camera and pan around the viewport, the transform's position and orientation track those changes.

1. Do any of the following:
   + Change to the default view: In the **Entity Inspector**, under **Camera**, choose **Return to default editor camera**.
   + Choose another camera to possess in the **Viewport Camera Selector**.
   + Disable the **Viewport Camera Selector** controls by entering game mode (**Ctrl+G**).
