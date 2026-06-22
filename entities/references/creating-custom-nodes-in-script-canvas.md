# Creating Custom Nodes In Script Canvas, Script Canvas Debugging, Creating Gameplay With Script Canvas, Managing Script Canvas Variables

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating Custom Nodes in Script Canvas; Script Canvas Debugging; Creating Gameplay with Script Canvas; Managing Script Canvas Variables.

## Creating Custom Nodes in Script Canvas

### Creating Custom Nodes in Script Canvas

Script Canvas is built on the [behavior context](component-entity-system-reflection-behavior-context.md). Exposing functionality through behavior context bindings is the preferred approach, since anything bound there becomes reachable from any behavior-context-aware scripting solution, Lua included. That said, when you need functionality unique to Script Canvas or a tailored visual scripting experience, the Script Canvas custom node API is available.

A gem that ships custom Script Canvas nodes has to declare a dependency on the Script Canvas Gem and set up Waf so the nodes compile. By contrast, anything you reflect through the behavior context needs no such dependency.

To keep things lean, custom nodes lean on [Automating boilerplate with AZ Code Generator](az-code-gen-intro.md) along with boilerplate code, which cuts the complexity and frees you to concentrate on the node's actual behavior.

How AZ Code Generator handles Script Canvas is shown in the diagram below.

![[AZ Code Generator and Script Canvas]]

During **Step 1**, AZ Code Generator reads `MyNode.h` and hunts for code generation tags (the source lives at `dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\CodeGen\CodeGen.h`). Once that pass finishes, it emits a file named `MyNode.generated.h`.

**Note**
Be sure to include `MyNode.generated.h` within `MyNode.h`, so that the preprocessor macro emitted by AZ Code Generator gets resolved by C++ during Step 3.

In **Step 2**, AZ Code Generator runs over `MyNode.h` a second time, this round producing a `.cpp` file.

**Note**
You also need to include `MyNode.generated.cpp` within `MyNode.cpp`. Doing so lets the generated code compile with access to every `#include` declaration present in `MyNode.cpp`.

By **Step 3**, AZ Code Generator has finished and the build proceeds normally. `MyNode.cpp` compiles successfully as long as all the generated files came out correct.

**Topics**
+ [Script Canvas Tags for AZ Code Generator](script-canvas-custom-nodes-az-code-generator-tags.md)
+ [Dynamic Data Slots](script-canvas-custom-nodes-dynamic-data.md)
+ [Extendable Nodes](script-canvas-custom-nodes-extendable.md)
+ [Implementing Node Behavior](script-canvas-custom-nodes-implementing-behavior.md)
+ [Creating Custom Script Canvas Nodes in a Gem](script-canvas-custom-nodes-gem.md)
+ [Node Libraries](script-canvas-custom-nodes-node-libraries.md)
+ [Node Contracts](script-canvas-custom-nodes-node-contracts.md)

## Script Canvas Debugging

### Script Canvas Debugging

You can debug a Script Canvas graph live while it runs in-game. Debug targets can be Lumberyard Editor itself or non-editor tools such as game launchers.

**To open the Script Canvas debugger and choose a target**

1. From the Script Canvas editor, choose **Tools**, **Debugging**. A debugger panel docks at the bottom of the Script Canvas editor.
![[Choose Tools, Debugging.]]

1. On the debugging panel's **Live** tab, pick the debug target from the dropdown. Lumberyard Editor is the default, but you can instead point Script Canvas at the game running standalone. See [In-Game Debugging](#script-canvas-debugging-in-game) for the details.
![[Choosing the debug target.]]

### Choosing Entities and Graphs to Debug

With a debug target selected, your next move is to pick which entities and graphs to debug.

**To choose entities and graphs to debug**

1. Expand the items on the **Entities** tab to reveal entities whose Script Canvas graphs are open to debugging. The **Entities** tab lists the entities the debugger knows about at edit time that carry Script Canvas graphs.
![[Entities with Script Canvas graphs.]]
**Note**
You can't run the same graph more than once on a single entity.

