# Trigger Area, Ui Canvas Asset Ref, Ui Canvas Proxy Ref, Vertex Containers ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Trigger Area; UI Canvas Asset Ref; UI Canvas Proxy Ref; Vertex Containers; VR Preview; Working with Components; Configuring Advanced Settings; Using the Console Window; Creating a Color Chart.

## Trigger Area

### Trigger Area

The **Trigger Area** component delivers general-purpose triggering services, taking [Shape](component-shapes.md) components as its bounds.

**To add a trigger component**

1.  Make a new entity, or add the **Trigger Area** component onto an existing one.

1.  Within the Entity Inspector, click **Add Component**, then pick **Trigger Area**.

Entity Inspector then shows the message, "This component is missing a required component service and has been disabled.

1. Click **Add Required Component**, then click whichever of the shape components shows up.

Whichever shape component you pick sets the boundaries for the trigger.

1. To alter your shape component's boundaries, just delete the current shape component and add a different one in its place.

**Note**
The **Trigger Area** component will not function with the PhysX system.

### Trigger Area Component Properties

These are the properties of the **Trigger Area** component:Network Bindable

Components that are network bindable get synchronized across the network.

**Bind To Network**
When selected, synchronizes the component across the network.Activation

**Trigger once**
When selected, the trigger shuts off after its first trigger event.

**Activated by**
Choose whether the trigger fires for **All entities**, letting any entity set off the area, or for **Specific Entities**, which lets you name particular entities.Tag filters

**RequiredTags**
The tags an entity must carry in order to trigger this area.

**ExcludedTags**
The tags that keep an entity from triggering this area.

### EBus Request Bus Interface

The request functions below pair with the EBus interface so your game's other components can communicate.

For more on working with the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### AddRequiredTag

Adds a required tag to this component's activation filtering criteria. The trigger is reevaluated as a result, and any entities inside that no longer meet the tag criteria are ejected.

**Parameters**
const `Tag&`
`requiredTag` – *Tag to be added*

**Return**
None

**Scriptable**
Yes

### RemoveRequiredTag

Drops a required tag from this component's activation filtering criteria. The trigger is reevaluated as a result, and any entities inside that no longer meet the tag criteria are ejected.

**Parameters**
const `Tag&`
`requiredTag` – *Tag to be removed*

**Return**
None

**Scriptable**
Yes

### AddExcludedTag

Adds an excluded tag to this component's activation filtering criteria. The trigger is reevaluated as a result, and any entities inside that no longer meet the tag criteria are ejected.

**Parameters**
const `Tag&`
`excludedTag` – *Tag to be added*

**Return**
None

**Scriptable**
Yes

### RemoveExcludedTag

Drops an excluded tag from this component's activation filtering criteria. The trigger is reevaluated as a result, and any entities inside that no longer meet the tag criteria are ejected.

**Parameters**
const `Tag&` **excludedTag** – *Tag to be removed*

**Return**
None

**Scriptable**
Yes

### EBus Notification Bus Interface

The request functions below pair with the EBus interface so your game's other components can communicate.

For more on working with the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

The **Trigger** component pushes notifications to:
+ Entities listening on the TriggerAreaNotificationBus for the entity carrying the trigger.
+ Entities listening on the TriggerAreaEntityNotificationBus for the entity moving into or out of the trigger.

### TriggerAreaNotificationBus

Through this bus the game can watch for events tied to one particular trigger. It reports every entity that moves into and out of this trigger.

#### OnTriggerAreaEntered

Tells listeners when `enteringEntityId` moves into this trigger.

**Parameters**
`enteringEntityId` – *ID of entity that has entered this trigger*

**Return**
None

**Scriptable**
Yes

#### OnTriggerAreaExited

Tells listeners when `enteringEntityId` moves out of this trigger.

**Parameters**
`enteringEntityId` – *ID of entity that has exited this trigger*

**Return**
None

**Scriptable**
Yes

### TriggerAreaEntityNotificationBus

Through this bus the game can watch for trigger-related events tied to one particular entity. It reports each time the player moves into or out of any trigger.

#### OnEntityEnteredTriggerArea

Fired when the entity moves into `triggerID`.

**Parameters**
`triggerId` – *ID of entity that the trigger is on*

**Return**
None

**Scriptable**
Yes

#### OnEntityExitedTriggerArea

