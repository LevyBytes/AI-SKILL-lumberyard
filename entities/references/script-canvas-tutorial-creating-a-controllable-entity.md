# Script Canvas Tutorial Creating A Controllable Entity, Script Canvas Tutorials, Script Canvas Tutorial Opening And Closing A Door With Trigger Areas And Variables, Working With Nodes

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Script Canvas Tutorial: Creating a Controllable Entity; Script Canvas Tutorials; Script Canvas Tutorial: Opening and Closing a Door with Trigger Areas and Variables; Working with Nodes.

## Script Canvas Tutorial: Creating a Controllable Entity

### Script Canvas Tutorial: Creating a Controllable Entity

This tutorial leads you through making a basic sphere that responds to keyboard input.

**Example**

Beyond node fundamentals, input, movement, and logging, you'll come away with these key concepts:
+ Adding nodes
+ Creating execution and data connections
+ Adding event nodes
+ Adding action nodes

### Prerequisites
+ Make the [Samples Project](sample-project-samples.md) your default project. See [Choosing a Game Project to Open](configurator-projects.md#project-configurator-launch-projects) for how.
+ Should your **Node Palette** be short on nodes, tweak your preferences to reveal hidden ones. See [Script Canvas Node Reference](script-canvas-node-reference.md) for more.
+ Diagnostic nodes, the **Print** node among them, only become available once you enable the **Script Canvas Diagnostic Library** gem and rebuild your game project. See [Enabling Gems](gems-system-using-project-configurator.md) for how.

**Topics**
+ [Prerequisites](#script-canvas-tutorial-controllable-character-prerequisites)
+ [Step 1: Create a Level](#script-canvas-tutorial-controllable-character-step-one)
+ [Step 2: Create an Entity and Add Components to Create a Controllable Entity](#script-canvas-tutorial-controllable-character-step-two)
+ [Step 3: Create an Input Script with Script Canvas](#script-canvas-tutorial-controllable-character-step-three)
+ [Step 4: Assign the Script to Your Entity and Test the Script](#script-canvas-tutorial-controllable-character-step-four)
+ [Step 5: Create a Script to Move Your Sphere](#script-canvas-tutorial-controllable-character-step-five)
+ [Step 6: Add Movement on the X-Axis for Your Sphere](#script-canvas-tutorial-controllable-character-step-six)

### Step 1: Create a Level

A level has to exist before you can build a keyboard-controlled sphere, so create one first.

**To create a level**

1. In Lumberyard Editor, choose **File**, **New**.

1. In the **New Level** dialog box, type **firstscriptcanvas**, then click **OK**.

1. In the **Generate Terrain Texture** dialog box, pick **512x512**, then click **OK**.

### Step 2: Create an Entity and Add Components to Create a Controllable Entity

Building a keyboard-driven sphere means creating an entity and equipping it with the **[Mesh](component-static-mesh.md)**, **[Rigid Body]** component, **[Mesh Collider]**, and **[Input](component-input.md)** components. You also set up an input mapping that turns WASD keystrokes into motion along the x and y directions.

**To create a controllable entity**

1. In Lumberyard Editor, right-click the **Perspective** viewport and choose **Create entity**.

1. Over in the **Entity Inspector**, do the following:

1. Set **Name** to **Player**.

1. Click **Add Component**, then pick the **Mesh** component.

1. On the **Mesh** component, beside **Mesh asset**, click the browse (**...**) button, choose the `\SamplesProject\Objects\default\primitive_sphere.cgf` file, and click **OK**.

1. In the viewport, grab the z-axis with the [**Move** tool](lumberyard-editor-toolbars.md#lumberyard-editor-toolbars-editmode) and lift the entity off the ground.

1. Back in the **Entity Inspector**, click **Add Component** and add each of these:
   + **Rigid Body Physics**
   + **Mesh Collider**.
   + **Input**

1. On the **Input** component, click the **Input Bindings Editor** icon. The **Asset Editor** opens.

1. In the **Asset Editor**, choose **File**, **New**, **Input Bindings**; for **File name**, type **player**, then click **Save**.

1. Inside the **Edit Asset** window, do the following:

1. Beside **Input Event Groups**, click **+** to create a new input event group.

1. Open the input event group and set **Event Name** to **move_x**.

1. Beside **Event Generators**, click **+** to add an event generator.

1. In the **Class to create** dialog box, click **OK** to add an input class.

1.  Open **move_x**, **Event Generators**, **gamepad_button_a**. For **Input Device Type**, pick **keyboard**.

1. For **Input Name**, pick **keyboard_key_alphanumeric_A**.

1. For **Event value multiplier**, type **-1**.

1. Run through steps C – E again. For **Input Name**, pick **keyboard_key_alphanumeric_D**, and for **Event value multiplier**, leave the default of `1`.

1. Expand the **keyboard_key_alphanumeric_A** event generator and confirm your settings match what's shown below.

1. Inside the **Edit Asset** window, do the following:

1. Beside **Input Event Groups**, click **+** to create a new input event group.

1. Open the input event group and set **Event Name** to **move_y**.

1. Beside **Event Generators**, click **+** to add an event generator.

1. In the **Class to create** dialog box, click **OK** to add an input class.

1. Open **move_y**, **Event Generators**, **gamepad_button_a**. For **Input Device Type**, pick **keyboard**.

1. For **Input Name**, pick **keyboard_key_alphanumeric_W**, and for **Event value multiplier**, leave the default of `1`.

1. Run through steps C – E again. For **Input Name**, pick **keyboard_key_alphanumeric_S**, and for **Event value multiplier**, type **-1**.

1. Expand **keyboard_key_alphanumeric_W** and confirm your settings match what's shown below.

1. Choose **File**, **Save**.

1. On the **Input** component, click the browse (**…**) button, choose the `player.inputbindings` file, and click **OK**.

### Step 3: Create an Input Script with Script Canvas

With the sphere now carrying physics and an input mapping, you're ready to author your first script in the **Script Canvas** editor.

**To create an input script**

1. In Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. From the **Script Canvas** editor, choose **File**, **New Script**.

1. Once the graph has loaded, choose **File**, **Save As**.

1. In the **Save As** dialog box, set **File name** to **player**, then click **Save**.

1. In the **Node Palette**, type **input** into the search box.
**Note**
Right-clicking an empty spot on the graph also brings up the node list.

1. Under **Gameplay**, **Input**, drag **Input Handler** out of the **Node Palette** onto the graph. **Input Handler** is an event node: when an event fires, it relays a message into the graph.

1. Set **Event Name** to **move_y**. This points the node at the input event to listen for.

1. In the **Node Palette**, type **Print** into the search box.

1. Under **Utilities**, **Debug**, drag **Print** out of the **Node Palette** onto the graph. **Print** is an action node. Running an action node carries out tasks such as requesting, setting, manipulating data, and firing functions. Action nodes additionally write data to the editor console, letting you inspect values while the script runs.

1. Wire the **Held** pin of **Input Handler** into the **In** pin of the **Print** node. This connection makes the **Print** node run after the input handler receives a held event.

1. Wire the **Value** pin of **Input Handler** into the **Value** pin of the **Print** node. This connection passes the input event value from the input handler into the first argument of the **Print** node.
**Note**
Execution on a node always runs left to right.
Data always enters on a node's left side and leaves from its right.
For more, see [Inputs, Outputs, and Connection Types](script-canvas-nodes-understanding.md#script-canvas-pins-and-connections).

1. Confirm your `player.scriptcanvas` file matches what's shown below.

1. In the **Script Canvas** editor, choose **File**, **Save**, or press **Ctrl+S**.

### Step 4: Assign the Script to Your Entity and Test the Script

The script you built reports the value of the input event. Now attach it to your entity and put it to the test.

**Note**
The tutorial's keyboard input won't register over a remote desktop session.

**To assign and test your script**

1. In Lumberyard Editor, select the **Player** entity you created.

1. In the **Entity Inspector**, click **Add Component**, then pick the **Script Canvas** component.

1. Under **Script Canvas**, click the browse (**...**) button, choose the `player.scriptcanvas` file, and click **OK**.

1. Open the console window by pressing **`**, or by choosing **Tools**, **Console**.

1. Press **Ctrl+G** to switch into game mode.

1. Fire your input event by pressing **W** and then **S**. Whenever the `move_y` event triggers, the **Console** pane in Lumberyard Editor prints the input event's value. Here it shows `1` for **W** and `-1` for **S**.

1. Once you've finished testing, press **Esc**.

### Step 5: Create a Script to Move Your Sphere

Having gotten your first script working, you can wire up nodes that move the sphere. You'll also scale the input event value to govern how fast it moves.

**To move your sphere**

1. In the **Script Canvas** editor, in the **Node Palette**, type **multiply** into the search box.

1. Under **Math**, drag **Multiply** out of the **Node Palette** onto the graph.

1. Wire the **Held** pin of **Input Handler** into the **In** pin of the **Multiply** node. This connection runs the **Multiply** node after the input handler receives a held event.

1. Wire the **Value** pin of **Input Handler** into the **Value A** pin of the **Multiply** node.

1. On the **Multiply** node, put **0.1** in **Value B**. Scaling the input event down this way slows the movement.

1. In the **Node Palette**, type **move** into the search box.

1. Under **Entity**, **Transform**, drag **Move Entity** out of the **Node Palette** onto the graph.

1. In the **Node Palette**, type **create from values** into the search box.

1. Under **Math**, **Vector3**, drag **Create From Values** out of the **Node Palette** onto the graph. This node assembles a vector 3 out of a number.

1. Wire the **Out** pin of **Multiply** into the **In** pin of the **Create From Values** node.

1. Wire the **Result** pin of **Multiply** into the **Y** pin of the **Create From Values** node. Since only a y direction is needed, leave **X** and **Z** at their default (`0`).

1. Wire the **Out** pin of **Create From Values** into the **In** pin of the **Move Entity** node.

1. Wire the **Vector 3** pin of **Create From Values** into the **Direction** pin of the **Move Entity** node.

1. Confirm your `player.scriptcanvas` graph matches what's shown below.

1. Save your graph.

1. In Lumberyard Editor, press **Ctrl+G** to switch into game mode and try out your script.

1. Press **W** to drive the sphere forward and **S** to drive it backward.

1. Once you've finished testing, press **Esc**.

### Step 6: Add Movement on the X-Axis for Your Sphere

Having turned your input event value into y-axis motion for the entity, you can now extend it to the x-axis.

**To add movement on the x-axis**

1. In the **Script Canvas** editor, drag across the graph to grab the **Input Handler**, **Multiply**, **Create From Values**, and **Move Entity** nodes. The selected nodes get an orange outline.

1. Press **Ctrl+C** to copy them.

1. Press **Ctrl+V** to paste the copies along with their connections. This duplicates the existing script so you can adjust the copy for x-axis motion.

1. With them still selected, move the nodes clear of the originals.

1. On the duplicate **Input Handler** node, set **Event Name** to **move_x**.
**Example**

Your `player.scriptcanvas` graph should resemble the following.

1. On the duplicate **Multiply** node, shift the connection from the **Y** pin over to the **X** pin on the duplicate **Create From Values** node.
**Note**
Disconnect a connection by dragging it onto empty canvas. Delete one by holding **Alt** and clicking it.

1. Confirm your `player.scriptcanvas` file graph matches what's shown below.
**Example**

1. Save your graph.

1. In Lumberyard Editor, press **Ctrl+G** to switch into game mode and try out your script.

1. Do the following:

1. Press **W** to drive the sphere forward.

1. Press **S** to drive the sphere backward.

1. Press **A** and **D** to slide the sphere sideways.

1. Once you've finished testing, press **Esc**.

## Script Canvas Tutorials

### Script Canvas Tutorials

Work through the **Script Canvas** tutorials below to get familiar with Lumberyard's visual scripting system.

### Prerequisites
+ Make the [Samples Project](sample-project-samples.md) your default project. See [Choosing a Game Project to Open](configurator-projects.md#project-configurator-launch-projects) for how.
+ Should your **Node Palette** be short on nodes, tweak your preferences to reveal hidden ones. See [Script Canvas Node Reference](script-canvas-node-reference.md) for more.
+ Diagnostic nodes, the **Print** node among them, only become available once you enable the **Script Canvas Diagnostic Library** gem and rebuild your game project. See [Enabling Gems](gems-system-using-project-configurator.md) for how.

**Topics**
+ [Prerequisites](#prerequisites-for-script-canvas-tutorial)
+ [Script Canvas Tutorial: Creating a Controllable Entity](script-canvas-tutorial-controllable-character.md)
+ [Script Canvas Tutorial: Opening and Closing a Door with Trigger Areas and Variables](script-canvas-tutorial-trigger-areas.md)
+ [Script Canvas Tutorial: Shooting a Target by Spawning Entities and Detecting Collisions](script-canvas-tutorial-collisions-targets.md)

## Script Canvas Tutorial: Opening and Closing a Door with Trigger Areas and Variables

### Script Canvas Tutorial: Opening and Closing a Door with Trigger Areas and Variables

In this tutorial you build a door that swings open and shut as your controllable sphere moves into and out of a trigger area.

**Example**

A few separate tasks are involved:
+ Create a trigger area
+ Add event nodes
+ Add variables

### Prerequisites
+ Finish the [Script Canvas Tutorial: Creating a Controllable Entity](script-canvas-tutorial-controllable-character.md).

**Topics**
+ [Prerequisites](#script-canvas-tutorial-trigger-area-prerequisites)
+ [Step 1: Create a Door and Trigger Area](#script-canvas-tutorial-trigger-areas-step-one)
+ [Step 2: Create a Script to Open and Close the Door](#script-canvas-tutorial-trigger-areas-step-two)

### Step 1: Create a Door and Trigger Area

Build a door and trigger area by creating an entity with child entities, then attaching components to those children.

**To create a door and trigger area**

1. In Lumberyard Editor, right-click the **Perspective** viewport near your controllable sphere and choose **Create entity**.

1. In the **Entity Inspector**, set **Name** to **Door Group**.

1. Create a door as follows:

1. In the **Entity Outliner**, right-click **Door Group** and choose **Create child entity**; the door will live on this child.

1. In the **Entity Inspector**, set **Name** to **Door Mesh**.

1. On the **Door Mesh** entity, click **Add Component** and pick the **[Mesh](component-static-mesh.md)** component.

1. On the **Mesh** component, beside **Mesh asset**, click the browse (…) icon and choose the `SamplesProject\Objects\Primitives\box_1x1.cgf` file.

1. Click **Add Component** and pick the **[Static Physics]** component.

1. Click **Add Component** and pick the **[Mesh Collider]** component. It sets the collision shape for the **Door Mesh** entity.

1. On the **[Transform](component-transform.md)** component, under **Scale**, put **X** at **2.5**, **Y** at **0.5**, and **Z** at **4.0**.

1. Confirm your **Door Mesh** entity matches what's shown below.
**Example**

1. Create a trigger area as follows:

1. Once more, in the **Entity Outliner**, right-click **Door Group** and choose **Create child entity**; the trigger area will live on this child.

1. In the **Entity Inspector**, set **Name** to **Door Trigger**.

1. Click **Add Component** and pick the **[Trigger Area](component-triggerarea.md)** component.

1. Using the [**Move** tool](lumberyard-editor-toolbars.md#lumberyard-editor-toolbars-editmode), nudge the **Door Trigger** entity so its Z position lines up with the **Door Mesh** entity.

1. On the **Trigger Area** component, click **Add Required Component** and choose **Box Shape**.

1. On the **Box Shape** component, under **Dimensions**, put **X** at **3.0**, **Y** at **9.0**, and **Z** at **6.0**.

1. Click **Add Component** and pick the **[Script Canvas](component-script-canvas.md)** component.

1. In Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. From the **Script Canvas** editor, choose **File**, **New Script**.

1. Once the new canvas has loaded, choose **File**, **Save As**.

1. For **File name**, type **door**, then click **Save**.

1. On the **Script Canvas** component, click the browse (**...**) icon, choose the `door.scriptcanvas` file, and click **OK**.

1. Confirm your **Door Trigger** entity matches what's shown below.
**Example**

### Step 2: Create a Script to Open and Close the Door

With the door and trigger area in place, write a script that opens and shuts the door as another entity steps into or out of the trigger area.

**To create a script that opens and closes the door**

1. In the **Script Canvas** editor, open the `door.scriptcanvas` file.

1. In the **Node Palette**, type **trigger** into the search box, then under **Gameplay**, **Trigger Area**, drag **On Area Entered** onto the canvas.
**Note**
This event node makes it easy to tap into Lumberyard's EBus messaging system. For more, see [Working with the Event Bus (EBus) system](ebus-intro.md).

1. On the **Trigger Area** node, click **Add/Remove Events**, then select the **On Area Exited** check box. That surfaces the entered and exited events off the **Trigger Area** EBus.

1. In the bottom-right pane, within the **Variable Manager**, click **Create Variable**.
**Note**
Variable nodes let you hold and update persistent values across your graph. For more, see [Managing Script Canvas Variables](script-canvas-managing-variables.md).

1. Choose **Vector3**, double-click **Variable 1**, and rename the variable to **opened_position**.

1. In the **Node Inspector**, set the **Z** value to **2**. A positive z-axis value lifts the door upward. Because the door entity is a child of **Door Group**, you can use local relative positions to define the door's open and closed spots.

1. Make another **Vector3** variable named **closed_position**. Leave its default of `0`, `0`, `0`.

1. Make another **Vector3** variable named **current_position**. Leave its default of `0`, `0`, `0`. This one tracks the door's current position.

1. Make another **Vector3** variable named **destination_position**. Leave its default of `0`, `0`, `0`. This one holds where the door heads as the entity enters or leaves the trigger area.
**Example**

You should now have four **Vector3** variable nodes like the following.

1. In the **Variable Manager**, do the following:

1. Drag the **open_position** node onto the canvas, then click **Get opened_position**.

1. Drag the **closed_position** node onto the canvas, then click **Get closed_position**.

1. Drag two **destination_position** nodes onto the canvas, then click **Set destination_position**.

1. On the canvas, make the following connections:

1. Wire the **Out** pin of **On Area Entered** into the **In** pin of a **Get opened_position** node.

1. Wire the **Out** pin of **On Area Exited** into the **In** pin of the **Get closed_position** node.

1. Wire the **Out** pin of **Get opened_position** into the **In** pin of the **Set destination_position** node.

1. Wire the **Vector3** pin of **Get opened_position** into the **Vector3** pin of the **Set destination_position** node.

1. Wire the **Out** pin of **Get closed_position** into the **In** pin of the other **Set destination_position** node.

1. Wire the **Vector3** pin of **Get closed_position** into the **Vector3** pin of the other **Set destination_position** node.

1. Confirm your `door.scriptcanvas` graph matches what's shown below.
**Example**

1. Grab the **Door Mesh** entity's position and interpolate toward the destination as follows:

1. In the **Node Palette**, type **get local** into the search box.

1. Under **Entity**, **Transform**, drag **Get Local Translation** onto the canvas. With this node you read the **Door Mesh** entity's present position and interpolate to the destination. A local translation is the entity's translation measured relative to its parent.

1. On the **Get Local Translation** node, hover over the **Source** text box and click the target button. Once active, the target button shows an orange outline.

1. In the **Entity Outliner**, pick **Door Mesh** to set the **Door Mesh** entity as the **Source** property on the **Get Local Translation** node.
**Note**
To clear an entity reference, right-click the **Source** text box twice and choose **Set to Self**.

1. In the **Script Canvas** editor, from both **Set destination_position** nodes, drag the **Out** pins into the **In** pin of **Get Local Translation**.
**Note**
With several connections feeding one logic pin, the node runs once for each triggered execution. It even runs more than once within the same game tick if multiple executions trigger together.

1. Run nodes for a set number of seconds as follows:

1. In the **Variable Manager**, drag **current_position** onto the canvas and click **Set current_position**.

1. Wire the **Out** pin of **Get Local Translation** into the **In** pin of the **Set current_position** node.

1. Wire the **Translation** pin of **Get Local Translation** into the **Vector3** pin of the **Set current_position** node.

1. In the **Node Palette**, type **duration** into the search box, then under **Timing**, drag **Duration** onto the canvas.

1. Wire the **Out** pin of **Set current_position** into the **Start** pin of the **Duration** node. Firing the **Duration** node resets its timer.

1. On the **Duration** node, put **1.0** (seconds) in **Duration**.
**Example**

1. Set up interpolation between the current position and the destination as follows:

1. In the **Variable Manager**, drag **current_position** onto the canvas, then click **Get current_position**.

1. In the **Variable Manager**, drag **destination_position** onto the canvas, then click **Get destination_position**.

1. In the **Node Palette**, type **lerp** into the search box, then under **Math**, **Vector3**, drag **Lerp** out of the **Node Palette** onto the canvas. This node mixes two values according to its **Percentage** property.

1. Wire the **Out** pin of **Duration** into the **In** pin of the **Get current_position** node.

1. Wire the **Elapsed** pin of **Duration** into the **Percentage** pin of the **Lerp** node.

1. Wire the **Out** pin of **Get current_position** into the **In** pin of the **Get destination_position** node.

1. Wire the **Vector3** pin of **Get current_position** into the **Start** pin of the **Lerp** node.

1. Wire the **Out** pin of **Get destination_position** into the **In** pin of the **Lerp** node.

1. Wire the **Vector3** pin of **Get destination_position** into the **End** pin of the **Lerp** node.
**Example**

1. Position the door while the **Duration** node blends between the current and destination spots, as follows:

1. In the **Node Palette**, type **set local translation** into the search box, then under **Entity**, **Transform**, drag **Set Local Translation** onto the canvas.

1. Wire the **Out** pin of **Lerp** into the **In** pin of the **Set Local Translation** node.

1. Wire the **Vector3** pin of **Lerp** into the **Translation** pin of the **Set Local Translation** node.

1. On the **Set Local Translation** node, hover over the **Source** text box and click the target button.

1. In the **Entity Outliner**, pick **Door Mesh** to set the **Door Mesh** entity as the **Source** property on the **Set Local Translation** node.

1. Confirm your `door.scriptcanvas` graph matches what's shown below.
**Example**

1. Save your graph.

1. In Lumberyard Editor, press **Ctrl+G** to switch into game mode and try out your script.

1. To roll the sphere forward into the door trigger area and slide the door open, press the **W**, **A**, **D** keys.

1. To roll the sphere back out of the trigger area and slide the door shut, press **S**.

1. Once you've finished testing, press **Esc**.

## Working with Nodes

### Working with Nodes

Game logic tends to be intricate, and that intricacy translates into many nodes wired together by a web of connections. To keep all of that under control, Script Canvas ships a set of purpose-built tools.

**Topics**
+ Understanding Script Canvas Nodes
+ Adding and Connecting Nodes
+ Adding Variable References in Script Canvas Nodes
+ Setting Entity Targets
+ Deleting Nodes
+ Disconnecting Nodes
+ Organizing Nodes
