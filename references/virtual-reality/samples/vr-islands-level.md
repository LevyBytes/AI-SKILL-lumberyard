# VR Islands Level: VR Islands Level, Using the InstantVR Entity, Using the HideOcean Entity

<a id="source-vr-islands-level"></a> <a id="source-vr-islands-level-1"></a> <a id="source-using-the-instantvr-entity"></a> <a id="source-using-the-hideocean-entity"></a>

What the VR Islands level (`VR_Islands_Sample`) demonstrates is building a straightforward VR level around the `instantvr` entity together with physics collision on the controllers. Its setting is a cluster of floating islands, and a player jumps between them by pulling the trigger button on an Oculus or Vive motion controller — hold the trigger to aim at a destination, then let go to make the teleport happen.

**Note**
Game logic in this level runs on Script Canvas and Lua. [Legacy systems] have all been swapped out or stripped away, save for the navigation mesh. That mesh, which teleporting in gameplay depends on, is produced by the **[VR Preview](../vr-preview.md)** component.

An `instantvr` slice drives this level, and it holds these child entities:
+ `Controller_One` – Stands in for the player's right hand.
+ `Controller_Zero` – Stands in for the player's left hand.
+ `Camera` – Stands in for the player's head.
+ `InvalidLocationSpawner` – Drops an invalid-location marker when a teleport lands within the terrain or the navigation mesh.
+ `ValidLocationSpawner` – Drops a valid-location marker when a teleport lands within the terrain or the navigation mesh.
+ `InputConfiguration` – Holds the input bindings that drive teleportation events.

To learn how to install the project that ships the VR Islands level, refer to [Virtual Reality Samples Project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-virtual-reality.md).

### Using the InstantVR Entity

Construction of the VR Islands level centers on the `instantvr` entity, which carries the components below:
+ **[Lua Script](../../scripting/lua/lua-script.md)** – For VR device tracking and teleportation, this component runs the `instantvr.lua` script, which you'll find in the `lumberyard_version\dev\VirtualRealityProject\Scripts\vr` directory.
Illustration: Lua Script component that shows the properties for the instantvr entity. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-islands.md)).
+ **[VR Preview](../vr-preview.md)** – On its own, this component lays out a 50x50 meter navigation area along with a navigation mesh inside it. That navigation mesh is what the `instantvr.lua` script needs in order to spot valid teleportation destinations.
**Note**
Every entity inside the navigation area must have the **Static** check box selected on its **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component, which is what lets the navigation mesh build correctly. By default the **Static** check box stays cleared.
Illustration: Example of the navigation mesh and the navigation area for the instantvr entity. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-islands.md)).

### Using the HideOcean Entity

Among the VR Islands level's contents is a `HideOcean` entity, which lets you conceal the ocean while the level is running in VR mode.

**To hide the ocean**

1. Bring up the **Console Variables** window; for how, see [Viewing the Console Window](../../editor/using-the-console-window.md).

1. In the **Console Variables** window, look up the `e_WaterOcean` console variable.

1. Give the `e_WaterOcean` console variable a value of **0**.