Fired when the entity moves out of `triggerID`.

**Parameters**
`triggerId` – *ID of entity that the trigger is on*

**Return**
None

**Scriptable**
Yes

Below is a sample script that uses the EBus interface.

```
local triggerexample =
{
    Properties =
    {
    }
}

function triggerexample:OnActivate()
    self.triggerHandler = TriggerAreaEntityNotificationBus.Connect(self, self.entityId)
end

function triggerexample:OnDeactivate()
    self.triggerHandler:Disconnect()
end

function triggerexample:OnEntityEnteredTriggerArea(entityId)
    Debug.Log("------- TRIGGERED.")
end

return triggerexample
```

## UI Canvas Asset Ref

### UI Canvas Asset Ref

The **UI Canvas Asset Ref** component is how you tie a UI canvas to a component entity within a level.

Once a UI canvas asset ref component is set up, you are able to:
+ Choose whether the UI canvas loads on its own when the level loads
+ Reference the UI canvas from the Script Canvas tied to it by using the **UI Canvas Asset Ref** Script Canvas nodes.

Pair this component with the [**UI Canvas on Mesh**](component-ui-canvas-on-mesh.md) component when you want a UI canvas sitting on a 3D mesh that a player can interact with.

For more on putting the **UI Canvas Asset Ref** component to use, see [Placing UI Canvases in the 3D World](ui-editor-placing-canvases-3d.md).

### UI Canvas Asset Ref Component Properties

These are the properties of the **UI Canvas Asset Ref** component:

**Canvas pathname**
The relative pathname pointing to the UI canvas asset file.

**Load automatically**
When selected, the canvas loads on its own as this component entity loads — usually when the level loads.

## UI Canvas Proxy Ref

### UI Canvas Proxy Ref

The UI Canvas Proxy Ref component lets you link a component entity in a level to a different component entity that is already running a UI canvas. Pair this component with the [**UI Canvas on Mesh**](component-ui-canvas-on-mesh.md) component when you want to put a UI canvas onto a 3D mesh that a player can interact with at several spots across the 3D world.

Reaching for this component is usually a special case, since it allows the same UI canvas to be shown on multiple entities throughout the 3D world. Thanks to the **UI Canvas Proxy Ref** component, the component entity it sits on can behave as though it carried a [**UI Canvas Asset Ref**](component-ui-canvas-asset-ref.md) component, all without loading a second copy of the UI canvas. The upshot: interact with the UI canvas on one 3D object and the second 3D object reflects those very same changes.

For a worked example of the **UI Canvas Proxy Ref** component in action, open the **UiIn3DWorld** level inside the **Samples Project**.

The picture below presents three entities sharing one loaded canvas. The curved plane entity carries a **UI Canvas Asset Ref** component, while the egg and the sphere each carry **UI Canvas Proxy Ref** components:

![[Image NOT FOUND]]

### UI Canvas Proxy Ref Component Properties

These are the properties of the UI Canvas Proxy Ref component:

**Canvas Asset Ref entity**
Click the picker (the hand icon) to choose the component entity you want to mirror. Whatever you pick has to carry the **UI Canvas Asset Ref** component.

## Vertex Containers

### Vertex Containers

`VertexContainer` is both a concrete type and an interface that a number of Lumberyard component buses draw on. The **[Polygon Prism Shape](component-polygon-prism.md)** component and the **[Spline](component-spline.md)** component implement it directly, while the **[Navigation Area](component-nav-area.md)** component makes use of it indirectly.

### Vertex Container Interface

A vertex container gives you the means to access, change, add, and remove vertices. It exposes several interfaces, each one layered on top of the last.

Those interfaces are:

