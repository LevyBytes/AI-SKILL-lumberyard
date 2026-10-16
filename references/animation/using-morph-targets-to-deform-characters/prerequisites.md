# Using Morph Targets to Deform Characters: Using Morph Targets to Deform Characters, Prerequisites, Importing Morph Targets, Opening Actor Files

<a id="source-using-morph-targets-to-deform-characters"></a> <a id="source-using-morph-targets-to-deform-characters-1"></a> <a id="source-prerequisites"></a> <a id="source-importing-morph-targets"></a> <a id="source-opening-actor-files"></a>

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

A morph target is a deformed mesh stored as a series of vertex positions. Morph targets also go by the names blend shapes or vertex-level deformations. You can put morph targets to work warping a character's face to animate facial expressions, or reshaping a character's body part to correct unwanted skinning deformation. You can also fake the way clothing deforms on a character.

Within the **Animation Editor**, you can drive morph targets through one of the following nodes:
+ **Motion** node – Runs morph target animations the same way it runs skeletal ones.
+ **Morph Target** node – Drives morph targets by varying their weight while the game runs.

### Prerequisites

To put morph targets to work in the **Animation Editor**, you have to do the following:
+ Prepare your asset for `.fbx` export. For more information, see [Customize FBX asset export with FBX Settings](../../assets/fbx/customize-fbx-asset-export-with-fbx-settings.md).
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
