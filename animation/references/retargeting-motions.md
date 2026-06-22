# Retargeting Motions, Advanced Rinlocomotion Sample, Animation Editor User Interface, Simplify Node Groups With Hub Nodes ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Retargeting Motions; Advanced\_RinLocomotion Sample; Animation Editor User Interface; Simplify Node Groups with Hub Nodes; Using Morph Targets to Deform Characters; Using Tags with Animation Graphs; Actor and effects animation in Lumberyard.

## Retargeting Motions

### Retargeting Motions

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

Turn to the Animation Editor to retarget motions from one actor onto another actor. That lets you reuse motions you've already authored for an actor, and rough out placeholder motions on other actors while purpose-built ones are still being made. The retarget feature also matters for keeping actors scaled right. Switch it off and the receiving actor would stretch and shrink to match the original actor the motion was captured on; switch it on and the receiving actor holds its own size.

As an example, picture a human character standing six feet tall whose motions were recorded for that actor, plus a giant character standing 18 feet tall. Play the human character's motions on the giant character without retargeting, and the giant scales down to the human character's size. Switch the retarget feature on, and the giant character keeps its full 18-foot height.

**Important**
For retargeting to work, your assets **must** satisfy these requirements:
Across **every** motion, the first frame has to be the actor's bind pose. For instance, if you have an animation spanning frames 1-100, drop the actor's bind pose (skinned mesh and bones) onto frame 0.
The bone naming and the hierarchy **must** match exactly across the original actor and the actor being retargeted. The receiving actor *may* carry extra leaf bones in its hierarchy, but the two hierarchies must agree wherever retargeting actually happens.

**Note**
When the retargeted actor already shares the original actor's bone names and transforms, you can skip the retarget motions procedure entirely.

**To retarget motions**

1. In your DCC tool, place the actor's bind pose — skinning and bones included — at frame one of your motion, then export that file out to Lumberyard. For more information, see [Importing Assets into Lumberyard](asset-pipeline-importing.md).

1. Open Lumberyard Editor.

1. Within the **Asset Browser**, right-click the file you imported, and pick **Edit Settings**.

1. Within the **Fbx Settings** window, on the **Motions** tab, pick **Add Modifier**, **Motion range**.
**Note**
Should the **Motion range** modifier not show up, make sure your `.fbx` file has keyframes.

1. Under **Motion range**, work through the following:

1. Set the **Start frame** to the frame without the bind pose. For instance, if the original actor's bind pose sits on frame 0, set the **Start frame** to 1. That keeps the bind pose from playing in your motion.

1. Set the **End frame** to your motion's last frame. Going by the example in the previous step, the last frame would be 100.

1. Click **Update**.
**Note**
Should you hit an error, check the number of keyframes in your motion, and update the **End frame**.

The frame settings show up in the following example:

1. Do steps 1 through 5 again for all the motions you want to retarget.

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, in the center pane, on the **Anim Graph** tab, open your [animation graph](animation-editor-animation-graph-user-interface.md).

1. Over in the right pane, on the **Attributes** tab, select the **Retarget** check box.
**Note**
You can also toggle the retarget feature on the **Motion**, **Blend Space 1D**, and **Blend Space 2D** nodes.

1. On the **Anim Graph** tab, save your animation graph.

1. To now run your motions and animation graph on a different actor:

1. Within the **Animation Editor**, pick **File**, **Open Actor**, and select the actor to retarget.

1. In the center pane, on the **Motion Sets** tab, open the motion set holding the motions you modified earlier.

1. In the center pane, on the **Anim Graph** tab, open the animation graph you saved earlier.

1. Confirm that the actor carrying the retargeted motions and animation graph behaves like the original actor.

## Advanced\_RinLocomotion Sample

### Advanced_RinLocomotion Sample

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

This sample level features the Rin character in a simplified environment and shows off how the **Animation Editor** draws on actors, motion sets, and animation graphs to drive character behavior. The animations you can play include idle, walk, run, turn, and several attacks.

The Advanced_RinLocomotion sample level lives in the `\dev\SamplesProject\Samples\Advanced_RinLocomotion` directory. Its assets live in the `\dev\SamplesProject\AnimationSamples\Advanced_RinLocomotion` directory.

