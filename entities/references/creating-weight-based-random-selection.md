# Creating Weight Based Random Selection, Adding Trees And Bushes, Reference Space Model, Modifying The Transform ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating Weight\-Based Random Selection; Adding Trees and Bushes; Reference Space Model; Modifying the Transform; Using the InstantVR Slice; InstantVR Lua Script Properties; Adding Clouds; Creating Wind Areas; Adding Localized Wind; Programmer's Guide to Component Mode; Working with the Input Component.

## Creating Weight\-Based Random Selection

### Creating Weight-Based Random Selection

With distribution driven by random selection, the vegetation asset picked for a given grid point shifts from point to point. Each asset's chance of being chosen comes from the weight it's assigned. In this procedure you set those weights and tie into the gradient through the **Vegetation Asset Weight Selector** component.

### Preparing the Vegetation Entity

The vegetation entity—the one carrying the **Vegetation Layer Spawner** component—has to hold a component that supplies selection values for the listed assets, a role filled here by the **Vegetation Asset Weight Selector** component. Adding several assets helps too, though it isn't required; with just one asset listed, that single asset plus bare ground is all you'll end up with after the gradient gets wired in over at [Creating a Gradient Entity](#create-gradient-entity).

**To prepare the vegetation entity**

1. Make sure your entity with the **Vegetation Layer Spawner** carries three or more vegetation assets.

To add more vegetation assets, do the following:

1. Within the **Vegetation Asset List** component's properties, click **+** next to **Embedded Assets**.
**Note**
For your first asset there's no need to click +, since an empty asset shows by default. Just specify the mesh.
![[In the Vegetation Asset List component's properties, next to Embedded Assets, click the plus sign.]]

1. Under the blank asset, shown as **<asset name>**, click **Browse (…)** next to **Mesh Asset**.
![[Under the blank asset, next to Mesh Asset, click Browse (…).]]

1. In the search bar, type a term such as **flower** and choose a vegetation asset.
![[In the search bar, enter a search term, such as flower, and select a vegetation asset.]]

Run through this step with different assets until you've listed three or more.

Even with several assets specified, only the first one you added shows in the Viewport. The procedures that follow walk you through distributing the vegetation so they all appear.

1. Click **Add Component**, **Vegetation Asset Weight Selector**.

In the next step, [Creating a Gradient Entity](#create-gradient-entity), you wire this component to the gradient, which hands back values from 0.0 to 1.0 at any given spot. Assets then map according to those values together with each asset's weight and order.

### Creating a Gradient Entity

The gradient entity is what feeds the noise signal that the vegetation entity references.

**To create a gradient entity**

1. [Create a child entity](creating-entity.md) beneath your vegetation area entity and select it.

1. Give your new entity a descriptive name like **Gradient**.
![[Rename your new entity to a descriptive name, such as Gradient.]]

1. [Add](component-working-adding.md) the component **Perlin Noise Gradient**.

This component produces Perlin noise, a kind of noise that echoes the randomness you see in nature.
**Note**
If the **Gradient** category is missing from your component list, you'll need to enable the **Gradient** gem.

1. Add the required **Gradient Transform Modifier** component.

This component governs how the procedural noise gets generated within world space.

1. Click **Add Required Component** and choose **Vegetation Reference Shape**.

1. Within the **Vegetation Reference Shape** component's properties, click the target button next to **Shape Entity Id**.
![[In the Vegetation Reference Shape component's properties, next to Shape Entity Id, click the target button.]]

1. From the **Entity Outliner**, choose the **TestBox** entity (or whichever entity carries your shape if you named it differently).

The **Shape Entity Id** field fills in with the name of the entity you picked and uses that entity's shape as its reference shape.
![[In the Entity Outliner, select the TestBox entity.]]

### Linking the Gradient to the Vegetation Area

The gradient you built can't influence the vegetation until you reference it from inside the vegetation area. In other words, whichever component you reference the gradient from (here, the **Vegetation Asset Weight Selector**) draws on the gradient's data when it selects its values.

You're free to reference the gradient you created from any number of components. In the procedure [Adding Scale, Rotation, and Position Modifiers](dynamic-vegetation-procedures-adding-modifiers.md), this same gradient feeds the vegetation modifiers.

**To link the gradient entity to the vegetation entity**

1. Pick the entity **BasicCoverage**.

1. On the **Vegetation Asset Weight Selector** component's properties, click the target next to **Gradient Entity Id**.
![[In the Vegetation Asset Weight Selector component's properties, next to Gradient Entity Id, click the target.]]

1. From the **Entity Outliner**, choose the **Gradient** entity.

The **Gradient Entity Id** field fills in with the entity name.

Your vegetation area should now show variation across its vegetation selection.
![[Vegetation area with random selection of listed assets.]]

## Adding Trees and Bushes

### Adding Trees and Bushes

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

You can drop realistic trees and bushes into the terrain of your environment level, and they have to be placed by hand.

**To add trees or bushes**

1. On the **Objects** tab of the **Rollup Bar**, click **Geom Entity**.

1. Beneath **Browser**, choose the vegetation you want.

1. Drag to drop the tree or bush into your level.

## Reference Space Model

### Reference Space Model

With the Viewport Interaction Model you can set up reference spaces for the entities you've selected, which lets you customize those entities relative to a reference space.

As you work with reference spaces, keep these rules in mind:
+ A fresh selection always falls back to its parent space, which is the world coordinate space whenever the entity has no parent.
+ Holding **Shift** snaps the manipulator to the world coordinate space.
+ Holding **Alt** snaps the manipulator to an entity's local coordinate space.
+ Custom spaces are easy to reach: either shift the manipulator (hold **Ctrl**, then click and drag) or designate some target entity as the reference space (hold **Ctrl** plus **Alt** and click that entity).

By handling this for you, the Viewport Interaction Model trims down the mental model and spares you from manually tracking which space (local or world) you last used. You can name a target and treat that target as a custom reference space, and this new model accommodates any arbitrary transformation.

### Switching Between Local and World Space

Using the manipulator, you can flip between local and world space while your entity stays selected in the viewport.

**To switch between local and world space**

1. In the viewport, pick a child entity that has a parent. Your selection always falls back to parent space.

1. Adjust the entity with the manipulator.

1. Press and hold **Shift** to switch to world space, or press and hold **Alt** to switch to local space. Then adjust the entity with the manipulator.
**Note**
When the entity you picked has no parent, your selection falls back to world space instead.
Parent space is whatever transform the parent entity holds in the hierarchy. An entity with no parent uses world space in its place.
**Example**

In the example below, the entity moves in world space because the car has no parent. Selecting the child entity (the tire) flips the manipulator to that entity's parent space (the car).
![[Switch between local and parent space in the viewport in Lumberyard.]]

Below are the shortcuts for working with the reference space mode.
****
[[See the AWS documentation website for more details]]

### Using Custom Reference Spaces

To build a custom reference space, move the manipulator independently of the entity. You can also grab another target entity to serve as a reference space. Once a reference space is set, the entities you select move relative to it.

**To create a custom reference space**

1. In the viewport, pick an entity.

1. Choose a manipulator mode, translation for example.

1. With **Ctrl** and **Alt** held down, click a target entity out in the viewport; this snaps the manipulator onto that target entity's translation or orientation.
**Example**

In the example below, the excavator entity becomes the car's reference space. When the manipulator moves the car, the car moves relative to that reference space.
![[Create a custom reference using another entity as a target in Lumberyard.]]

1. Adjust the entity with the manipulator.

Below are the shortcuts for working with custom reference spaces.
****
[[See the AWS documentation website for more details]]

**Note**
Both the manipulator and the custom reference space are context-driven and come into play only while an entity is selected. With no entity selected, there's no manipulator and no way to create a reference space. The reference space doesn't carry over between selections, though if you move it, that move can be undone.

## Modifying the Transform

### Modifying the Transform

Relocating the manipulator elsewhere in the viewport lets you change the scale, rotation, or translation of the entity, which makes managing your entities easier.

**To modify the transform**

1. In the viewport, pick an entity. The manipulator shows up.

1. Drag the manipulator to transform the entity you selected.

1. Press and hold **Ctrl**, then click and drag the manipulator to a different spot.

1. Use the manipulator once more to adjust the entity's scale, rotation, or translation.
**Example**

In the example below, the manipulator is shifted away from the car, switched to rotate mode, and then used to rotate the car.
![[Move and rotate an entity using a manipulator in Lumberyard.]]

Below are the shortcuts for switching among the different manipulator modes.
****
[[See the AWS documentation website for more details]]

## Using the InstantVR Slice

### Using the InstantVR Slice

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

The **instantVR** slice bundles entities, scripts, and assets that hand you the basic building blocks of VR functionality, giving you a launch point for building your own VR application.

The VR functionality this slice supplies covers:
+ An implementation of models-tracked controllers
+ Teleportation that uses a navigation mesh to mark out a valid area
+ Generation of an initial navigation area

The **instantVR** slice ships as part of the Virtual Reality Project sample level. Before running the procedure below, follow [VirtualRealityProject](sample-project-virtual-reality.md) to download, install, and select the Virtual Reality Project.

**To use the **instantVR** slice**

1. In the [**Asset Browser**](asset-browser-intro.md), browse to `dev\VirtualRealityProject\slices\`.
![[Image NOT FOUND]]

1. Drag `instantvr.slice` into the viewport.

The Lumberyard beaver marks the starting location in this slice, and two controllers plus a navigation area also turn up.

1. Click the **VR Preview** button to switch on VR preview, then press **Ctrl+G** to run your level.

The trigger buttons on your controllers let you teleport around the space.

![[Image NOT FOUND]]

![[Image NOT FOUND]]

## InstantVR Lua Script Properties

### InstantVR Lua Script Properties

The **instantVR**'s assets are viewable in the **Entity Outliner**. Inside the **instantVR** slice sits a Lua script named `instantVR`, which holds many of the child entities responsible for controller tracking and teleport support.

![[Image NOT FOUND]]

These are the properties the `instantVR` Lua script exposes:

**TeleportInputEventNameRight**
The name of the input event that fires the right controller's teleport.

**ControllerEntityRight**
The name of the right controller entity.

**TeleportUseNavMesh**
When selected, the teleport function validates against the navigation area.
Selecting **TeleportUseNavMesh** but not **TeleportUseTerrain** makes the teleport ray cast lean only on the nav mesh to find the valid area; with no nav mesh found, it paints an 'invalid' indicator onto terrain.
With both selected, teleport validation casts a ray at both the terrain and the navigation mesh. The teleport spot counts as valid only when both beams strike terrain and nav mesh; otherwise it's invalid.

**TeleportEntityInvalid**
The name of the entity that spawns the invalid teleport location entity.

**TeleportEntityValid**
The name of the entity that spawns the valid teleport location entity.

**TeleportInputEventNameLeft**
The name of the input event that fires the left controller's teleport.

**TeleportMaxDistance**
The farthest distance you can teleport.

**CameraEntity**
The name of the camera entity, which sets the transform for the HMD and controllers.

**TeleportUseTerrain**
When selected, the teleport function validates against the terrain.
Selecting **TeleportUseTerrain** but not **TeleportUseNavMesh** makes the teleport ray cast validate against terrain alone, so the teleport stays valid as long as it touches terrain.
With both selected, teleport validation casts a ray at both the terrain and the navigation mesh. The teleport spot counts as valid only when both beams strike terrain and nav mesh; otherwise it's invalid.

**TeleportBeamSpawner**
The name of the teleport beam arc entity that entities spawn along, although it doesn't trace the ray cast line precisely.

To tailor the `instantVR` Lua script, give these tweaks a try:
+ Swap the controllers for a different model by changing the **Static asset** on the **Static Mesh** component.
+ Bump **TeleportMaxDistance** up to a large value.
+ Clear **TeleportUseNavMesh** and scale the walls.
+ Open the **InvalidLocationSpawner** and **ValidLocationSpawner** dynamic slices and swap out the entities they spawn.

### InstantVR Known Issue

Changing the size and position of the navigation area in Lumberyard Editor means you have to rebuild it by hand, clicking **Game**, **AI**, **Generate Triangulation**. The navigation area also rebuilds itself automatically whenever you restart Lumberyard Editor or reload the level.

## Adding Clouds

### Adding Clouds

In your level you can build lifelike clouds that drift, cast shadows, and let objects pass through them.

To put clouds in your level, attach an entity's **[Sky Cloud](component-sky-cloud.md)** component. Through the **Sky Cloud** component you define a cloud's shape and volume, how quickly it drifts, the size of its loop box, and more.

The sections below address additional cloud effects: shading of clouds, shadows from clouds, and 2D distance clouds.

**Topics**
+ [Placing Distance Clouds](weather-clouds-2d-distance-mesh.md)
+ [Adding 3D Cloud Shadows](weather-clouds-3d-shadows.md)
+ [Setting Cloud Shading Parameters](weather-clouds-shading.md)

## Creating Wind Areas

### Creating Wind Areas

****

| --- |
| This topic references tools and features that are legacy. If you want legacy tools available in Lumberyard Editor, switch off the CryEntity Removal gem through the Project Configurator or the command line. To read more about legacy features, consult the Lumberyard Legacy Reference. |

A wind area marks out a region in which objects feel wind. With no direction assigned, wind spreads in every direction outward from the area's center.

**To create a wind area**

1. In the **Rollup Bar**, under **Objects**, click **Entity**.

1. Under **Browser**, expand **Physics** and double-click **WindArea**.

1. Drag the entity into your level to drop it. A bounding box with direction areas appears.

1. Under **Entity Properties**, set values for these parameters:
   + **Active** – Switches wind inside the area on or off.
   + **AirDensity** – When above 0, slows down objects traveling through the air.
   + **AirResistance** – When above 0, gives lightweight objects buoyancy.
   + **Ellipsoidal** – Applies an ellipsoidal falloff to air speed.
   + **FalloffInner** – Marks the distance at which distance-based air speed starts dropping off.
   + **Speed** – Sets the wind speed.
   + **Dir** – Sets the wind direction.
   + **Size** – Sets the size of the wind area.

## Adding Localized Wind

### Adding Localized Wind

****

| --- |
| This topic references tools and features that are legacy. Should you want legacy tools in Lumberyard Editor, deactivate the CryEntity Removal gem using the Project Configurator or the command line. For further detail on legacy features, refer to the Lumberyard Legacy Reference. |

Localized wind models wind coming from one particular object, like a fan or a jet exhaust. You configure it through the wind entity.

**To set localized wind parameters**

1. In the **Rollup Bar**, under **Objects**, click **Entity**.

1. Under **Browser**, expand **Physics** and double-click **Wind**.

1. Drag the entity into your level and drop it where you want it.

1. Under **Entity Properties**, set these parameters:
   + **FadeTime** – Switches fade time on or off.
   + **vVelocity** – Sets both the strength and the direction of the wind.

## Programmer's Guide to Component Mode

### Programmer's Guide to Component Mode

****

| --- |
| This feature is in preview release and is subject to change.  |

As a programmer, you can extend your components with Component Mode support. Doing so makes it easier for the designers on your team to work with components. With this feature you're able to:
+ Edit a component straight in the viewport by way of manipulators
+ Build editing modes and tools without having to author custom standalone editors
+ Set up shortcuts of your own

For more information, see [Editing Components in the Viewport](edit-mode-for-components.md).

**Topics**
+ [Step 1: Choose a Component](adding-component-mode.md)
+ [Step 2: Add a ComponentModeDelegate](delegate-component-mode.md)
+ [Step 3: Write a New Component Mode](write-component-mode.md)
+ [Step 4: Add Shortcuts for Component Mode](adding-shortcuts-for-component-mode.md)
+ [Step 5: Handle Selection in the Viewport](handling-selection-viewport.md)
+ [Step 6: Building Component Mode](building-component-mode.md)
+ [Tips for Working with Component Mode](additional-tips-for-component-mode.md)

**Note**
Before diving in, make sure you know the component entity framework and have authored a component already. For more information, see the [Programmer's Guide to Entities and Components](component-entity-system-pg-intro.md).

## Working with the Input Component

### Working with the Input Component

For an **Input** component, you can author an `.inputbindings` file and define the input values and events within it.

**Topics**
+ [Creating an Input to Event Binding Asset](#component-input-event-binding-asset)
+ [Creating Input Event Groups](#input-event-groups)
+ [Creating Event Generators](#event-generators)
+ [Mapping Input Events to Gameplay Actions](#mapping-the-input-events-to-gameplay-actions)
+ [Testing Your Input Events](#testing-your-input-events-in-gamemode)

### Creating an Input to Event Binding Asset

Use these steps to author an `.inputbindings` file.

**To create an input to event binding asset**

1. [Create](creating-entity.md) an entity.

1. In the **Perspective** viewport, select the entity.

1. In the **Entity Inspector**, click **Add Component**, and add the **Input** component.

1. In the [**Entity Inspector**](component-entity-inspector.md), under **Input**, click the Input Bindings Editor icon to open the **Asset Editor**.

1. In the **Asset Editor**, choose **File**, **New**, **Input Bindings**.

1. Type a name for the `.inputbindings` file and click **Save**.

### Creating Input Event Groups

Once your `.inputbindings` file exists, you can add input event groups for the various actions.

**To add an input event group**

1. In the **Asset Editor**, for your `.inputbindings` file, click the **+** icon.

1. For **Event Name**, type a name for your event, such as *Action*.

### Creating Event Generators

With your input event group created, you can now attach event generators to it. An event generator is a handler that raises the named event. A pressed key, a held mouse button, or a sequence of game controller actions, for instance, produces the named event.

**To add an event generator to your input event group**

1. In the **Asset Editor**, for your input event group, next to **Event Generators**, click the **+** icon.

1. In the **Class to create** window, select **Input**, and click **OK**.

1. Make your changes to the event generator. Every event generator carries a set of properties you can tailor.
**Event Generator Properties**
(see the AWS documentation for the full property list)
**Example**

The `.inputbindings` file below sets a keyboard as the device type and the spacebar as the input name.

1. Save your `.inputbindings` file.

1. In the **Entity Inspector**, in the **Input** component, for **Input to event binding**, click the browse (**…**) icon and select your `.inputbindings` file.

### Mapping Input Events to Gameplay Actions

Once you've authored an `.inputbindings` file and defined your input events, a Script Canvas graph or a Lua script can tie those input events to gameplay actions. Build your graph visually with the **Script Canvas** editor, or write your own scripts in the Lua Editor (Lua IDE).

### Using a Script Canvas Graph for Input

A Script Canvas graph can be built to map onto your input events. For more information, see [Creating Gameplay with Script Canvas](script-canvas-intro.md).

**To use a Script Canvas graph for input**

1. In the **Perspective** viewport, select the entity.

1. In the **Entity Inspector**, click **Add Component** and add the **[Script Canvas](component-script-canvas.md)** component.

1. In the **Script Canvas** component, for **Script Canvas Asset**, specify a Script Canvas graph like the following.
**Example Script Canvas Graph**

In the graph below, the **Input Handler** node ties the **Event Name** `Action` to the `.inputbindings` file.

### Using a Lua Script for Input

A Lua script can likewise be written to map onto your input events. For more about Lua, see [Writing Lua Scripts](lua-scripting-intro.md).

**To add a Lua script for input**

1. In the **Perspective** viewport, select the entity.

1. In the **Entity Inspector**, click **Add Component**, and add the **[Lua Script](component-lua-script.md)** component.

1. In the **Lua Script** component, specify a Lua script file like the following.
**Example Lua Script**

The Lua script below ties the **Event Name** `Action` to the `.inputbindings` file.

```
   local tutorial_input =
   {
   	Properties =
   	{
   	},
   }
   function tutorial_input:OnActivate()
   	self.Inputs = {}

self.Inputs.OnPressed = function(_, value)
   		TransformBus.Event.SetLocalScaleZ(self.entityId, 2.0)
   	end

self.Inputs.OnHeld = function (_, value)
   		TransformBus.Event.RotateAroundLocalZ(self.entityId, 0.01)
   	end

self.Inputs.OnReleased = function (_, value)
   		TransformBus.Event.SetLocalScaleZ(self.entityId, 1.0)
   	end

self.InputNotificationBus = InputEventNotificationBus.Connect(
   		self.Inputs, InputEventNotificationId("Action")
   	)

end

function
   tutorial_input:OnDeactivate()
   	self.InputNotificationBus:Disconnect()
   end

return tutorial_input
   ```

### Testing Your Input Events

With the Script Canvas graph or Lua script in place, you can test your input events.

**To test your input events**

1. In the **Perspective** viewport, select your entity.

1. In the **Entity Inspector**, click **Add Component**, and add the **[Mesh](component-static-mesh.md)** component.

1. For **Mesh asset**, specify a mesh asset file. This gives your entity a shape. For example, you can specify the `lumberyard_version\dev\SamplesProject\Objects\Primitives\cube_001.cgf` file.

1. Press **Ctrl+G** to enter game mode.

1. Press the keyboard spacebar so that your entity rotates on the local z-axis.
**Example**

1. To exit gameplay mode, press **Esc**
