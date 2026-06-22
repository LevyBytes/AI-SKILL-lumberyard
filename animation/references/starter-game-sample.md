# Starter Game Sample, Woodland Asset Package Legacy, Samples Project, Using Lumberyard Sample Projects And Levels ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Starter Game Sample; Woodland Asset Package – Legacy; Samples Project; Using Lumberyard sample projects and levels; Script Canvas Concepts and Terms; Post Effects Nodes; Adding and Connecting Nodes; Aligning Nodes; Setting Up a Simulated Object; Setting Up the Simulated Object Anim Graph Node.

## Starter Game Sample

### Starter Game Sample

Reach for the Starter Game sample when you want to watch Lumberyard's various systems cooperate to form a game. It's a compact third-person title assembled on top of Lumberyard's component entity system. Beyond component entities, the sample puts bipedal locomotion, the Dynamic Vegetation system, the Script Canvas visual scripting system, and PhysX-driven physics on display, among other features. The character you control is Valena, a human stranded after crash-landing on a faraway planet; she roams the world while fending off the enemy robots that have taken it over.

![[Starter Game sample for Lumberyard.]]

Starter Game ships inside the Lumberyard installation package. PC and the supported consoles can run it, but MacOS and mobile devices are not covered.

To make them easy to drop into your own projects, every reusable asset and script has been organized into the Asset Gems below, which live under `dev\Gems\StarterGame`:
+ Starter Game Audio
+ Starter Game Characters (includes animations)
+ Starter Game Environment
+ Starter Game User Interface
+ Starter Game Weapons

**To run the Starter Game sample**

1. Make Starter Game the active default project:

1. Launch the Project Configurator from its desktop icon with a double-click.

1. Within the Project Configurator, pick **Starter Game**.

1. Hit **Set as default**, then close the Project Configurator.

1. Start Lumberyard Editor.

1. When the **Welcome to Lumberyard Editor** dialog box appears, pick **Open level**.

1. Inside the **Open a Level** dialog box, browse to the **Game** folder, highlight the **SinglePlayer** level, and click **Open**.

1. Kick off the game with **Ctrl+G**.

1. Use the following keyboard keys and mouse controls:
[[See the AWS documentation website for more details]]

