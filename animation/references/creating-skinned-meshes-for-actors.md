# Creating Skinned Meshes For Actors, Exporting Actors And Motions, Troubleshooting Skinned Meshes, Creating Additive Animations ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating Skinned Meshes for Actors; Exporting Actors and Motions; Troubleshooting Skinned Meshes; Creating Additive Animations; Create and animate characters; Twitch ChatPlay System; Adding a Director \(Scene\) Node; Adding Component Entities.

## Creating Skinned Meshes for Actors

### Creating Skinned Meshes for Actors

Follow the best practices below as you build your character for the **Animation Editor**. Within Lumberyard, a character amounts to a skinned mesh.

### Setting up the World Coordinate System and Root Joint

When your DCC uses either the y-up or z-up world coordinate system, set up your character along these lines:
+ Give your skinned mesh a root joint. This is required so that motion extraction behaves correctly in the **Animation Editor**.
+ Keep transforms, groups, and parent nodes out of the hierarchy above your root joint. For motion extraction to work properly, the root joint has to sit as the topmost parent of the skeletal hierarchy.
+ Place the root joint's position right at the origin: 0,0,0.
+ Zero out the root joint's rotation and orientation, setting both to 0,0,0.
+ Position your character so its front faces you in the front orthographic camera view.
+ While working in the Lumberyard **Animation Editor**, make sure your imported character points toward the positive y direction. Asset Processor drops a **Coordinate system change** modifier into the `.fbx` settings on its own. For **Facing Direction**, the default is **Rotate 180 degrees around the up axis**, which lines up the game entity's forward direction with the character so both face the same way.
+ Should your character face the negative y direction after import into the **Animation Editor**, head to the **Asset Browser**, right-click your `.fbx` file and choose **Edit Settings**. For the **Coordinate system change** modifier, set **Facing Direction** to **Do Nothing**.
+ Apply the same **Coordinate system change** modifier to the actor and to every one of the actor's motions. This is required so that animations behave correctly in the **Animation Editor**.

### Setting up Skin Binding

Keep these best practices in mind as you set up skin binding:
+ Clear the geometry history off your mesh before you skin the geometry to joints.
+ As you skin your mesh, cap your maximum influences per vertex at four. Through the `.fbx` pipeline, Lumberyard presently handles only four weight influences per vertex.
+ Skin bind your mesh at the origin facing the same forward direction as the root joint.
+ Verify the bind pose before you export your skinned mesh. If the mesh shifts after unbinding, for instance, you'll need to reskin it to avoid errors in Lumberyard.
+ Make sure your skinned mesh holds a single bind pose in your DCC before exporting to an `.fbx` file.
+ Leave static meshes out of your skinned meshes. Lumberyard can't render unskinned meshes parented to bones.

To reskin your mesh, follow the steps below:

**To reskin your mesh in Maya**

1. For **Menu Set**, choose **Rigging**.

1. Click **Skin**, **Unbind Skin**.

1. In the **Detach Skin Options** dialog box, for **History**, choose **Delete history**. Click **Detach** and then click **Close**.

1. Move or rotate your mesh to the appropriate position.

1. Click **Modify**, **Freeze Transformations**.

1. In the **Freeze Transformations Options** dialog box, select the **Translate**, **Rotate**, and **Scale** check boxes. Click **Freeze Transform** and then click **Close**.

1. Select your mesh.

1. Choose **Edit**, **Delete by Type**, **History**.

1. In the outliner, select the bones that you want skinned. Hold **Ctrl** and select the mesh that you want skinned.

1. Click **Skin**, **Bind Skin**.

1. In the **Bind Skin Options** dialog box, for **Bind to** choose **Selected joints**. For **Bind method**, choose your preferred bind method. For the **Skinning method**, choose **Dual quaternion** or **Linear**. Click **Bind Skin** and then click **Close**.
**Note**
You must export and save your deformer weights in order to import the weight maps after reskinning.

**To reskin your mesh in 3ds Max**

1. Select your mesh.

1. On the **Modify** tab, expand **Advanced Parameters**. Click **Save**.