**Contents**
+ [FixedVertices Interface](#component-vertex-container-the-fixedvertices-interface)
+ [VariableVertices Interface](#component-vertex-container-the-variablevertices-interface)
+ [VertexContainerInterface](#component-vertex-container-the-vertexcontainerinterface)

### FixedVertices Interface

`FixedVertices` is the most basic of them. It offers `GetVertex` and `UpdateVertex` functions for the vertices held in a container, plus a `Size` function reporting how many vertices the container holds.

Since the vertex count is fixed, you cannot add or remove vertices. An array or an `AZStd::fixed_vector` will do to implement this interface.

### VariableVertices Interface

Everything `FixedVertices` does, the `VariableVertices` interface does too, and on top of that it adds `AddVertex`, `InsertVertex`, and `RemoveVertex` functions. `VariableVertices` further supplies a helper named `Empty` that reports whether a container holds any elements or none at all.

To put the `VariableVertices` interface into practice, reach for either an `AZStd::vector` or a `VertexContainer`.

### VertexContainerInterface

The `VertexContainerInterface` opens up everything the prior two interfaces offer along with the `VertexContainer` type. As a convenience, it also adds `SetVertices` and `ClearVertices` functions that can replace every vertex or wipe them all in a single call. The `SetVertices` function accepts a `vertices` parameter holding the full list of vertices to store.

**Note**
A `VertexContainer` owns the vertices it can reach; they are not kept somewhere else (a `VertexContainer` is not a view).

As noted, the **Spline** component EBus and the **Polygon Prism** component EBus implement the `VertexContainerInterface`. The **Navigation Area** component taps the interface too, by way of its reliance on the **Polygon Prism Shape** component. Internally, every one of these components leans on the `VertexContainer` type to keep track of its vertices.

For more on the interfaces within the `VertexContainerInterface`, look at the code and code comments in the `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Math\VertexContainerInterface.h` file.

For more on the `VertexContainer` type, look at the code and code comments in the `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Math\VertexContainer.h` file.

**Note**
A `VertexContainer` can hold `Vector2` or `Vector3` types. Which vector type it uses is locked in at compile time, back when the type is created. That helps certain components which forbid moving points on the `Z` (vertical) axis and treat points purely in two dimensions. The **Polygon Prism** component uses the `Vector2` type.

### EBus Request Bus Interface Example

Below is a sample Lua script that uses the `RequestBus` interface.

```
local firstVertex = <type_with_vertex_container>.vertexContainer[1];
local lastVertex = <type_with_vertex_container>.vertexContainer[spline.vertexContainer:size()];

...RequestBus.Event.AddVertex(self.entityId, lastVertex + Vector3(1, 2, 3));
...RequestBus.Event.UpdateVertex(self.entityId, 0, firstVertex + Vector3(1, 2, 3));
...RequestBus.Event.InsertVertex(self.entityId, spline.vertexContainer:size() - 1, lastVertex + Vector3(1, 2, 3));
...RequestBus.Event.ClearVertices(self.entityId);
...RequestBus.Event.RemoveVertex(self.entityId, spline.vertexContainer:size() - 1);

-- Note: In Lua, use the member functions of VertexContainer, which start indexing from 1
.vertexContainer:AddVertex(lastVertex + Vector3(1, 2, 3));
.vertexContainer:UpdateVertex(1, firstVertex + Vector3(1, 2, 3));
.vertexContainer:InsertVertex(spline.vertexContainer:size(), lastVertex + Vector3(1, 2, 3));
.vertexContainer:ClearVertices();
.vertexContainer:RemoveVertex(spline.vertexContainer:size());
```

## VR Preview

### VR Preview

Adding the **VR Preview** component to an entity, or spawning it from a slice, produces a user-editable [navigation mesh](component-navigation.md). That navigation mesh marks out the legitimate spots that users are allowed to teleport to. The **VR Preview** component wires up the dependencies you need for exploring or moving through a scene in virtual reality. The component itself exposes no editable properties.

**To use the VR Preview component**

1. [Create a new entity](creating-entity.md).

1. Open the [**Entity Inspector**](component-entity-inspector.md). Attach the **VR Preview** component to the entity by choosing **Add Component**, **VR**, **VR Preview**.

A navigation mesh sized 50x50x50 is built around the entity.

1. [Save the entity to a slice](component-slice-push-changes.md).

From here you can drag the saved slice onto another part of the level, and the navigation mesh will be built around the entity there.

The navigation mesh produced is its own entity, distinct from the original. Lumberyard derives the new nav mesh entity's name by tacking `_NavMesh` onto the original entity name.

Deleting the original entity leaves the nav mesh entity in place. Deleting the nav mesh entity, however, means it won't be regenerated.

## Working with Components

### Working with Components

The component entity system tools are what you use to make entities and attach components to them. You'll need to [create an entity](creating-entity.md) before you can do any component work.

**Topics**
+ [Adding Components to an Entity](component-working-adding.md)
+ [Managing Components](creating-adding-components.md)
+ [Editing Component Properties](editing-component-properties.md)
+ [Disabling and Enabling Components on Entities](enabling-disabling-components.md)
+ [Editing Components in the Viewport](edit-mode-for-components.md)
+ [Using Manipulators](component-manipulators-using.md)
+ [Working with the Viewport Interaction Model](working-with-viewport-interaction-model.md)

## Configuring Advanced Settings

### Configuring Advanced Settings

To set up advanced settings for the project you've selected, click **Advanced Settings** in the **Project Configurator**.

At startup, the **System Entity Editor** spots any missing required system components and pulls them in. The **System Entity Editor** then presents a dialog listing every component it added to your project.

These are the tabs in the **System Entity Editor** interface:
+ **System Entity**
+ **Memory Settings**

### System Entity Editor

At the heart of every Lumberyard application sits a single entity, shown as `SystemEntity` in the picture below. The components on this entity, called [system components](az-module-system-components.md), drive Lumberyard's major systems. Through the **System Entity Editor**, game developers can tailor the project's components and configuration settings.

To add a system component, click **Add Component**.

### Memory Settings

Click the **Memory Settings** tab to set up and manage the memory settings for your project.

## Using the Console Window

### Using the Console Window

Inside Lumberyard Editor, the console window keeps a running record of every editor command, process, and output. As an example, deleting an entity makes the console display the action and its output. The console also lets you enter or change console variables (CVARs). Console variables are a kind of variable you can adjust within Lumberyard Editor.

**Topics**
+ [Viewing the Console Window](#viewing-the-console-window)
+ [Exporting All Console Commands and Variables](#exporting-console-variables-cvars)
+ [Configuring Console Variables](#configuring-console-variables-cvars)
+ [Console in Depth](system-console.md)
+ [Console Variable Tutorial](system-cvar-tutorial.md)

### Viewing the Console Window

Commands can be typed straight into the console window, or you can search and edit console variables there.

**To view the console window**

1. In Lumberyard Editor, choose **Tools**, **Console**.

1. Click the **X** icon in the left corner to bring up the **Console Variables** window. That window lists every console variable available.

1. Type a name to look up a specific console variable. To find out more about it, hover over the name.

### Exporting All Console Commands and Variables

You can pull a full list of console commands and variables, complete with their descriptions and current values.

**To export a list of all console commands and variables**

1. In the **Console** window, enter the following command: DumpCommandsVars

1. Go to the `lumberyard_version\dev\` directory and open the `consolecommandandvars.txt` file.
**Example**

The file shows you the available commands and variables.

1. A sub-string parameter can be supplied to narrow the results you get. As an example, the DumpCommandsVars i_ command exports every command and variable starting with the prefix `i_`, such as `i_giveallitems` and `i_debug_projectiles`.

### Configuring Console Variables

Console variables can also be set from code or named in configuration files. They're applied in this order:

1. Configuration files:
   + The `game.cfg` file in your project directory
   + The `lumberyard_version\dev\system_gamesystem.cfg` file for your game system
   + The `lumberyard_version\dev\engine\config\user.cfg` file
   + The `level.cfg` file in your project's level directory

1. Code

1. Console variables typed directly into the console

That same execution order is also the override order. To illustrate, a console variable set in code outranks one from a configuration file (and within those files `level.cfg` outranks `user.cfg`, and so forth). A matching console variable in a flow graph beats the one set in code. Topping everything, a console variable typed right into the console overrides all the rest.

### Configuring Console Variables in the Console

You can assign values to console variables in the console to push changes into your level.

**To configure console variables in the console**
+ Do one of the following:
  + In the **Console Variables** window, find the variable name, double-click its value, and then type the value you want.
  + In the **Console** command line, type the console variable along with its value, and then press **Enter**. As an example, enter the r_DisplayInfo=1 command to surface debugging information in the viewport.

### Configuring Console Variables in Configuration Files

You can assign values to console variables inside the configuration files, such as the level configuration file (`level.cfg`).

**To configure console variables with a configuration file**

1. Go to the directory holding the configuration file. As an example, to configure the `level.cfg` file, go to the `lumberyard_version\dev\ProjectName\Levels\level_name` directory.

1. Open the file in a text editor, or create one.

1. Provide the console variable name along with its value. For example: `r_DisplayInfo=1` surfaces debugging information in the viewport.

1. Save the file.

## Creating a Color Chart

### Creating a Color Chart

Building a color chart lets you apply color grading across your project. A color chart relies on a reference image, which might be a frame from your game or any image that holds a broad spread of colors. From there you adjust that image — tweaking hue, saturation, brightness, and the like.

Once you point the **[Set Color Chart](set-color-chart-node.md)** node at your color chart file, Lumberyard reads the image along with its color chart and pushes the resulting color shifts onto your level. As one example, a color chart with negative saturation can give your game a dark, muted look.

**To create a color chart**

1. Duplicate the color chart file `default_cch.tiff`. It lives in the `lumberyard_version\dev\Engine\EngineAssets\Textures` directory.
**Note**
This exact file is required so that the Resource Compiler can recognize the color chart and use it when processing the color charts you build.

Here is a sample color chart image:
![[Color chart example for Lumberyard.]]

1. Pick a reference image that covers a broad range of colors and has not yet been color corrected, then do the following:
**Note**
A high-resolution or large reference image isn't necessary.
Any image works as a reference, including a screenshot pulled from your game.

1. Copy the color chart image and paste it onto the reference image.

1. Flatten every layer in the image.

1. Save the file as `filename_cch.tif`, for instance `default_startergame_cch.tif`.
**Note**
The `_cch` suffix on the image file name is optional.
**Example default color chart image**

The image below comes from the [Starter Game Sample](sample-level-starter-game.md) and carries the color chart in its lower-right corner.
![[Color chart example reference for the Set Color Chart node in Script Canvas.]]

1. Duplicate the image, then proceed as follows:

1. Apply whatever color correction you're after to the image. Keep the corrections moderate, since extreme shifts can cause colors to overlap once the scene is processed.

1. Save the file as `filename_cch.tif`, for instance `saturation_cch.tif`.
**Example modified color chart image**

The image below has its saturation reduced.
![[Color chart example reference with color correction applied for the Set Color Chart node in Script Canvas.]]

1. Move all three files (`default_cch.tiff` plus your color charts) into your game project directory, for instance `lumberyard_version\dev\StarterGame\textures\defaults\`.
**Note**
That directory is where you point the file path for the color chart file inside the **Set Color Chart** node. For details, see [Finding the Texture Name](finding-texture-by-names.md).

1. So that Lumberyard Editor treats your images as color charts, compile them in one of these ways:
   + In Lumberyard Editor, open the **Asset Browser**, browse to the color chart file, and double-click it.
   + With the RC Shell Commands plugin installed, right-click the image and pick **RC Compile Image**.
![[Use the Resource Compiler to open the color chart image.]]
**Note**
That plugin can be installed from Lumberyard Setup Assistant. For details, see [Using Lumberyard Setup Assistant to Set Up Your Development Environment](lumberyard-launcher-intro.md).

1. In the Resource Compiler, confirm that **ColorChart** is selected, click **Generate Output**, and then click **OK**.
![[Example color chart processed by the Asset Processor.]]
**Note**
Clearing the **Tiled** option lets you preview the image properly; that option has no effect on your color chart.
For more detail on **ColorChart** settings, click **Show preset info**. These settings live in the `rc.ini` file, found in the `lumberyard_version\dev\Bin64vc141\rc\` directory.
For details, see [Using the Resource Compiler Image Tool](asset-pipeline-images-using-resourcecompiler-image-tool.md).

1. Run steps 5 and 6 again for each of your color chart images.

1. Inside the **Script Canvas** editor, build a script. In each **[Set Color Chart](set-color-chart-node.md)** node, supply the path to a color chart file you made along with the **Fade Time**.
**Example Set Color Chart Script**

Here is what the example script does:

1. As the graph begins, the **Set Color Chart** node loads a default color chart from the `default_startergame_cch.tif` file.

1. The **Delay** node holds for three seconds.

1. Over the following five seconds, the **Set Color Chart** node fades the screen toward the color chart held in the `saturation_cch.tif` file.
![[Example Set Color Chart node with the default color chart image specified and the new color chart.]]

1. Attach the **[Script Canvas](component-script-canvas.md)** component to an entity and assign the script. For details, see [Working with Components](component-working.md).

1. To try your script in game mode, press **Ctrl+G**.
**Example**

The example below shows the script in action.
![[Use the Set Color Chart node and set a color chart to modify the color grading in your game project.]]

1. To leave game mode, press **Esc**.
