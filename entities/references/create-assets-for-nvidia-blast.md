# Create Assets For Nvidia Blast, Processing Assets For Nvidia Blast, Script Canvas Nodes For Nvidia Blast, Cloth Visual Debugger ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Create assets for NVIDIA Blast; Processing assets for NVIDIA Blast; Script Canvas nodes for NVIDIA Blast; Cloth visual debugger; Collision Groups; Collision Layers; Debugger Configuration; Global Configuration; Using Pivot Mode.

## Create assets for NVIDIA Blast

### Create assets for NVIDIA Blast

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

You author assets for NVIDIA Blast in Houdini using the supplied tools and plug-ins. Work through the steps below to create blast assets for Lumberyard and export them.

**Note**
Any mesh can go through these steps. You'll get the best results with a fully enclosed mesh. The root mesh and the chunks it yields can both carry custom normals, UV sets, and vertex color streams.

**Contents**
+ [Fracture a mesh for NVIDIA Blast](#nvidia-blast-fracture-mesh)
+ [Export an asset for NVIDIA Blast](#nvidia-blast-export)

### Fracture a mesh for NVIDIA Blast

**To fracture a mesh**

1. In Houdini, make an object that holds a mesh. So that runtime asset generation doesn't throw warnings and errors, be sure the mesh has UV and Normal attributes.

1. Down at the **SOP** level, append a **Name** SOP onto the geometry you want fractured.

1. Into the **Name** SOP's **Name** parameter, type **root**. Doing so stamps a `name` primitive attribute of value **root** onto the geometry, which marks the root mesh so it can be identified.

1. The **Fracture Selection** tool can wire up a fracture network for you automatically. First, though, it helps to grasp the two Houdini Digital Assets the NVIDIA Blast gem supplies for fracturing geometry, **Fracture Single** and **Fracture Hierarchy**:
   + **Fracture Single** breaks the supplied geometry into the chunk count you ask for. Append a **Fracture Single** SOP onto already-fractured geometry to build extra fracture levels.
   + **Fracture Hierarchy** breaks the supplied geometry apart, then breaks the resulting chunks again for every additional level set by the **Fracture levels** parameter. Specify **2** **Fracture levels** and **10** **Fractures per level**, and the root geometry splits into ten chunks while each of those splits into ten more.
**Warning**
**Fracture Hierarchy** produces chunk counts that climb exponentially. Push **Fracture levels** and **Fractures per level** too far and you can wind up with assets too big for NVIDIA Blast to load and simulate. When you want fine control across several fracture levels, reach for multiple **Fracture Single** SOPs.
**Note**
Standard Houdini SOPs are what both the **Fracture Single** and **Fracture Hierarchy** Houdini Digital Assets (HDAs) are built from. Open these HDAs to inspect their network contents and to use them as a starting point for your own custom fracture SOPs.

What the supplied **Fracture Selection** tool does is add a **Fracture Single** SOP and route the root mesh together with the chunks the fracture yields into a **Merge** SOP.

With the **Name** SOP still selected, pick **Fracture Selection** off the **Fracture tools for Blast** shelf. That appends a **Fracture Single** SOP to the network and feeds it, along with the root mesh, into a **Merge** SOP. Notice that the **Fracture Single** SOP names **root** as the **Group to fracture** and **chunk** as the **Chunk name prefix**.

1. To see the fracture:

1. Confirm the **Display** flag is on for the **Merge** SOP.

1. From the **Display options** toolbar on the right side of the **Perspective** viewport, pick the **Display groups and attribute list** toggle. That switches on the groups and attributes overlay inside the **Perspective** viewport.

1. Within the groups and attributes overlay, pick the **Gear** button to bring up the list options.

1. Among the list options, pick **Attributes** and check **name** so the geometry shows by its name attribute. The list reveals the geometry hierarchy, and in the perspective viewport the mesh chunks are tinted by their name primitive attribute.
**Note**
With Houdini's geometry select mode on primitive, hit the **S** key to enter select mode and click any chunk, at any level, in the groups and attributes overlay to grab that chunk plus its descendants.

1. Spotting where the mesh fractured can be tricky when the root geometry is complex. **Exploded View** helps you inspect the fracture result more closely. To get an exploded view of the fractured mesh:

1. Append a **Partition** SOP onto the **Merge** SOP.

1. Append an **Exploded View** SOP onto the **Partition** SOP.

1. Switch on the **Display** flag for the **Exploded View** SOP.

1. Fractures can nest — that is, a fracture chunk can itself be fractured further. To tack on another fracture level:

1. Add a **Fracture Single** SOP into the network.

1. Wire the output of the **Fracture_root** SOP to the input of the freshly added **Fracture Single** SOP.

1. Wire the output of the freshly added **Fracture Single** SOP to the input of the **Merge** SOP.

1. Within the **Fracture Single** SOP, point it at a chunk you want fractured. Below, the **Group to fracture** parameter receives **chunk1** — the rabbit's face — through the path **root/chunk1**.

### Export an asset for NVIDIA Blast

With the fracturing done, export both `.fbx` and `.blast` assets so that **Asset Processor** can prepare them for Amazon Lumberyard.

**To export an asset**

1. Add a **Blast Export** SOP into the network.

1. Run a wire from the **Merge** SOP's output into the **Blast Export** SOP's input.

1. Confirm the **Root Name** and **Chunk name prefix** parameters are set correctly.

1. Give the **Object name** parameter the name you want. This parameter's value is what names the exported `.fbx` and `.blast` files.

1. Set the **Output Directory** parameter. Left at its default, the `.fbx` and `.blast` files go to wherever the Houdini scene file lives.

1. Turn off the **Static root** parameter.
   + With **Static root** enabled, the root mesh is a static rigid body that gravity doesn't affect. Enough force fractures the root mesh, after which the chunks simulate dynamically.
   + With **Static root** disabled, the root mesh is dynamic, behaves like a rigid body, and is affected by gravity. Enough force fractures the root mesh, after which the chunks simulate dynamically.
**Note**
Every chunk simulates as a dynamic rigid body. To make a non-root chunk behave as a static rigid body instead, append the word **static** onto that non-root chunk's name primitive attribute. This comes in handy when you mean to destroy one part of an entity while the rest of it stays put.
For more, see [Partial destruction with NVIDIA Blast](nvidia-blast-static-chunks.md).

1. Pick **Export Blast Asset** to produce a `.blast` asset.

1. Pick **Export FBX** to produce a `.fbx` asset.

## Processing assets for NVIDIA Blast

### Processing assets for NVIDIA Blast

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Blast assets exported out of Houdini have to go through **Asset Processor** to produce run-time assets. You have two ways to process Blast assets for Lumberyard: an automated route via Python Asset Builder, and a manual route where you pick the meshes to process yourself.

**Important**
Letting meshes process automatically takes less time than hand-configuring blast meshes for processing. Still, it pays to understand both routes. A common pattern is to use the automatic route for that first export and afterward hand-edit the mesh assets, attaching modifiers that supply custom normals or a vertex color stream.
Once you've hand-edited the `.fbx` asset in **FBX Settings**, a `.assetinfo` file gets created for that `.fbx` asset. The `.assetinfo` file keeps **Python Asset Builder** from processing the mesh assets automatically. Any later change to the source `.fbx` file — adding or removing fracture levels or chunks, for instance — then has to be made by hand in **FBX Settings**.

**Contents**
+ [Process Blast assets automatically](#nvidia-blast-automatic-process)
+ [Process Blast mesh assets manually](#nvidia-blast-manual-process)

### Process Blast assets automatically

When Blast assets process automatically, a blast slice asset is produced that folds the blast mesh chunks into the **Blast Family Mesh Data** component. When a blast asset carries dozens of chunks, letting the Python asset builder for NVIDIA Blast process it automatically can spare you some time.

**Note**
Processing assets automatically for NVIDIA Blast requires that your project was built with the **Python Asset Builder** and **EditorPythonBidnings** gems turned on. See [Python Asset Builder gem](python-asset-builder.md) for more.

**To process Blast assets automatically**

1. Drop the `.blast` and `.fbx` files belonging to your Blast asset somewhere under a project asset directory.

1. Start Lumberyard Editor. **Asset Processor** picks up the `.blast` and `.fbx` files and turns out the runtime meshes plus a blast asset and a blast slice asset.

1. Confirm the assets processed successfully on the **Jobs** tab of **Asset Processor**. Should you need to reprocess the assets, do this:

1. Within **Asset Processor**, pick the **Assets** tab.

1. In the asset list, right-click your asset so its context menu opens.

1. Off the context menu, pick **Reprocess File**.

### Process Blast mesh assets manually

Processing blast assets by hand has you create a mesh group per chunk mesh, which gives **Asset Processor** what it needs to generate the run-time asset. Going manual also means you yourself attach each run-time mesh onto the **Blast Family Mesh Data** component. When the blast mesh chunks need modifiers — say a vertex color stream — this is the route you take.

**To process Blast assets manually**

1. Place the `.blast` and `.fbx` files for that Blast asset inside one of your project's asset directories.

1. Start Lumberyard Editor.

1. Find the `.fbx` asset in **Asset Browser** and double-click it to open **FBX Settings**.

1. Pick the **Meshes** tab.

1. Build one **Mesh group** for each mesh in the `.fbx` asset.

1. If a **Mesh group** already exists, make sure only the first mesh from the **Select Meshes** list is selected in it.

1. Add another **Mesh group** by picking **Add another mesh**.

1. Add the following mesh to the fresh **Mesh group**: pick the **Hierarchy** button beside **Select meshes**, then select that mesh from the listing.

1. Keep redoing steps **b** and **c** so every mesh in the listing ends up assigned to a **Mesh group** of its own.

1. **Optional:** When meshes call for special processing — such as a vertex color stream from the **Mesh (Advanced)** modifier — add modifiers to each mesh group as needed.

1. Pick the **Update** button at the bottom right of **FBX Settings**. **Asset Processor** produces the run-time assets, and a **File progress** window opens to show feedback on the process.

## Script Canvas nodes for NVIDIA Blast

### Script Canvas nodes for NVIDIA Blast

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Several **Script Canvas** nodes ship with the NVIDIA Blast gem for scripting destructible assets. You'll find the nodes under the **Blast** group in **Script Canvas**.

**Contents**
+ [BlastFamilyComponentNotificationBus nodes](#blast-family-notification-bus-nodes)
+ [BlastFamilyComponentNotificationBus nodes](#blast-family-request-bus-nodes)
+ [BlastFamilyDamageRequestBus nodes](#blast-family-damage-request-bus-nodes)

### BlastFamilyComponentNotificationBus nodes

**On Actor Created**
Fires as an event notification whenever the given entity's destroyed object spawns a new actor.

**On Actor Destroyed**
Fires as a notification whenever the given entity's destroyed object loses an actor.

### BlastFamilyComponentNotificationBus nodes

**Get Actors Data**
Reads back the actor data — its entity id, whether or not the actor is static, and the like — from the destructible object that the given entity uses.

### BlastFamilyDamageRequestBus nodes

**Capsule Damage**
Chunks and bonds no farther than **minRadius** from either **position0** or **position1** take full damage. Past that, damage falls off linearly until the distance reaches **maxRadius**.

**Destroy Actor**
Tears down the actors belonging to the destroyed object that the given entity uses.

**Get Family Id**
Hands back the entity id of the given entity's **Blast Family**.

**Impact Spread Damage**
Chunks and bonds no farther than **minRadius** from **position** take full damage. Past that, damage falls off until the distance reaches **maxRadius**. That falloff is computed with BFS over the support graph rather than Euclidean distances.

**Radial Damage**
Chunks and bonds no farther than **minRadius** from **position** take full damage. Past that, damage falls off linearly until the distance reaches **maxRadius**.

**Shear Damage**
Bonds orthogonal to **normal** take full damage, while bonds parallel to it take none. How much chunks are damaged depends on their distance to **position**. Between **minRadius** and **maxRadius** the damage falloff is linear.

**Stress Damage**
Stress damage is applied with a **force** vector rather than a scalar value. The damage propagates between bonds according to the support graph.

**Triangle Damage**
Chunks and bonds that intersect a triangle whose vertices are **position0**, **position1**, and **position2** all take full damage.

## Cloth visual debugger

### Cloth visual debugger

This feature is in preview release and is subject to change.

![[Debug visualization of the NVIDIA Cloth component]]

Switch on debug cloth visualization with the following console variables (CVARs) entered in the editor console.

**`cloth_DebugDraw <value>`**
Draw the cloth mesh wireframe.
**0**: Disable wireframe display.
**1**: Enable wireframe display.

**`cloth_DebugDrawNormals <value>`**
Draw the cloth mesh normals.
**0**: Disable normals display.
**1**: Enable normals display.
**2**: Enable normals, tangents and bitangents display.

**`cloth_DebugDrawColliders <value>`**
Draw the cloth colliders.
**0**: Disable collider display.
**1**: Enable collider display.

**`cloth_DebugDrawMotionConstraints <value>`**
Draw the cloth motion constraints.
**0**: Disable motion constraint display.
**1**: Enable motion constraint display.

**`cloth_DebugDrawBackstop <value>`**
Draw the cloth backstop.
**0**: Disable backstop display.
**1**: Enable backstop display.

## Collision Groups

### Collision Groups

Collision groups let you spell out which layers a collider interacts with. A collision group works much like a mask whose set bits each map to a collision layer.

A pair of colliders interacts when each one's collision layer sits in the other's collision group. If one collider's layer is absent from the other's collision group, the two don't interact.

**To create a collision group**

1. From Lumberyard Editor, open **Tools**, **PhysX Configuration**.

1. Click the **Collision Groups** tab. The layers set up on the **Layers** tab show here as columns.

1. Click **Add**, then type the group's name into the text box.

1. Check or clear the boxes to set which layers belong to each collision group.

1. Close the configuration tool. Changes to the groups only take effect once the configuration tool is closed.

**To assign a collision group to a collider**

1. Inside the Lumberyard Editor viewport, select whichever entity holds the collider.

1. Over in the **Entity Inspector**, within the **PhysX Collider** component, at **Collides With**, choose one of your created collision groups from the drop-down list.

### Example Collision Group Configuration

The example below sets up **Player**, **Enemy**, **Bullet**, **Foliage**, and **Terrain** layers, along with these collision groups:
+ **PlayerBullet** – Collides with **Enemy** and **Terrain**.
+ **EnemyBullet** – Collides with **Player** and **Terrain**.
+ **TerrainCollision** – Collides with **Player**, **Enemy**, **Bullet**, and **Terrain**.
+ **PlayerCollision** – Collides with **Enemy**, **Bullet**, and **Terrain**.

A bullet the player fires carries this layer and group:
+ Layer: **Bullet**
+ Group: **PlayerBullet**

A bullet the enemy fires carries this layer and group:
+ Layer: **Bullet**
+ Group: **EnemyBullet**

**Note**
There's no need to define an "enemy bullet" or "player bullet" layer. Instead you keep a single **Bullet** layer and build separate collision groups to spell out what it collides with.

## Collision Layers

### Collision Layers

Collision layers let you bundle objects of one type together, while collision groups spell out what those layers collide with. A game can hold at most 64 layers.

Layers commonly cover objects such as:
+ Terrain
+ Static objects
+ Players
+ Enemies
+ Projectiles

Which layers you define is up to your game. When a collider is created, it gets a collision layer at index [0] named `Default`, and that can't be changed.

**To create a collision layer**

1. From Lumberyard Editor, open **Tools**, **PhysX Configuration**.

1. Click the **Layers** tab.

1. Type the layer's name into one of the open text fields. A layer name can run no longer than 32 characters.

**To assign a collision layer to a collider**

1. Inside the Lumberyard Editor viewport, make an entity and select it.

1. Over in the **Entity Inspector**, attach a **PhysX Collider** component to that entity.

1. Within the **PhysX Collider** component, at **Collision Layer**, choose one of your created colliders from the drop-down list.

### Notes
+ Rename a layer and its references update on their own, but you can't reorder layers.
+ Suppose an entity with a **PhysX Collider** component stays selected in the viewport while the **PhysX Configuration** window is open and you add, rename, or remove a collision layer there — none of those edits surface in the **Entity Inspector**. Deselect the entity and pick it again in the viewport to make them appear.

## Debugger Configuration

### Debugger Configuration

The **PhysX Configuration** tool lets you set how Lumberyard talks to the PhysX Visual Debugger (PVD). PVD is a separate third-party program that captures the PhysX data coming out of Lumberyard Editor. Replaying that capture lets you observe how your physics effects play out.

NVIDIA's [PhysX Visual Debugger (PVD)] documentation has additional detail.

**To configure the PhysX Visual Debugger**

1. Begin by grabbing the PVD from the [download] page.
**Note**
Downloading the PVD requires an NVIDIA account. Lacking one, walk through the account-creation flow and then sign in.

1. Work through the installer's prompts.

1. With the program installed, launch the PVD. It needs to be open for any data to be recorded out of Lumberyard Editor.

1. Inside Lumberyard Editor, load an existing level or build one containing entities that carry PhysX components. As one example, set up a dynamic entity that drops. See [Creating a Dynamic PhysX Entity](component-physx-rigid-body-physics.md#example-creating-dynamic-game-entity) for the details.

1. From Lumberyard Editor, choose **Tools**, **PhysX Configuration**.

1. Select the **Debugger** tab.

1. The settings available to you are below.
![[PhysX Visual Debugger settings.]]
****
[[See the AWS documentation website for more details]]

1. To confirm PVD is talking to Lumberyard, set **PVD Auto Connect** to either **Game** or **Editor**, then switch into gameplay or editor mode. Based on your choice, the console prints the message below.

```
   (PhysX) - Successfully connected to the PhysX Visual Debugger (PVD).
   ```

1. Bring up the PhysX Visual Debugger to inspect what was recorded.
**Example**
![[Review the recorded data from Lumberyard Editor in the PhysX Visual Debugger.]]

1. Connecting to or dropping the PVD by hand is also possible through these console variable commands.

```
   physx_PvdConnect
   ```

```
   physx_PvdDisconnect
   ```

See [Debugging PhysX](debugging-physx.md) for further information.

## Global Configuration

### Global Configuration

The **Global Configuration** tab is where you set both world settings and editor settings.

![[PhysX Global Configuration tab]]

### World Configuration

Settings under **World Configuration** are described in the table that follows.

****

| Property | Description |
| --- | --- |
| **Max Time Step** `m_maxTimeStep` | Specifies the largest time step that the simulation can process. This setting prevents instability in the simulation if `m_fixedTimeStep` is not set. It also prevents the simulation from taking too long. If the time between frames is greater than `m_maxTimeStep`, the time is limited to this value. Specify small increments.  The default is `0.05` (1/20th of a second). |
| **Fixed Time Step** `m_fixedTimeStep` | Controls the frequency of the interval at which Lumberyard does the simulation. The default is `0.017` (1/60th of a second).    A lower value results in a more accurate simulation, but at a higher runtime cost.   Higher values can cause results that are less stable.   If this value is set to `0`, the simulation does not use the fixed time and uses the time between frames, which can vary.   If the frame time is greater than this value, Lumberyard splits the time to the number of steps yielded by the following calculation: frame_time/m_fixedTimeStep |
| Gravity | Gravity vector in the world.  The default **X**, **Y**, and **Z** values are `0.0`, `0.0`, and `-9.81`. |
| Raycast Buffer Size | Maximum number of hits that can be returned from a raycast query.  The default is `32`. |
| Shapecast Buffer Size | Maximum number of hits that can be returned from a shapecast query.  The default is `32`. |
| Overlap Query Buffer Size | Maximum number of hits that can be returned from an overlap query.  The default is `32`. |
| Continuous Collision Detection | If set, enables continuous collision detection in the world.  Disabled by default. |
| Persistent Contact Manifold | If set, attempts to improve the calculation of the entities that are colliding and preserves this data between frames.  Enabled by default, which is the recommended setting. Persistent manifolds store the contact data created in one frame for potential reuse in subsequent frames. For example, if the corner of box A collides with the side of box B, the contact data is stored and the manifold stores the collision point. If box A's corner no longer collides in approximately in the same location in the next frame, the data is disregarded. If box A moves too far (for example, if it rotates so far that the corner no longer touches), that data is discarded. Otherwise, the manifold provides faster collision results by using the data from the previous frame to calculate the collision. Although persistent manifolds require more memory, they improve performance and the accuracy of the simulation by reducing jitter and other unwanted physics artifacts. |

### Editor Configuration

The options below pertain to the **Debug Draw COM** (center of mass) option on the [PhysX Rigid Body](component-physx-rigid-body-physics.md) component.

****

| Property | Description |
| --- | --- |
| Debug Draw Center of Mass Size | The size of the debug draw circle that represents the center of the mass. Possible values are from `0.1` to `5.0` meters.  The default value is `0.1`. |
| Debug Draw Center of Mass Color | The color of the debug draw circle that represents the center of mass. To specify a color, enter its RGB values in the text box. The color of the icon next to the text box shows the color that you entered. The default values are `255`, `0`, `0` (red). |

**Note**
The Debug Draw gem and the [PhysX Debug](gems-system-gem-physx-debug.md) gem are unrelated to these options, which ship as part of the PhysX gem instead.

## Using Pivot Mode

### Using Pivot Mode

Pivot mode lets you treat either the default pivot or an entity's center as the manipulator's reference point. It comes in handy when you want to transform several entities around one shared reference point.

**Note**
For now this is a single global toggle and won't handle mixed scenarios, like snapping one entity's center onto another entity's pivot.

**To use pivot mode**

1. Within the viewport, pick an entity or a group of them.

1. Press **P** to flip the reference point from the pivot to the entity's center and back.
**Example**

In the example that follows, the chosen entities rotate around the manipulator.
![[Modify entities using pivot mode in Lumberyard.]]
