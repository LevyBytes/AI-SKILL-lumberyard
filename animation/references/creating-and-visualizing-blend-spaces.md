# Creating And Visualizing Blend Spaces, Controller Nodes, Creating And Simulating A Physx Ragdoll, Creating Blend Trees ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating and Visualizing Blend Spaces; Controller Nodes; Creating and Simulating a PhysX Ragdoll; Creating Blend Trees; Creating Simulated Objects.

## Creating and Visualizing Blend Spaces

### Creating and Visualizing Blend Spaces

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

A blend space is a set of sample motions laid out spatially by their coordinates. Its visual form is a graph carrying xy-axes for those coordinates, and quantities like movement speed, heading, and turn angle are what those xy-axes can represent. Each motion turns up as one point — a white dot — within the graph, or blend space.

Pick a point in the blend space (either interactively or via parameter controls), and your character right away plays a resulting motion worked out from the sample motions and the appropriate blend weights.

Within a 1D blend space the motions match up with points along a line. Within a 2D blend space the motions match up with points across a 2D space.

### Prerequisites

You have to finish the following before blend space nodes can go into the animation graph:
+ Selected an actor
+ Selected a motion set
+ Created an animation graph

For more information, see [Getting Started with the Animation Editor](animation-editor-quick-start.md).

### Creating Blend Spaces

Making a blend space means you add a blend tree node plus a blend space node, then fill in values for the blend space node's attributes.

Out of its **Output Pose** port, a blend space node emits a pose. Route that output into the **Input Pose** port of the **Final Output** node, or into the input port of any other node that takes a pose as input.

These are the ports the **Blend Space 1D** node carries:
+ **X** – The value at this input port marks the current position of interest within the 1D blend space.
+ **Output Pose** – The blend space node works out the blended motion matching the current position of interest and sends that motion out this port.

These are the ports the **Blend Space 2D** node carries:
+ **X** – The value at this input port is the x-coordinate of the current position of interest within the 2D blend space.
+ **Y** – The value at this input port is the y-coordinate of the current position of interest within the 2D blend space.
+ **Output Pose** – The blend space node works out the blended motion matching the current position of interest and sends that motion out this port.

**To create a blend space and specify attributes**

1. Within the Animation Editor, on the **Anim Graph** tab in the top middle pane, right-click the grid, then pick **Create Node**, **Sources**, **Blend Tree**.

1. Open the **Blend Tree** node by double-clicking it to reach the blend tree view.

1. Drop a blend space node into the blend tree using one of these approaches:
   + On the **Anim Graph** tab, in the blend tree view, right-click the grid, then pick **Create Node**, **Blending**, **Blend Space 2D** or **Blend Space 1D**.
   + From the **Anim Graph Palette**, on the **Blending** tab, drag the **Blend Space 2D** or **Blend Space 1D** icon into the blend tree view.

1. Double-click the blend space node to move into the blend space view. With the **Blend Space 2D** node, your view ought to resemble the following:

1. Over in the **Attributes** pane, set values for the blend space node's attributes. These values configure your blend space.
**Note**
Undock the **Attributes** pane so you can read the attributes and values without scrolling.
   + To go with provided values for the xy-axes, do this:

1. For **Calculation method (X-Axis)**, choose **Automatically calculate motion coordinates**.

1. For **X-Axis Evaluator**, choose a common motion characteristic.

1. For **Calculation method (Y-Axis)**, choose **Automatically calculate motion coordinates**.

1. For **Y-Axis Evaluator**, choose another common motion characteristic.
   + To supply custom values for the xy-axes, do this:

1. For **Calculation method (X-Axis)**, choose **Manually enter motion coordinates**.

1. For **Calculation method (Y-Axis)**, choose **Manually enter motion coordinates**.

Mixing provided and custom values works too. As an example, you could hand-enter motion coordinates for the x-axis while having the **Travel distance** evaluator calculate them automatically for the y-axis.