With the sample level open, head to the **Perspective** viewport in Lumberyard Editor and use the following keyboard keys and mouse controls:
+ To start the level, press **Ctrl+G**.
+ To move forward, left, backward, and right, press the **W**, **A**, **S**, and **D** keys, respectively.
+ To look around, move the pointer.
+ To attack, press the left mouse button.
+ To jump, press the **Space** key.
+ To exit game mode, press **Esc**.

A controller hooked up to your computer works as well:
+ To control the movement direction, use the left joystick.
+ To control the camera navigation around the character, use the right joystick.
+ To attack, press **X**.
+ To jump or dive roll, press **A**.
+ To zoom in the camera, press the right trigger.
+ To zoom out the camera, press the left trigger.
+ To snap the camera to the back of the character, press the right joystick.

## Animation Editor User Interface

### Animation Editor User Interface

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

**Topics**
+ Opening Animation Editor
+ Anim Graph Interface
+ Motion Sets Interface
+ Motions Interface

### Opening Animation Editor

The **Animation Editor** opens out of Lumberyard Editor.

**To open the Animation Editor**
+ From Lumberyard Editor, choose **Tools**, **Animation Editor**.

Within the **Animation Editor**, the following are available to you:

1. The menu bar lets you handle these tasks:
   + Open actor files.
   + Open, create, and save your workspaces.
   + Select and deselect actor instances.
   + Change the layout view of the editor.
   + Display or hide menus for the **Animation Editor**.

1. View your character in the perspective window.

1. **Anim Graph** – View and edit your animation graph to define your character's behavior.

1. **Anim Graph Palette** – Drag and drop nodes into the animation graph grid.

1. **Anim Graphs Navigation** – View the hierarchy of your nodes.

1. **Parameters** – View, add, edit, or delete parameters for the animation graph.

1. **Attributes** – View, add, edit, or delete attributes for the selected node in the animation graph.

1. **Resource Management** – Add, load, save, and delete animation graphs.

1. **Recorder** – View what triggers the recording and manage the playback options.

1.  **Time View** – View recorded debug information and edit event tracks of the selected motion.

## Simplify Node Groups with Hub Nodes

### Simplify Node Groups with Hub Nodes

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

A **Hub** node works as a connection point joining groups of nodes within an animation graph. This pass-through node emits, or forwards along, the pose of whichever node fed into it. Hub nodes cut down the complexity of transitions by serving as the central point in a state machine. Wire several nodes to hubs and you can fold together transition lines sharing the same conditions, then arrange the nodes so the resulting state machine stays easy to follow.

**Example**
The following animation graph holds many groups and transitions.

The very same graph, with **Hub** nodes added, simplifies transitions between the groups, which leaves the graph cleaner and easier to read.

**To use Hub nodes in your animation graph**

1. Drop a **Hub** node into an animation graph using one of these approaches:
   + From the **Anim Graph Palette**, choose the **Sources** tab and drag **Hub** onto the graph.
   + In the graph, right-click and pick **Create Node**, **Sources**, **Hub**.

1. Repeat to drop in as many **Hub** nodes as you need.

1. Between the **Hub** nodes, add multiple like nodes — motion nodes or state machines, say — and create transitions.
**Example**

Placing transitions between motions in between two **Hub** nodes simplifies them.

Here, the transition between **attack01** and **Hub0** is a shared one. Take the **Hub0** node away, and you'd then have to add those two conditions off **attack01** onto each of the four transitions leading into the **attack01*** nodes, one by one.

1. For every transition entering a **Hub** node, set its **Transition Time** to `0.0` seconds. That keeps an extra delay from being tacked onto the transition.

## Using Morph Targets to Deform Characters

### Using Morph Targets to Deform Characters

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

A morph target is a deformed mesh stored as a series of vertex positions. Morph targets also go by the names blend shapes or vertex-level deformations. You can put morph targets to work warping a character's face to animate facial expressions, or reshaping a character's body part to correct unwanted skinning deformation. You can also fake the way clothing deforms on a character.

Within the **Animation Editor**, you can drive morph targets through one of the following nodes:
+ **Motion** node – Runs morph target animations the same way it runs skeletal ones.
+ **Morph Target** node – Drives morph targets by varying their weight while the game runs.

### Prerequisites

To put morph targets to work in the **Animation Editor**, you have to do the following:
+ Prepare your asset for `.fbx` export. For more information, see [Customize FBX asset export with FBX Settings](fbx-intro.md).
+ Create and animate morph targets on your character in your DCC tool (Maya, for example).
+ Export the character as an `.fbx` file.