1. For a full roster of every Script Canvas graph in the project, click the **Graphs** tab. Each table row shows all the entities that use the graph in question. The **Graphs** tab comes in handy when you debug dynamically spawned scripts — more on that under [Debugging a Dynamically Spawned Graph](#script-canvas-debugging-debugging-a-dynamically-spawned-graph) later in this topic.
![[Graphs that are attached to entities.]]

1. From either the **Entities** tab or the **Graphs** tab, tick the check boxes beside the entities or graphs you intend to debug.
![[Selecting entities to debug.]]

1. To grab every instance of a chosen graph, select **All Graph Instances**.
![[Selecting all instances of a graph.]]

### Configuring Debugger Options

The options below let you shape how the debugger behaves.

**Auto Capture**

![[The Auto Capture option enabled.]]

Turn this on when you want the debugger to start grabbing a target's output the instant it connects. With external tools, capture kicks off right away once enabled; with Lumberyard Editor, it begins as the editor enters game mode.

**Live Updates**

![[The Live Updates option enabled.]]

Turn this on to watch the data arrive as it's captured. Leave it off and the capture happens quietly, with the data shown only after it completes.

**Note**
With live updates on and a heavy volume of data coming in, editor performance takes a clearly noticeable hit. Turning live updates off helps performance, particularly on longer captures.

### Running the Debugger

Once you've picked the entities or graphs to debug, you're set to run the Script Canvas debugger.

**To run the Script Canvas debugger**

1. Click **Capture**. Pressing **Capture** drops Lumberyard into gameplay mode on its own.
![[The Script Canvas debugger Capture button.]]
**Note**
With **Editor** chosen as the capture target, the game has to be running before the debugger will return any results.

The Script Canvas debugger starts collecting data as the graph runs. With live updates on, the data shows up in the debugger panel the moment the graph under debug goes active during gameplay; otherwise it appears once the capture finishes.
![[Data being captured in the Script Canvas debugger.]]

1. When you've gathered enough, click **Capture** a second time to halt the data capture.

### Examining Captured Data

What you capture lands in a log ordered by processing sequence, with each line standing for one node's processing.

![[Captured data in the Script Canvas debugger.]]

**Note**
At present, only one set of captured data can be held at a time. Capturing a fresh set wipes out the previous one.

**To examine the captured data**

1. Click a line in the log to bring up the matching Script Canvas node.

A line generally displays the node's **In** signal and **Out** signal. When the **In** or **Out** signal is missing, the node sits at either the start or the end of its execution line. In the image below, for instance, the **Set Location Rotation** node closes out the execution line, so it shows no **Out** signal.
![[Choosing a debugger line to show the corresponding node on a Script Canvas graph.]]

1. Step through the log messages in the debugger panel with the up or down arrow keys; as you go, the matching node lights up in the Script Canvas graph.

1. Expand a log message to inspect the data the node was working with.
![[Expanding a log message to reveal its data.]]
**Note**
A few nodes tack on extra information that shows up as annotations. The **Print** node, for example, sends along the full string it displayed.

1. Click the ![[Expand log messages.]] expand icon to open every line.

1. Click the collapse ![[Expand log messages.]] icon to close every line.

1. Use the **Search** box to look up a node by name (or several names).
![[Using search to find specific nodes in the Script Canvas debugger.]]

### Debugging a Dynamically Spawned Graph

A dynamically spawned graph is typically bound up in a dynamic slice. Since the engine can't know such graphs at edit time, picking them out has to happen by graph name instead of by whatever entity or entities carry them.

**To debug a dynamically spawned graph**

1. On the **Graphs** tab, pick the graph's name.

1. From there, follow the same steps you'd use for any other Script Canvas graph. The debugger logs the graph's operations once it goes active during gameplay.

### In-Game Debugging

For in-game debugging, point the Script Canvas debugger at a running game launcher.

**To debug a running game**

1. Run `GridHub.exe` out of the `Bin64vcxxx` directory matching your Visual Studio version (for example, `lumberyard_version\dev\Bin64vc141\GridHub.exe`). GridHub supplies the network environment that links Lumberyard with its tools. For more, see [Using GridHub](gridhub-intro.md).
**Note**
GridHub has to be running before any non-editor targets will show up on the **Live** tab.

1. Launch your game's launcher (for example, `lumberyard_version\dev\Bin64vc141\SamplesProjectLauncher.exe`.

1. On the Script Canvas debugger's **Live** tab, pick the launcher from the list of debug targets. Choosing the launcher as the target records Script Canvas execution for whichever graphs you specify.
![[Choosing a launcher debug target.]]

### Notes

Bear the following in mind whenever you use the Script Canvas debugger.

### Performance

While it's capturing data, the editor slows down badly. Counter this by switching off live updates and steering clear of long capture sessions. Long sessions can quickly send logging events soaring. Picture a game at 60fps with 40 Script Canvas nodes firing every tick: that's 2400 log messages to display each second, which climbs to 144,000 messages after a single minute. Keeping the scope and intensity of logging in check is the way to hold the captured volume down.

### Saving Issues

Modify a graph and save it, and some IDs get remapped inside the asset though not inside the visualized Script Canvas scene. The upshot is that the unified ID used in logging messages stops matching the visual presentation, which breaks the visual scraping. The fix is to close the Script Canvas scene and reopen it.

## Creating Gameplay with Script Canvas

### Creating Gameplay with Script Canvas

Script Canvas is Amazon Lumberyard's visual scripting environment for authoring game logic and behaviors. Because it plugs into Lumberyard's component entity system, it gives you an approachable, readable way to write behavior on the very same framework that backs Lua and C++. Its visual approach means you can assemble [scripts] for game logic without writing code, and event-driven scripts keep your scripts small by sparing you the complex logic of tracking states.

Script Canvas is extensible as well. You can craft your own reusable Script Canvas functions, and since the system rests on AzCore, you can author custom Script Canvas nodes that tap into the serialization, reflection, modularization, and EBus messaging systems.

Getting Script Canvas running in Lumberyard takes turning on the [Script Canvas](gems-system-gem-script-canvas.md) gem along with its dependencies.

**Topics**
+ [Learning Guide](script-canvas-learning-guide.md)
+ [Common Tasks](script-canvas-common-tasks.md)
+ [Editor Reference](script-canvas-editor-reference.md)
+ [Programmer Guide](script-canvas-advanced-topics.md)
+ [Script Canvas Node Reference](script-canvas-node-reference.md)

## Managing Script Canvas Variables

### Managing Script Canvas Variables

The **Variable Manager** displays every variable your Script Canvas graph uses. Those variables hold the custom data your game logic depends on — you might lean on them to build counters, keep entity references, set a direction, or define a color.

**Topics**
+ [Adding and Configuring Variables](#script-canvas-add-and-configure-variable-nodes)
+ [Setting Default Values for Variables](#script-canvas-modify-variable-values)
+ [Creating Get or Set Variable Nodes](#script-canvas-create-get-or-set-nodes)
+ [Creating Value-Changed Nodes](#script-canvas-create-on-value-changed-nodes)
+ [Deleting Variables](#script-canvas-delete-variable-nodes)
+ [Using Container Types (Arrays and Maps)](script-canvas-containers.md)

### Adding and Configuring Variables

Dropping a variable into the graph is what declares it and gives it an initial value.

**To add and configure a variable**

1. In the **Script Canvas** editor, open an existing Script Canvas graph or make a new one.

1. In the **Variable Manager**, click **Create Variable** and then pick the variable type you want. You can type in the search box to narrow the list of types.
**Note**
By default, the most common variable types are pinned at the top of the list. You're free to tailor that pinned set to the types you reach for most: click the box to the left of any variable type to pin or unpin it.
![[Choose from variable types in the Script Canvas Variable Manager.]]

1. Over in the **Node Inspector**, set up the properties for your variable.
![[Configure variable properties in the Script Canvas Node Inspector.]]

Say you add a **Color** variable — then you can do the following:
   + For **Name**, type a name that identifies the color variable. Double-clicking the name in the **Variable Manager** also lets you rename it.
   + For **Color**, type an RGB value or use the color picker.
   + For **Display Order**, type the relative position where you'd like the variable to sit in the Script Canvas editor, or leave it at the default of -1.
   + For **Scope**, pick **In** to surface the variable's property and value beneath the assigned **[Script Canvas](component-script-canvas.md)** component in the **Entity Inspector**; leaving the default of **Local** instead keeps that variable confined to the graph alone.
**Note**
This lets a single Script Canvas graph serve more than one entity while still tailoring part of the graph per entity. Once you change the variable's value on a component, that value wins out over whatever default the graph specifies.
![[Example of Color variable properties in the Script Canvas Node Inspector.]]

1. In the **Script Canvas** editor, choose **File**, **Save** to keep your changes.

### Setting Default Values for Variables

A variable's default value can be set from either the **Node Inspector** or the **Variable Manager**.

**To set variable values**

1. In the **Variable Manager**, click the variable you'd like to change. Use the search box to filter down the graph's variables.

1. Take either of these routes to update your variable's properties:
   + In the **Node Inspector**, adjust the variable values as you see fit.
![[Set the variable default values in the Node Inspector.]]
   + In the **Variable Manager**, change certain variable values directly — they sit in a third column and can be clicked or double-clicked.
![[Set the variable default values in the Variable Manager.]]

1. In the **Script Canvas** editor, choose **File**, **Save** to commit your changes to the graph.

### Creating Get or Set Variable Nodes

Get and set variable nodes are how you read or write a variable's value.

**To create get or set variable nodes**
+ Take any of these routes:
  + Drag the variable out of the **Variable Manager** onto the canvas, then choose **Get *variable name*** or **Set *variable name***.
  + Right-click the variable in the **Variable Manager** and choose **Get *variable name*** or **Set *variable name***.
![[Right-click to create a get or set variable in the Script Canvas Variable Manager.]]
  + Or use these keyboard shortcuts:
    + Hold **Shift** while dragging the variable from the **Variable Manager** to the canvas to make a get variable node.
    + Hold **Alt** while dragging the variable from the **Variable Manager** to the canvas to make a set variable node.

### Creating Value-Changed Nodes

**OnVariableValueChanged** (value-changed) event nodes let you respond when a variable's value changes.

**To create value-changed nodes**
+ Take either route:
  + Drag the variable from the **Variable Manager** onto the canvas, then choose **On *variable name* Changed**.
![[Drag a variable from the Script Canvas Variable Manager to the canvas to create an on-value-changed node.]]
  + Add a fresh **OnVariableValueChanged** event node to your graph and point its **Source** field at a variable using the field's gear button. For help dropping a node onto a graph, see [Adding and Connecting Nodes](script-canvas-working-with-nodes-adding-and-connecting.md).
![[Set the Source field of an OnVariableValueChanged event node using the field's gear button.]]

### Deleting Variables

Variables can be removed from the graph or from the **Variable Manager**.

**To delete a variable**
+ Take any of these routes:
  + Select the variable node on the canvas and press **Delete**.
  + Select the variable in the **Variable Manager** and press **Delete**.
  + Right-click the variable in the **Variable Manager** and choose **Delete *variable name***.
![[Delete a variable in the Script Canvas Variable Manager.]]
