# VR Box Garden Level: VR Box Garden Level, VR Device Tracking and Controller Gameplay, VR Playspace, Procedurally-Spawned Stacking Boxes

<a id="source-vr-box-garden-level"></a> <a id="source-vr-box-garden-level-1"></a> <a id="source-vr-device-tracking-and-controller-gameplay"></a> <a id="source-vr-playspace"></a> <a id="source-procedurally-spawned-stacking-boxes"></a>

What the VR Box Garden level teaches is how Lumberyard's component entity system lets you stand up a VR playspace, wire basic VR gameplay, and track controllers. Both Script Canvas and Lua handle the VR device tracking, the input events, and the gameplay events that follow.

To learn how to install the project that ships the VR Box Garden level, refer to [Virtual Reality Samples Project](../virtual-reality-samples-project.md).

### VR Device Tracking and Controller Gameplay

These are the pieces the VR Box Garden level relies on:
+ `Input Configurator` entity – Manages VR device tracking together with input events.
+ **[Input](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-input.md)** component – Declares the input events that fire when the trigger button on an Oculus or Vive motion controller is used.
+ **[Lua Script](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lua-script.md)** component – Runs the `vrdevice_tracking.lua` script to follow how the VR controllers move and rotate, then hands those transforms off to the matching controller entities.

For the controllers, the level relies on a `controller_right.slice` on the right and a `controller_left.slice` on the left. Each controller watches for input events and, on detecting one, spawns a projectile. Those projectile entities rely on the **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component to travel forward.

Every slice belonging to the VR Box Garden level sits in the `lumberyard_version\dev\VirtualRealityProject\slices` directory.

The scripts the VR Box Garden level draws on are these:
+ `vrdevice_tracking` Lua script – Keeps the controller entities' in-game position and rotation aligned with the physical controllers.
+ `input_play_sound` Lua script – Fires off a spawning sound whenever an input event occurs. Which sound plays is set on the **Lua Script** component.
**Note**
Sound only works correctly if the entity carries both the **[Audio Proxy](../../audio/audio-proxy.md)** component and the **[Audio Trigger](../../audio/audio-trigger/properties.md)** component.
+ Script Canvas graph – Produces a projectile. The dynamic slice that gets spawned is named on the **[Spawner](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spawner.md)** component. This graph lives on the controller entity. Within the **Input Handler** node, the **Event Name** matches the event declared in the **Input Configurator**.

### VR Playspace

What the level's playspace contains is the following:
+ Base – Built from the `Playspace_Base` entity, which carries a `vrplayspace_base.lua` script. That Lua script resizes the static mesh so it fits the VR playspace's dimensions, which come from where the VR device reports the playspace's four corners.
+ Posts – Spawned during runtime out of the `Playspace_Posts` entity. A Lua script on this entity works out how many posts are needed and where, then places them along the playspace edges at a steady spacing.
+ Corners – Relies on a Lua script to find each corner's spot and shift to the right position. Four entities exist, one per corner, and the Lua script lets you tag each corner with a number.

Illustration: Example of the playspace area in the VR Box Garden level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-box-garden.md)).

### Procedurally-Spawned Stacking Boxes

To show how a chosen quantity of boxes can be generated procedurally at runtime, the level puts six `Box Spawner` entities to work with the `random_spawner.lua` script. In play, these boxes serve as shooting targets.

The following parameters on the **Spawner** component are the ones you can tweak to shape the random generation.

Illustration: Spawner component parameters in the VR Box Garden level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-box-garden.md)).

For more information, see [Spawner Component Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spawner.md#component-spawner-properties).

If you want spawn events to be triggerable, attach a **Lua Script** component to whichever entity already holds the **Spawner** component. A dynamic slice called `greybox.slice` is what each spawned box uses.

Illustration: Lua Script component parameters to trigger spawn events. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-box-garden.md)).
