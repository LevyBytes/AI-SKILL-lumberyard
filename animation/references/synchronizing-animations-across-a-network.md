# Synchronizing Animations Across A Network, Synchronizing Game State Using Components, Nvidia Blast Visual Debugger, Simulate Destruction With Nvidia Blast ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Synchronizing Animations Across a Network; Synchronizing Game State Using Components; NVIDIA Blast visual debugger; Simulate destruction with NVIDIA Blast; Partial destruction with NVIDIA Blast; NVIDIA Cloth gem; Cloth for Actor components.

## Synchronizing Animations Across a Network

### Synchronizing Animations Across a Network

Adding an animation graph plus a motion set to a character is what the **[AnimGraph](component-animgraph.md)** component is for. Synchronizing that **AnimGraph** component's parameters — its EMotion FX animation state — across the network calls for these two components:
+ **[Network Binding](component-network-binding.md)**
+ **[Anim Graph Net Sync](component-animgraph-netsync.md)**

Shipping inside the [**EMotion FX Animation**](gems-system-gem-emotionfx-animation.md) gem, the **Anim Graph Net Sync** component depends on the **Network Binding** component. Any entity carrying the **Anim Graph** component can take an **Anim Graph Net Sync** component as well.

**Topics**
+ [Adding Animation Synchronization to an Entity](#network-synchronizing-animation-adding-to-an-entity)
+ [Running the Samples Project in a Server and Client Configuration](#network-synchronizing-animation-testing-with-server-and-client-launchers)

### Adding Animation Synchronization to an Entity

Walk through the steps below to attach the **Network Binding** and **Anim Graph Net Sync** components to the Rin character found in the [Advanced_RinLocomotion Sample](animation-editor-rin-locomotion-sample.md) level of the [Samples Project](sample-project-samples.md).

**To add animation synchronization to an entity**

1. Inside the **Project Configurator**, carry out the following:

1. Using the steps under [Choosing a Game Project to Open](configurator-projects.md#project-configurator-launch-projects), make **SamplesProject** your default project.

1. Using the steps under [Enabling Gems](gems-system-using-project-configurator.md), turn on the **Multiplayer** gem for the Samples Project.

1. Shut down the **Project Configurator**, and then [launch Lumberyard Editor](lumberyard-editor-intro.md).

1. Within Lumberyard Editor, pick **File**, **Open Level**, or hit **Ctrl+O**.

1. From the **Open a Level** dialog box, under **Levels**, **Samples**, pick **Advanced_RinLocomotion**, then click **Open**.

1. Pick **Tools**, **Entity Inspector**.

1. Within the viewport, zoom in on the Rin character and select it.

1. Confirm that **Rin** shows up in the **Name** field of the **Entity Inspector**.

1. Type **anim** into the **Entity Inspector** search box.

Rin's **AnimGraph** component carries four parameters:
   + `movement_speed`
   + `movement_direction`
   + `attacking`
   + `jumping`

After you attach the **Network Binding** and **Anim Graph Net Sync** components, changes to these parameters replicate out to the other network peers.

1. From the **Entity Inspector**, pick **Add Component**.

1. Type **Network** into the **Entity Inspector** search box.

1. Pick **Network Binding**.

1. Within the **Entity Inspector**, click **Add Component**.

1. Type **anim** into the **Entity Inspector** search box.

1. Pick **Anim Graph Net Sync**.

The **Anim Graph Net Sync** component is now attached to the **Rin** entity.

Out of the box, the **Anim Graph Net Sync** component keeps only the animation parameters in sync. If you want more precision — at the cost of additional network bandwidth — you can also opt to synchronize **active nodes** and **motion nodes**.

1. Pick **File**, **Save** or hit **Ctrl+S** to save the level.

### Running the Samples Project in a Server and Client Configuration

With the **Net Binding** and **Anim Graph Net Sync** components now on the Rin entity, you can verify the synchronization by launching the server and game launcher applications.

**To test the animation graph network synchronization**

1. Within Lumberyard Editor, pick **Game**, **Export to Engine**, or hit **Ctrl+E** so your level is exported to the Samples Project game launcher.

1. When the message box reporting **The level was successfully exported** appears, click **OK**.

1. Open a Windows command console pointed at the `lumberyard_version\dev\Bin` directory you're working with.
   + For Visual Studio 2017, the directory is `lumberyard_version\dev\Bin64vc141\`.
   + For Visual Studio 2019, the directory is `lumberyard_version\dev\Bin64vc142\`.

1. Launch the server with the following command:

```
   SamplesProjectLauncher.exe +mphost +map advanced_rinlocomotion
   ```

1. Hold on until the server game is up and the Rin character has rendered completely.

1. Hit **Alt+Tab** to switch back to the command prompt.

1. Launch and connect the client with the following command:

```
   SamplesProjectLauncher.exe +mpjoin
   ```

1. Hold on until the client game is up and the Rin character has rendered completely.

1. Hit **Alt+Tab** to switch back to the server application.

1. Drive the Rin character with these keys:
   + Press the **W**, **A**, **S**, and **D** keys to move forward, left, backward, and right, respectively.
   + Move the pointer to look around.
   + Press the left mouse button to attack.
   + Press the **Space** key to jump.

1. Watch how, whenever you drive Rin on the server side, that same character on the client side reproduces every movement in lockstep.

1. Over in the server application, press the backtick key (**`**) to bring up the console, then type **quit**.

1. Over in the client application, press the backtick key (**`**) to bring up the console, then type **quit**.

## Synchronizing Game State Using Components

### Synchronizing Game State Using Components

Within the AZ framework, the network binding API gives components a means of keeping their states synchronized over the network.

Turning on network synchronization for a component takes the following:

1. Derive the component from `NetBindable` and put the network binding interfaces into effect.

1. Build a new replica chunk type, adding to it the datasets and RPCs needed to deliver synchronization.

**Topics**
+ [Synchronizing an Entity with a NetBindingComponent](#network-synchronizing-netbindingcomponent)
+ [Binding Process on Remote Nodes](#network-synchronizing-binding-process-remote)
+ [Unbinding Process](#network-synchronizing-unbinding-process)
+ [NetBindable Component Flexibility](#network-synchronizing-netbindable-flexibility)
+ [Entity IDs](#network-synchronizing-entity-ids)
+ [Synchronizing Animations Across a Network](network-synchronizing-animation.md)
+ [Creating a NetBindable Component](network-replicas-binding.md)
+ [Transform Component Interpolation](network-transform-component-interpolation.md)

### Synchronizing an Entity with a NetBindingComponent

Since a dedicated `NetBindingComponent` drives the actual binding work, any entity you want synchronized has to have a `NetBindingComponent` on it. When a game joins a multiplayer session, that `NetBindingComponent` gathers up the replica chunks from the entity's `NetBindable` instances and folds them into a [Replica](network-replicas-replica.md) primary. Spawning and other binding details for the entity are captured and stored by a dedicated `NetBindingChunk`. Any `NetBindingComponent` instance that activates during a multiplayer session begins the binding process on its own.

### Binding Process on Remote Nodes

When replicas reach remote nodes, `NetBindingChunk` launches the entity spawn and binding sequence on that remote node. This binding sequence is fully asynchronous. First the replicas come active. Next an entity spawn request goes into the queue. Once the entity is ready, its `NetBindable` components bind to the chunks that correspond to them. The entity is activated last.

### Unbinding Process

As replicas get removed, the affected `NetBindingComponent` instances begin the unbinding process. By default an entity unbound from a proxy replica is deleted, yet that need not always happen. A game is free to leave all its entities where they are and slide smoothly into single-player mode.

### NetBindable Component Flexibility

Binding an entity to the network requires a `NetBindingComponent` to be present. That arrangement lets `NetBindable` components serve in single-player modes at no extra runtime cost. You can also switch off `NetBindable` instances one at a time. This buys you extra flexibility: by default the transform component takes care of synchronizing an entity's transform, yet for special entities you can hand that job to a physics or animation component offering more advanced synchronization.

### Entity IDs

Within Lumberyard, a unique ID on every entity makes it referenceable inside the game. These entity IDs are 64-bit strings produced by an algorithm that guarantees uniqueness across computing devices. To keep binding simpler, the net binding system spawns the entities it binds to proxy replicas using the same ID as the primary.

In the diagram below you can see the net binding system both binding an entity onto the network and spawning one, with the spawned entity reusing the very ID that gets bound to a proxy replica.

## NVIDIA Blast visual debugger

### NVIDIA Blast visual debugger

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Switch on the `BLAST_DEBUG` console variable to bring up the visual debugger for NVIDIA Blast.

**To enable the variable**

1. At the editor console, type `BLAST_DEBUG` 1**.

1. Click inside **Perspective** so the viewport becomes active.

1. Hit the **F3** key to switch the view to wireframe.

1. Hit **Control + P** to start the simulation and watch the debugger.

1. Hit **Control + P** to leave the simulation.

In the example here, as the rabbit falls, the bonds joining the fractured chunks appear as green lines. When it hits, those bonds turn orange as they weaken and red once they break.

## Simulate destruction with NVIDIA Blast

### Simulate destruction with NVIDIA Blast

This feature is an experimental release and is subject to change.

Bringing NVIDIA Blast assets into Lumberyard follows a short sequence: make an entity, attach a **Blast Family** component, attach a **Blast Family Mesh Data** component, and finally point those components at your blast assets.

**Note**
The steps that follow assume, for a fast test of NVIDIA Blast, that your assets were exported from Houdini with **Static root** turned off in the **Blast Export** SOP. When **Static root** is off the asset behaves dynamically, so you can trigger destruction simply by letting the entity fall onto a PhysX collision surface like **PhysX Terrain**. Turn **Static root** on instead and the root stays static, meaning some outside force — a projectile strike, say — is needed to break it.
For more information, see [Create assets for NVIDIA Blast](nvidia-blast-create-blast-asset.md).

**Contents**
+ [Create an entity for NVIDIA Blast](#nvidia-blast-create-entity)
+ [Add automatically processed mesh assets to a NVIDIA Blast entity](#nvidia-blast-entity-automatic-assets)
+ [Add manually created mesh assets to a NVIDIA Blast entity](#nvidia-blast-entity-manual-assets)
+ [Test NVIDIA Blast destruction simulation](#nvidia-blast-simulate-destruction)

### Create an entity for NVIDIA Blast

Building the entity is where you attach the NVIDIA Blast behavior and decide how the asset comes apart.

**To create an entity for NVIDIA Blast**

1. Confirm the terrain carries a **PhysX Terrain** level component. Within **Level inspector**, pick **Add Component** and choose **PhysX Terrain** from the listed components.

1. Make a fresh entity by right-clicking inside **Perspective** and picking **Create entity** from the menu that appears.

1. Attach a **Blast Family** component to the entity. From **Entity Inspector**, pick **Add Component** and choose **Blast Family** in the component list. This component is what gives the entity its NVIDIA Blast behavior. For more information, see [Blast Family component](component-blast-family.md).

1. Assign the **Blast asset** on the **Blast Family** component. Use the **Folder** button next to the **Blast asset** property and pick your `.blast` asset from the Blast Asset selection window.
![[Add the .blast asset to the Blast Family component.]]

1. Assign the **Blast Material** on the **Blast Family** component. A Blast material governs how various forces erode the bonds binding the fractured asset, and the damage threshold at which it breaks apart. For more information see [Specify destruction properties with Blast materials](nvidia-blast-materials.md).

1. Attach a **Blast Family Mesh Data** component to the entity. From **Entity Inspector**, pick **Add Component** and choose **Blast Family Mesh Data** in the component list. This component supplies the NVIDIA Blast meshes to the entity. For more information, see [Blast Family Mesh Data component](component-blast-family-mesh-data.md).

If your mesh assets went through **Python Asset Builder**, work through the steps in: [Add automatically processed mesh assets to a NVIDIA Blast entity](#nvidia-blast-entity-automatic-assets).

If instead you hand-tuned your mesh assets through **FBX Settings**, work through the steps in: [Add manually created mesh assets to a NVIDIA Blast entity](#nvidia-blast-entity-manual-assets).

### Add automatically processed mesh assets to a NVIDIA Blast entity

While processing your NVIDIA Blast assets, **Python Asset Builder** produces a `blast_slice` asset. That blast slice wires the mesh assets and material into the **Blast Family Mesh Data** component on its own.

**To add automatically processed mesh assets**

1. On the **Blast Family Mesh Data** component, give the Blast mesh a material. Use the **Folder** button beside the **Material** property and pick a material in the material selection window.

1. On the **Blast Family Mesh Data** component, fill in the **Blast Slice** property. Use the **Folder** button beside the **Blast Slice** property and pick the asset in the Blast Slice selection window.

Turn on the **Show mesh assets** property when you want the mesh list visible.
![[Add the blast slice asset to the Blast Family Mesh Data component.]]

1. Your entity is now ready to simulate destruction. Move on to: [Test NVIDIA Blast destruction simulation](#nvidia-blast-simulate-destruction).

### Add manually created mesh assets to a NVIDIA Blast entity

When your NVIDIA Blast mesh assets were hand-edited in **FBX Settings**, follow the steps below to attach them to the entity.

**To add manually processed assets**

1. On the **Blast Family Mesh Data** component, give the Blast mesh a material. Use the **Folder** button beside the **Material** property and pick a material in the material selection window.

1. On the **Blast family mesh data** component, turn on the **Show mesh assets** property so the mesh asset list appears.

1. Create a mesh slot in the list. Pick the **+** button beside **Mesh assets** to drop a new slot into the **Mesh assets** list.

1. Populate the slot with a mesh. Use the **Folder** button beside the numbered mesh slot property and pick a mesh asset from the **Static Mesh** selection window.

1. Keep repeating steps **3** and **4** until every mesh belonging to the blast asset is present in the **Blast family mesh data** component.
![[Add mesh assets manually to the Blast Family Mesh Data component.]]

1. Your entity is now ready to simulate destruction. Move on to: [Test NVIDIA Blast destruction simulation](#nvidia-blast-simulate-destruction).

### Test NVIDIA Blast destruction simulation

Since the blast asset left Houdini with **Static root** disabled, and a **PhysX Terrain** level component sits in the level, you can verify destruction just by letting the object fall onto the terrain.

**To test the destruction simulation**

1. Keep the entity selected and tap the **2** key to switch on the move tool.

1. Grab the **Z** axis on the move gizmo and drag to lift the entity a few units off the terrain.

1. Hit **Control + P** to watch the simulation. On impact with the terrain the entity falls and breaks apart.

1. Hit **Control + P** again to stop the simulation.

![[Add the blast slice asset to the Blast Family Mesh Data component.]]

## Partial destruction with NVIDIA Blast

### Partial destruction with NVIDIA Blast

This feature is an experimental release and is subject to change.

There are cases where destroying only part of an entity is what you want. Picture a breakable wall whose lower portion should stay put as a static mesh with colliders even after a projectile blows away the upper portion. To get that behavior, append **static** to the `name` primitive attribute on the non-root mesh chunks back in Houdini.

### Make non-root chunks static in NVIDIA Blast

Marking non-root chunks as static inside Houdini is what produces partial destruction of the asset.

**To make non-root chunks static**

1. Within Houdini, drop an **Attribute String Edit** SOP into the network.

1. Wire the **Attribute String Edit** SOP into the network.

1. Run the **Merge** SOP output into the **Attribute String Edit** SOP input.

1. Run the **Attribute String Edit** SOP output into the **Blast Export** SOP input.

1. On the **Attribute String Edit** SOP, open the **Attributes** tab, switch on the **Primitives** parameter, and pick the **name** attribute from its list.

1. On the **Attribute String Edit** SOP, open the **Filter** tab and point the **From** parameter at the path name of whatever chunk should become static, for instance **root/chunk5**.

1. On the **Attribute String Edit** SOP, in the **Filter** tab, give the **To** parameter that same path but with **static** appended — for example **root/chunk5static**.
**Important**
Once a chunk is fractured, marking it static also makes all of its descendants static when the asset reaches Lumberyard.

1. More chunks can be added to the **Attribute String Edit** SOP. Pick the **+** icon beside the **Number of filters** parameter to create another filter, then redo steps **4** and **5** for the next chunk you want static.

In the picture below the chunks forming the rabbit's back half have been turned static. Notice that 12 filters now populate the filter list of the **Attribute String Edit** SOP. The renamed chunks show up in the groups-and-attributes overlay inside the perspective viewport.
![[Create static chunks in Houdini for NVIDIA Blast.]]

1. Switch on the **Static root** parameter in the **Blast Export** SOP before you export the asset.

The resulting Lumberyard simulation is shown below. A big invisible PhysX rigid body collider lands on the rabbit, the front half breaks apart and its chunks behave as dynamic rigid bodies, while the rabbit's back half stays put.

![[Create static chunks in Houdini for NVIDIA Blast.]]

## NVIDIA Cloth gem

### NVIDIA Cloth gem

This feature is in preview release and is subject to change.

Simulated fabric helps make environments and characters feel more alive. Drawing on the NVIDIA Cloth library, the **NVIDIA Cloth** gem delivers quick and stable cloth simulation inside Amazon Lumberyard.

For information on using **NVIDIA Cloth**, see [Simulate cloth with NVIDIA Cloth](nvidia-cloth-intro.md).

### Functionality provided by the NVIDIA Cloth gem

Here is what the NVIDIA Cloth gem brings:
+ A **Cloth** modifier available for Mesh and Actor import inside **FBX Settings**.
+ A **Cloth** component for any entity holding a **Mesh** or **Actor** component.
+ Cloth colliders you can attach to actors within **Animation Editor**.
+ Example Mesh and Actor assets plus slices, found under: *lumberyard_version*\dev\Gems\NvCloth\Assets\
+ A public C++ API through which other systems and gems can reach cloth simulation functionality.

### Enable the NVIDIA Cloth gem

Turning on the NVIDIA Cloth gem takes the following:

**Note**
Out of the box, NVIDIA Cloth runs its simulation on the CPU. For GPU-accelerated NVIDIA Cloth simulation, work through the install steps at: [GPU cloth simulation with NVIDIA CUDA](nvidia-cloth-gpu.md)

1. Through [Project Configurator](configurator-projects.md), add the **NVIDIA Cloth** gem to your project. This gem depends on the gems below:
   + **LmbrCentral**
   + **Emotion FX Animation**

1. Configure your project with this command.

```
   lmbr_waf configure
   ```

1. Build your project with this command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
   ```

For more information on gems, see the [Gems system documentation](gems-system-gems.md).

## Cloth for Actor components

### Cloth for Actor components

This feature is in preview release and is subject to change.

**Cloth** depends on the **NVIDIA Cloth** gem being enabled. For more information, see the [NVIDIA Cloth gem](nvidia-cloth.md) documentation.

Cloth assets for **Actor**-component entities can be authored in whatever content creation tool you prefer and brought into Lumberyard through an `.fbx` file. Such an actor asset is expected to include:

**Actor mesh**
One or more skeleton-skinned meshes that visually represent the actor and are **not** themselves simulated as cloth.

**Cloth mesh**
One or more meshes that do get simulated and rendered as cloth.
+ The cloth mesh has to be skinned to bones, though those bones can be shared rather than dedicated to the cloth mesh. They do need to belong to the actor's skeletal hierarchy. Since the simulation drives this mesh, keeping the number of extra bones small is recommended.
+ Per-vertex mass and constraint data can be painted onto the cloth using your content tool's vertex color feature. For more information see [Per vertex properties for cloth](nvidia-cloth-vertex-data.md).

**Skeleton**
A skeleton that drives both the actor and cloth meshes. The cloth meshes can be skinned to dedicated bones or any bones in the hierarchy, but those driving bones must live within the skeleton's hierarchy.

**Animation**
A **Motion set** plus an **Anim graph** built on the actor's skeleton. With **Motion constraints**, keyframed cloth animation can be blended together with simulated cloth.

**Note**
Sample **Actor** component cloth assets ship inside the **NVIDIA Cloth** gem directory, at `/dev/Gems/NvCloth/Assets/Objects/cloth/Chicken/`.

For imformation on exporting actor assets, see [FBX Settings actor export](fbx-actor-export.md)

### Add Cloth to Actor components

You make cloth by attaching a **Cloth** component to an entity that already carries an **Actor** component, then tuning that **Cloth** component's properties.

1. Within Lumberyard Editor, drop a new entity into the level.

1. Attach an **Actor** component to the entity and point it at the actor asset and material.

1. Attach an **Anim Graph** component and point it at the actor anim graph asset and motion set.

1. Attach a **Cloth** component to the entity.

1. Configure the cloth data on the actor asset.

1. Use the button next to the **Mesh node** property to bring up the **FBX Settings** window.
![[Amazon Lumberyard cloth component mesh node select.]]

1. In the **FBX Settings** window, go to the **Actors** tab and pick **Add Modifier**, **Cloth**.

1. Within the **Cloth** modifier area:

1. Pick the cloth mesh from the drop-down list.

1. Where it applies, pick the vertex color stream and channel holding the **Inverse Masses** data. Absent that data, every vertex falls back to an inverse mass of 1.0.

1. Where it applies, pick the vertex color stream and channel holding the **Motion Constraints** data. Absent that data, every vertex falls back to a motion constraint of 1.0.

1. Where it applies, pick the vertex color streams and channels holding the **Backstop Offset** and **Backstop Radius** data. Absent that data, the simulation applies no backstop constraints at all.
![[Amazon Lumberyard cloth modifier setup.]]

1. Pick the **Update** button. **Asset Processor** then reprocesses the asset so it carries the cloth data.

1. Set up the cloth component.

1. From the drop-down list, choose the cloth mesh node.
![[Amazon Lumberyard cloth component.]]

1. Tune the cloth properties until the cloth behaves the way you want. For more information, see [Cloth Component](component-cloth.md).

1. The **Motion constraints** properties **Max Distance** and **Scale** let you blend between simulated cloth and keyframe animation.

### Add cloth colliders to an actor

Attaching cloth colliders to an actor keeps the cloth from passing through the actor's mesh while it simulates. You add these colliders to actors inside **Animation Editor**. For information on adding cloth colliders to an actor, see [Add Cloth Colliders to actors](char_animation_add_cloth_colliders.md).

### View the Cloth Simulation

Within Lumberyard Editor, hit Ctrl+G or click the **Play** button to launch your project.

![[Amazon Lumberyard cloth simulation with the NVIDIA Cloth gem.]]
