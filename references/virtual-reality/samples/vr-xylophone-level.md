# VR Xylophone Level: VR Xylophone Level, VR Device Tracking, VR Controllers and Projectiles, Domino Tiles

<a id="source-vr-xylophone-level"></a> <a id="source-vr-xylophone-level-1"></a> <a id="source-vr-device-tracking"></a> <a id="source-vr-controllers-and-projectiles"></a> <a id="source-domino-tiles"></a>

What the VR Xylophone level walks you through is putting together basic VR gameplay on Lumberyard's component entity system. Both Script Canvas and Lua handle the VR device tracking, input events, and the gameplay events tied to them.

To learn how to install the project that ships the VR Xylophone level, refer to [Virtual Reality Samples Project](../virtual-reality-samples-project.md).

### VR Device Tracking

The pieces the VR Xylophone level relies on are these:
+ `Input Configurator` entity – Manages VR device tracking together with input events.
+ **[Input](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-input.md)** component – Declares a pair of input events (**FireLargeBox** and **FireSmallBox**) that fire when the trigger button on an Oculus or Vive motion controller is used.
Illustration: Input component in the VR Xylophone level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-xylophone.md)).
Illustration: Input bindings file with input event groups in the VR Xylophone level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-xylophone.md)).
+ **[Lua Script](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lua-script.md)** component – Runs the `vrdevice_tracking.lua` script to follow how the VR controllers move and rotate, then passes those transforms to the matching controller entities.
Illustration: Input and Lua Script components in the VR Xylophone level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-xylophone.md)).

### VR Controllers and Projectiles

For its controllers, the VR Xylophone level uses a `controller_right.slice` on the right and a `controller_left.slice` on the left. Both slices live in the `lumberyard_version\dev\VirtualRealityProject\slices` directory.

The right and left controllers are configured much the same way, the difference being that they spawn separate projectiles and apply separate materials. In the image below you can see the entities for the left controller (green) and the right controller (red), along with their respective projectile entities.

Illustration: Entities for left and right controllers and projectile entities in the VR Xylophone level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-xylophone.md)).

The projectile entities, too, are nearly identical apart from size and color. So that they bump into and react against the domino entities in a physically plausible fashion, they carry the **[Rigid Body]** component plus the **[Primitive Collder]** and **[Box Shape](../../components/shapes-and-splines/shapes-cylinder-capsule-disk-box-sphere-compound/scaling-shapes.md)** components. Once spawned, the projectile entities lean on the **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component to travel forward.

The `projectile_largebox.slice` and `projectile_smallBox.slice` files are in the `lumberyard_version\dev\VirtualRealityProject\slices` directory.

The scripts the VR Xylophone level draws on are these:
+ `vrdevice_tracking` Lua script – Keeps the controller entities' in-game position and rotation matched to the physical controllers.
+ Script Canvas graph – Spawns a projectile and plays a spawning sound the moment an input event fires. This graph sits on the controller entity.
  + Within the **Input Handler** node, the **Event Name** is the event declared in the **Input Configurator**.
  + Which sound to play is named on the **Audio Trigger** component.
  + Which dynamic slice to spawn is named on the **Spawner** component.
Illustration: Script Canvas graph in the VR Xylophone level to spawn a projectile and play a spawning sound. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-xylophone.md)).

### Domino Tiles

The domino tiles are what the projectile entities interact with. Each tile is an instance drawn from eight slices that vary by color, letter, and sound pitch, and the pitch sounds when a tile's trigger touches another collider.

Every domino tile slice carries a child entity holding the **Trigger Area** and **Lua Script** components. The **Trigger Area** component fires an event that plays the sound named in the `triggerarea_play_sound.lua` script.

Illustration: Domino tile slices in the VR Xylophone level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-xylophone.md)).
