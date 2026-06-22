# Using The Bottom Toolbar, Selecting Material Surface Type, Particles Attributes Reference, Audio Attribute ...

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using the Bottom Toolbar; Selecting Material Surface Type; Particles Attributes Reference; Audio Attribute; VR Box Garden Level; VR Xylophone Level; Legacy Sample Project \(GameSDK\); Multiplayer Sample Network Features; Virtual Reality Samples Project.

## Using the Bottom Toolbar

### Using the Bottom Toolbar

Lumberyard Editor carries a bottom toolbar that reports status and offers the features listed below.

![[Image NOT FOUND]]

### Status

The **status** bar (A) tells you how many entities are selected and surfaces usage hints for Lumberyard Editor's buttons and menu items.

### Coordinates/Transforms

The **coordinates/transform** area (B) reports the cursor's position or a transform's status, and lets you type in new transform values. What these fields hold shifts with your task:
+ As you create an entity or glide the mouse across the viewport, these fields report the cursor's spot in absolute world coordinates.
+ As you translate an entity by dragging it through the viewport, these fields report the entity's spot in absolute world coordinates.
+ Mid-transform on an entity, these fields turn into spinners you can type values into directly or change with the mouse wheel.
+ With a transform button active and several entities selected, these fields report the first selection's transform values.

### Set Vector

The **Set Vector** button (C) lets you set position, rotation, or scale on the selected entities.

### Goto Position

The **Goto Position** button (D) brings up the **Go to position** dialog box for setting a world position and rotation for the perspective view. Type in floating-point coordinates and rotation, or dial the values with the spinners. Click the **Go To** button and the viewport jumps to those coordinates and rotates the view at once.

![[Image NOT FOUND]]

### Lock Selection

The **Lock Selection** button (E) switches selection locking on, keeping you from accidentally picking something else in a level.

With your selection locked, you can click or drag the mouse anywhere across the viewport and keep your selection intact. To clear or change your selection, click **Lock Selection** once more to unlock it.

### Lock Axis Vectors

The **Lock Axis Vectors** button (F) keeps scale operations uniform.

### Speed Control

The **Speed** button (G) lets you adjust how fast the viewport moves. Pick a preset speed from the list, type a value into the field, or nudge the speed up or down with the spinners.

### Terrain Collision

The **Enable Terrain Camera Collision** button (H) switches terrain collision on to stop the camera from dropping below the terrain surface.

### Move Player and Camera Separately

The **Move Player and Camera Separately** button (I) lets the viewport camera move independently of the player entity.

### Simulate

The **Simulate** button (J) switches physics simulation and AI on, letting you try out physics and AI behavior right in the editor without entering game mode.

### Mute Audio

The **Mute Audio** button (K) mutes audio across both editor and play mode.

### VR Preview

The **VR Preview** button (L) shows your project in [virtual reality mode](virtual-reality-preview.md) once a [virtual reality](virtual-reality.md) gem is enabled.

## Selecting Material Surface Type

### Selecting Material Surface Type

A material's surface governs its physical effects and how it responds to other materials and its surroundings. A metal surface, for example, is hard, doesn't shatter, throws off spark particles when hit by bullets, and rings with a distinctive sound when struck. A grass surface is the opposite: soft, swayed by wind, kicking up grass strands and dirt particles on impact, and sounding nothing like metal.

**To select a material surface type**

1. From Lumberyard Editor, click **Tools**, **Material Editor**.

1. Over in the left pane, click the asset you're after to select it.

1. Under **Material Settings**, make a choice for **Surface Type**.

## Particles Attributes Reference

### Particles Attributes Reference

| --- |
| This topic covers tools and features that are legacy. To use legacy tools in Lumberyard Editor, turn off the CryEntity Removal gem with either the Project Configurator or the command line. For more on legacy features, consult the Lumberyard Legacy Reference. |

Inside the **Particle Editor**, you can change how both emitters and particles look and act. Every available parameter lives in the **Attributes** pane. Aside from a parameter's base value, most numeric parameters can vary randomly across a particle or emitter lifetime.

