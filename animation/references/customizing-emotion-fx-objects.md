# Customizing Emotion Fx Objects, Customizing State Machine Routing With Sparse Motion Sets, Simple Jacklocomotion Sample, Using Math Nodes ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Customizing EMotion FX Objects; Customizing State Machine Routing with Sparse Motion Sets; Simple\_JackLocomotion Sample; Using Math Nodes; Motion Sets Interface; Motions Interface; Animation Editor Nodes; Getting Started with the Animation Editor.

## Customizing EMotion FX Objects

### Customizing EMotion FX Objects

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

Registering object types of your own is supported through the EMotion FX API, including state machine nodes, blend tree nodes, transitions, and conditions. Those custom object types can live in your game code or in a custom gem. This hands you granular control over the Lumberyard animation system.

### Registering Custom Objects

Ahead of registering custom objects, activate the EMotion FX `SystemComponent` so the EMotion FX runtime initializes correctly. Then issue an EBus call to the `EMotionFXRequestBus::Events::RegisterAnimGraphObjectType` method. One way to be sure the EMotion FX runtime is up is to register your custom node from a component that declares a dependency on `EmotionFXAnimationService`. There's no need to instantiate the EMotion FX `SystemComponent` yourself or call `Activate` by hand; component dependencies handle those for you.

**To register your custom node**

1. In your custom gem or game project code, define your subclass of `EMotionFX::AnimGraphObject`.

1. Create a subclass of `AZ::Component`.

1. In your component's `GetDependentServices()` method, add the dependency to `EmotionFXAnimationService`:

```
   dependent.push_back(AZ_CRC("EmotionFXAnimationService", 0x3f8a6369));
   ```

1. In your component's `Activate()` method, register your node type:

```
   EmotionFXAnimation::EMotionFXRequestBus::Broadcast(
     &EmotionFXAnimation::EMotionFXRequestBus::Events::RegisterAnimGraphNodeType,
       MyCustomNode::Create(nullptr)
   );
   ```

### Implementing AnimGraphObject Subclasses

For every object in the animation graph, `AnimGraphObject` is the base class. Its base-class constructor is protected; rather than constructing objects directly, you instantiate them with the `Create()` method. To spin up further instances, the Lumberyard animation system (EMotion FX) takes an existing `AnimGraphObject` and invokes its `Clone()` method.

Every `AnimGraphObject` subclass owns a unique type ID, which handles serializing an object to and unserializing it from an `.animgraph` file. To declare an object's type ID, you use a public anonymous enum carrying a `TYPE_ID` member.

In implementing an `AnimGraphObject` subclass, you must define the following methods:

| Method | Description |
| --- | --- |
| uint32 GetBaseType() const | Names the object's base type. There are three base types: nodes, transitions, and conditions. |
| const char* GetTypeString() const | Supplies the object type name in string form. |
| const char* GetPaletteName() const | Supplies the name shown to the user in the UI. |
| AnimGraphObject::ECategory GetPaletteCategory() const | Names where in the UI palette or tab the object belongs. |
| AnimGraphObject* Clone(AnimGraph* animGraph) | Builds a new instance of the same object type, with the clone's animation graph set to animGraph. |
| AnimGraphObjectData* CreateObjectData() | Builds a new AnimGraphObjectData instance. This stands for the data unique to each type of node within an AnimGraphInstance. |

## Customizing State Machine Routing with Sparse Motion Sets

### Customizing State Machine Routing with Sparse Motion Sets

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

You may hit a case where you've got different characters that lack the exact motions of the character you originally built the animation graph for. Rather than duplicating big chunks or authoring brand-new animation graphs per character, you can let all your characters share one animation graph.

Whether transitions and routes into a motion state in a state machine are allowed or denied can hinge on whether the given motion entry exists.

**Topics**
+ Sparse Motion Sets
+ Hierarchical Motion Sets and Overwriting Motion Entries
+ Customizing State Machines Based on Motion Sets

### Sparse Motion Sets

Inside a motion set is a list of motion entries. Every motion entry carries a motion ID that you get to define — for instance, you might name a motion ID *Walk* or *Jump*. The motion entry maps that custom motion ID, such as *Walk*, onto a specific motion file like `/SampleProject/Animations/Human_Walk.motion`.