1. In the **Attributes** pane, for **Motions**, click the **+** button to bring in the source motion assets for your blend space.

1. Within the **Motion Selection Window**, pick the motions you want added to the blend space, then click **OK**.
   + The coordinate value calculates on its own if you picked **Automatically calculate motion coordinates** for **Calculation method** and chose a motion characteristic for the **Evaluator**.
   + You have to key in coordinate values if you picked **Manually enter motion coordinates** for **Calculation method**.

1. Once your motions sit in the blend space and the coordinate values are worked out, confirm that your blend space view resembles the following:

1. Within the blend space view, do this:

1. Drag inside the blend space to shift the point of interest (shown as a red dot).

1. With the point highlighted, the matching motion is computed automatically by blending the motions held at the three vertices of the triangle. Check the blend weights shown beside each of the motions.

1. Notice how motions nearer the point carry a higher blend weight than motions farther off.

1. Over in the **Attributes** pane, you can do this:
   + View the coordinate values for each motion
   + Change the values to remap the animations and the blend space graph
   + Remove a motion from the blend space

## Controller Nodes

### Controller Nodes

The controller nodes below are the ones available in the **Animation Editor**.

**Topics**
+ Get Transform
+ Set Transform

### Get Transform

What the **Get Transform** node does is pull the transform data off a joint of your choosing. That transform takes in translation (position), rotation, and scale. Turn to this node when you want to return the transform for your animations.

**To create a Get Transform node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, on the **Anim Graph** tab, either open an animation graph you already have or click the **+** icon to spin up a fresh one.

1. Right-click the graph, then pick **Create Node**, **Sources**, **Blend Tree**.

1. Double-click the **Blend Tree** node, right-click the graph, then pick **Create Node**, **Controllers**, **Get Transform**.

Your graph now shows the **Get Transform** node.

1. To pull the transform off a specific animation, right-click the graph and pick **Create Node**, **Sources**, **Motion**.

1. Run a connection from the **Motion** node's **Output Pose** to the **Get Transform** node's **Input Pose**.

1. With the **Get Transform** node, on the **Attributes** tab, click **Select node**. Doing so picks the joint you want the transform pulled from.

1. Inside the **Node Selection Window**, pick your preferred joint and click **OK**.

For **Output Translation** (position), **Output Rotation**, and **Output Scale**, the **Get Transform** node emits the vector (x, y, z).

1. Over in the right pane, on the **Attributes** tab, set the **Transform Space**. The options are the following.
****

### Set Transform

What the **Set Transform** node does is set the transform onto a selected joint, taking in translation (position), rotation, and scale.

**To create a Set Transform node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, on the **Anim Graph** tab, either open an animation graph you already have or click the **+** icon to spin up a fresh one.

1. Right-click the graph, then pick **Create Node**, **Sources**, **Blend Tree**.

1. Double-click the **Blend Tree** node, right-click the graph, then pick **Create Node**, **Controllers**, **Set Transform**.

For its inputs the **Set Transform** node takes **Input Pose**, **Translation** (position), **Rotation**, and **Scale**, and then it emits **Output Pose** for the selected nodes (joints).

1. With the **Set Transform** node, on the **Attributes** tab, click **Select joint**. Doing so designates the joint you want the transform set from.

1. Pick your preferred joint and click **OK**. For **Output Pose**, the **Set Transform** node emits the vector (x, y, z).

1. Over in the right pane, on the **Attributes** tab, set the **Transform space**. The options are the following.
****

## Creating and Simulating a PhysX Ragdoll

### Creating and Simulating a PhysX Ragdoll

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

Within the animation system, a ragdoll is a character's physical stand-in that you can drive to play out behaviors such as hit reactions and character death. That physical stand-in is a hierarchy of simple-shaped rigid bodies tied together by joints. Lifelike behaviors come from the animation system and the PhysX system cooperating: you author the ragdoll setup in the animation system, while PhysX takes charge of how a character moves in response to environmental interactions and outside forces. As an example, you can rig your ragdoll so the character spins as it drops when force is applied around the character's outer shoulder.

