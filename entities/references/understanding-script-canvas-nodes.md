# Understanding Script Canvas Nodes, Setting Entity Targets, Script Canvas Tutorial Shooting A Target By Spawning Entities And Detecting Collisions

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Understanding Script Canvas Nodes; Setting Entity Targets; Script Canvas Tutorial: Shooting a Target by Spawning Entities and Detecting Collisions.

## Understanding Script Canvas Nodes

### Understanding Script Canvas Nodes

Every Script Canvas node is built from three parts: a title bar, its inputs, and its outputs.

**Title Bar** – Sits in a colored band running across the top of the node. Some nodes add a subtitle to it, though many do without.

**Inputs** – Run down the left edge of the node. An input is either an execution (logic) input or a data input. Execution inputs make the node fire, while data inputs feed it the values it needs to process or to make decisions.

**Outputs** – Run down the right edge of the node. Like inputs, they come in execution and data varieties.

### Inputs, Outputs, and Connection Types

Lumberyard works with two principal pin-and-connection kinds. One set of inputs and outputs governs the path of logic and the sequence of execution; the other set carries data from node to node.

**Logic inputs, outputs, and connections**
Triangular inputs and outputs on each node drive how a script runs, fixing the order of execution. A **Script Canvas** script begins running once the entity carrying it is activated. Each node takes input on its left, and after it completes it triggers whatever nodes are wired to its outputs on the right.
When one output logic pin feeds several connections, those logic branches run one after another, ordered by when each connection was made, oldest first. Need a particular order? Enforce it with a single logic flow or with a **Sequencer** node.
When an incoming logic pin has several connections, the node fires once per trigger of the logic flow. So a node wired to three other nodes in a script ends up running three separate times.

**Data inputs, outputs, and connections**
Data connections let scripts move values between nodes for reading and writing. A value is read off the right side of one node and applied to the left side of another.

### Making Connections

Pins connect only to pins of the same kind. Logic pins join only to logic pins, and a data pin joins only to a data pin of the matching type. Mismatched pins, such as a logic pin and a data pin, cannot be wired together.

**To make a connection**

1. On the **Script Canvas** editor canvas, drag from one node's input pin over to another node's output pin. A connecting line appears between them.

1. To shift a connection onto a different pin, grab the end of the line off one pin and drop it on another.

Removing a connection is done by right-clicking it and choosing **Delete**. Alternatively, hold **Alt** and click the connection to remove it.

### Variable Nodes

Variable nodes give Script Canvas a way to read from or write to particular variables.

Another route for reading or writing a variable is a variable reference placed on a node's data pin.

To learn more about variables in Script Canvas, see [Managing Script Canvas Variables](script-canvas-managing-variables.md).

For details on building variable references, see [Adding Variable References in Script Canvas Nodes](script-canvas-adding-variable-references.md).

### Event Nodes

Through Lumberyard's [Event Bus (EBus) system](ebus-intro.md), events travel in both directions, so Script Canvas supplies sender nodes and receiver nodes.

### Sender Nodes

A sender either delivers an event straight to one entity or broadcasts it to every entity that is listening for and willing to handle that event. Most events can be addressed, meaning they can target a specific entity. Since entities are the usual destination, `Entity Id` is the most common address type, but other address types are available too.

The example below relies on Light events to build a sender node.

**To create a sender node**

1. Type **Light** into the **Node Palette** search box. Light-related nodes appear in the results.

In the **Node Palette**, the dark blue rows are sender events. Every Light-related sender event offers a way to talk to, set up, or change how a particular Light component behaves. Any of these Light sender events can be dispatched to an entity that carries a Light component. If the entity owning the Script Canvas graph also carries a Light component, it can send the event to itself.

1. Drag **Turn On** or **Turn Off** onto the canvas to make a sender node.

A sender node's **Source** pin names the entity doing the sending. It defaults to **Self**, so Light events go to the same entity the Script Canvas component lives on. You can repoint the source to any entity in the game world, though.

The **State** pin holds a Boolean that drives the light's state.

### Receiver Nodes

A receiver carries out some behavior whenever it picks up a given event.

The example below builds a receiver node for a Light event.

**To create a receiver node**

1. Type **Turn** into the **Node Palette** search box.

Among the results, event receivers such as **Turned Off** and **Turned On** are marked with a light blue icon.

1. Drag **Turned On** onto the canvas to make a receiver node.

A receiver node's **Source** pin names the entity the event arrives from. It defaults to **Self**, meaning the node picks up Light events for the same entity the Script Canvas component lives on. You can retarget it to any entity in the game world.