**Topics**
+ Prerequisites
+ Importing Morph Targets
+ Opening Actor Files
+ Previewing Morph Targets on Actors
+ Creating Motion Nodes with Morph Targets
+ Creating Morph Target Nodes

### Importing Morph Targets

Bring an `.fbx` file into Lumberyard and every morph target and morph target motion in that file comes in as part of the actor. That lets you open your actor file in the **Animation Editor** with no further steps.

You can also change the way morph targets are imported.

**To change how morph targets are imported**

1. Within the **Asset Browser**, right-click your `.fbx` file and pick **Edit Settings**.

1. Within the **FBX Settings** window, click the **Actors** tab.

A modifier turns up to signal that morph targets will be imported.

1. Click the button beside the **Select morph targets** field.

1. Within the **Select nodes** window, pick the morph targets you want imported, then click **Select**.

1. Within the **FBX Settings** window, click **Update** to save your changes.

**To change how morph target motions are imported**

1. Within the **Asset Browser**, right-click your `.fbx` file and pick **Edit Settings**.

1. Within the **FBX Settings** window, click the **Motions** tab.
**Note**
If your `.fbx` file holds morph target animations, a modifier turns up to signal that morph target motions will be imported. You can drop the modifier if you'd rather keep the morph target motions out of your `.motion` file.

1. Click **Update** to save your changes.

### Opening Actor Files

Open your actor file in the **Animation Editor** and, by default, all morph targets and morph target motions come in with it. To change the way morph targets are imported, see Importing Morph Targets.

**To open an actor file**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, pick **File**, **Open Actor**.

1. Within the **Pick EMotion FX Actor** window, pick an actor to import, then click **OK**.

### Previewing Morph Targets on Actors

Ahead of time, you can take a look at an actor's morph targets.

**To preview morph targets**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, pick **View**, **Morph Targets**.

1. Within the **Morph Targets** window, take a look at morph target shapes on your actor by running through the following:

1. Select the **Select All** check box.

When this is on, the morph target sliders take priority over the morph target motions playing on your actor.

1. Slide the controls beside the morph target name to watch the actor's mesh deform.

1. Click **Edit** beside the morph target to tune the slider's range as needed. The default range runs `0` to `1`.

1. After the preview, uncheck the **Select All** box and shut the **Morph Targets** window.

### Creating Motion Nodes with Morph Targets

Building a motion node with morph targets runs much like the other ways of generating a motion node.

**To create a motion node with morph targets**

1. Within the **Animation Editor**, on the **Motion Sets** tab, under **Motion Set Management**, do one of the following:
   + Click the **+** icon to create a motion set.
   + Click the folder icon to open the **Pick EMotion FX Motion Set** window and pick a motion set to import. Click **OK**.

1. In the **Anim Graphs** pane, click the **+** icon to make an animation graph.

1. Drag the **Motion** node out of the **Sources** tab in the **Anim Graph Palette** onto the animation graph.

1. In the animation graph, pick the **Motion** node you added.

1. Over in the **Attributes** pane, click **Select motions**.

1. Within the **Motion Selection** window, pick the motion holding the morph targets you want imported, then click **OK**.

### Creating Morph Target Nodes

As an alternative to building a motion node with morph targets, you can drop in a **Morph Target** node to animate morph targets straight inside the animation graph.

**To create a morph target node**

1. Within the **Animation Editor**, drag the **Blend Tree** node out of the **Sources** tab in the **Anim Graph Palette** onto the animation graph.

1. In the animation graph, double-click the **Blend Tree** node. You should see a **Final Node** node along with additional nodes in the **Anim Graph Palette**.

1. Drag the **Morph Target** node out of the **Blending** tab in the **Anim Graph Palette** onto the animation graph.

1. Work through the following to add a bind pose for use as an input pose:

1. Drag the **Bind Pose** node out of the **Sources** tab in the **Anim Graph Palette** onto the animation graph.

1. Run a connection from the **Bind Pose** node's **Output Pose** to the **Morph Target** node's **Input Pose**.

1. Work through the following to add a parameter that controls the morph target's weight:

1. Drag the **Parameters** node out of the **Sources** tab in the **Anim Graph Palette** onto the animation graph.

1. In the **Parameters** pane, click the **+** icon to make a parameter.

1. Within the **Create Parameter** window, work through the following:

1. For **Value Type**, pick **FloatSlider**.