1. Save the mesh envelope (skin).

1. On the **Modify** tab, select the skin. Right-click the skin and choose **Delete**.

1. On the **Utilities** tab, click **Reset XForm**.

1. Click **Reset Selected**.

1. Click **Collapse**.

1. Click **Collapse Selected**.

1. On the **Modify** tab, right-click **Editable Mesh**, and choose **Editable Poly**.

1. For **Modifier List**, choose **Skin**.

1. Under **Advanced Parameters**, click **Load** and choose the mesh envelope (skin) that you saved earlier.
**Note**
You must save your weights in order to load the weights after adding a new skin modifier.

1. In the **Load Envelopes** dialog box, click **Match by Name** to preserve the weights that you saved earlier. Close the dialog box.

Should you want to give a skinned mesh a root joint, work through the preceding steps to unbind and reskin your mesh.

## Exporting Actors and Motions

### Exporting Actors and Motions

Follow the best practices below as you export your skinned meshes through the **FBX Settings** tool.
+ When you work in the z-up world coordinate system, follow these guidelines:
  + Confirm that z is chosen as the up-axis world coordinate system in your DCC scene.
  + As you export an `.fbx` file, set z for the axis conversion up axis.
+ When you work in the y-up world coordinate system, follow these guidelines:
  + Confirm that y is chosen as the up-axis world coordinate system in your DCC scene.
  + As you export an `.fbx` file, set y for the axis conversion up axis.
+ As you create an `.actor` file, export your skinned mesh in the bind pose with no keyframes.
+ As you create a `.motion` file, bake the animations before exporting. You can instead bake them while running your DCC's `.fbx` export tools.
+ Export the skeleton and mesh only. Keep transforms, groups, and parent nodes out of the hierarchy above your root joint. For motion extraction to work properly, the root joint has to sit as the topmost parent of the skeletal hierarchy.
+ Strip out any geometry, bones, vertices, materials, and nodes the `.fbx` asset doesn't need. Trimming these shortens processing time and improves the odds the automatic processing succeeds without later tweaks. Inside your DCC, you might tag nodes with an `_ignore` suffix to keep them from being processed.
+ We suggest enabling either the [EMotion FX Animation](gems-system-gem-emotionfx-animation.md) gem or the CryLegacyAnimation gem, but not the two together. The animation gem you aren't using can be turned off. For more information, see [Add modular features and assets with Gems](gems-system-gems.md).
+ Follow these guidelines for vertex count:
  +

**If you enabled the CryLegacyAnimation gem:**
Asset Processor works through your `.fbx` file to produce an `.actor` file. Now and then, the vertex tally won't line up with the original count from the `.fbx` file. After asset processing, Lumberyard caps skinned geometry at 65,536 vertices. Even so, your DCC tool's original vertex count can't reach 65,536 vertices. A good modeling rule of thumb is to divide 65,536 by 3, giving you 21,845 vertices, which lets you import `.fbx` files holding 21,845 vertices or fewer. Once you export the `.fbx` file, confirm that Asset Processor handled the skinned mesh without trouble. If it didn't, trim the model's vertex count until the file processes cleanly.
  +

**If you enabled the [EMotion FX Animation](gems-system-gem-emotionfx-animation.md) gem:**
After processing, the theoretical ceiling on vertices for skinned meshes is 4,294,967,295 (232 – 1). That limit runs extraordinarily high, yet we still suggest sticking to best practices as you model your skinned meshes. Keep your polygon count reasonable and fitting for the game device you're targeting. Play with the polygon count to land the quality you want while still keeping game performance in balance. If your game shows many actors on screen at once, you may have to dial the polygon count back. Polygon counts can run anywhere from 1,000 to 30,000. Which count suits you comes down to the game device along with the actor's performance and quality.
  + The more vertices an `.fbx` file holds, the longer Asset Processor needs to process it. Check Asset Processor frequently and watch for errors.

### Using the Maya Game Exporter

The settings below are the ones the Maya Game Exporter typically uses as you bring your skinned mesh character into Lumberyard.