A few parameters carry extra settings:
+ **Random** – Sets how far a particle's parameter value strays from the default of `0` (meaning no variation).
+ **Strength Over Emitter Life** – Drives the alpha strength across the particle's lifetime. It applies to finite particles only, and has no impact when set to continuous.
+ **Strength Over Particle Life** – Drives the alpha strength across the lifetime of one individual particle. You might use it, for instance, to make a smoke particle fade away once its lifetime ends. Where you bring the value down to zero decides whether the particle fades sooner or later.

**Topics**
+ Using the Curve Editor in the Particle Editor
+ Advanced Attribute
+ Audio Attribute
+ Collision Attribute
+ Comment Attribute
+ Configuration Attribute
+ Emitter Attribute
+ Lighting Attribute
+ Movement Attribute
+ Particles Attribute
+ Rotation Attribute
+ Size Attribute
+ Visibility Attribute

## Audio Attribute

### Audio Attribute

The **Audio** attribute is where you set which sounds the particle system plays and at what moments.

**Audio Attribute Parameters for CPU Emitters**

| Name | Description |
| --- | --- |
| Start Trigger | Picks the start trigger sound asset that plays with the emitter. |
| Stop Trigger | Picks the stop trigger sound asset that plays with the emitter. |
| Sound FXParam | Feeds the modulate value into the sound. What it does hinges on how you set up the particlefx parameter for that individual sound, so depending on the sound it might change volume, pitch, or other attributes. A Random value plus a Strength Over Emitter Lifetime curve are available. Valid values: `0+`Default value: `1` |
| Sound Control Time |  |

## VR Box Garden Level

### VR Box Garden Level

What the VR Box Garden level teaches is how Lumberyard's component entity system lets you stand up a VR playspace, wire basic VR gameplay, and track controllers. Both Script Canvas and Lua handle the VR device tracking, the input events, and the gameplay events that follow.

To learn how to install the project that ships the VR Box Garden level, refer to [Virtual Reality Samples Project](sample-project-virtual-reality.md).

### VR Device Tracking and Controller Gameplay

These are the pieces the VR Box Garden level relies on:
+ `Input Configurator` entity – Manages VR device tracking together with input events.
+ **[Input](component-input.md)** component – Declares the input events that fire when the trigger button on an Oculus or Vive motion controller is used.
+ **[Lua Script](component-lua-script.md)** component – Runs the `vrdevice_tracking.lua` script to follow how the VR controllers move and rotate, then hands those transforms off to the matching controller entities.

For the controllers, the level relies on a `controller_right.slice` on the right and a `controller_left.slice` on the left. Each controller watches for input events and, on detecting one, spawns a projectile. Those projectile entities rely on the **[Script Canvas](component-script-canvas.md)** component to travel forward.

Every slice belonging to the VR Box Garden level sits in the `lumberyard_version\dev\VirtualRealityProject\slices` directory.

The scripts the VR Box Garden level draws on are these:
+ `vrdevice_tracking` Lua script – Keeps the controller entities' in-game position and rotation aligned with the physical controllers.
+ `input_play_sound` Lua script – Fires off a spawning sound whenever an input event occurs. Which sound plays is set on the **Lua Script** component.
**Note**
Sound only works correctly if the entity carries both the **[Audio Proxy](component-audio-proxy.md)** component and the **[Audio Trigger](component-audio-trigger.md)** component.
+ Script Canvas graph – Produces a projectile. The dynamic slice that gets spawned is named on the **[Spawner](component-spawner.md)** component. This graph lives on the controller entity. Within the **Input Handler** node, the **Event Name** matches the event declared in the **Input Configurator**.

### VR Playspace

What the level's playspace contains is the following:
+ Base – Built from the `Playspace_Base` entity, which carries a `vrplayspace_base.lua` script. That Lua script resizes the static mesh so it fits the VR playspace's dimensions, which come from where the VR device reports the playspace's four corners.
+ Posts – Spawned during runtime out of the `Playspace_Posts` entity. A Lua script on this entity works out how many posts are needed and where, then places them along the playspace edges at a steady spacing.
+ Corners – Relies on a Lua script to find each corner's spot and shift to the right position. Four entities exist, one per corner, and the Lua script lets you tag each corner with a number.

![[Example of the playspace area in the VR Box Garden level.]]