1. For **Minimum** and **Maximum**, keep the default values.

1. Click **Create**.

1. In the animation graph, work through the following:

1. Run a connection from the **Parameter** node's **Parameter** to the **Morph Target** node's **Morph Weight**.

1. Run a connection from the **Morph Target** node's **Output Pose** to the **Final Node** node's **Input Pose**.

1. In the animation graph, pick the **Morph Target** node if it isn't already selected.

1. Over in the **Attributes** pane, click **select morph targets**.

1. Within the **Morph target selection** window, pick the morph target you want imported, then click **OK**.

The morph target gets updated in the **Morph Target** node in the animation graph and in the **Attributes** pane.

1. In the **Anim Graphs** pane, activate the animation graph by double-clicking the name.

1. In the **Parameters** pane, slide the control to play the animation.

## Using Tags with Animation Graphs

### Using Tags with Animation Graphs

****

| --- |
| This capability ships as a [preview] release, so expect it to change.  |

Within the **Animation Editor**, tags give you a way to record what state a character is in right now and to govern how it moves between states. A tag behaves as a Boolean flag that sits in one of two positions — active (enabled) or inactive (disabled). Happy, Holding Sword, and Left Leg Injured are the kinds of labels a tag might carry.

### Adding Tags

Under the hood, each tag corresponds to an animation graph parameter. Defining a parameter lets you hand a distinct value to every entity that shares one animation graph and that same parameter. Take the **Speed** parameter as an example: each entity driving the graph can run at its own value. The same goes for tags — you might leave Holding Sword active on one entity while Happy is the active tag on another. Parameters are covered in more depth under [About Parameters](char-animation-editor-concepts-and-terms.md#animation-graph-parameters).

**To create a tag**

1. Open the **Animation Editor** from the **Tools** menu in Lumberyard Editor.

1. Over in the **Parameters** pane of the **Animation Editor**, press the **+** button.
![[Image NOT FOUND]]

1. When the **Create Parameter** dialog box appears, fill it in as follows:

1. Set **Value type** to **Tag**.

1. Give your tag a name under **Name**.

1. Optionally type a note for the tag under **Description**.

1. Under **Default**, tick the check box if you want the tag enabled.
![[Image NOT FOUND]]

1. Choose **Create**.

### Adding Conditions to Tags

Tag conditions are the mechanism that lets the state machine swap which state is active. For instance, you can pick one jump animation or another according to which tag is on — reaching Awesome Jump would mean turning on the Freaky, Awesome, and Happy tags.

![[Image NOT FOUND]]

Tags also combine with wildcard transitions, which is handy for singling out a state that every other state should be able to reach. By wildcard transition we mean a transition that may start from any node. In the figure above, the arrow placed to the left of **Idle** is that wildcard transition — so any state can move into **Idle** as long as the wildcard transition's condition holds.

Two attributes make up a tag condition: test function and tags.

![[Image NOT FOUND]]

**Test Function**
Sets which tag status is needed for the condition to pass.

These are the choices on offer:
+ **All tags active** – Unless every tag is active, the condition stops the change.
+ **One or more tags inactive** – The change is blocked unless a minimum of one tag is inactive.
+ **One or more tags active** – The change is blocked unless a minimum of one tag is active.
+ **No tag active** – Unless every tag is inactive, the condition stops the change.

**Tags**
Names the tags that the condition looks at.

To attach a tag to a condition, first click the transition line running between your nodes. Then, in the **Attributes** pane, choose the values you intend to apply.

![[Image NOT FOUND]]

**Note**
Only tags already present in the **Parameters** pane are selectable here. See [Adding Tags](#animation-editor-adding-tags) for more.

## Actor and effects animation in Lumberyard

### Actor and effects animation in Lumberyard

### Working with animation in Lumberyard

Find out how to bring game characters and other actors to life across your Lumberyard scenes and cinematics, and how to layer in particle-based animation effects as well.

**In this section:**

| Topic area | Description |
| --- | --- |
| [Character animation](char-intro.md) | Find out how to build and animate game characters and other actors throughout your Lumberyard game scenes and levels with the Animation Editor and EMotionFX (EMFX). |
| [Particle effects](particle-intro.md) | Find out how to layer particle-based effects onto your Lumberyard game scenes and levels by means of the Particle Editor. |
| [Cinematics](cinematics-intro.md) | Find out how to author in-game cinematic sequences using the Track View Editor together with component entities. |
