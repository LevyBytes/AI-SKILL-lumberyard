# Profiler Tutorial, Resetting The Transform, Vr Islands Level, Multiplayer Sample Gameplay Architecture ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Profiler Tutorial; Resetting the Transform; VR Islands Level; Multiplayer Sample Gameplay Architecture; Adding Scripts to Entities; Script Canvas Best Practices; Common Tasks.

## Profiler Tutorial

### Profiler Tutorial

****
Still in preview, Profiler is subject to revision.

You can register an application within GridHub and then use Profiler to capture, inspect, play back, and export whatever data you gather.

**Topics**
+ [Registering Your Application](#profiler-registering-application)
+ [Launching Profiler](#profiler-launching)
+ [Capturing Data](#profiler-capturing-data)
+ [Inspecting Data](#profiler-inspecting-data)
+ [Playing Back Data](#profiler-playing-back-data)
+ [Exporting Data](#profiler-exporting-data)

### Registering Your Application

For Profiler to pull information out of your application, the application has to be registered in GridHub first. Do that by adding `AzFramework::TargetManagementComponent` to the application's `SystemComponent`.

**Note**: This component already ships by default in Lumberyard's built-in applications.

### Launching Profiler

Profiler differs from many Lumberyard utilities in that it runs from its own executable.

**To launch profiler**
+ Run `Profiler.exe` out of the Lumberyard `dev\Bin64\` directory.
![[Profiler initial window]]

### Capturing Data

Profiler runs in two primary modes: *capture mode* and *inspection mode*.

Capture mode is used by following the steps below.

**To capture data**

1. Click **Target**.
![[Target button]]

Profiler lists the applications open to profiling:
![[Applications available for profiling]]

1. Pick a target application.

Once a target is chosen, the target selector reflects the connection's state to that target. On your next Profiler launch, it picks your target for you automatically whenever it's reachable.
![[Application selected for data capture]]

Horizontally, the window splits into channels that each have their own Profiler instances. A channel groups the Profiler instances tied to one specific system.

1. Each Profiler instance within a channel gets a distinct color, and a solid color means the instance is active:
![[Active profiler instances]]

Click the color beside a Profiler instance. Once it's no longer solid, the Profiler instance has gone inactive:
![[Inactive profiler instances]]

Clicking the color once more re-enables the display and reactivates the instance.

1. With a target chosen and your wanted Profiler instances selected, click **Capture**.
![[Capture button]]

As soon as the capture starts, data fills in across the channels.
![[Capture begin]]

1. End the data capture by clicking **Stop Capture**.
![[Stop Capture button]]

1. At the prompt, write the captured data to disk. Profiler stores it in a binary file with a `.drl` extension, reloads it from disk, and flips over to inspection mode.
**Note**
Skipping the save discards the data.

### Inspecting Data

Profiler lets you go through the data you've captured.

**To inspect captured data**

1. In Profiler, click **File**, **Open Data**, or press **Ctrl+O**:
![[Open Data]]

1. Browse to the `.drl` file holding your saved data and open it.

On its main screen, Profiler lays out the system-information channels at a glance. The file behind this example holds 1162 frames of data:
![[Profiler main screen]]

Use this main view to spot anomalies across channels or to survey particular areas of interest from a high level.

On opening the main window, the scroll box at the bottom sits to the right because playback halted at the end of the captured data.

Note the red vertical line over on the right.

1. Click within the window's channels area.
![[Click the window]]

The red vertical line jumps to your click point, and the frame indicator reports the line's new spot. This red line — the *scrubber* — can be dropped on whichever frame you'd like to study closely. For finer placement of the scrubber, type a number into the **Frame** indicator.
![[Frame indicator]]

The scrubber shifts to match.

1. To pull up detailed information on the frame the scrubber sits on, click the **Detailed Profiling Information** icon next to whichever profiler instance's data you want:
![[Detailed Profiling Information]]

A detail window opens with the Profiler instance's information.
![[Detail window]]

Because each profiler lays out its details differently, those detail windows can vary in appearance. For information on system-specific detail windows in Profiler, see [Using Profiler for Networking](network-profilers.md), [Using the Profiler for CPU Usage](profiler-cpu.md), and [Using Profiler for VRAM](profiler-vram.md).

1. Head back to capture mode from inspection mode by clicking the **LIVE** tab.
![[Click LIVE to return to capture mode]]

### Playing Back Data

A portion of your captured data can be marked off and played back.

You'll have noticed that the first time you moved the scrubber, a yellow vertical line showed up on the right at the data's end:

![[Yellow marker at the end]]

That yellow marker can be moved and sets the end of the playback range you want. It defaults to the data's end but the red scrubber may hide it.

1. Scroll the window fully left, to where the capture range begins.
![[Yellow marker at beginning]]

A yellow marker now appears at the data's start as well. These two yellow markers — which default to the beginning and end of the capture range — let you fence playback off to the stretch of data you're interested in. You'll put them to use shortly.

With a large number of frames (as here), the opening view won't display every frame by default.

1. View all frames together by clicking the **Frame Count Selector**, which sets how many frames are visible, and choosing **All frames**:
![[Choose all frames]]

The full span of captured data is now visible, with the yellow markers bracketing the start and end:
![[All frames]]

1. Drag both yellow markers onto the stretch of data you'd like to play back. Where the scrubber sits doesn't matter for now.
![[]]

1. Hit **Play** to begin playback:
![[Play recorded data]]

During playback the scrubber travels from the first yellow marker to the second, then loops back to the first.

A few things worth remembering:
   + Should playback run too quickly (60 is the default), use the **Playback Speed** option to set it anywhere from 1 through 60.
   + Clicking somewhere in the playback window mid-playback halts playback and drops the scrubber on your click point.
   + You can park the scrubber on a frame of interest and click a profiler instance's detail button to bring up that frame's detail window.
   + For added convenience and visibility, keep the profiler instance detail window open so its data updates as the scrubber loops between markers.
![[Detail window and main window open]]

1. Hit **Stop** to halt playback.

### Exporting Data

Certain Profiler instances offer an export option for writing data to a `.csv` file.

**To export data from a Profiler instance to a `.csv` file**

1. Click the **Save to CSV** icon on the Profiler instance whose data you want to keep:
![[Click Save to CSV]]
**Note**
The data export option isn't present on every profiler.

1. Pick the fields to export by clicking **Customize** in the export dialog box.
![[Customize export fields]]

## Resetting the Transform

### Resetting the Transform

Resetting an entity's transform sends that entity back to where it sat before.

**To reset the transform**
+ Within the viewport, pick an entity or group of entities and press **R**.

Bear in mind that what the reset does hinges on the active manipulator mode. In translation mode, for example, the reset clears the translation on the chosen entity or entities.

Holding the **Shift**, **Alt**, or **Ctrl** keys changes the reset into different sorts of resets. Every one of these reset operations is also available from the **Edit** menu. The table below describes each option.
****
[[See the AWS documentation website for more details]]
**Example**

In the example that follows, you can reset the transform while the entity transforms are still shifting and bring them back to their original transform.
![[Modify entities and reset their transform in Lumberyard.]]

## VR Islands Level

### VR Islands Level

What the VR Islands level (`VR_Islands_Sample`) demonstrates is building a straightforward VR level around the `instantvr` entity together with physics collision on the controllers. Its setting is a cluster of floating islands, and a player jumps between them by pulling the trigger button on an Oculus or Vive motion controller — hold the trigger to aim at a destination, then let go to make the teleport happen.

**Note**
Game logic in this level runs on Script Canvas and Lua. [Legacy systems] have all been swapped out or stripped away, save for the navigation mesh. That mesh, which teleporting in gameplay depends on, is produced by the **[VR Preview](component-vrpreview-component.md)** component.

An `instantvr` slice drives this level, and it holds these child entities:
+ `Controller_One` – Stands in for the player's right hand.
+ `Controller_Zero` – Stands in for the player's left hand.
+ `Camera` – Stands in for the player's head.
+ `InvalidLocationSpawner` – Drops an invalid-location marker when a teleport lands within the terrain or the navigation mesh.
+ `ValidLocationSpawner` – Drops a valid-location marker when a teleport lands within the terrain or the navigation mesh.
+ `InputConfiguration` – Holds the input bindings that drive teleportation events.

To learn how to install the project that ships the VR Islands level, refer to [Virtual Reality Samples Project](sample-project-virtual-reality.md).

### Using the InstantVR Entity

Construction of the VR Islands level centers on the `instantvr` entity, which carries the components below:
+ **[Lua Script](component-lua-script.md)** – For VR device tracking and teleportation, this component runs the `instantvr.lua` script, which you'll find in the `lumberyard_version\dev\VirtualRealityProject\Scripts\vr` directory.
![[Lua Script component that shows the properties for the instantvr entity.]]
+ **[VR Preview](component-vrpreview-component.md)** – On its own, this component lays out a 50x50 meter navigation area along with a navigation mesh inside it. That navigation mesh is what the `instantvr.lua` script needs in order to spot valid teleportation destinations.
**Note**
Every entity inside the navigation area must have the **Static** check box selected on its **[Transform](component-transform.md)** component, which is what lets the navigation mesh build correctly. By default the **Static** check box stays cleared.
![[Example of the navigation mesh and the navigation area for the instantvr entity.]]

### Using the HideOcean Entity

Among the VR Islands level's contents is a `HideOcean` entity, which lets you conceal the ocean while the level is running in VR mode.

**To hide the ocean**

1. Bring up the **Console Variables** window; for how, see [Viewing the Console Window](console-intro.md#viewing-the-console-window).

1. In the **Console Variables** window, look up the `e_WaterOcean` console variable.

1. Give the `e_WaterOcean` console variable a value of **0**.

## Multiplayer Sample Gameplay Architecture

### Multiplayer Sample Gameplay Architecture

Five core entities, plus the same number of supporting gameplay systems, make up the Multiplayer sample. What follows is a conceptual walkthrough of how the Multiplayer sample is put together.

### Principal Entities in the Multiplayer Sample

Ships, asteroids, gravity wells, bullets, and collectibles are the Multiplayer sample's principal entities, and several components are shared among them.

### Common Components

These components are held in common by the game's principal entities:
+ `SimpleSpacePhysicsComponent` – Lets objects travel through space and feel the pull of gravity.
+ `CollisionSystemComponent` – Lets objects interact with one another in the world.
+ `NetBindingComponent` – Switches on the net binding code of an entity's other components and tells the game the entity ought to be replicated over the network.

### Ships

A variety of ships in the Multiplayer sample illustrate how a selectable game state can sync from a client to a session at the moment a player first joins. Varied ship types also make for varied play experiences — some carry long-range weapons, while others are short-range or unarmed. The components tied to ships are these:
+ `ShipComponent` – Tells Lumberyard that an object is a ship. On the host it also receives whatever commands the player issues and converts them into the motion that drives the ship.
+ `ShipGunComponent` – Looks after firing bullets.
+ `ActiveModifiersComponent` – Oversees the modifiers acting on the ship.
+ `CollectibleInterpreterComponent` – Slots an interpretation layer in so that what a collectible actually grants as a modifier can vary, letting a collectible be implemented to suit the ship type. As an example, a gun-bearing ship that picks up a collectible receives a special laser, whereas a weaponless ship gets a non-weapons [buff].
+ `HealthComponent` – Tracks the ship's relative health for as long as it stays operational.

### Asteroids

Of every slice in the Multiplayer sample, asteroids are the most plentiful. They come in three sizes (small, medium, and large) and behave identically while intact. On destruction, though, they differ, spawning varying counts of asteroids and collectibles. Carpeting the playfield with them opens the door to optimization techniques that deliver a decent visual result without burning through bandwidth. The components tied to asteroids are these:
+ `AsteroidComponent` – Marks an object as an asteroid to the game engine.
+ `DeathActionComponent` – Lets actions fire when the object is destroyed. In the sample, the `DeathActionComponent` spawns extra asteroids and collectibles.
+ `DamageComponent` – Sets how much damage the asteroid inflicts when it strikes a ship.
+ `HealthComponent` – Sets how much damage an asteroid can absorb before being destroyed.

### Gravity Wells

By destroying and spawning objects even when no one is interacting, gravity wells keep the action going and stop the game state from stalling out. The components tied to gravity wells are these:
+ `GravityWellComponent` – Marks an object as a gravity well.
+ `GravitySourceComponent` – Exerts gravity on physical objects and pulls them toward the source object.

### Bullets

Ships rely on bullets to wear down asteroids and one another. Using bullets propels gameplay and racks up points. The components tied to bullets are these.
+ `BulletComponent` – Marks an object as a bullet.
+ `DamageComponent` – Sets how much damage a bullet inflicts when it strikes a ship or asteroid.

### Collectibles

Collectibles bring fun and a sense of stakes to the game while giving a means to enable and test dynamic, in-game tweaks to systems that are otherwise static. The sample leans on collectibles to test how constantly shifting objects are handled, aiming to strike the right balance between a natural look and good controllability. The component tied to collectibles is this.
+ `CollectibleComponent` – Marks an object as a collectible.

### Multiplayer Sample Gameplay Systems

The game logic that's central to running the game is handled by the Multiplayer sample's gameplay systems.

### Game Manager

General game logic — starting and ending the game, running the results screens, and other duties not owned by individual game modes — all falls to the `GameManagerComponent`. It runs strictly as a server-only component. Ordinarily a component like this would be confined to a dedicated server and kept out of any player build of the game. It syncs no data and isn't replicated across the network.

### Score Attack Game Mode

Together with the `GameManagerComponent`, the `ScoreAttackGameModeComponent` supplies the rules of play and syncs score-attack data out to players.

### Asteroid Manager

New asteroids are created and their lifespans overseen by the `AsteroidManagerComponent`, which decides where, how, and how many asteroids enter the game. Though it ships with the level, this component syncs no data and shouldn't be bundled into a player build of the game.

### Collectible Manager

Whenever asteroids are destroyed, the `CollectibleManagerComponent` responds by spawning collectibles. Though it ships with the level, this component syncs no data and shouldn't be bundled into a player build of the game.

### Spawn Manager

Wrapping the **[Spawner](component-spawner.md)**, the `SpawnManagerComponent` lets the sample spawn objects in elaborate ways without needing several spawner components. The spawn manager makes it easy to automate variation among spawned entities. For instance, when an asteroid spawns, you can name a general type and let the spawn manager pick the specific type at random from those it supports — sparing you from stating a type on every spawn request.

The approach also keeps maintenance simple, since it lets one object handle every object of a given type. All asteroids, for example, are defined in a single place and tagged distinctly (`SmallAsteroid`, `MediumAsteroid`, or `LargeAsteroid`). That holds down both the number of interactions the objects need and the volume of information they have to trade.

Within the sample, just one object manager (an asteroid or collectible manager, for instance) knows where an object's spawner is located, and that location typically sits on the object itself.

### Multiplayer Sample Network Architecture

A server-authoritative architecture underpins the sample. Client-side input is handled on the player and turned into RPCs, which the server then processes.

### Player Object

As each client joins the session, it builds an object on the server that stands in for the player and carries the information relevant to that player's configuration. Full control of player configuration stays with the client, and the server reads it from the object. The player object is made up of a `GamePlayerComponent` and an accompanying `GamePlayerChunk`.
+ `GamePlayerComponent` – Stands in for the player on the server. The client owns it while it replicates over to the server, and it handles per-client settings — the player's chosen name and the ship to spawn among them. A user is free to change those settings during play, with each change needing to propagate back to the server.
+ `GamePlayerChunk` – The [Replica Chunks](network-replicas-chunks.md) that holds player information on the server. The `GamePlayerChunk` names the player's display name and the ship the player wants to spawn.

### Ship Object

A `ShipComponent` plus a related `ShipComponentReplicaChunk` make up the ship object.
+ `ShipComponent` – Looks after the ship's overall logic, controls, and configurations.
+ `ShipComponentReplicaChunk` – Carries the RPCs that get invoked on the client and forwarded to the server, which then validates, sanitizes, and applies the outcome to the game state.

### See Also

For more on networking in the Multiplayer sample, see [Multiplayer Sample Network Features](sample-project-multiplayer-enhanced-network-features.md).

## Adding Scripts to Entities

### Adding Scripts to Entities

Much as with Lua scripts, the way you attach a script to a level or slice is by giving an entity a **Script Canvas** component. That component grants the entity Script Canvas capabilities and offers a field where you point to a script assignment. The **Script Canvas** component is where you name the script.

For more information, see the [Script Canvas](component-script-canvas.md) component.

For more on giving an entity a component, see [Adding Components to an Entity](component-working-adding.md).

## Script Canvas Best Practices

### Script Canvas Best Practices

Two habits stand out when working in Script Canvas: lean on an event-driven design, and fold repeated logic into custom nodes so your graphs stay readable.

### Use an Event-Driven Approach

Out of the box, Script Canvas nodes carry no state. That changes once you wire a node to the [TickBus](component-entity-system-pg-tick-bus.md), which lets a node hold state across ticks. Whenever a node becomes stateful, it falls to the engineer to watch its lifetime and its performance cost.

Within the built-in Script Canvas libraries, the main reason state exists is to pace how a graph runs — the **Delay** node is a good illustration. Even so, leaning on an event-driven style tends to keep both authoring and execution simpler, which is why it is the preferred path.

The recommended route is to surface functionality to Script Canvas via the behavior context, and that holds even for behavior meant only for Script Canvas. Going through the behavior context naturally pushes you toward event-driven patterns built on EBuses. The payoff is modular, loosely coupled behavior that keeps graphs simpler and lets the engine apply its execution optimizations.

### Use Custom Nodes to Simplify Your Graphs

Watch for patterns that users hit often yet that remain awkward to build, then collapse them into custom nodes or better behavior context methods. Pairing custom nodes with EBuses trims graph complexity overall and makes the act of authoring a graph feel more natural. To learn how to author your own nodes, refer to [Creating Custom Nodes in Script Canvas](script-canvas-custom-nodes.md).

### Be Careful with Entity Activation Order

Firing events while an entity is still activating can produce results you didn't intend. Activation order across entities isn't guaranteed, so an event raised during activation may miss entities that still needed to handle it. The **On Graph Start** and **On Entity Activated** nodes are especially exposed to this ordering problem, so take care when you dispatch events out of them.

The dependable way to make sure every interested entity is ready before an event arrives is to defer the message onto the tick bus. You do this by routing a **Once** node into the **On Tick** message, as the following image illustrates. With that pattern in place, by the time the message goes out, every entity bound to the script event will receive it.

![[The Once node connected to the On Tick message]]

## Common Tasks

### Common Tasks

This section walks through the everyday work you'll do with Script Canvas — recommended practices, troubleshooting guidance, and how to drive the debugger.

**Topics**
+ [Adding Scripts to Entities](script-canvas-adding-scripts.md)
+ [Script Canvas Best Practices](script-canvas-best-practices.md)
+ [Script Canvas Errors and Troubleshooting](script-canvas-errors-and-troubleshooting.md)
+ [Script Canvas Debugging](script-canvas-debugging.md)
