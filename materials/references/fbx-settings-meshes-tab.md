# Fbx Settings Meshes Tab, Find By Name And Index, Find By Name, Finding The Material Name ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: FBX Settings Meshes tab; Find by Name and Index; Find by Name; Finding the Material Name; Game Build Types in Amazon Lumberyard; Graphics Scripting; Placing Lightning Arc.

## FBX Settings Meshes tab

### FBX Settings Meshes tab

****

| --- |
| This capability ships as a preview release and may change. |

By default, every mesh inside an `.fbx` file is consolidated into one runtime asset (`.cgf`). The **Meshes** tab lets you organize chosen meshes from the `.fbx` into mesh groups instead. Whatever you place in a single **Mesh group** is emitted as its own `.cgf` file. Once processed, those runtime assets show up beneath the `.fbx` file inside the **Asset Browser**.

**Contents**
+ [Meshes tab properties](#fbx-settings-meshes-tab-properties)
+ [Cloth modifier](#w31aac11b9c11c11c11)
+ [Comment modifier](#w31aac11b9c11c11c13)
+ [Level of Detail modifier](#w31aac11b9c11c11c15)
+ [Material modifier](#w31aac11b9c11c11c17)
+ [Mesh (Advanced) modifier](#w31aac11b9c11c11c19)
+ [Origin modifier](#w31aac11b9c11c11c21)
+ [Touch Bending modifier](#w31aac11b9c11c11c23)
+ [CryPhysics Proxy modifier](#w31aac11b9c11c11c25)

### Meshes tab properties

![The FBX Settings Meshes tab.]

****Add another mesh****
Creates a new mesh group for processing. A group may hold a single mesh or several meshes drawn from the `.fbx` file, and each group emits one `.cgf` file.

****Name mesh****
Type the label for the mesh group here. The value you supply becomes the name of the `.cgf` file holding the processed meshes, which then shows up beneath the `.fbx` file in the **Asset Browser**.

****Select meshes****
Pick which meshes from the `.fbx` file belong to this **mesh group**. Click the **Hierarchy** icon to reveal every mesh discovered in the `.fbx`, then tick the ones you want folded into the group and rendered as visible geometry. Any meshes meant to serve as PhysX collider assets should be left unchecked here so they're kept out of the **Mesh group**.

****Add Modifier****
Modifiers expose extra, specialized processing controls. Click the **Add Modifier** button to bring up the modifiers you can choose from:
+ **Cloth**
+ **Comment**
+ **CryPhysics Proxy**
+ **Level of Detail**
+ **Material**
+ **Mesh (Advanced)**
+ **Origin**
+ **Touch Bending**
A modifier stays hidden until the gem supplying it has been turned on in your project.

### Cloth modifier

![The FBX Settings Meshes tab Cloth modifier.]

Attach NVIDIA Cloth data to a chosen mesh so it behaves under cloth physics.

**Note**
Every mesh in the **Mesh group** that you want simulated as cloth must carry its own **Cloth** modifier.
Adding a **Cloth** modifier to a mesh group forces the **Merge Meshes** property of the **Mesh (Advanced)** modifier to be disregarded and treated as off. Because a cloth mesh has to be handled on its own, it can't be combined with other meshes.

To learn more, refer to [Simulate cloth with NVIDIA Cloth](nvidia-cloth-intro.md).

****Select Cloth Mesh****
Choose which mesh gets cloth data and is simulated as a cloth object.

**Note**
Details on the **Inverse Masses**, **Motion Conrstraints**, and **Backstop** properties that follow are covered in [Per vertex properties for cloth](nvidia-cloth-vertex-data.md).

****Inverse Masses****
Pick a vertex color stream that supplies per-vertex inverse mass values for the cloth solve. When no stream is chosen, every vertex of the cloth mesh receives an inverse mass of **1.0**.

****Inverse Masses Channel****
Choose which channel within the vertex color stream holds the inverse mass values.

****Motion Constraints****
Pick a vertex color stream that supplies per-vertex motion constraint values for the cloth solve. When no stream is chosen, each vertex of the cloth mesh receives a motion constraint of **1.0**.

****Motion Constraints Channel****
Choose which channel within the vertex color stream holds the motion constraint values.

****Backstop****
Pick a vertex color stream that supplies per-vertex backstop values for the cloth solve. When no stream is chosen, backstop is turned off for the cloth mesh.

****Backstop Offset Channel****
Choose which channel within the vertex color stream holds the backstop offset values.

****Backstop Radius Channel****
Choose which channel within the vertex color stream holds the backstop radius values.

### Comment modifier

![The FBX Settings Meshes tab Comment modifier.]

Attach a note to the file. For instance, you might record what changed in the `.fbx` for tracking, or jot down export-option reminders. Notes have no bearing on how the file gets processed, and a mesh group can carry several comment modifiers.

### Level of Detail modifier

![The FBX Settings Meshes tab Level of Detail modifier.]

Attach level of detail (LoD) meshes to the **Mesh group**.

1. Click the **+** button to add an LoD.

1. Click the **Trash Can** button to delete an LoD.

1. Click the **Hierarchy** button to choose which meshes go into the LoD.

An LoD is a streamlined mesh carrying fewer polygons, smaller and fewer textures, and pared-down materials. Less geometric detail is needed the farther an entity sits from the camera, so as that distance grows the entity drops to a lower LoD.

Beyond the base static mesh, as many as five LoDs can be defined, labeled [`1`] through [`5`], where [`1`] holds the *highest* detail. Moving away from the camera, the entity first steps from the base mesh to LoD 1 and keeps stepping down through the LoDs as distance increases. Although LoDs are optional, building them is encouraged, since they help maintain strong performance and visuals across hardware of differing capability.

**Note**
While authoring the mesh in your 3D package, appending `_lod1`, `_lod2`, `_lod3`, `_lod4`, `_lod5` to mesh names automatically attaches a **Level of Detail** modifier and slots the meshes into the matching LoDs. The mapping runs `_lod1` to [`0`], `_lod2` to [`1`], and onward.

### Material modifier

![The FBX Settings Meshes tab Material modifier.]

The **Material** modifier keeps the `.mtl` file tied to a mesh group in sync automatically whenever the mesh assets change.

Think of a material as shaders plus properties that describe a mesh's surface. It bundles shader and texture assignments, shader-property settings (smoothness, opacity, emissive color, and so on), and, where needed, a physics-material assignment specifying physical traits like friction. A mesh group output as `myfile.cgf` carries a matching material file called `myfile.mtl`.

After a mesh group runs through processing, **Asset Processor** produces a material file (`.mtl`) that enumerates the group's materials along with their properties. Since one mesh may carry several materials and a group may hold several meshes, the `.mtl` can list quite a few materials even when the asset looks plain.

****Update materials****
With this on, the texture map file names in the `.mtl` are rewritten to match the texture map names declared inside the `.fbx` file.

****Remove unused materials****
With this on, any material found in the `.mtl` that isn't declared in the `.fbx` file is stripped out.

### Mesh (Advanced) modifier

![The FBX Settings Meshes tab Mesh (Advanced) modifier.]

The **Mesh (Advanced)** modifier unlocks deeper mesh-processing controls, among them a vertex-precision setting that can cut memory use and a control for picking which vertex color stream rides along into the processed mesh.

****Vertex Precision****
Set how precise the vertex data is for the mesh group. **16-bit** floats span -65,500 to 65,500 with three significant decimal digits. Choosing **16-bit** shrinks processed meshes considerably, though vertices in the resulting `.cgf` may drift a little from where they sat in the `.fbx`. That drift can become visible on large meshes, finely detailed meshes, or meshes positioned well away from the origin. If vertices look like they've moved in the runtime asset, switch to **32-bit** for a wider range of values and extra decimal precision.
Vertices at 32-bit precision draw more resources and can slow performance on certain platforms. A few platforms support 16-bit precision natively and run faster with it, so review your target hardware to decide which precision serves you best.

****Merge Meshes****
With this on, all sub-meshes within the group are fused into one mesh as an optimization.

****Use Custom Normals****
Turn this on to keep custom normals; leave it off and **Asset Processor** computes averaged normals instead.
Normals are per-vertex attributes describing which way a surface faces. Artists can tailor them in third-party modeling software to give a mesh a faceted look, carve hard edges between surfaces, or soften how a surface reads. Custom normals can travel inside `.fbx` files.

****Vertex color stream****
When the mesh for this **Mesh group** holds a vertex color stream, you can select it from this list for processing.
A vertex color stream carries per-vertex color values that materials can read. Such streams also frequently tag meshes with arbitrary data, like the inverse mass figure used in cloth simulation, which is why a mesh may have more than one. If several exist, be sure to select the stream meant to feed your materials.

### Origin modifier

![The FBX Settings Meshes tab Origin modifier.]

Adjust a mesh's position (translation), orientation (rotation), and scale away from how it was originally authored.

****Relative Origin Node****
Choose the transform the mesh is processed against. Out of the box, the mesh origin lands at scene position `0`, `0`, `0` from the `.fbx` file.

****Translation****
Applies a position offset to the processed mesh.

****Rotation****
Applies an orientation offset, in degrees, to the processed mesh.

****Scale****
Applies a scale offset to the processed mesh.

### Touch Bending modifier

![The FBX Settings Meshes tab Touch Bending modifier.]

The **Touch Bending** modifier prepares mesh assets for touch bending. As a collision effect most commonly applied to vegetation like plants or tall grass, touch bending makes an asset bend away from any entity brushing past it. With this modifier you could, say, build a wheat field that parts and sways as a player walks through it.

A touch-bendable asset needs a rig much like an actor's. For guidance on building them, see [Adding Touch (Collision) Bending Effects](vegetation-bending-touch-intro.md).

****Select root bone****
Identify the root bone of the touch-bendable mesh.

****Proximity Trigger Mesh(es)****
Click the **Hierarchy** button to pick the collision meshes that set off the touch bending effect. You can select more than one trigger mesh, but each extra one costs performance. A fresh PhysicsNoDraw material with a NoCollide type gets generated for the mesh(es).

****Stiffness****
Choose a stiffness from **0.0** to **1.0** across all branches to govern how readily the asset bends.

****Damping****
Choose a damping value from **0.0** to **1.0** across all branches to govern how fast the asset settles back to rest once a collision ends.

****Thickness****
Choose a thickness across all branches to govern the degree of bending. Thickness is read as a cylinder radius in meters, usually a small fraction under **1.0**. Permitted values run from **0.00001** up to infinity.

### CryPhysics Proxy modifier

![The FBX Settings Meshes tab CryPhysics Proxy modifier.]

**Important**
A coming Lumberyard release will retire the legacy physics system, so use the PhysX system instead.

Pick meshes to serve as proxy physics meshes under the legacy physics system.

****Physics meshes****
Click the **Hierarchy** icon to choose, from the `.fbx` file, the meshes that act as physics proxies. A physics proxy wraps render geometry (for tasks such as hit detection or physics collision) and stays lean with a low polygon count for performance. Simple primitives like a cube, sphere, or capsule give the best physics results.
When your `.fbx` file holds a mesh node ending in `_phys`, that node automatically gains a new **Physics Proxy** modifier.

## Find by Name and Index

### Find by Name and Index

Locates a procedural material using the substance file name together with a graph's index. Every substance file holds one or more graphs, and each graph maps to a procedural material.

**Contents**
+ [Inputs](#find-by-name-and-index-node-input)
+ [Outputs](#find-by-name-and-index-node-output)

![FindbyNameandIndex finds the substance name and graph index for a procedural material.]

**To find the substance name**

1. From Lumberyard Editor, open **Tools**, **Plug-ins**, **Substance Editor**.

1. Navigate to whichever substance material you need. Its name shows up in the **Substance** field, and the graph name shows up on the tab.
**Example**

Here the substance material path reads `materials/substance/brickwall_04.sbsar`, with `BrickWall_04` appearing as the graph name on the tab.
![Finding the substance material name and graph index in the Substance Editor.]

1. Copy that substance material path, then in the **Find by Name and Index** node, carry out the following:

1. For **Substance Name**, paste in the substance material path.

1. For **Graph Index**, enter the graph you're after. Counting from the far left, the first tab is index `0`, the next `1`, and so forth. Where the substance material holds just one graph, keep **Graph Index** at `0`.

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Substance Name | String | The path name of the substance material .sbsar or .smtl file to find. |
| Graph Index | Number | Index of the specific graph in the substance material.  Default value: `0` |
| Force Load | Boolean | Forces the procedural material to load, if it's not already loaded. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Procedural Material | Procedural material | The specified procedural material to return.  Returns `Invalid` if the material can't be found. |

## Find by Name

### Find by Name

Locates a procedural material using the substance file name together with the graph name. Every substance file holds one or more graphs, and each graph maps to a procedural material.

**Contents**
+ [Inputs](#find-by-name-procedural-material-node-input)
+ [Outputs](#find-by-name-procedural-material-node-output)

![FindByName finds substance and graph names for procedural materials.]

**To find the substance name for a procedural material**

1. From Lumberyard Editor, open **Tools**, **Plug-ins**, **Substance Editor**.

1. Navigate to whichever substance material you need. Its name shows up in the **Substance** field, and the graph name shows up on the tab.
**Example**

Here the substance material path reads `materials/substance/brickwall_04.sbsar`, and the graph name is `BrickWall_04`.
![Finding the substance material name and graph name in the Substance Editor.]

1. Copy that substance material path, then in the **Find by Name** node, carry out the following:

1. For **Substance Name**, paste in the substance material path.

1. For **Graph Name**, type the graph name.

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Substance Name | String | The path name of the substance material .sbsar or .smtl file to find. |
| Graph Name | String | Name of the specific graph in the substance material. |
| Force Load | Boolean | Forces the procedural material to load, if it's not already loaded. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Procedural Material | Procedural material | The specified procedural material.  Returns `Invalid` if the material can't be found. |

### Find by Name

Locates and hands back the material whose name you give. The material has to be loaded in memory for it to be located.

On occasion the **Find by Name** node may not turn up the material you expected.

**Example**

1. Suppose you have an entity called `Crate` carrying a material file named `crate.mtl`.

1. Within your script, you reach the `crate.mtl` file through the **[Find by Name](#material-find-by-name-node)** node, firing it as the graph begins via the **On Graph Start** node. Even so, the **[Find by Name](#material-find-by-name-node)** node may be unable to load the material right away, since loading the material file can take the entity a few extra frames.

1. For this case, either of these nodes can tell you when the `Crate` entity has finished loading the `crate.mtl` file:
   + Swap in the **[Load by Name](material-load-by-name-node.md)** node in place of the **[Find by Name](#material-find-by-name-node)** node.
   + Swap in the **[On Ready](material-owner-on-material-owner-ready-node.md)** node in place of the **On Graph Start** node.

There are times you'll want to keep the material around for later. See **[Material Variables](script-canvas-variable-material-node.md)** for details.

**Contents**
+ [Inputs](#material-find-by-name-node-input)
+ [Outputs](#material-find-by-name-node-output)

![[findbymaterialname, findbymaterialnamdenode, findbynamenode, findbyname]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material Name | String | The path name of a material to find. For more information, see [Finding the Material Name](finding-materials-by-name.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Material | Material | The material that was found. Returns Invalid if the material is not found. |

## Finding the Material Name

### Finding the Material Name

Nodes in the **Script Canvas** editor can reference materials by name. Typically that name is the path beginning at the top asset directory, minus the trailing `.mtl` extension.

**To find the material name**

1. From Lumberyard Editor, open **Tools**, **Material Editor**.

1. Within the **Material Editor**, browse to the material file.

1. Right-click that material file and pick **Copy Path to Clipboard**, which puts the file's path on the clipboard.
**Example**

Within the Samples Project, `logo_white.mtl` carries the material name `materials/gettingstartedmaterials/logo_white`.
![Find material names in the Material Editor in Lumberyard Editor.]

## Game Build Types in Amazon Lumberyard

### Game Build Types in Amazon Lumberyard

Amazon Lumberyard supports a range of build types, one suited to each phase of your development workflow:

**Profile mode builds for game developers, designers, and artists**
+ Delivers an optimized build geared toward game development.
+ Carries performance instrumentation along with debugging output.
+ Builds shaders at runtime, which can call for the remote shader compiler.
+ Talks to Asset Processor and compiles assets on demand.
+ Offers logging, crash reporting, metrics, and similar troubleshooting aids.

**Debug mode builds for programmers**
+ Delivers an unoptimized engine that still carries every feature the profile version does.
+ Layers on extra memory checks and tests.
+ Supplies step-by-step code that lets programmers debug execution.

**Release mode builds for customer previews, demos, and launches**
+ Pulls assets and data only out of `.pak` files.
+ Reads shaders from `.pak` files for speed, though it may compile DirectX shaders at runtime when one isn't present in the `.pak` files.
+ Cannot rely on the virtual file system (VFS) or remote asset access.
+ Skips talking to Asset Processor, since Asset Processor doesn't ship alongside the game.
+ Strips out most logging, instrumentation, profiling, and other measurement metrics.
+ Strips out all developer and programmer conveniences such as the console, cheat commands, command-line parsing, and batch-mode processing.
+ Folds everything into one executable file rather than DLLs.

For how to run each build type and configure builds, see [Waf Commands and Options](waf-commands.md)

## Graphics Scripting

### Graphics Scripting

Scripted access to graphics features is what the Graphics Scripting gem unlocks. Turn it on and you can drive things like full-screen effects, color correction, environment settings, and shadow calculations — among others — from Script Canvas or Lua.

![[Enable the Graphics Scripting gem to add support for Script Canvas nodes.]]

The Graphics Scripting gem won't work on its own — the [Script Canvas](gems-system-gem-script-canvas.md) gem has to be enabled too. Also required is the [LmbrCentral Gem](gems-system-gem-lmbr-central.md), which is on by default and carries the material-scripting controls plus the **[High Quality Shadow](component-high-quality-shadow.md)** component.

To enable gems, see [Enabling Gems](gems-system-using-project-configurator.md).

## Placing Lightning Arc

### Placing Lightning Arc

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Dropping a lightning arc entity into a level requires you to give it at least one target. Arcs then leap between that entity and every linked target. In Lumberyard Editor the arc only shows up once you switch on **AI/Physics** or step into game mode (**Ctrl + G**).

**To place a lightning arc**

1. On the **Rollup Bar**'s **Object** tab, choose **Entity**.

1. Within **Browser**, open **Environment** and drag **LightningArc** into your scene.

1. Confirm that **Active** is checked under **Entity Properties**.

1. From the bottom toolbar, choose **AI/Physics**. Doing so reveals the lightning arc inside Lumberyard Editor once the targets are placed and linked.
![[Image NOT FOUND]]

1. For each target you want, go to the **Objects** tab of the **Rollup Bar** and choose **AI**. Then, under **Object Type**, choose **Tagpoint**.

1. Drag your cursor into the scene and click wherever you want the lightning to arc to set the tag point.

1. Pick your lightning arc entity in the scene to link the tag point to it.

1. To reach **Entity Links**, scroll down or fold up the other **Rollup Bar** headings as needed. Choose **Pick Target**, then select the tag point you placed. When it shows up in the **Link Name** list, double-click that link name and rename it to **Target**.

1. To give the arc a material, click inside the **Mtl** text box beneath **Entity**. That opens the **Material Editor**.

1. Open `materials\effects`, right-click whichever lightning effect you want, and choose **Assign to Selected Objects**. Then close the **Material Editor**.