Starting with Lumberyard v1.24, the target can instead be set through a [variable reference](script-canvas-adding-variable-references.md). Each time that variable changes, the EBus handler resyncs the Source to whatever the variable reference holds.

1. Click **Add/Remove Events**.

Since a receiver node typically bundles several events, clicking **Add/Remove Events** lets you review and add whichever event receivers a component offers. Here the Light component surfaces two: **Turned Off** and **Turned On**.

1. Select the **Turned Off** check box so the **Turned Off** event joins the receiver node.

A second blue band shows up in the node. It is now watching for both the **Turned On** and **Turned Off** events.

1. Click **Add/Remove Events** once more and clear the **Turned Off** check box. That drops the **Turned Off** event from the receiver node.

#### Displaying and Using Connection Controls

Each receiver node carries connection-related pins, or controls, that stay hidden until you reveal them. With these controls you decide when an event is connected or disconnected (connected meaning the event is ready to receive, disconnected meaning it is not). They can also signal you on a successful connect, a disconnect, or an error.

The example below works with the Light component **Turned On** event node.

**To enable and use Display Connection Controls**

1. Make sure **Node Inspector** is showing. In Script Canvas editor, choose **View**, **Node Inspector**, or press **Ctrl+Shift+I**.

1. Click the Light **Turned On** node so it is selected.

1. In **Node Inspector**, select **Display Connection Controls**.

The Light component **Turned On** receiver node grows to reveal its connection-related pins.
   + **Connect** and **Disconnect** – The **Disconnect** pin keeps the receiver node from connecting. When you want the event connected and ready to receive, use the **Connect** pin.

These two pins come in handy especially with the **On Tick** event. Say you have a heavy operation you'd rather not run on every game tick; you can keep the **On Tick event** disconnected until you actually need it.
**Note**
Once you turn on a receiver node's **Display Connection Controls** property, the node stops connecting on its own. Script Canvas takes this as a sign that you intend to dictate when the connection happens.
   + **OnConnected** – Fires upon a successful connect. Handy when you want execution to keep flowing down the connection path the moment the connection is made.
   + **OnDisconnected** – Fires upon a successful disconnect. Handy when you want execution to keep flowing down the disconnection path the moment the connection is made.
   + **OnFailure** – An event won't connect when it needs a source and none, or an invalid one, is supplied. The **OnFailure** pin surfaces diagnostic detail you can use to confirm whether address data reached the **Source** pin of the receiver node correctly.

**Example**
The example below enables **Display Connection Controls** on the **On Tick** event receiver node. At the start of the graph's life the **Tick** event sits disconnected. Once the light switches on, the example randomizes the light's color on every tick.

## Setting Entity Targets

### Setting Entity Targets

Some nodes hold an entity property, which tells the node which entity it should act on. Out of the box, plenty of nodes point at **Self**, the entity whose **[Script Canvas](component-script-canvas.md)** component runs the current script. Nothing stops you from pointing at a different entity instead.

**To reference entities for a node**

1. Find the node you need in the **Node Palette** and drag it onto the canvas.

1. On the node, hover over the entity property and click the target icon.

1. From the Lumberyard Editor viewport or the **Entity Outliner**, pick the entity you want referenced.

1. To wipe the entity, hover over the entity property and click the **x** icon.

1. To send a property back to self, right-double-click the entity property and pick **Set to Self**.

## Script Canvas Tutorial: Shooting a Target by Spawning Entities and Detecting Collisions

### Script Canvas Tutorial: Shooting a Target by Spawning Entities and Detecting Collisions

Picking up where the prior two tutorials left off, this one has you build a sphere you can steer that fires projectiles at a target.

**Example**

A few separate tasks are involved:
+ Spawn entities
+ Add scripts that run on the spawned entities
+ Set up collision
+ Add tag filtering

### Prerequisites
+ Finish the [Script Canvas Tutorial: Creating a Controllable Entity](script-canvas-tutorial-controllable-character.md) and [Script Canvas Tutorial: Opening and Closing a Door with Trigger Areas and Variables](script-canvas-tutorial-trigger-areas.md).