To put the **[PhysX Ragdoll](component-physx-ragdoll.md)** to work, attach it to an entity inside Lumberyard Editor. From there, the procedures below walk you through creating and controlling the ragdoll's physical stand-in.

**Important**
You can let the ragdoll interact physically with the terrain. For that, add a **[PhysX Terrain](component-physx-terrain.md)** component onto an entity in the level.
For now the **PhysX Character Controller** component doesn't work alongside the **PhysX Ragdoll** component.

By the end of this topic you'll know how to do the following:
+ Set up a ragdoll.
+ Add the ragdoll to an animation graph.
+ Simulate a ragdoll in Lumberyard Editor.

### Setting Up a Ragdoll

Setting up a ragdoll comes down to the following:
+ Define joints for the ragdoll.
+ Add ragdoll colliders.
+ Create joint limits.

On top of that, your actor has to carry a motion extraction node that serves as a root node. Your ragdoll has to carry a root node that's a direct parent of the motion extraction node. Take the Rin character: its motion extraction node is `root`, and the ragdoll root node it relies on is `'C_pelvis_JNT`, which sits as a child of `root`.

### Step 1: Define Joints for the Ragdoll

Run through the following to pick the joints for your ragdoll.

**To select joints for the ragdoll**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, on the right side of the menu bar, pick **Physics** from the drop-down list. That switches the layout.

1. Pick **File**, **Open Actor** and select your actor.

1. Inside the **Skeleton Outliner**, multi-select whichever joints you want in your ragdoll.

1. Right-click one of the selected joints, then pick **Ragdoll**, **Add to ragdoll**.
**Note**
Joints can be added to the ragdoll whenever you like.

1. Click the filter icon beside the search text box, and pick **Ragdoll joints and colliders**. That narrows the view to just the joints in the ragdoll instead of the whole animation skeleton.

Icons in the **Skeleton Outliner** signal that:
   + A joint is part of the ragdoll
   + A joint holds ragdoll colliders
   + A joint holds hit detection colliders

1. Inside the **OpenGL Render window**, the render options let you show or hide the ragdoll colliders (drawn in orange), ragdoll joint limits, and the hit detection colliders (drawn in blue).
**Note**
When your ragdoll colliders and hit detection colliders match in size, you might have to hide whichever colliders you aren't working on.

1. On the **Ragdoll** tab, you can review and edit the ragdoll properties for the selected joint — for instance the rigid body mass, sleeping threshold, and colliders.

### Step 2: Add Ragdoll Colliders

Between joints that sit next to each other in the skeleton, the ragdoll suppresses collisions on its own. So adjacent colliders are free to overlap, but a pair of colliders that aren't adjacent shouldn't intersect. Should that pair intersect, they'll collide once the ragdoll is simulated.

In the example below, the collider for the second spine joint (highlighted) is allowed to intersect the first or third spine joint. The first and third spine joints, by contrast, shouldn't intersect.

**To add a ragdoll collider**

1. Within the **Animation Editor**, on the **Ragdoll** tab, click **Add ragdoll collider**, then pick **Add box**, **Add capsule**, or **Add sphere**.

1. On the **Ragdoll** tab, work through the following in the collider properties:

1. Set the **Offset** and **Rotation** to nudge the collider into the right spot. The **Offset** and **Rotation** are measured relative to the joint transform.

1. Resize the collider by adjusting its dimensions (for a **Capsule**, for example, set the **Height** and **Radius**).

1. Pick **File**, **Save Selected Actors**. That writes the ragdoll data into the character's `.assetinfo` file. From there the Asset Processor bakes the ragdoll data into the `.actor` file.

### Step 3: Create a Joint Limit

Joint limits come switched on for every joint in your ragdoll. That lets you edit the joints and make sure each one is configured right.

The image below shows joint limits configured correctly.

**To create a joint limit**

1. Within the **Animation Editor**, in the **OpenGL Render Window**, tune the child local rotation until the red axis runs along the bone.

1. Tune the parent local rotation until the red axis sits inside the swing cone.

1. Tune the twist limit value until the line sits inside the wedge.

### Adding Your Ragdoll to an Animation Graph

Making an animation graph that drives your character's ragdoll simulation comes down to the following:
+ Prepare the actor asset.
+ Adjust the animation graph to enable the ragdoll.
+ Preview

Your character's ragdoll simulation is driven by the animation graph. As soon as your character moves into a blend tree holding a ragdoll node, the ragdoll switches on and simulates in game mode within Lumberyard Editor. Once your character leaves that state, the ragdoll switches off. Inside the Animation Editor the ragdoll node emits a bind pose.

**To create an animation graph to transition from running state to ragdoll state**

1. Within the **Animation Editor**, on the right side of the menu bar, pick **AnimGraph** from the drop-down list. That switches the layout.

1. In the **Anim Graph** pane, click the **+** icon to spin up a new animation graph.

1. Right-click the grid, then pick **Create Node**, **Sources**, **Motion**. As an alternative, from the **Anim Graph Palette**, on the **Sources** tab, drag **Motion** onto the animation graph.

1. Pick the **Motion** node in the animation graph.

1. Over in the **Attributes** pane, work through the following:

1. For **Name**, type a name for your motion — say, **Run**.

1. Click **Select motions**. Within the **Motion Selection** window, pick a motion and then click **OK**.

1. Right-click the grid, then pick **Create Node**, **Sources**, **Blend Tree**. As an alternative, from the **Anim Graph Palette**, on the **Sources** tab, drag **Blend Tree** onto the animation graph.

1. Pick the **Blend Tree** node in the animation graph.

1. Over in the **Attributes** pane, type a name for your blend tree — say, **Ragdoll**.

1. In the animation graph, run a connection from the **Motion** node to the **Blend Tree** node. For instance, connect the **Run** node to the **Ragdoll** node.

1. Double-click the **Blend Tree** node.

1. Right-click the grid, then pick **Create Node**, **Sources**, **Ragdoll**. As an alternative, from the **Anim Graph Palette**, on the **Sources** tab, drag **Ragdoll** onto the animation graph.

1. Run a connection from the **Ragdoll** node's **Output Pose** to the **Final Node** node's **Input Pose**.

1. At the root of the animation graph, pick the transition line running from the **Motion** node into the **Blend Tree** node. For instance, pick the transition line joining the **Run** node to the **Ragdoll** node.

1. Over in the **Attributes** pane, click **Add condition**, then pick **Time Condition**.

1. Under **Time Condition**, set the **Countdown Time**.

1. In the animation graph, click the **Motion** node to get a preview.

### Simulating Your Ragdoll

With your ragdoll and animation graph built, you can run the ragdoll in game mode within Lumberyard Editor.

**To simulate your ragdoll**

1. Within Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. In the **Entity Inspector**, for **Name**, type **Ragdoll**.

1. Add an **Actor** component:

1. Click **Add Component**, **Actor**.

1. In the **Actor** component, for **Actor asset**, click the browse (**...**) button.

1. Within the **Pick EMotion FX Actor** window, pick the actor you set the ragdoll up on, then click **OK**.

1. Add an **Anim Graph** component:

1. Click **Add Component**, **Anim Graph**.

1. In the **Anim Graph** component, for **Motion set asset**, click the browse (**...**) button.

1. Within the **Pick EMotion FX Motion Set** window, pick your motion set, then click **OK**.

1. In the **Anim Graph** component, for **Anim graph**, click the browse (**...**) button.

1. Within the **Pick EMotion FX Anim Graph** window, pick your animation graph, then click **OK**.

1. Click **Add Component**, **PhysX Ragdoll**.

1. To launch the level and simulate your ragdoll, press **Ctrl+G**.

## Creating Blend Trees

### Creating Blend Trees

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

Within the **Animation Editor**, an animation graph is built from nodes and connections that lay out transitions along with the way data moves between nodes. Both state machines and blend trees are supported by the **Animation Editor**. For more information about state machines, see [About State Machines](char-animation-editor-concepts-and-terms.md#understanding-state-machines).

Picture a blend tree as a left-to-right run of nodes whose input and output ports are color coded by data type. A node's input ports sit on its left side, its output ports on the right. Whatever pose is wired to the **Final Node** is what the blend tree emits; that node ships with every blend tree and can't be deleted. Choose not to wire a node to **Input Pose**, and the **Final Node** falls back to a bind pose.

**To create a blend tree**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, on the **Anim Graph** tab, click the **+** icon to make an animation graph.

1. Click the **Save** icon. Browse to the directory where you'd like your animation graph saved. Type a name for your file and then click **Save**.

1. In the center pane, on the **Anim Graph** tab, right-click the grid, then pick **Create Node**, **Sources**, **Blend Tree**.

As an alternative, from the **Anim Graph Palette**, on the **Sources** tab, drag **Blend Tree** onto the animation graph.

1. Open the blend tree node you just made by double-clicking it. Doing so adds a new link above the animation graph carrying the node name. The **Final Node** turns up as well.

1. Work through the following to add nodes and connections:

1. In the animation graph, right-click the grid and pick **Create Node**. Pick a node from these categories:
      + **Sources**
      + **Blending**
      + **Controllers**
      + **Logic**
      + **Math**
      + **Misc**

1. Do step 6a again to drop more nodes into your blend tree.

1. Wire the nodes by dragging inputs onto outputs. Watch for these color cues:
      + Gray – Dashed gray helper lines flag the ports you're allowed to connect to.
      + Green – When releasing the mouse button is okay, the connection curve goes green.
      + Red – When the connection isn't allowed, the connection curve goes red.
      + Yellow – In transition states the connection curve goes yellow, such as while you drag a connection between ports.

**Topics**
+ Creating and Visualizing Blend Spaces
+ Blending Poses with Blend Nodes

## Creating Simulated Objects

### Creating Simulated Objects

While you animate a character (actor), your actor may wear items that move out of step with the main motion. As an example, if your actor runs while wearing a backpack, the backpack may sway back and forth. To reproduce that dynamic movement, you build a simulated object. A simulated object works as a container for the bones on your actor. Inside the **Animation Editor**, you get to dictate how slack items — chains, backpacks, long hair, and so on — react to the actor's motion.

**Note**
Simulated objects don't register collisions against ragdoll colliders or against PhysX entities placed in the level.

Over this procedure, you'll do the following:

1. Build a simulated object and attach it to an actor.

1. Drop colliders onto the skeleton so the object collides with the actor's body.

1. Tune your settings so the animation comes out smoother and more realistic.

1. Watch the simulation in the render window.

### Prerequisites

Before starting, you have to do the following:
+ Using Project Configurator, turn on the [Samples Project](sample-project-samples.md).
+ Within the **Animation Editor**, finish the following:
  + Import your actor, such as the `rinActor.fbx` file
  + Create a motion set
  + Import your motions, such as the `rin_Run.fbx`

For more information, see [Step 1: Creating a Motion Set](animation-editor-quick-start.md#creating-a-motion-set-with-animation-editor).

**Topics**
+ Prerequisites
+ Setting Up a Simulated Object
+ Setting Up the Simulated Object Anim Graph Node
+ Setting Up Simulated Object Colliders
+ Using Debug Mode to Refine the Simulation
+ Using Parameters to Adjust the Animation During Runtime