Should Valena die while you're testing Starter Game in the editor, hit **Esc** to leave the game.
**Note**
While you're in gameplay mode, tapping the tilde (**~**) key flips the viewport's debugging readout on or off. See [Using Console Debug Views](debugging-intro.md#debugging-debug-views) for the details.

## Woodland Asset Package – Legacy

### Woodland Asset Package – Legacy

****

| --- |
| The tools and features referenced in this topic are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through either the [Project Configurator] or the [command line]. For a fuller picture of legacy features, consult the [Lumberyard Legacy Reference]. |

Inside the Woodland asset package is a set of free wilderness assets you can draw on to build a forest scene or to seed your own levels with vegetation and the other natural touches a woodlands setting calls for. Because the Woodland assets are static art, you won't have to recompile your project once you've added them.

**Note**
Lumberyard 1.9 and any earlier release will work with this package.

**To install the Woodland asset package**

1. Grab the Woodland Asset Package from [Lumberyard Previous Versions] and unpack it into the `\dev\Gems\AssetCollection_Woodland` directory at the root of your Lumberyard install. You may have to create that folder yourself or rename the one that was extracted.

1. Start the Project Configurator.

1. In the Project Configurator, find your project and click **Enable Gems**.

1. From the **Gems (extensions)** page, check **Woodland Asset Collection**.

1. Click **Save**.

1. Open Lumberyard Editor, then do the following:
   + From the Rollup Bar, click **Geom Entity** and choose your meshes.
   + Open **Tools**, **Material Editor** and pick your materials and textures.
   + Open **Tools**, **Geppetto** and pick your animations.

Sample images from the Woodland asset collection:

![[Image NOT FOUND]]

![[Image NOT FOUND]]

## Samples Project

### Samples Project

****

| --- |
| The tools and features referenced in this topic are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through either the [Project Configurator] or the [command line]. For a fuller picture of legacy features, consult the [Lumberyard Legacy Reference]. |

What the Samples Project bundles is a pair of collections — sample levels and code — that show off how to put various Lumberyard features to use.

You'll find the Samples Project's level files in the `lumberyard_version\dev\SamplesProject\Levels` directory.

Within the `Samples` subdirectory are these levels:
+ [Advanced Rin Locomotion](animation-editor-rin-locomotion-sample.md)
+ [Audio Sample](#sample-project-samples-audio)
+ [Fur Technical Sample](shader-ref-fur.md)
+ [Metastream Sample](gems-system-gem-metastream.md)
+ [Script Canvas Sample](script-canvas-basic-sample.md)
+ [Scripted Entity Tweener Sample](ui-animating-tweener.md)
+ [Simple Jack Locomotion](animation-editor-jack-locomotion-sample.md)

Within the `UI` subdirectory are these levels:
+ UI Features – Shows off [UI components](ui-editor-components.md), [UI animation](ui-animation.md), [font rendering](ui-fonts.md), [language support and localization](localization-intro.md), and C++ canvases plus custom components.
+ [UI in 3D World](ui-editor-placing-canvases-3d.md) – Shows off placing game UI onto 3D objects.
+ [UI Main Menu Lua Sample](ui-editor-loading-canvases-lua.md) – Shows off loading a UI canvas by way of Lua.
+ UI Main Menu Script Canvas Sample – Shows off loading a UI canvas with the [**Script Canvas** editor](script-canvas-intro.md).

### Audio Sample

What this sample shows is how to pair the [**Audio Trigger**](component-audio-trigger.md) and [**Audio Rtpc**](component-audio-rtpc.md) components with Lua scripts so that a door opening and closing makes the matching sounds.

The level file's Lua script is fully annotated to explain the example. These sounds are tied together:
+ Sounds
  + Door open
  + Door creak
  + Door creak stop
  + Door slam
+ Rtpc
  + Creak volume
  + Creak pitch

To run the example, do this:
+ Press **W/S** to swing the door.
+ Press **Q** to open the door.
+ Press **E** to open the door.
+ Press the **spacebar** to open or close the door.

To bring up the Lua script, pick the **Door** entity (which sits under **DoorTest**), then click the **{ }** button beside the script property to launch the Lua IDE.

For more about audio, configuring sounds, and working with Wwise LTX, see [Adding Audio and Sound Effects](audio-intro.md).

## Using Lumberyard sample projects and levels

### Using Lumberyard sample projects and levels

A selection of sample projects, levels, and assets ships with Lumberyard, all of it located in the `\lumberyard_version\dev` directory.

Use the Project Configurator to set or switch your default project; for more, see [Creating Lumberyard projects](configurator-intro.md).

**Samples Project**
Numerous sample levels in the Samples Project put various Lumberyard features on display, among them the [Fur Shader](shader-ref-fur.md), [Rin Locomotion](animation-editor-rin-locomotion-sample.md), [UI samples](ui-editor-components.md), and more. For the complete list with descriptions, see [Samples Project](sample-project-samples.md).

![[Image NOT FOUND]]

**Multiplayer Sample**
Reach for the Multiplayer Sample game when you want to exercise Lumberyard's [GridMate](network-interest-manager-large-scale-worlds.md) networking features.

![[Image NOT FOUND]]

**In-App Purchases**
How to put the In-App Purchases (IAP) gem to work in a Lumberyard application running on a mobile device is what the [In-App Purchases sample](sample-project-inapp-purchases.md) demonstrates.

**Cloud Gem Samples Project**
Cloud gems in the Cloud Gem Samples Project let you fold cloud-connected functionality into your game.
+ [Dynamic Content](cloud-canvas-cloud-gem-dc-manager.md) – Push new or revised game assets up to the cloud, where they can be downloaded to game clients automatically.
+ [Player Account](cloud-canvas-cloud-gem-player-account.md) – Use a self-contained solution for authenticating and managing players in your game.

For more information, see [Cloud Gems](cloud-canvas-cloud-gems-intro.md).

**Virtual Reality Project Sample**
A template for building VR applications on any supported device, that's what the Virtual Reality Project sample is. You can [download] this content on its own.

![[Image NOT FOUND]]

**Legacy Sample Projects**
The sample projects and assets below come as a separate download from the Lumberyard [Legacy Downloads] page.
+ [**Woodland Asset Collection**](sample-level-woodland-assets.md) – Free assets for building your levels.
![[Image NOT FOUND]]
+ [**Beach City Night Asset Collection**](sample-level-beach-city-night-assets.md) – A set of free assets for trying Lumberyard out or making your own games.
![[Image NOT FOUND]]
+ [**Legacy Project (GameSDK)**](sample-project-legacy.md) – Lets you make use of GameSDK functionality.
![[Image NOT FOUND]]

**Topics**
+ [Samples Project](sample-project-samples.md)
+ [Starter Game Sample](sample-level-starter-game.md)
+ [Script Canvas Basic Sample](script-canvas-basic-sample.md)
+ [Advanced_RinLocomotion Sample](animation-editor-rin-locomotion-sample.md)
+ [Simple_JackLocomotion Sample](animation-editor-jack-locomotion-sample.md)
+ [Multiplayer Sample](sample-project-multiplayer-enhanced.md)
+ [Virtual Reality Samples Project](sample-project-virtual-reality.md)
+ [In-App Purchases Sample](sample-project-inapp-purchases.md)
+ [Woodland Asset Package – Legacy](sample-level-woodland-assets.md)
+ [Beach City Sample Project – Legacy](sample-level-beach-city-night-assets.md)
+ [Legacy Sample Project (GameSDK)](sample-project-legacy.md)

## Script Canvas Concepts and Terms

### Script Canvas Concepts and Terms

Here is the vocabulary you'll encounter throughout **Script Canvas**:

**Script**
Combine nodes, their properties, and the connections between them, and the result is a visual script.

**Node**
Nodes are the building blocks — data, events, and actions — from which you assemble logic and behavior in **Script Canvas**.

The node types break down as follows:

*Event nodes*
These hook into event bus (EBus) handlers so they can wait for something to happen — stepping into a trigger area, bumping into an object, switching off a light, or a game tick.
For details on the EBus interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

*Action nodes*
These move data to or from an EBus. Typical jobs include reading an entity's mass, switching on a light, updating the text on a UI element, or playing an animation.
For details on the EBus interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

*Variable and data nodes*
These hold the custom data your game logic needs. Reach for them to build counters, keep entity references, set a direction, define a color, and the like. You drop variable nodes into a script to declare and initialize a variable, then read or write its value with get and set nodes.
The data types you'll work with most in **Script Canvas** are:
+ Boolean
+ Color
+ Entity
+ Number
+ String
+ Transform
+ Vector 2/3/4

*Logic*
Logic nodes cover comparisons and timing. Use them to test whether two values match, to steer when nodes run, to pause a node for a set duration, and more.

*Math*
Math nodes handle calculations — arithmetic, geometry, algebra, calculus, and so on.

*Debugging*
Debugging nodes confirm a script behaves the way you expect. Use them to dump data to the console or viewport and to surface errors. They pass execution flow along but are skipped in release builds.

*User defined*
You can author your own nodes tailored to your project. For more, see [Creating Custom Nodes in Script Canvas](script-canvas-custom-nodes.md).

**Node Palette**
The **Node Palette** is a searchable catalog of nodes. By default it sits docked on the left side of the **Script Canvas** editor.

**To display the Node Palette**

1. From Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. In the **Script Canvas** window, do one of the following:
   + Choose **Tools**, **Node Palette**.
   + Press **Ctrl+Shift+L**.
**Note**
With a script already open, right-clicking the canvas brings up the menu too.

**Node Inspector**
The **Node Inspector** surfaces a node's properties, which you can edit either there or right on the node itself. This window is hidden in the editor by default.

**To display the Node Inspector**

1. Open [**Script Canvas**](script-canvas-editor-interface.md).

1. Do one of the following:
   + Click **Tools**, **Node Inspector**.
   + Press **Ctrl+Shift+I**.

## Post Effects Nodes

### Post Effects Nodes

The **Script Canvas** editor lets you set up the post effect nodes listed below. Post effects come in handy when you want to dress up a scene after it has rendered, adding things like color, blur, or water treatments. Switch an effect on once and it stays on until you switch it off. To animate an effect's settings or fade it in or out, fire the matching **Enable*** node each frame with different settings.

**Important**
Post effects nodes require the [Graphics Scripting](gems-system-gem-graphics-scripting.md) gem to be enabled for your game project. See [Enabling Gems](gems-system-using-project-configurator.md) for how.

**Topics**
+ [Apply Effect Group At Position](apply-effect-group-at-position-node.md)
+ [Disable Blur](disable-blur-node.md)
+ [Disable Color Correction](disable-color-correction-node.md)
+ [Disable Depth of Field](disable-depth-of-field-node.md)
+ [Disable Directional Blur](disable-directional-blur-node.md)
+ [Disable Effect Group](disable-effect-group-node.md)
+ [Disable Frost](disable-frost-node.md)
+ [Disable Ghosting](disable-ghosting-node.md)
+ [Disable Radial Blur](disable-radial-blur-node.md)
+ [Disable Rain Drops](disable-rain-drops-node.md)
+ [Disable Sharpen](disable-sharpen-node.md)
+ [Disable Visual Artifacts](disable-visual-artifacts-node.md)
+ [Disable Volumetric Scattering](disable-volumetric-scattering-node.md)
+ [Disable Water Droplets](disable-water-droplets-node.md)
+ [Disable Water Flow](disable-water-flow-node.md)
+ [Enable Blur](enable-blur-node.md)
+ [Enable Color Correction](enable-color-correction-node.md)
+ [Enable Depth of Field](enable-depth-of-field-node.md)
+ [Enable Directional Blur](enable-directional-blur-node.md)
+ [Enable Effect Group](enable-effect-group-node.md)
+ [Enable Frost](enable-frost-node.md)
+ [Enable Ghosting](enable-ghosting-node.md)
+ [Enable Radial Blur](enable-radial-blur-node.md)
+ [Enable Rain Drops](enable-rain-drops-node.md)
+ [Enable Sharpen](enable-sharpen-node.md)
+ [Enable Visual Artifacts](enable-visual-artifacts-node.md)
+ [Enable Volumetric Scattering](enable-volumetric-scattering-node.md)
+ [Enable Water Droplets](enable-water-droplets-node.md)
+ [Enable Water Flow](enable-water-flow-node.md)
+ [Screen Fader](screen-fader-node.md)
+ [Set Color Chart](set-color-chart-node.md)

## Adding and Connecting Nodes

### Adding and Connecting Nodes

The simplest route is to drag a node out of the **Node Palette** and drop it on the canvas. There are also faster ways to drop in and wire up nodes that bypass the **Node Palette** entirely, covered in the sections that follow.

### Creating a Chain of Linked Nodes

Daisy chaining lets you stamp out nodes one after another, with Script Canvas wiring each new node's pins back to the node before it on your behalf.

**To create a chain of linked nodes**

1. Toward the right edge of the graph, press **Shift** + **Right-click**.

1. Type the full or partial name of the node you're after into the context menu's search box.

1. Either press **Enter** to take the highlighted result or click a different node name from the list.

The new node lands on the graph with a connector trailing out of its output pin, and the context menu reopens on its own so you can drop in and link the next node.

1. Keep adding linked nodes for as long as you like; the ones you placed earlier slide off toward the left as you go.
**Note**
Begin a chain on the left of the graph and the nodes you produce will rapidly disappear off-screen. So that earlier nodes stay visible, kick things off with **Shift+Right-click** over on the right side of the graph.

1. Press **ESC** when you want to leave daisy-chaining mode.

### Spawning a Connected Node Off an Existing Node's Output Pin

**To branch a fresh, wired-up node off one node's output pin**

1. Starting at an output pin on the existing node, pull a line out onto the canvas.

1. Type the full or partial name of the node you're after into the context menu's search box.

1. Either press **Enter** to take the highlighted result or click a different node name from the list. The pins of the new node wire themselves up to the existing node's pins automatically.

1. Want a whole chain off that output pin? Hold **Shift** while you pull a line out of the output pin and onto the canvas.

### Dropping a Node Into the Link Between Two Wired Nodes

When you place a node on top of a live connection, it can hook itself up on its own; there are two routes to that:
+ Slide an existing node into the gap.
+ Spawn a brand-new node in the gap.

**To splice an already-existing node into the link between two wired nodes**

1. Drag a node onto the line joining the two nodes and hold it there.

1. The moment an expanding, box-shaped animation plays, the pins are linked; Script Canvas shoves the neighboring nodes out of the way to make room.

1. Node nudging ships turned on. To toggle it, go to **Edit**, **Settings**, **Global Preferences** and check or uncheck the **Allow Node Nudging On Splice** option.

**To spawn a brand-new node onto the link joining two wired nodes**

1. Right-click the line joining the two nodes.

1. Within the context menu's search box, do either of the following:
   + Type the node's name and press **Enter**.
   + Pick a node out of the list.

The new node's pins hook up automatically to the node on its left and the one on its right.

### Wiring Two Existing Nodes Together on Their Own

Drop one node directly over another, and the matching pins get paired up for you by Script Canvas.

**To have two nodes link up by themselves**

1. Drag a node onto the edge of the node you mean to join it to, pausing there a moment. As an example, bring the left edge of one node over the right edge of the other.

1. Once the expanding, box-shaped animation plays across the overlapping nodes, their pins are connected.

1. Reposition the new node on the graph however you like.

## Aligning Nodes

### Aligning Nodes

Selected nodes in a Script Canvas graph can be aligned through the context menu, with hot keys, or by way of the alignment icons sitting above the graph.

| Icon | Description |
| --- | --- |
| [Image NOT FOUND] | Top align. |
| [Image NOT FOUND] | Bottom align. |
| [Image NOT FOUND] | Left align. |
| [Image NOT FOUND] | Right align. |

**To snap a selection of nodes up to its highest member**
+ Take any one of these routes:
  + Click **Top Align**.
  + Press **Shift + Up Arrow**.
  + Right-click the graph and pick **Align**, **Align top**.

**To snap a selection of nodes down to its lowest member**
+ Take any one of these routes:
  + Click **Bottom Align**.
  + Press **Shift + Down Arrow**.
  + Right-click the graph and pick **Align**, **Align bottom**.

**To pull a selection of nodes over to its left-hand member**
+ Take any one of these routes:
  + Click **Left Align**.
  + Press **Shift + Left Arrow**.
  + Right-click the graph and pick **Align**, **Align left**.

**To push a selection of nodes over to its right-hand member**
+ Take any one of these routes:
  + Click **Right Align**.
  + Press **Shift + Right Arrow**.
  + Right-click the graph and pick **Align**, **Align right**.

## Setting Up a Simulated Object

### Setting Up a Simulated Object

The procedure below adds movement to a tassel that hangs from the character.

**To set up a simulated object**

1. In the **Animation Editor**, choose **Layouts** and choose **SimulatedObjects**.

1. In the **Skeleton Outliner**, select the bones to add to a simulated object. Narrow the results by typing into the search bar or applying a filter.

1. With the bones selected, right-click and choose **Simulated Object**, **Add selected joints**, **<New simulated object>**.
**Example**

Here the `L_tassle_01_JNT` bone together with its children is selected.
![[Select bones to create a simulated object in the Animation Editor.]]

1. When the dialog box appears, type a name for the simulated object and click **OK**.
**Example**
![[Name your simulated object.]]

Your new simulated object shows up in the **Simulated Object** panel.
![[New simulated objects appear in the Simulated Object panel.]]

1. In the **Simulated Objects** panel, select an object or joint. Whatever properties you can tweak then show up in the **Simulated Object Inspector** panel.
**Note**
Previewing the simulation becomes possible once you've made an anim graph. Leave the defaults as they are for now.
**Example**

The chain's first joint (`L_tassle_01_JNT`) is set to **Pinned**. A pinned joint tracks the original joint. When several joints exist, pin any you don't want behaving as part of the simulated object. The root joint stays pinned at all times.
![[Review the properties for the simulated object and specify whether to pin them.]]

1. In the render window, view the collider radius of each joint in the simulated object. To see every collider, select the simulated object; to see just one, select a single joint.
**Tip**
In the render window, click the ![[Image NOT FOUND]] icon to toggle the collider.
The **Collision radius** sets how far the simulated object joint stays clear of a collider defined within the simulated object. At a value of `0`, the joint sits right on the collider's surface.
Once the next section is done, you can tune the **Collider radius** until the result looks how you want.
**Example**
![[View how the collider radius of each joint and how it moves with the animation of the actor.]]

1. To save your actor, click the save icon in the **Actor Manager**.
**Example**
![[Save your actor in the Actor Manager.]]

## Setting Up the Simulated Object Anim Graph Node

### Setting Up the Simulated Object Anim Graph Node

With the simulated object in place, build an anim graph so you can watch the simulation. Doing so lets you see how the tassel reacts relative to the actor's main movement.

**To set up an anim graph node for the simulated object**

1. In the **Anim Graph** panel, click the **+** icon to create an anim graph.

1. Right-click the graph and choose **Create Node**, **Sources**, **Blend Tree**.
**Example**
![[Create a blend tree node for your anim graph for the simulated object.]]

1. Open the **BlendTree0** node with a double-click, then right-click the anim graph grid and choose **Create Node**, **Physics**, **Simulated Object**.
**Example**
![[Create a simulated object node in the BlendTree0 node.]]

1. Connect the **Pose** output of the **SimulatedObject0** node to the **Input Pose** of the **FinalNode0** node.

1. Right-click the anim graph and choose **Create Node**, **Sources**, **Motion**.

1. Connect the **Output Pose** of the **Motion0** node to the **Pose** input of the **Simulated Object0** node.
**Example**

The result should resemble the following.
![[Create an anim graph for the simulated object.]]

1. With the **Motion0** node selected, go to the **Attributes** panel and click the **+** icon to attach a motion to it.

1. In the **Motion Selection Window**, pick a motion such as the `run`, then click **OK**.

1. Save the anim graph under a name like `simulatedobjects.animgraph`.

1. With the **SimulatedObject0** node selected, head to the **Attributes** panel and click **Select simulated objects**.
**Example**
![[Select a simulated object for the anim graph.]]

1. From the dialog box, pick the simulated object.
**Example**
![[Select the simulated object that you created.]]

1. Save the anim graph.
**Example**

Over in the **Anim Graph** panel, click the play icon to run the anim graph. Because the colliders you gave each joint don't yet collide with anything else, the tassel passes straight through the actor's arm and chest.

The next procedure has you build another collider bound to the actor's skeleton, which stops the tassel from slipping into the actor's body.
![[Animate the actor and the simulated object.]]