**Topics**
+ [Prerequisites](#script-canvas-tutorial-collisions-target-prerequisites)
+ [Step 1: Set Up a Projectile Entity](#script-canvas-tutorial-collisions-targets-step-one)
+ [Step 2: Create a Script to Propel the Projectile Forward](#script-canvas-tutorial-collisions-targets-step-two)
+ [Step 3: Save the Projectile Entity as a Slice](#script-canvas-tutorial-collisions-targets-step-three)
+ [Step 4: Set Up the Player Entity to Spawn the Slice](#script-canvas-tutorial-collisions-targets-step-four)
+ [Step 5: Set Up the Input Binding for the Projectile](#script-canvas-tutorial-collisions-targets-step-five)
+ [Step 6: Add Logic to the Player Script to Spawn the Projectile](#script-canvas-tutorial-collisions-targets-step-six)
+ [Step 7: Create a Target Entity](#script-canvas-tutorial-collisions-targets-step-seven)
+ [Step 8: Add Logic to the Projectile to Destroy Target Entities](#script-canvas-tutorial-collisions-targets-step-eight)

### Step 1: Set Up a Projectile Entity

Build a projectile entity by creating an entity and giving it the **[Mesh](component-static-mesh.md)**, **[Rigid Body]** component, **[Mesh Collider]**, and **[Script Canvas](component-script-canvas.md)** components.

**To create a projectile entity**

1. In Lumberyard Editor, right-click the **Perspective** viewport near your sphere and choose **Create entity**.

1. Over in the **Entity Inspector**, do the following:

1. Set **Name** to **Projectile**.

1. Within the **Transform** component, under **Scale**, put **X** at **0.25**, **Y** at **0.25**, and **Z** at **0.25**.

1. Click **Add Component**, then pick the **Mesh** component.

1. Within the **Mesh** component, beside **Mesh asset**, click the browse (**...**) button, choose the `\SamplesProject\Objects\default\primitive_sphere.cgf` file, and click **OK**.

1. Back in the **Entity Inspector**, click **Add Component** and pick each of these:
   +  **Rigid Body Physics**
   + **Mesh Collider**
   + **Script Canvas**

1. In Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. From the **Script Canvas** editor, choose **File**, **New Script**.

1. Once the graph has loaded, choose **File**, **Save As**.

1. In the **Save As** dialog box, set **File name** to **projectile**, then click **Save**.

1. Within the **Script Canvas** component, beside **Script Canvas Asset**, click the browse (**...**) button, choose the `projectile.scriptcanvas` file, and click **OK**.

1. Confirm the **Projectile** entity matches what's shown below.
**Example**

### Step 2: Create a Script to Propel the Projectile Forward

With the projectile in place, write a script that launches it forward the moment it spawns.

**To create a projectile script**

1. In the **Script Canvas** editor, open `projectile.scriptcanvas` if it didn't stay open from [Step 1: Set Up a Projectile Entity](#script-canvas-tutorial-collisions-targets-step-one).

1. In the **Node Palette**, type **start** into the search box.

1. From **Utilities**, drag **On Graph Start** out of the **Node Palette** onto the graph. This event node fires only on the first tick after the entity comes up.

1. In the **Node Palette**, type **Get Forward**.

1.  Under **Entity**, **Transform**, drag the **Get Forward** node onto the graph.

1. Wire the **Out** pin of **On Graph Start** into the **In** pin of the **Get Forward** node.

1. On the **Get Forward** node, put **200** in **Scale**.

1. In the **Node Palette**, type **Set Velocity** and drag that node onto the graph.

1. Wire the **Out** pin of **Get Forward** into the **In** pin of the **Set Velocity** node.

1. Wire the **Forward** pin of **Get Forward** into the **Velocity** pin of the **Set Velocity** node.

1. Give the projectile a lifetime as follows:

1. In the **Node Palette**, type **delay** into the search box.

1. From **Timing**, drag **Delay** out of the **Node Palette** onto the graph.

1. Wire the **Out** pin of **On Graph Start** into the **In** pin of the **Delay** node.

1. On the **Delay** node, put **1.0** in **Time**.

1. Now destroy the projectile once that time elapses:

1. In the **Node Palette**, type **destroy** into the search box.

1. Under **Entity**, **Game Entity**, drag **Destroy Game Entity and Descendants** out of the **Node Palette** onto the graph.

1. Wire the **Out** pin of **Delay** into the **In** pin of the **Destroy Game Entity and Descendants** node.

1. Confirm your `projectile.scriptcanvas` graph matches what's shown below.
**Example**

1. In the **Script Canvas** editor, choose **File**, **Save**, or just press **Ctrl+S**.

### Step 3: Save the Projectile Entity as a Slice

Having written the projectile script, you can now store the projectile entity as a slice.

**To save the projectile entity as a slice**

1. In Lumberyard Editor's **Entity Outliner**, right-click **Projectile** and choose **Create slice**.

1. In the **Save As** dialog box, set **File name** to **projectile**, then click **Save**.

1. To let the projectile spawn, do the following:

1. In the **Asset Browser**, browse to the `projectile.slice` file you just made.

1. Right-click `projectile.slice` and choose **Set Dynamic Slice**. Scripts running on a dynamic slice correctly remap source entity assignments onto whichever entity the graph runs on.

1. Back in the **Entity Outliner**, right-click **Projectile** and click **Delete**. Since your player script will spawn the projectile entity dynamically, the entity no longer needs to sit in the scene.

### Step 4: Set Up the Player Entity to Spawn the Slice

With the slice created, configure your **Player** entity so it spawns that slice.

**To set up the player entity to spawn the slice**

1. In Lumberyard Editor's **Entity Outliner**, right-click the **Player** entity and choose **Create child entity**.

1. Give the child entity a name such as *spawner*.

1. On the **Transform** component, set the **Translate Y** property to **1.0**. That places the spawn point one meter ahead of the parent entity.

1. With the child entity selected, click **Add Component** in the **Entity Inspector** and pick the **[Spawner](component-spawner.md)** component.

1. On the **Spawner** component, beside **Dynamic slice**, click the browse (**...**) icon, choose the `projectile.slice` file, and click **OK**.

1. Confirm the **spawner** entity matches what's shown below.

### Step 5: Set Up the Input Binding for the Projectile

Now that the **Spawner** component is on, set up the input binding so pressing the **Spacebar** fires the projectile.

**To set up the projectile input binding**

1. In Lumberyard Editor's **Entity Outliner**, select the **Player** entity.

1. In the **Entity Inspector**, under **Input**, click the **Input Bindings Editor** icon.

1. Inside the **Edit Asset** window, do the following:

1. Beside **Input Event Groups**, click **+** to create a new input event group.

1. Open the input event group and set **Event Name** to **shoot**.

1. Beside **Event Generators**, click **+** to add an event generator.

1. In the **Class to create** dialog box, click **OK** to add an input class.

1. Open **shoot**, **Event Generators**, **gamepad_button_a**. For **Input Device Type**, pick **keyboard**.

1. For **Input Name**, pick **keyboard_key_edit_space**.

1. Confirm your settings match what's shown below.

1. In the **Edit Asset** window, choose **File**, **Save**.

### Step 6: Add Logic to the Player Script to Spawn the Projectile

With the input binding ready, extend the **Player** script so a press of the **Spacebar** spawns the projectile.

**To add logic to the player script**

1. In Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. From the **Script Canvas** editor, choose **File**, **Open**. Pick `player.scriptcanvas`, then click **Open**.

1. Set up the event node to watch for the input event:

1. In the **Node Palette**, type **input** into the search box.

1. Under **Gameplay**, **Input**, drag **Input Handler** out of the **Node Palette** onto the graph. **Input Handler** is an event node: when an event fires, it relays a message into the script.

1. Set **Event Name** to **shoot**.

1. Control how fast the shoot event repeats:

1. In the **Node Palette**, type **once** into the search box.

1. Under **Logic**, drag **Once** out of the **Node Palette** onto the graph.

1. Wire the **Held** pin of **Input Handler** into the **In** pin of the **Once** node.

1. In the **Node Palette**, type **spawn** into the search box.

1. Under **Gameplay**, **Spawner**, drag **Spawn** out of the **Node Palette** onto the graph.

1. Wire the **Out** pin of **Once** into the **In** pin of the **Spawn** node.

1. On the **Spawn** node, for **Source**, type the name of the child entity carrying the **Spawner** component from [Step 4](#script-canvas-tutorial-collisions-targets-step-four).

1. In the **Node Palette**, type **delay** into the search box.

1. Under **Timing**, drag **Delay** out of the **Node Palette** onto the graph.

1. Wire the **Out** pin of **Spawn** into the **In** pin of the **Delay** node.

1. On the **Delay** node, put **0.25** (seconds) in **Time**.

1. Wire the **Out** pin of **Delay** into the **Reset** pin of the **Once** node.
**Note**
Execution on a node always runs left to right. See [Inputs, Outputs, and Connection Types](script-canvas-nodes-understanding.md#script-canvas-pins-and-connections) for more.

1. Confirm your `player.scriptcanvas` graph matches what's shown below.
**Example**

1. Choose **File**, **Save**, or just press **Ctrl+S**.

1. In Lumberyard Editor, press **Ctrl+G** to switch into game mode and try out your script.

1. Do the following:
   + Press **W** to drive the sphere forward.
   + Press **S** to drive the sphere backward.
   + Press **A** and **D** to slide the sphere sideways.
   + Press the **Spacebar** to launch a projectile straight ahead.

Holding the **Spacebar** fires the spawn just once, and every 0.25 seconds the **Delay** node resets the **Once** node.

1. Once you've finished testing, press **Esc**.

### Step 7: Create a Target Entity

With the **Player** entity now firing projectiles, add a **Target** entity for it to knock out.

**To create a target entity**

1. In Lumberyard Editor, make an entity: right-click the **Perspective** viewport near your controllable sphere and choose **Create entity**.

1. In the **Entity Inspector**, set **Name** to **Target**.

1. Click **Add Component**, then pick the **Mesh** component.

1. On the **Mesh** component, beside **Mesh asset**, click the browse (**...**) button, choose the `\SamplesProject\Objects\default`\`primitive_cylinder.cgf` file, and click **OK**.

1. Click **Add Component** and pick each of these:
   + **Static Physics**
   + **Mesh Collider**
   + **Tag**

1. On the **Tag** component, click **+** to add a tag and, for **[0]**, type **Target**.

1. Confirm your **Target** entity matches what's shown below.
**Example**

### Step 8: Add Logic to the Projectile to Destroy Target Entities

Now that the **Target** entity exists, give the projectile the logic it needs to wipe out any entity carrying the **Target** tag.

**To add logic to destroy target entities**

1. In the **Script Canvas** editor, open the `projectile.scriptcanvas` file.

1. Add collision nodes as follows:

1. In the **Node Palette**, type **collision** into the search box.

1. Under **Physics**, **Physics Component**, drag **On Collision** out of the **Node Palette** onto the graph. This node carries a special data entry called collision.

1. Add a **Set hit** node as follows:

1. In the bottom-right pane, within the **Variable Manager**, click **Create Variable**. Variables let you hold and update persistent values across your graph.

For more, see [Managing Script Canvas Variables](script-canvas-managing-variables.md).

1. Choose **Collision**, double-click **Variable 1**, and rename the variable to **hit**.

1. Right-click the **hit** variable and choose **Set hit**.

1. Grab the **Out** pin on **On Collision** and drag it into the **In** pin of the **Set hit** node.

1. Wire the **Collision** pin of **On Collision** into the **Collision** pin of the **Set hit** node.

1. Add tags as follows:

1. In the **Node Palette**, type **CRC32** into the search box.

1. Under **Math**, **CRC32**, drag **Create CRC32** out of the **Node Palette** onto the graph. Tag names are stored as CRC32s by the tag system.

1. Wire the **Out** pin of **Set hit** into the **In** pin of the **Create CRC32** node.

1. On the **Create CRC32** node, put **Target** in **String**.

1. In the **Node Palette**, type **tag** into the search box.

1. Under **Gameplay**, **Tag**, drag **Has Tag** out of the **Node Palette** onto the graph.

1. Wire the **CRC32** pin of **Create CRC32** into the **Tag** pin of the **Has Tag** node.

1. Add a **Get hit** node as follows:

1. In the **Variable Manager**, right-click the **hit** variable and choose **Get hit**.

1. Wire the **entity: EntityID** pin of **Get hit** into the **Source** pin of the **Has Tag** node. That way the **Has Tag** node checks the entity the projectile struck rather than the projectile itself.

1. Wire the **Out** pin of **Create CRC32** into the **In** pin of the **Get hit** node.

1. Wire the **Out** pin of **Get hit** into the **In** pin of the **Has Tag** node.

1. Add the **If** node as follows:

1. In the **Node Palette**, type **if** into the search box.

1. Under **Logic**, drag **If** out of the **Node Palette** onto the graph.

1.  Wire the **Out** pin of **Has Tag** into the **In** pin of the **If** node.

1. Wire the **Result** pin of **Has Tag** into the **Condition** pin of the **If** node.

1. Add a destroy node as follows:

1. In the **Node Palette**, type **destroy** into the search box.

1. Under **Entity**, **Game Entity**, drag **Destroy Game Entity and Descendants** out of the **Node Palette** onto the graph.

1. Wire the **True** pin of **If** into the **In** pin of the **Destroy Game Entity and Descendants** node.

1. Wire the **entity: EntityID** pin of **Get hit** into the **EntityID** pin of the **Destroy Game Entity and Descendants** node.

1. Confirm your `projectile.scriptcanvas` graph matches what's shown below.
**Example**

1. In the **Script Canvas** editor, choose **File**, **Save**, or just press **Ctrl+S**.

1. In Lumberyard Editor, press **Ctrl+G** to switch into game mode and try out your script.

1. To aim and fire at the target, do the following:
   + Press **W** to drive the sphere forward.
   + Press **S** to drive the sphere backward.
   + Press **A** and **D** to slide the sphere sideways.
   + Press the **Spacebar** to launch a projectile straight ahead.

1. Once you've finished testing, press **Esc**.