### Procedurally-Spawned Stacking Boxes

To show how a chosen quantity of boxes can be generated procedurally at runtime, the level puts six `Box Spawner` entities to work with the `random_spawner.lua` script. In play, these boxes serve as shooting targets.

The following parameters on the **Spawner** component are the ones you can tweak to shape the random generation.

![[Spawner component parameters in the VR Box Garden level.]]

For more information, see [Spawner Component Properties](component-spawner.md#component-spawner-properties).

If you want spawn events to be triggerable, attach a **Lua Script** component to whichever entity already holds the **Spawner** component. A dynamic slice called `greybox.slice` is what each spawned box uses.

![[Lua Script component parameters to trigger spawn events.]]

## VR Xylophone Level

### VR Xylophone Level

What the VR Xylophone level walks you through is putting together basic VR gameplay on Lumberyard's component entity system. Both Script Canvas and Lua handle the VR device tracking, input events, and the gameplay events tied to them.

To learn how to install the project that ships the VR Xylophone level, refer to [Virtual Reality Samples Project](sample-project-virtual-reality.md).

### VR Device Tracking

The pieces the VR Xylophone level relies on are these:
+ `Input Configurator` entity – Manages VR device tracking together with input events.
+ **[Input](component-input.md)** component – Declares a pair of input events (**FireLargeBox** and **FireSmallBox**) that fire when the trigger button on an Oculus or Vive motion controller is used.
![[Input component in the VR Xylophone level.]]
![[Input bindings file with input event groups in the VR Xylophone level.]]
+ **[Lua Script](component-lua-script.md)** component – Runs the `vrdevice_tracking.lua` script to follow how the VR controllers move and rotate, then passes those transforms to the matching controller entities.
![[Input and Lua Script components in the VR Xylophone level.]]

### VR Controllers and Projectiles

For its controllers, the VR Xylophone level uses a `controller_right.slice` on the right and a `controller_left.slice` on the left. Both slices live in the `lumberyard_version\dev\VirtualRealityProject\slices` directory.

The right and left controllers are configured much the same way, the difference being that they spawn separate projectiles and apply separate materials. In the image below you can see the entities for the left controller (green) and the right controller (red), along with their respective projectile entities.

![[Entities for left and right controllers and projectile entities in the VR Xylophone level.]]

The projectile entities, too, are nearly identical apart from size and color. So that they bump into and react against the domino entities in a physically plausible fashion, they carry the **[Rigid Body]** component plus the **[Primitive Collder]** and **[Box Shape](component-shapes.md#box-shape-component-properties)** components. Once spawned, the projectile entities lean on the **[Script Canvas](component-script-canvas.md)** component to travel forward.

The `projectile_largebox.slice` and `projectile_smallBox.slice` files are in the `lumberyard_version\dev\VirtualRealityProject\slices` directory.

The scripts the VR Xylophone level draws on are these:
+ `vrdevice_tracking` Lua script – Keeps the controller entities' in-game position and rotation matched to the physical controllers.
+ Script Canvas graph – Spawns a projectile and plays a spawning sound the moment an input event fires. This graph sits on the controller entity.
  + Within the **Input Handler** node, the **Event Name** is the event declared in the **Input Configurator**.
  + Which sound to play is named on the **Audio Trigger** component.
  + Which dynamic slice to spawn is named on the **Spawner** component.
![[Script Canvas graph in the VR Xylophone level to spawn a projectile and play a spawning sound.]]

### Domino Tiles

The domino tiles are what the projectile entities interact with. Each tile is an instance drawn from eight slices that vary by color, letter, and sound pitch, and the pitch sounds when a tile's trigger touches another collider.

Every domino tile slice carries a child entity holding the **Trigger Area** and **Lua Script** components. The **Trigger Area** component fires an event that plays the sound named in the `triggerarea_play_sound.lua` script.

![[Domino tile slices in the VR Xylophone level.]]

## Legacy Sample Project \(GameSDK\)

### Legacy Sample Project (GameSDK)

Shipped with Lumberyard is a package called the Legacy Game Sample, which illustrates how to make use of Lumberyard features such as CryAction and CryAISystem. This fully working game puts in place the parts a game needs to talk to several of Lumberyard's low-level systems. For anyone who knows CryEngine, the legacy game sample amounts to a reworked take on the GameSDK project.

The legacy game sample is handy for gauging the impact of edits you make to the engine core and for confirming those edits don't trigger unintended side effects. Treat it as a reference for how to communicate with Lumberyard engine systems. We'd advise against building a brand-new game on top of it.

**Note**
Only Windows runs the legacy game sample; console and mobile devices aren't supported. The sample works with Lumberyard 1.9 and earlier.

**To download and access GameSDK**

1. Grab the `GameSDK.zip` package from [Lumberyard Previous Versions] and unpack it into your Lumberyard directory — for instance, `\lumberyard\1.x.0.0`.

1. Launch [Lumberyard Setup Assistant](lumberyard-launcher-using.md), and from the **Summary** page click **Project Configurator**.
**Note**
For the GameSDK project to start up properly, you have to open the Project Configurator by way of Lumberyard Setup Assistant. That path lets Lumberyard Setup Assistant move the SDKs it needs out of the `3rdParty` directory and into the `dev\GameSDK` directory.

1. In the Project Configurator, pick **GameSDK**.

1. Click **Set as default**, then close the Project Configurator.

1. [Rebuild](gems-system-gems.md) the GameSDK project.

1. Bring up Lumberyard Setup Assistant. From the **Summary** page, click **Launch editor**.

**Note**
Reaching the audio for this project calls for Audiokinetic Wave Works Interactive Sound Engine (Wwise) version 2014.1.14 or newer.

## Multiplayer Sample Network Features

### Multiplayer Sample Network Features

The Multiplayer sample brings the following features to the table.
+ **Dedicated Server Split (Partial)** – Since clients are able to host game sessions for LAN play too, a genuine split never happens even when a client carries no server code. That said, the code is partitioned so that the split could be done with little effort. One component puts a dedicated server split to use:
  + `GameManagerComponent` – Built to exist on the server alone. It leans on the `GameModeBus` to sync the display state (for instance, whether the game is set to start a round or whether the current round has wrapped up). For the details, look at the source files in the `\dev\Code\MultiplayerSample\Modules\MultiplayerSampleModule\Source\Components\GameLogic` directory.
+ **Client Authoritative Control** – Lets a client keep sole control over an object whose actions get processed on the server. A few components put client authoritative control to use:

+ `ShipComponent` – A client's ship-control commands set off a chain of RPCs that the `ShipComponent` exposes, which the server then processes. The commands are limited to whoever owns the object. For the details, look at the source files in the `\dev\Code\MultiplayerSample\Modules\MultiplayerSampleModule\Source\Components\Ship` directory.
  + `ManualPlayerControllerComponent` – Stands in for the human-driven player. For the details, look at the source files in the `\dev\Code\MultiplayerSample\Modules\MultiplayerSampleModule\Source\Components\ShipController` directory.
  + `BaseAutomatedPlayerControllerComponent` – Stands in for an AI-driven player, mapping computer-generated input onto the RPC calls. For the details, look at the source files in the `\dev\Code\MultiplayerSample\Modules\MultiplayerSampleModule\Source\Components\ShipController` directory.
+ **Encryption** – Encryption runs through `FileDataSource` with self-signed certificates and certificate pinning. What's expected is a set of X.509 PEM files, divided into a non-password-protected key (`multiplayersample.key.pem`) and a cert file (`multiplayer.cert.pem`), both kept in the `MultiplayerSample\certificates` directory. Should either file be absent, a set of certificates gets produced via RSA2048 using some default answers you can adjust in the `wscript` file. For more, see [How To Generate a Private Key and Public Certificate](network-encryption-enabling.md#network-encryption-enabling-generate-key-and-certificate). For important notes on self-signed certificates in the Multiplayer sample, see [About Self-Signed Certificates in the Multiplayer Sample](sample-project-multiplayer-enhanced.md#sample-project-multiplayer-enhanced-self-signed-certificates). In the Multiplayer sample, encryption shows up in these features:
  + `GameManager` – Exposes a `SetupEncryption` function that handles setting up certificates for the game. For the details, look at the source files in the `\dev\Code\MultiplayerSample\Game\Game` directory.
  + `MultiplayerUtils` (in Multiplayer Gem) – Holds utility functions that handle configuring the [carrier description](network-carrier.md#network-carrier-carrierdesc) for hosting and joining. The code demonstrates configuring the [SecureSocketDriver](network-encryption-enabling.md#network-encryption-enabling-securesocketdesc) and firing an EBus event to flag its use for the connection. For the details, look at the source files in the `\dev\Gems\Multiplayer\Code\Include\Multiplayer` directory.
+ **RPC Traits** – In Lumberyard, RPCs let games push events or requests to remote nodes via GridMate [replicas](network-replicas.md), which keep the session's state in sync. Within the Multiplayer sample, RPC traits drive the ships, govern the HUD state, and govern audio controllers. To see how they get attached to RPCs, look at the source files in the locations below.
****
[[See the AWS documentation website for more details]]
+ **Custom Component Net Binding** – For a Lumberyard component to share data across the network, it has to carry the [NetBindingComponent](network-replicas-binding.md). Several Multiplayer sample components illustrate custom component net binding.
  + `CoreGameHUDController` – A worked example carrying datasets, RPCs, RPC traits, and callbacks. For the details, look at the source files in the `\dev\Code\MultiplayerSample\Modules\MultiplayerSampleModule\Source\Components\GameLogic` directory.
+ **Custom Type Marshalling** – In GridMate, every bit of [data marshalling](network-marshalling.md) — whether for a dataset or an RPC — is written with a dedicated `Marshaler` type. When the type is something complex like a class or container, that marshaler marshals each field using nested marshalers, and you can write custom marshalers to handle custom types. One component puts custom type marshalling to use:
  + `ScoreAttackGameModeComponent` – Its `PlayerRoundInfo` struct shows the most straightforward way to define a custom marshaler for a custom type without having to override it explicitly in the dataset definition. For the details, look at the source files in the `\dev\Code\MultiplayerSample\Modules\MultiplayerSampleModule\Source\Components\GameLogic` directory.

## Virtual Reality Samples Project

### Virtual Reality Samples Project

A template for building virtual reality (VR) applications on any supported device — that's the Virtual Reality Samples Project. It comes set up with the baseline gems (HMD Framework, Oculus, and OpenVR) that VR requires, and it showcases the following core VR features:
+ Room-scale VR setup
+ Tracked controller input system
+ Spatialized audio playback
+ Stereo 360 video playback

![[Example image from the VR project sample level.]]

**To install the Virtual Reality Samples Project**

1. Grab the `vrproject.zip` package from [Lumberyard Downloads] and unpack it into your Lumberyard directory, such as `lumberyard_version\`

1. Launch [Lumberyard Setup Assistant](lumberyard-launcher-using.md), and on the **Summary** page click **Configure project**.
**Note**
For the VR project to start up properly, you have to open the Project Configurator by way of Lumberyard Setup Assistant. That route lets Lumberyard Setup Assistant move the SDKs it needs out of the `3rdParty` directory and into the `dev\VirtualRealityProject` directory.

1. In the Project Configurator, pick **VirtualRealityProject**, then click **Set as default**.

1. Close the Project Configurator.

1. Bring up Lumberyard Setup Assistant.

1. Download the SDKs needed to view video playback for the Virtual Reality Samples Project.
**Important**
Video playback on the TV in the `VR_TVR`oom_Sample** level has to be switched on before you can watch any video. For how to set up video playback, see [Setting Up Video Playback](component-videoplayback.md#component-videoplayback-setup).

1. Close Lumberyard Setup Assistant.

1. With video playback setup finished, you also have to [build](game-build-intro.md) the virtual reality project.

1. Start `Editor.exe` from one of these directories:
   + For Visual Studio 2017, use the `lumberyard_version\dev\Bin64vc141` directory.
   + For Visual Studio 2019, use the `lumberyard_version\dev\Bin64vc142` directory.

**Topics**
+ [VR Islands Level](sample-level-vr-islands.md)
+ [VR TV Room Level](sample-level-vr-tv-room.md)
+ [VR Xylophone Level](sample-level-vr-xylophone.md)
+ [VR Box Garden Level](sample-level-vr-box-garden.md)