You add motion entries to a motion set with the **+** icon or the folder icon in the motion set window. The **+** icon spins up a new motion entry where you can set the motion ID, yet leaves it unassigned to any motion file. Clicking the folder icon lets you pick a motion to bring in; from the motion file name, a default motion ID gets generated for you.

A *sparse motion set* is one whose motion entries have no motion file assigned to them.

Pick an unassigned motion entry on a motion state in a state machine, and the motion gains a red border around the node. Should the motion state activate, the character drops to a bind pose. In the example below, the character's animation graph never moves from idle to jump because the **Jump** node draws on a sparse motion set with no motion file assigned. So the character stays put in the **Idle** node.

### Hierarchical Motion Sets and Overwriting Motion Entries

A motion set is allowed to hold child motion sets kept in the same file. Each child motion set inherits all the motion entries from the parent.

In the example below, a hierarchical motion set holds the **Human** motion at the root level. The **Zombie** motion set, a child, inherits from the parent **Human** motion set. The **Zombie** motion set carries no motion entry of its own for `Jump`.

**Example : Hierarchical Motion Set**

**Human (motion set)**
+ + Idle – `GenericIdle.motion`
+ + Walk – `GenericWalk.motion`
+ + Jump – `GenericJump.motion`

**Zombie (motion set)**
  + + Walk – `ZombieWalk.motion`

Since the parent motion set defines the `Jump` motion entry along with a motion file, the child motion set inherits that motion. So when the **Zombie** motion set activates, characters carrying it play the human `Jump` motion.

To keep your zombie characters from jumping, switch off inheritance for that one motion. Within the child motion set, create a new motion entry named `Jump` and flag it as unassigned. That way you override the parent's motion entry, by leaving it unassigned for the child motion set.

**Example : Child Motion Set with Unassigned Jump Motion**

**Human (motion set)**
+ + Idle – `GenericIdle.motion`
+ + Walk – `GenericWalk.motion`
+ + Jump – `GenericJump.motion`

**Zombie (motion set)**
  + + Walk – `ZombieWalk.motion`
  + + Jump – *Unassigned*

The **Zombie** motion set draws the `Idle` motion from the parent motion set, customizes the `Walk` motion, and switches off the `Jump` motion.

With hierarchical motion sets, creating a motion entry and unassigning it is what turns off inheritance from the parent motion set. Outside of hierarchical motion sets, that comes to the same thing as having no motion entry with the given motion ID.

### Customizing State Machines Based on Motion Sets

A single animation graph can be shared among several characters. A pair of characters running off one shared graph can each work with its own motion set. For instance, you might have a human character on the human motion set and a zombie character on the **Zombie** motion set, both drawing from one animation graph.

You can set up the state machine to steer clear of motion states that are unassigned. Here, you'd rather the zombie not move into the **Jump** state, since that motion was left unassigned for the zombie motion set.

**To configure the state machine to avoid motion sets**

1. Within the **Anim Graph**, pick the transition line between your motion nodes. For instance, you might select the transition line between the **Idle** and **Jump** nodes.

1. On the **Attributes** pane, click **Add Condition**, then pick **Motion Condition**.

1. For **Motion**, pick the **Jump** state.

1. For **Test Function**, pick **Is Motion Assigned?**.

Because the **Zombie** motion set has no motion file assigned for `Jump`, the character can't move from the idle to the jump state. The condition's traffic light goes red and blocks the transition. This gives you control over whether a character is allowed to enter a particular motion state.

## Simple\_JackLocomotion Sample

### Simple_JackLocomotion Sample

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

This sample level features Jack the robot in a basic environment and shows off how the **Animation Editor** draws on actors, motion sets, and animation graphs to drive character behavior. The animations you can play include idle, walk, run, and navigate.

The Simple_JackLocomotion sample level lives in the `\dev\SamplesProject\AnimationSamples` directory. Its assets live in the `\dev\SamplesProject\AnimationSamples\Simple_JackLocomotion` directory.

