# Script Canvas Functions, Learning Guide, More Learning Opportunities With Script Canvas, Installing The Project N E M O Sample ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Script Canvas Functions; Learning Guide; More Learning Opportunities with Script Canvas; Installing the Project N\.E\.M\.O\. Sample; Grouping Nodes; Shadow Nodes; Script Canvas Editor Shortcuts; Time of Day Nodes; Deleting Nodes; Disconnecting Nodes; Organizing Nodes; Selecting Nodes Using Hot Keys; Navigating Graphs; Creating Script Events in Script Canvas.

## Script Canvas Functions

### Script Canvas Functions

In the Script Canvas editor you can build reusable graphs known as functions, each of which then becomes available as a node in your other Script Canvas graphs. As with functions in conventional programming languages, Script Canvas functions encourage reuse and abstraction: they let you collapse a cluster of nodes that handle one task down to a single function node. You might, for example, fold a chain of nodes doing linear interpolation into a function named Interpolate, and gather the nodes that clamp acceleration into one named ClampAcceleration. On top of that, when the same logic shows up across several graphs, a function makes maintenance easier because you only edit it in one spot.

Your function takes its place beside the rest of the Script Canvas nodes in the **Node Palette**, filed under **Global Functions**.

Building a function means defining its input and output variables along with every node in between that yields the result.