**Export settings for .actor files**
+ Use the **Model** tab to export your `.fbx` files.
![[Models tab in the Maya Game Exporter.]](fbx-settings-actors-model-tab.png)
+ Use the following settings:
  + Select **Export Selection** from the drop-down list.
  + Select the **Skinning** check box.
  + If you are exporting blendshapes (morph targets), select the **Blendshapes** check box.
  + Clear the **Animation** check box. If this is selected, a `.motion` file is created.
  + Select your world coordinate system from the **Up Axis** drop-down list.
  + Navigate to a save path and specify the name of your `.fbx` file.
+ Once you've settled on these settings, select the whole skeleton's worth of bones for the character along with all of the skinned meshes.
+ Click **Export**.

**Export settings for .motion files (Animation Clips tab)**
+ Use the **Animation Clips** tab to export your `.fbx` files.
![[Animation Clips tab in the Maya Game Exporter.]](fbx-settings-motions-animation-clips-tab.png)
+ Use the following settings:
  + Select **Export Selection** from the drop-down list.
  + Click the **+** button to add an animation clip.
  + For **Clip Name**, enter a name for the clip.
  + For **Start** and **End**, specify a frame.
  + Select the **Bake Animation** check box.
  + Select your world coordinate system from the **Up Axis** drop-down list.
  + Navigate to a save path and specify the name of your `.fbx` file.
+ Once you've settled on these settings, select every bone in the character's skeleton.
+ If blendshapes are going out with your animation, also select the skinned mesh carrying the blendshape animations. When a character's face mesh carries blendshapes, for example, pick the skeleton along with that face mesh.
+ Click **Export**.

**Export Settings for .motion files (Time Editor tab)**
+ Use the **Time Editor** tab to export your `.fbx` files.
![[Time Editor tab in the Maya Game Exporter.]](fbx-settings-motions-time-editor-tab.png)
+ Use the following settings:
  + Select **Export Selection** from the drop-down list.
  + Select the clip that you want to export from the **Time Editor Clips** drop-down list.
  + Click the **+** button to add an animation clip.
  + Select the **Bake Animation** check box.
  + Select your world coordinate system from the **Up Axis** drop-down list.
  + Navigate to a save path and specify the name of your `.fbx` file.
+ Once you've settled on these settings, select every bone in the character's skeleton.
+ If blendshapes are going out with your animation, also select the skinned mesh carrying the blendshape animations. Should a character's face mesh hold blendshapes, say, grab both the skeleton and the face mesh together.
+ Click **Export**.

## Troubleshooting Skinned Meshes

### Troubleshooting Skinned Meshes

When your character's skinning looks visually broken inside the **Animation Editor**, one of these causes could be to blame:
+ The `.actor` and `.motion` files don't share a matching **Coordinate system change** modifier
+ A reset of the bind pose may be in order

**To change the coordinate system modifier**

1. In Lumberyard Editor, in the **Asset Browser**, navigate to your `.fbx` file.

1. Right-click the `.fbx` file and choose **Edit Settings**.

1. In the **FBX Settings** window, for the **Coordinate system change** modifier, set **Facing Direction** to **Do Nothing** or **Rotate 180 degrees around the up axis**.

1. Ensure your `.actor` and `.motion` files use the same **Coordinate system change** modifier.

**To reset a bind pose in Maya**

1. Ensure your character is in the bind pose.

1. In Maya, select the character root bone.

1. In the **Rigging** menu, click **Skin** and then select the **Go to Bind Pose** check box.

1. For the **Input** box, choose **Select by name**.

1. Search for all bind poses by entering **bindPose*** in the search box.

1. Press **Enter** to select all of the bind poses and then press **Delete**.

1. Select the root bone of your character.

1. In Maya, in the bottom left corner, enter the following to reset the bind pose for your character: `dagPose -bp -save;`

## Creating Additive Animations

### Creating Additive Animations

