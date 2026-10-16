# Getting Started with the Animation Editor: Getting Started with the Animation Editor, Step 1: Creating a Motion Set

<a id="source-getting-started-with-the-animation-editor"></a> <a id="source-getting-started-with-the-animation-editor-1"></a> <a id="source-step-1-creating-a-motion-set"></a>

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

Run through the procedures below to get started with the **Animation Editor**.

Across this procedure, the work breaks down like so:
+ Bring in your actor file and assemble a motion set that names the motions you want for your character.
+ Put together a basic animation graph out of nodes.
+ Build a blend tree that fuses the motions, then drive the character from idle through walking to running with a slider.

The files this procedure uses come from the Samples Project. For more information, see [Samples Project](../../samples/samples-project.md).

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
