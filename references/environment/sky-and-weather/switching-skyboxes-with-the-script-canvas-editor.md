# Switching Skyboxes with the Script Canvas Editor: Switching Skyboxes with the Script Canvas Editor

<a id="source-switching-skyboxes-with-the-script-canvas-editor"></a> <a id="source-switching-skyboxes-with-the-script-canvas-editor-1"></a>

With the **Script Canvas** editor you can author a script that swaps the skybox material.

**To switch skyboxes with a script**

1. From Lumberyard Editor, open **Tools**, **Script Canvas**.

1. In the **Script Canvas** editor, pick **File**, **New Script**.

1. Right-click the canvas, then search for and add these nodes:
   + **On Graph Start**
   + **[Load by Name](../../rendering/materials-and-textures/load-by-name.md)**
   + **[Set Skybox Material](../../rendering/materials-and-textures/set-skybox-material.md)**

1. Build out your script as follows:

1. Grab the **Out** pin on **On Graph Start** and drag a wire to the **In** pin on **Load By Name**.

1. For the **Material Name** parameter, give the path to the material the skybox should use. See [Finding the Material Name](../../rendering/materials-and-textures/finding-the-material-name.md) for more details.

1. Grab the **Out** pin on **Load By Name** and drag a wire to the **In** pin on **Set Skybox Material**.

1. Grab the **Material** pin on **Load By Name** and drag a wire to the **Material** pin on **Set Skybox Material**.
**Example**
Illustration: Switch the skybox material with the Script Canvas editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sky-skyboxes-switch.md)).

1. Save the script and bind it to an entity carrying the **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component.

1. Close the **Script Canvas** editor.