With the sample level open, head to the **Perspective** viewport in Lumberyard Editor and use the following keyboard keys and mouse controls:
+ To start the level, press **Ctrl+G**.
+ To move forward, left, backward, and right, press the **W**, **A**, **S**, and **D** keys, respectively.
+ To look around, move the pointer.
+ To toggle the **LookAt** node on and off during the idle animation, press **Tab**.
+ To aim, hold the left mouse button.
+ To exit game mode, press **Esc**.

A controller hooked up to your computer works as well:
+ To control the movement direction, use the left joystick.
+ To control the camera navigation around the character, use the right joystick.
+ To toggle the character aim on and off, press the right trigger.
+ To toggle the **LookAt** node on and off during the idle animation, press the left trigger.

## Using Math Nodes

### Using Math Nodes

Lumberyard's **Animation Editor** ships with a set of math nodes that run math operations on various kinds of input. Those math nodes pass the result(s) of the operation along as output.

**Topics**
+ Rotation Math 2 Node
+ Rotation Limit Node
+ Vector Decompose Nodes
+ Boolean Logic Node

### Rotation Math 2 Node

With the **Rotation Math 2** node, you can run math operations on incoming rotations, which take the form of [quaternions](ly-glos-chap.md#quarternion).

This node multiplies the input rotation by the **Default Value** you set to express an output rotation. The **Default Value** stands in as the rotation for an unconnected input, and you supply it as Euler angle degrees — that is, rotation around the X, Y, and Z axes.

**To use the Rotation Math 2 node**

1. Run the **Output Rotation** output rotation output(s) into the input(s) of the **RotationMath2** node.

1. Pick the **RotationMath2** node.

1. Over in the right pane, on the **Attributes** tab, set the **Math Function**. The options are the following:.
**Rotate**
Multiplies two input quaternions, or one input with the **Default Value**.
**Inverse rotate**
Multiplies the **x** input by the inverse of the **y** input. You can also lean on this to work out X's rotation relative to Y.

1. If just one input rotation exists, set the unconnected rotation values (X, Y, Z) for the **Default Value**.

### Rotation Limit Node

With the **Rotation Limit** node, you can constrain an input rotation. To pull that off, the node breaks the quaternion's rotations apart along the relevant axes and confines their angles to a range. You set the minimum and maximum possible angle values to clear up any ambiguity between the shortest- or longest-path angle that two values describe.

**To use the **Rotation Limit** node**

1. Run a rotation output into the **Input Rotation** of the **RotationLimit** node.

1. Pick the **RotationLimit** node.

1. IIn the right pane, on the **Attributes** tab for **Rotation limits**, key in **Min angle** and **Max angle** values for **X**, **Y**, and **Z**.
**Note**
The **Min angle** can't go above the **Max angle**. Should it, the error shows up in red and the value won't commit to the graph.

1. For **Twist axis**, pick the **X**, **Y**, or **Z Axis**.

What the **Twist axis** names is the axis along which the **Rotation Limit** node decomposes the rotation and applies the constraints you've edited.

### Vector Decompose Nodes

With **Vector Decompose** nodes, you can emit one or more specific values out of a vector.

**Example**
Say you have a 3D vector XYZ marking a position in a 3D world, but a computation only needs its height (Z). You'd feed your vector into a **Vector3Decompose** node and use just the Z output for the calculation.

You can skip **Vector Decompose** nodes entirely when all you're doing is adding or subtracting a single X, Y, Z, or W position. For routine **Vector3**-to-**Vector2** (and the reverse) conversion, or **Vector3**-to-**Vector4** (and the reverse) conversion, the **Animation Editor** converts vectors automatically like so:
+ **Vector2** to **Vector3** – Adds the **Z** component set to `0`.
+ **Vector3** to **Vector2** – Ignores the **Z** component from **Vector3**.
+ **Vector3** to **Vector4** – Adds the **W** component set to `0`.
+ **Vector4** to **Vector3** – Ignores the **W** component from **Vector4**.

### Boolean Logic Node

With the **Boolean Logic** node, you can run a function across a pair of boolean inputs. A boolean always holds `1` or `0` — true or false — much like a check box. To the **Boolean Logic** node, anything non-zero reads as true (`1`) while zero reads as false (`0`). So `0.54`, `10.43`, and -`2.25` all register as true (`1`); only `0.0` registers as false (`0`).

For the output type, you can draw from the **Float** output or the **Bool** output. A `0` or `1` comes out of the **Bool** output, whereas the **Float** output emits a float value you set in the attributes.

### Boolean Logic Node Attributes

A set of attributes on the **Boolean Logic** node runs operations on boolean values.

****

| Attribute | Description |
| --- | --- |
| **Name** | Name of the node. |
| **Logic Function** | Lets you set the following functions against the boolean inputs: |
| **Default Value** | Stands in as a second value whenever only one input value is given. |
| **Float Result When True** | Sets a float value to emit when the boolean function comes out true (`1`). You also have to use the **Float** output connector to send this value out. |
| **Float Result When False** | Sets a float value to emit when the boolean function comes out false (`0`). You also have to use the **Float** output connector to send this value out. |

## Motion Sets Interface

### Motion Sets Interface

Turn to the **Motion Set** pane to build motion set files and load motion files into them.

In the **Motion Sets** pane, you can do the following:

1. **Motion Sets Management** – Add, open, save, or delete motion sets.

1. **Motion Sets** – Add, open, or delete the motion files in the selected motion set.

## Motions Interface

### Motions Interface

Turn to the motions pane to bring in and manage the motion files within a motion set.

In the **Motions** pane, you can do the following:

1. Add, save, open, or delete motions.

1. **Motion Properties** – Set how you want the motion to animate along with the motion's play speed.

## Animation Editor Nodes

### Animation Editor Nodes

The nodes below are the ones available in the Animation Editor.

**Topics**
+ Creating Blend Trees
+ Controller Nodes
+ Simplify Node Groups with Hub Nodes
+ Using Math Nodes
+ Actions

## Getting Started with the Animation Editor

### Getting Started with the Animation Editor

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

Run through the procedures below to get started with the **Animation Editor**.

Across this procedure, the work breaks down like so:
+ Bring in your actor file and assemble a motion set that names the motions you want for your character.
+ Put together a basic animation graph out of nodes.
+ Build a blend tree that fuses the motions, then drive the character from idle through walking to running with a slider.

The files this procedure uses come from the Samples Project. For more information, see [Samples Project](sample-project-samples.md).

The files for this procedure live in the following directory:

`lumberyard_version\dev\SamplesProject\AnimationSamples\Simple_JackLocomotion`

**Topics**
+ Step 1: Creating a Motion Set
+ Step 2: Creating an Animation Graph
+ Step 3: Blending the Animations

### Step 1: Creating a Motion Set

The procedure below has you bring in your character, Jack the robot, pick the motions you want, and then load those motions into a motion set.

**To create a motion set**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within Animation Editor, pick **Layouts**, **AnimGraph**.

1. Within the **Animation Editor**, pick **File**, **Open Actor** and browse to the `AnimationSamples\Simple_JackLocomotion` directory.

1. Pick the `JackBind_ZUp.fbx` file, then click **OK**.

Your character Jack turns up in the **Animation Editor**.

1. On the **Motion Sets** tab, under **Motion Set Management**, click the **+** icon to add a motion set.

1. Pick the **MotionSet0** node.

1. In the **Motion Set** pane, click the folder icon to add motions.

1. Browse to the `AnimationSamples/Simple_JackLocomotion` directory, and pick the following files:
   + `Jack_Idle_ZUp.fbx`
   + `Jack_Strafe_Run_Forwards_ZUp.fbx`
   + `Jack_Strafe_Walk_Forwards_ZUp.fbx`

1. Click **OK**.

1. In the **Motion Set Management** pane, click the **Save** icon.

1. Browse to the `/SamplesProject/AnimationSamples/Simple_JackLocomotion` directory. For the file name, type **quickstart**, then click **Save** to save the `quickstart.motionset` file.

### Step 2: Creating an Animation Graph

The procedure below has you build an animation graph along with its nodes.

**To create an animation graph**

1. On the **Anim Graph** tab, click the **+** icon to make an animation graph.

1. Click the **Save** icon.

1. Browse to the `/SamplesProject/AnimationSamples/Simple_JackLocomotion` directory. For the file name, type **quickstart**, then click **Save** to save the `quickstart.animgraph` file.

1. On the **Anim Graph** tab, right-click the grid, then pick **Create Node**, **Sources**, **Motion**.

1. Pick the **Motion0** node and, in the **Attributes** pane, click **Select motions**. Within the dialog box, pick `Jack_Idle_ZUp.fbx`, then choose **OK**.

1. Right-click the grid, then pick **Create Node**, **Sources**, **Blend Tree**.

1. From the **Motion0** node, click and drag a line over to the **BlendTree0** node. A transition line with an arrow ties the nodes together.

1. From the **BlendTree0** node, click and drag a line over to the **Motion0** node.

1. In the **Parameters** pane, click the **+** icon to make a parameter.

1. Leave the **Value type** parameter on its default, **Float (slider)**.

1. For **Name**, rename `Parameter0` to **speed**.

1. Click **Create**.

1. In the animation graph, pick the transition line running from the **Motion0** node into the **BlendTree0** node.

1. Over in the **Attributes** pane, click **Add condition**.

1. Within the **Select a Condition** dialog box, pick **Parameter Condition**, then click **Add Condition**.

1. In the **Attributes** pane, under **Parameter Condition**, click **Select parameter** and pick **speed**.

1. For **Test Function**, leave the default value of **param > testValue**. What this means: once the speed climbs above zero, the idle motion gives way to the blend tree, and the character starts moving.

1. In the animation graph, pick the transition line running from the **BlendTree0** node into the **Motion0** node.

1. Over in the **Attributes** pane, click **Add condition**.

1. Within the **Select a Condition** dialog box, pick **Parameter Condition**, then click **Add Condition**.

1. In the **Attributes** pane, under **Parameter Condition**, click **Select parameter**. Pick **speed**, then click **OK**.

1. For **Test Function**, pick **param == testValue**. What this means: once the speed drops back to zero, the motion returns to idle, and the character stops moving.

### Step 3: Blending the Animations

The procedure below has you put the blend tree node to work building your blend tree, which mixes the walk and run animations together.

**To blend the animations**

1. In the animation graph, double-click the **BlendTree0** node.

1. Right-click the grid and pick **Create Node**, **Sources**, **Motion**.

1. Pick the **Motion1** node.

1. Over in the **Attributes** pane, choose **Select motions**.

1. Within the **Motion Selection Window**, pick `jack_strafe_walk_forwards_zup`, then click **OK**.

The attributes for the **Motion1** node ought to look like this:

1. In the animation graph, right-click the grid and pick **Create Node**, **Sources**, **Motion**.

1. Pick the **Motion2** node.

1. Over in the **Attributes** pane, click **Select motions**.

1. Within the dialog box, pick `jack_strafe_run_forwards_zup`, then click **OK**.

The attributes for the **Motion2** node ought to look like this:

1. Right-click the grid and pick **Create Node**, **Blending**, **Blend Two**.

1. Pick the **BlendTwo0** node.

1. In the **Attributes** pane, for **Sync Mode**, pick **Full Clip Based**.

1. For the **Motion1** node, pick the **Output Pose** box and drag the connector over to the **Pose 1** input of the **BlendTwo0** node.

1. For the **Motion2** node, pick the **Output Pose** box and drag the connector over to the **Pose 2** input of the **BlendTwo0** node.

1. For the **BlendTwo0** node, pick the **Output Pose** box and drag the connector over to the **Input Pose** of the **FinalNode0** node.

Your blend tree ought to look like the following:

1. Right-click the grid and pick **Create Node**, **Sources**, **Parameters**.

1. Right-click the grid and pick **Create Node**, **Math**, **Smoothing**.

1. For the **Parameters0** node, pick the **speed** output box and drag the connector over to the **Dest** input box of the **Smoothing0** node.

1. For the **Smoothing0** node, pick the **Result** output box and drag the connector over to the **Weight** input box of the **BlendTwo0** node.

Your blend tree ought to look like the following:

1. Within the **Animation Editor**, pick **File**, **Save All**. Then, in the dialog box, click **OK**.

1. Browse to the `/SamplesProject/AnimationSamples/Simple_JackLocomotion` directory. For the file name, type **quickstart**, then click **Save** to save the workspace.

1. On the **Anim Graph** tab, click the **Play** button. Your character should now animate in the idle mode.

1. In the **Parameters** pane, slide the **speed** control to the right to make Jack walk. Slide it further right to make Jack run.