**Topics**
+ [Creating a Script Canvas Function](#script-canvas-creating-functions)
+ [Using a Script Canvas Function in a Graph](#script-canvas-using-functions)
+ [Function Example: Linear Interpolation](#script-canvas-example-linear-interpolation)

### Creating a Script Canvas Function

Kick off a new function by choosing **File**, **New Function** in the Script Canvas editor.

![[Choose File, New Function in the Script Canvas editor to start a new Script Canvas function.]]

There's also a second route: the function create button up in the top-right corner of the editor canvas.

![[Use the function create button as an alternate method for creating a new Script Canvas function.]]

**Function Entry and Exit Points**
Every function needs entry and exit points. You make one by right-clicking a node's input or output execution slot and picking **Expose** from the context menu. As a rule, the entry point comes from the input execution slot of your function's first node, and the exit point from the output execution slot of its last node.

![[Create an entry or exit point for a Script Canvas function by right-clicking an execution slot.]]

**Note**
To rename the execution slots on the function's node, edit the name field on the entry point or exit point node.

If you haven't yet settled on how an entry or exit point should tie into the rest of your function, you can instead spin one up from the toolbar buttons: ![[Image NOT FOUND]]. Hook up its execution slot later, once you're ready.

**Function Data Parameters**
Functions can carry input and output data parameters too. Input parameters are the values handed into the function; output parameters are the values it returns. Both get defined as variables in the **Variable Manager**. A function may also hold local variables, which never appear on the function's node.

![[Create function data parameters with variables in the Variable Manager.]]

A variable's scope dictates whether — and where — it shows up on the function node.

| Scope | Location on Node | Usage |
| --- | --- | --- |
| Local | (None) | A variable scoped just to the function and used nowhere else. |
| In | Input slot | An input parameter — a value gets handed into the function for it. |
| Out | Output slot | A result variable whose value the function hands back as its result. |
| In / Out | Both sides | An input parameter the function may change and then return as its result. |

### Using a Script Canvas Function in a Graph

After you save a Script Canvas function, it turns up automatically in the **Node Palette** under **Global Functions**. New functions default to your project's `scriptcanvas\functions` directory. Save them in a subfolder, or under a different project directory, and that folder layout drives how the functions get sorted within **Global Functions**.

Working with a function is no different from working with any other Script Canvas node — just drag and drop it into a graph. On drop, a node representing the function appears on the canvas.

![[Drag and drop functions from the Node Palette, under the Global Functions category, onto your graph.]]

### Function Example: Linear Interpolation

For this walkthrough we'll build a linear interpolation function, captured by the formula *Result = Start + Time * (End - Start)*.

Along the way you'll pick up how to:
+ Set up a function's entry and exit points
+ Add input parameter slots
+ Define return values

When you're done, the function graph should resemble this:

![[Once you work through every step here, the result is a function that performs linear interpolation.]]

1. Begin a new function via **File**, **New Function**, or with the function create button in the canvas's top-right corner.

1. In **Variable Manager**, add these four variables:
   + **Start**
   + **End**
   + **Time**
   + **Result**

1. Give *Start*, *End*, and *Time* a **scope** of **In** — those become your input parameters.

1. Give *Result* a **scope** of **Out** — that becomes your return value.

1. Add the **Subtract**, **Multiply**, and **Add** nodes to your canvas, wiring them together the way the earlier image lays out.

1. With [variable references](script-canvas-adding-variable-references.md), carry out the following:

1. On the **Subtract** node, point one input at *End* and the other at *Start*, subtracting *Start* from *End*.

1. On the **Multiply** node, feed in the subtraction's result alongside a reference to *Time*, multiplying *(End - Start)* by *Time*.

1. On the **Add** node, take the multiplication's result and reference the *Start* variable so the two get added together. Then reference the *Result* variable in the result slot so the final value lands in *Result*.

1. Create entry and exit points for your function.

1. Right-click the **Subtract** node's **In** slot and pick **Expose** from the context menu.

1. (Optional) Rename that entry point node to **In**, keeping in line with how node input execution slots are conventionally named.

1. Right-click the **Add** node's **Out** slot and pick **Expose** from the context menu.

1. (Optional) Rename that exit point node to **Out**, keeping in line with how node output execution slots are conventionally named.

1. Lastly, use **File**, **Save** to save the function under the name **Interpolate**. It's now ready to drop into a Script Canvas graph:
![[Drop a function into a Script Canvas graph and it shows up as a node whose label is taken from the function's filename.]]

## Learning Guide

### Learning Guide

This Learning Guide takes you on a tour of the Script Canvas interface, hands you a set of tutorials to start building in the visual scripting environment, and points you toward further resources for learning Script Canvas. There's a glossary of terms here too, ready to revisit as you find your footing.

**Topics**
+ [Script Canvas Editor Interface](script-canvas-editor-interface.md)
+ [Script Canvas Concepts and Terms](script-canvas-concepts-and-terms.md)
+ [Script Canvas Tutorials](script-canvas-tutorials.md)
+ [More Learning Opportunities with Script Canvas](script-canvas-learning-opportunities.md)

## More Learning Opportunities with Script Canvas

### More Learning Opportunities with Script Canvas

A few extra ways to deepen your knowledge of Script Canvas are gathered here.

**Sample Levels**
To get you rolling with Script Canvas, these sample levels are on hand:
+ For a simple starting point, see the [Script Canvas Basic Sample](script-canvas-basic-sample.md) that ships with your Lumberyard install — it has a tank fire a projectile at a target.
+ For something deeper, set up the [Project N.E.M.O.](script-canvas-nemo-sample.md) sample level, in which you pilot a mini sub past undersea mines using a third-person camera.

**Video Tutorials**
The Tutorial Guide also offers these video tutorials to help carry you toward Script Canvas mastery:
+ [Tour of Script Canvas (2 videos)]
+ [Explosive Red Barrel (4-part series)]
+ [Tank Demo (3-part series)]
+ [Using Trigger Areas and Capturing Player Input (5-part series)]

## Installing the Project N\.E\.M\.O\. Sample

### Installing the Project N.E.M.O. Sample

Project N.E.M.O (Nautical Emergency Maneuvers and Operations) is a finished sample level built to demonstrate several headline Script Canvas features. In it, the player pilots a mini sub on a brief underwater run, threading past obstacles while grabbing pickups. Submarine controls, the behavior of mines and squids, the HUD, pickups, world-space UI, and the end-of-game logic are all driven through Script Canvas and script events.

Getting the sample running takes two passes: first install and set up Lumberyard, then fetch, configure, and compile the project.

### Step 1: Install and Configure Lumberyard

The steps below cover installing Lumberyard and preparing it for the Project N.E.M.O. sample level. Already have Lumberyard installed? Skip ahead to step 2 for the configuration.

**To install and configure Lumberyard for the Project N.E.M.O. sample level**

1. [Download] the Lumberyard installer and run it.

1. Do one of the following:
   + Installing fresh? Click **Launch Lumberyard Setup Assistant**.
   + Already installed? Open the **Lumberyard Setup Assistant** icon on your desktop.

1. Click **Customize**.

1. Within **Lumberyard Setup Assistant**, confirm that both **Run your game project** and **Run the Lumberyard Editor and tools** are checked.

1. Check **Compile the game code** along with **Compile the engine and asset pipeline**.

1. Pick the Visual Studio release you intend to use under **Visual Studio Version**.

1. Click **Install required SDKs**.

1. Under **Required SDKs**, click **Install all**.

1. Once every required SDK is in place, close **Lumberyard Setup Assistant**.

### Step 2: Download, Configure, and Build the Project

With Lumberyard ready, move on to fetching, configuring, and compiling the sample project.

**To download, configure, and build the Project N.E.M.O. sample level**

1. Grab the [NEMO.zip] file.

1. From the `.zip` file, unpack the `NEMO` and `Engine` folders into the `lumberyard_version\dev\` directory.

1. On your desktop, click the **Project Configurator** icon.

1. Inside Project Configurator, pick the **NEMO** project, then click **Set as default**.

1. Close **Project Configurator**.

1. Open a command window in the `lumberyard_version\dev\` directory and execute:

```
   lmbr_waf configure
   ```

1. Run whichever of the following matches your Visual Studio release.

```
   lmbr_waf build_win_x64_vs2017_profile -p
                       game_and_engine
   ```
**Note**
Expect the build to take a while.

The Project N.E.M.O. sample level is now in place. To read more about the sample and its use of Script Canvas, visit the [Amazon Game Tech Blog].

## Grouping Nodes

### Grouping Nodes

When a Script Canvas graph gets large, gathering nodes into groups helps you organize a script's parts and cut down on clutter. You can nest groups, give them names, and tint them with color.

### Creating and Managing Node Groups

**To create a node group from existing nodes and/or node groups**

1. Highlight whichever nodes you want bundled together.

1. Right-click the graph and pick **Group** or **New group**.

1. Type a name for the group, then press **Enter**.

**To create an empty group**
+ Right-click any blank area of the graph and pick **New group**. Its borders stretch and accept nodes just like the main graph does.

**To collapse a group**
+ Use any of these:
  + Double-click the group.
  + Right-click the group and pick **Collapse**.
  + Within **Node Inspector**, choose the **Collapse Group** option.

The border of a collapsed group is drawn with a dashed line.

**To expand a group**
+ Use any of these:
  + Double-click the group.
  + Right-click the group and pick **Expand**.
  + Within **Node Inspector**, clear the **Collapse Group** option.

**To edit the name of a group**
+ Do one of the following:
  + Right-click the title bar of the expanded group and pick **Edit group title**.
  + Within **Node Inspector**, edit the name in the **Group Name** box.

**To resize a group's borders to fit the contents of the group**

1. Double-click the group's left or right border to squeeze out empty horizontal space.

1. Double-click the group's top or bottom border to squeeze out empty vertical space.

**To ungroup a group**
+ Right-click the group and pick **Ungroup**.

**To delete a group**
+ Right-click the group and pick **Delete**.
**Note**
Removing a group also clears every node it holds plus any wires those nodes had to outside nodes. To strip away just the container while keeping its nodes and connections, pick **Ungroup** instead.

### Enabling Groups as Bookmarks

Turning a group into a bookmark gives you a fast way to jump around the groups in your graphs.

**To bookmark a group**

1. Highlight the group.

1. Within **Node Inspector**, choose **Enable as Bookmark**.

### Customizing Groups

Through the **Node Inspector** you can recolor a group and adjust the font used for its title.

**To change the color of a node group**

1. Highlight the node group.

1. Within **Node Inspector**, do one of the following:
   + Know the RGB values already? Type them into the **Group Color** text box.
   + Otherwise click the **Group Color** icon to open the **Select Color** dialog box.

1. In the **Select Color** dialog box, choose your color. Options include the basic swatches, a custom mix, or **Pick Screen Color** to sample any color on screen with the pointer.

1. Click **OK**.

**To change the font settings for the node group title**

1. In Node Inspector, open **Font Settings**.

1. Set the title-font values you want; each edit shows up right away.
[See the AWS documentation website for more details]

## Shadow Nodes

### Shadow Nodes

For configuring shadow effects in the **Script Canvas** editor, the shadow nodes below are available to you.

**Topics**
+ [High Quality Shadow](script-canvas-high-quality-shadow-nodes.md)
+ [Recompute Static Shadows](recompute-static-shadows-node.md)

## Script Canvas Editor Shortcuts

### Script Canvas Editor Shortcuts

The keyboard shortcuts available in the Script Canvas editor are listed in the table below.

****

| Key Combination | Action | Description |
| --- | --- | --- |
| Arrow Keys | Scroll graph | Pans the graph left, right, up, or down. |
| Ctrl+C | Copy | Puts the chosen nodes and their wiring on the clipboard. |
| Ctrl+V | Paste | Drops clipboard nodes and their wiring into the current graph. |
| Ctrl+D | Duplicate | Clones the chosen nodes within the current graph, which amounts to a Ctrl+C followed by Ctrl+V. |
| Ctrl+Left Arrow | Select inputs | Grabs every node feeding the input pins of the node you have selected. |
| Ctrl+Right Arrow | Select outputs | Grabs every node fed by the output pins of the node you have selected. |
| Ctrl+Up Arrow | Select connected nodes | Grabs every node wired to the node you have selected. |
| ESC | Clear selection | Drops the current node selection. |
| Ctrl+Shift+P | Screenshot | Captures the region around the selected nodes to the clipboard; with nothing selected, it captures the whole active graph instead. |
| Shift+Left Arrow | Align left | Lines the selected nodes up along a left edge. |
| Shift+Right Arrow | Align right | Lines the selected nodes up along a right edge. |
| Shift+Up Arrow | Align top | Lines the selected nodes up along a top edge. |
| Shift+Down Arrow | Align bottom | Lines the selected nodes up along a bottom edge. |
| Ctrl+Alt+M | Add comment | Drops in a new comment built from the default comment preset. See [Creating Comment and Group Presets](script-canvas-comment-and-group-presets.md) about presets. Note: NVIDIA's GeForce Experience overlay binds this same hotkey by default for toggling the microphone, which can clash. |
| Ctrl+Shift+G | Group selection | Bundles the selected graph nodes using the default node group preset. See [Creating Comment and Group Presets](script-canvas-comment-and-group-presets.md) about presets. |
| Ctrl+Shift+H | Ungroup | Breaks apart the group you currently have selected. |
| Ctrl+Number_Key | Create bookmark | Saves the present view as a bookmark tied to the number key you chose. Pick a number already taken by a bookmark or bookmark-enabled group and you'll be asked whether to reassign it. See [Adding Bookmarks for Script Canvas](script-canvas-bookmarks.md) for more on bookmarks, and [Grouping Nodes](script-canvas-node-groups.md) on enabling groups as bookmarks. |
| Number_Key | Jump to bookmark | Snaps to the bookmark tied to the key you press. |
| Ctrl+Plus Sign (+) | Zoom in | Magnifies the graph. |
| Ctrl+Minus Sign (-) | Zoom out | Shrinks the graph. |
| Ctrl+Shift+Up Arrow | Zoom to selection | Frames the view on whichever nodes are currently selected. |
| Ctrl+Shift+Down Arrow | Show entire graph | Fits the whole graph on screen, zooming out far enough to show every node. |
| Ctrl+Shift+Left Arrow | Show start of chain | Frames the view on nodes that take no input and reach the selected node through their outputs. |
| Ctrl+Shift+Right Arrow | Show end of chain | Frames the view on nodes that produce no output and reach the selected node through their inputs. |
| Ctrl+K, Ctrl+C | Comment out selected nodes | Comments out the chosen nodes and grays them; commented-out nodes skip runtime yet remain at edit time. |
| Ctrl+K, Ctrl+U | Uncomment selected nodes | Restores the chosen nodes from a commented-out state. |

**Note**
If a shortcut seems dead, some other process running in the background may have claimed that key combination. It's worth checking the [forums] to see whether others hit the same snag.

### Mouse Shortcuts

The shortcuts below rely on the mouse, or on the keyboard together with the mouse.

****

| **User Action** | **Result** | **Description** |
| --- | --- | --- |
| Alt+Left Click node | Disconnect and delete a single node or group | Unwires and removes whichever node or group you clicked. |
| Alt+Left Click connection | Delete a connection | Removes the clicked connection from the active graph. |
| Alt+Left Click slot | Delete connections | Removes every connection on the clicked slot from the active graph.  Make sure the connections you mean to remove are highlighted first when you press **Alt+Left Click**, or you risk deleting the node by mistake. |
| Middle Mouse Button (Scroll Wheel) Click graph tab | Close graph | Shuts the open graph belonging to the tab you clicked. If that graph has unsaved changes, you'll be asked to save first. |
| Scroll mouse wheel | Zoom the graph | Magnifies or shrinks the graph. |

## Time of Day Nodes

### Time of Day Nodes

In the **Script Canvas** editor, time of day nodes let you set the present time, dial the rate at which time advances, and load saved time of day configuration files.

For more on setting up time of day effects, see [Adding Sky Effects](sky-intro.md) and [Creating Time of Day Sky Effects](sky-tod-intro.md).

**Topics**
+ [Get Speed](get-speed.md)
+ [Get Time](get-time.md)
+ [Load Definition File](load-definition-file.md)
+ [Set Speed](set-speed.md)
+ [Set Time](set-time.md)

## Deleting Nodes

### Deleting Nodes

There's more than one way to remove nodes in Script Canvas.

**To clear out a node (or several) along with everything wired to it**

1. Highlight whichever node or nodes you intend to remove.

1. Carry out either of these actions.
   + Press **Delete**.
   + Right-click, then pick **Delete**.

**To delete a single node**
+ Hover over the node you want gone and press **Alt+Left-click**. Should that node have linked to exactly one neighbor, that connection vanishes with it; should it have sat between two neighbors, those two reconnect to each other.
**Note**
A single **Alt+Left-click** removes only one node — you can't clear several at once this way.

**To remove all unused nodes in a graph**
+ Within Script Canvas editor, pick **Edit**, **Remove Unused**, **Nodes**.

## Disconnecting Nodes

### Disconnecting Nodes

Script Canvas gives you several different ways to sever the connections running between nodes.

**To drop a connection via the context menu**

1. Rest your pointer on the connection. The solid white line shifts into a stream of moving blue dashes.

1. Right-click that blue dashed line.

1. From the context menu, pick **Delete**.

**To drop a connection with the **Delete** key**

1. Rest your pointer on the connection. The solid white line shifts into a stream of moving blue dashes.

1. Give the blue dashed line a left-click.

1. Press **Delete**.
**Note**
The blue dashed line has to be left-clicked first; only then do you press **Delete**.

**To drop connections by holding the **Alt** key**

1. Hold **Alt** and rest your pointer on the line. It turns red.

1. Left-click the line.

**To shake a node loose from everything it's wired to**

1. With your pointer, grab a connected node and jiggle it loose from its neighbors. Where the moved node had bridged two other nodes, those two reconnect to one another.

1. This behavior can be adjusted under **Edit**, **Settings**, **Global Preferences**, **Shake to Desplice**.

## Organizing Nodes

### Organizing Nodes

It doesn't take much for a Script Canvas graph to balloon past what fits legibly on a single screen. That makes hunting down the part you care about harder and your layout messier — and the next time you (or a teammate) come back to it, the logic can be tough to recall at a glance. The Script Canvas editor answers that with a small kit of organizing tools. The topics ahead walk you through arranging, annotating, and bookmarking portions of a graph, plus shortcuts for grabbing several nodes at once and moving around large graphs efficiently.

**Topics**
+ Aligning Nodes
+ Commenting Nodes
+ Grouping Nodes
+ Creating Comment and Group Presets
+ Adding Bookmarks for Script Canvas
+ Navigating Graphs
+ Selecting Nodes Using Hot Keys

## Selecting Nodes Using Hot Keys

### Selecting Nodes Using Hot Keys

The hot key combinations below let you grab whole clusters of nodes at a time.
+ Press **Ctrl + A** to grab every node in the graph.
+ Press **Ctrl+Left Arrow** to grab everything feeding the selected node's input pins.
+ Press **Ctrl+Right Arrow** to grab everything fed by the selected node's output pins.
+ Press **Ctrl + Up Arrow** to grab everything wired to both the input and output pins of the selected node.

## Navigating Graphs

### Navigating Graphs

When you need to step through every node of one kind on a graph — say, to review how each is configured — follow the steps below.

**To cycle through instances of the same node**

1. Enter the node's name in the **Node Palette** search box.

1. From the results, click the name of the node whose copies you want to track down.

1. Press **F8** to move rightward beginning at the leftmost occurrence of that node; matching nodes light up with an orange glow.

1. Press **F7** to move leftward beginning at the rightmost occurrence.

1. Press **F7** or **F8** once more to loop back around to the start or end of the cycle.

## Creating Script Events in Script Canvas

### Creating Script Events in Script Canvas

Within Lumberyard Editor, the Asset Editor is where you author script events.

**To create a script event**

1. From Lumberyard Editor, pick **Tools**, **Asset Editor**.

1. Inside the **Asset Editor**, pick **File**, **New**, **Script Events**.

1. Back in the **Asset Editor**, fill in the fields that describe your script event.
**Script Event Properties**
[See the AWS documentation website for more details]
**Event Properties**
[See the AWS documentation website for more details]
**Parameter Properties**
[See the AWS documentation website for more details]

1. Pick **File**, **Save**, or hit **Ctrl+S**.

1. When the **Save As** dialog box appears, give your `.scriptevents` file a name and click **Save**.
**Note**
To confirm the script event asset wrote out properly, look to the bottom of the Asset Editor for an "`file_name.scriptevents` - Asset loaded!" message. Should the error Failed to save asset due to validation error appear instead, consult the Lumberyard Editor **Console** window or the `lumberyard_version\dev\Cache\project_name\pc\user\log\Editor.log` file for details.