Additive animations are ones you layer on top of a base animation. A common use is dropping a partial-body animation over a full-body animation. Since additive animations leave the base animation's functionality alone, you can reuse one base to spin up plenty of motion variations. That reuse also brings the perk of cutting your total asset count way down.

Because an additive animation keeps the underlying animation's style intact, it works well for layering poses and animations onto a character's upper body. With additive animations, for example, you can have a character breathe, glance around, flinch, or shift posture. That variety enlivens the animations and heads off what could otherwise be a monotonous look.

There are two routes to creating additive animations:
+ During runtime, reach for the **Blend Two Additive** node together with the **Pose Subtract** node. For more information, see [Blend Two Additive Node](animation-editor-blending-blendtwoadditive.md) and [Pose Subtract Node](animation-editor-blending-posesubtract.md).
+ At asset processing time, use the **Asset Browser** along with the FBX settings motion additive modifier to turn an existing animation into an additive one. Taking this route lifts the generation of additive animations off runtime processing and boosts runtime performance. The procedure below walks you through it.

**To convert a motion into an additive animation**

1. From Lumberyard Editor, choose **Tools**, **Asset Browser**.

1. In the **Asset Browser**, locate the FBX animation file that you want to convert into an additive animation.

1. Right-click the FBX animation file and choose **Edit Settings**.

1. In the **FBX Settings** dialog box, on the **Motions** tab, click **Add Modifier**, and then choose **Additive Motion**.

1. In the **Motion additive** section, for **Base frame**, specify the number of the frame that contains the reference pose that you want to subtract.

If you're authoring an additive animation for the idle state, for instance, the base frame might be your idle motion's first frame. If you're authoring an additive aim blendspace, the base frame might be the frame holding the center aim.
**Note**
The reference pose you intend to subtract has to live in the FBX file you selected.

## Create and animate characters

### Create and animate characters

Nearly every game project needs an animated character moving through the environment. That might be a character under player control, or one driven by AI that engages with the level around it.

In Amazon Lumberyard, the **EMotion FX Animation Editor** is your tool for animating characters. Building a character means binding one or more skinned models onto an animation skeleton (authored within a digital content creation tool such as Maya). From there you import the character into the **Animation Editor** and assign the animations you want it to carry.

You can then blend animations so your character flows from one animation into the next, and set the conditions under which an animation plays for a character. You might, for example, have your character start out idle. After a few seconds, the character begins to walk, then run, then slow back down until it returns to idle.

Within the **Animation Editor**, you get to preview your characters' animations and the blends between them.

Lumberyard ships the **FBX Settings** tool, which takes static `.fbx` content — meshes, skeletons, skins, animations, and materials — and converts it into Lumberyard assets. For more information, see [Customize FBX asset export with FBX Settings](fbx-intro.md).

**Note**
On Lumberyard 1.10 or earlier, the legacy animation system (Geppetto and Mannequin) is available for these tasks. For more information, see [Animation System](char-legacy-intro.html) in the *Amazon Lumberyard Legacy Reference*.

**Topics**
+ [Animation Editor Concepts and Terms](char-animation-editor-concepts-and-terms.md)
+ [Animation Editor User Interface](animation-editor-user-interface.md)
+ [Animation Editor File Types](char-animation-editor-file-types.md)
+ [Getting Started with the Animation Editor](animation-editor-quick-start.md)
+ [Referencing External Anim Graphs](referencing-character-animation-editor-anim-graph.md)
+ [Synchronizing Animation Graphs: Example](char-animation-editor-sync-graph.md)
+ [Animation Editor Components](char-animation-editor-components.md)
+ [Using Morph Targets to Deform Characters](animation-editor-using-morph-targets-to-deform-characters.md)
+ [Customizing State Machine Routing with Sparse Motion Sets](animation-editor-customizing-state-machines-with-sparse-motion-sets.md)
+ [Animation Editor Nodes](animation-editor-node.md)
+ [Using Tags with Animation Graphs](animation-editor-using-tags.md)
+ [Customizing EMotion FX Objects](animation-editor-customizing-emotionfx-objects.md)
+ [Creating Custom Motion Events and Parameters Using C++](char-animation-editor-custom-events-parameters.md)
+ [Creating and Simulating a PhysX Ragdoll](animation-editor-creating-and-simulating-physx-ragdoll.md)
+ [Creating Additive Animations](char-fbx-importer-motion-additive.md)
+ [Retargeting Motions](animation-editor-retargeting-animations.md)
+ [Creating Simulated Objects](animation-editor-creating-simulated-objects.md)
+ [Add Cloth Colliders to actors](char_animation_add_cloth_colliders.md)
+ [Best Practices for Working with Skinned Meshes for Animation](best-practices-for-working-with-meshes-for-animations.md)

