# Script Canvas Tutorial

<a id="source-script-canvas-tutorial-creating-a-controllable-entity-script-canvas-tutorials-script-canvas-tutorial-opening-and-closing-a-door-with-trigger-areas-and-variables-working-with-nodes"></a> <a id="source-overview"></a> <a id="source-script-canvas-tutorial-creating-a-controllable-entity"></a> <a id="source-script-canvas-tutorial-creating-a-controllable-entity-1"></a> <a id="source-prerequisites"></a> <a id="source-step-1-create-a-level"></a>

This tutorial leads you through making a basic sphere that responds to keyboard input.

**Example**

Beyond node fundamentals, input, movement, and logging, you'll come away with these key concepts:
+ Adding nodes
+ Creating execution and data connections
+ Adding event nodes
+ Adding action nodes

### Prerequisites
+ Make the [Samples Project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-samples.md) your default project. See [Choosing a Game Project to Open](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md#project-configurator-launch-projects) for how.
+ Should your **Node Palette** be short on nodes, tweak your preferences to reveal hidden ones. See [Script Canvas Node Reference](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-node-reference.md) for more.
+ Diagnostic nodes, the **Print** node among them, only become available once you enable the **Script Canvas Diagnostic Library** gem and rebuild your game project. See [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md) for how.

**Topics**
+ [Prerequisites](prerequisites.md#source-prerequisites)
+ [Step 1: Create a Level](prerequisites.md)
+ [Step 2: Create an Entity and Add Components to Create a Controllable Entity](controllable-entity-component-setup.md)
+ [Step 3: Create an Input Script with Script Canvas](create-an-input-script-with-script-canvas.md)
+ [Step 4: Assign the Script to Your Entity and Test the Script](create-an-input-script-with-script-canvas.md)
+ [Step 5: Create a Script to Move Your Sphere](create-a-script-to-move-your-sphere.md)
+ [Step 6: Add Movement on the X-Axis for Your Sphere](create-a-script-to-move-your-sphere.md)

### Step 1: Create a Level

A level has to exist before you can build a keyboard-controlled sphere, so create one first.

**To create a level**

1. In Lumberyard Editor, choose **File**, **New**.

1. In the **New Level** dialog box, type **firstscriptcanvas**, then click **OK**.

1. In the **Generate Terrain Texture** dialog box, pick **512x512**, then click **OK**.