## Twitch ChatPlay System

### Twitch ChatPlay System

Twitch ChatPlay hands you an adaptable framework for crafting custom game interactions between broadcasters and viewers on Twitch, the foremost social video platform and gaming community in the world.

With Twitch ChatPlay you get support for chat commands, polls, and surveys that Twitch viewers can set off through the Twitch chat channel. You might, for example, set up a #cheer chat command that kicks off celebration animations in your game.

A collection of Script Canvas nodes implements Twitch ChatPlay; they open a connection to a Twitch channel and treat the incoming traffic as game input, no different from any other input device.

Twitch ChatPlay bundles in the components and services below:
+ Twitch IRC servers
+ Twitch ID authentication
+ Twitch account

The diagram below lays out Twitch ChatPlay's server-side components.

![[Twitch ChatPlay server-side components]](chatplay-server.png)

The diagram below lays out Twitch ChatPlay's client-side components.

![[Twitch ChatPlay client-side components]](chatplay-client.png)

## Adding a Director \(Scene\) Node

### Adding a Director (Scene) Node

Settling which camera your sequence draws from means you have to add a [Director (Scene) Node](cinematics-track-view-nodes-director.md).

**To add a Director node in the Track View**

1. From Lumberyard Editor, open **Tools**, **Track View**.

1. Within the Track View, pick an existing sequence or make a new one.

1. Do one of the following:
   + Right-click your sequence and choose **Add Director (Scene) Node**.
   + Click the **Add Director Node** icon.

By default, a **Camera** track shows up on the **Director (Scene) Node**, governing which camera is live for the sequence. Assigning and swapping cameras needs only this one track.

To read up on the other tracks available to you, see the [Director (Scene) Node](cinematics-track-view-nodes-director.md).

Once you place an animation key on the **Camera** track, selecting that key lets you pick the camera that should be live from the **Key Properties** pane. With a camera assigned, its name shows up on the track.

For a string of jump cuts hopping from one camera to another across a sequence, drop animation keys onto the **Camera** track of the **Director** node. The **Director** node reads the key properties on the **Camera** track to decide which camera to switch to.

## Adding Component Entities

### Adding Component Entities

Within the Track View, what a sequence animates depends on what you place into it. If, for example, you mean to animate an entity carrying an **Actor** or **Light** component, drop that component entity into a sequence and then tweak its properties.

**To add a component entity to a sequence**

1. From the viewport or the **Entity Outliner**, pick the entity.

1. Inside the Track View, pick or create whichever sequence you intend to use.

1. Do one of the following:
   + In the node browser, right-click and choose **Add Selected Entity**.
   + On the **Sequence/Node** toolbar, click the **Add Selected Entity** icon.

Every component entity carries the **Transform** component. Because of that, the **Position** and **Rotation** properties are animatable on each component entity belonging to the sequence, however you need them.

Should the entity carry other components, those too may turn up in the sequence. Note, though, that a handful of components can't be animated within the Track View.

For the ones that are available, a right-click reveals the extra tracks you can bring into the sequence. A few component properties cannot become a track in a sequence and so cannot be animated.

To learn more, see [Component Entities and Component Nodes](cinematics-track-view-nodes-component-entity.md).

The topics below cover working with the usual component entities inside a sequence.

**Topics**
+ [Adding Lighting](cinematics-adding-lighting-to-scenes.md)
+ [Adding a Camera](cinematics-cameras-intro.md)
