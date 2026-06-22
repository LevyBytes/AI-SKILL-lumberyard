# Emotion Fx Transition Guide Version 1 25, Enable Volumetric Scattering, Fbx Settings Actor Export, Customize Fbx Asset Export With Fbx Settings ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: EMotion FX transition guide version 1\.25; Enable Volumetric Scattering; FBX Settings actor export; Customize FBX asset export with FBX Settings; FBX Settings mesh export; FBX Settings motion export; Multiple UV sets for meshes and actors; FBX Settings export properties.

## EMotion FX transition guide version 1\.25

### EMotion FX transition guide version 1.25

With Lumberyard 1.25, anim graphs gain deferred initialization of their unique datas. Instead of allocating every unique data for the entire anim graph up front, the engine holds off until each object is first used. So, on a transition into some state, the target transition's unique data gets allocated and initialized just before that transition begins to blend. The result is shorter instantiation time and quicker spawning of new characters running an anim graph, with the gain scaling up alongside the size of the anim graph.

### Changes and using unique datas in custom nodes
+ The whole anim graph no longer has its unique datas pre-allocated.
+ A unique data is now created on demand, requested through `AnimGraphInstance::FindOrCreateUniqueData()`.
+ Anything shared between characters that run the same anim graph should live as a member of the anim graph node — the name of the joint a look-at node targets, for instance.
+ Per-instance data belongs in the node's unique data class. An example is the concrete joint index derived from the joint name on the node, since anim graphs can be reused across characters whose skeletons differ.
+ `UniqueData::Update()` is where shared data gets read and arranged for efficient use on the character instance. For instance, this is where the joint index for a particular character instance would be resolved from the shared joint name.
+ `Update()` runs whenever the unique data is invalidated and then requested through `AnimGraphInstance::FindOrCreateUniqueData()`.
+ Picking a new joint name in the UI invalidates the unique datas across every active anim graph instance and triggers `Update()` so all the joint indices refresh.
+ A freshly created unique data starts out invalidated and refreshes itself automatically ahead of its first use.

### Accessing unique datas from within a custom node

Unique datas can be reached two ways:
+ `AnimGraphInstance::FindOrCreateUniqueData():`

Call `AnimGraphInstance::FindOrCreateUniqueData():` from your node's `Update()`, `TopDownUpdate()`, `PostUpdate()` or `Output()` functions. Doing so guarantees current unique data: if none exists yet it is created and initialized, and if one already exists you get its pointer. Should the unique data be invalidated at request time, `UniqueData::Update()` fires on its own. The object you get back is valid and up to date in every respect.
+ `AnimGraphInstance::GetUniqueObjectData():`

Call `AnimGraphInstance::GetUniqueObjectData():` to reach a node's unique data directly. A `nullptr` comes back when the unique data isn't there. The unique data could also be stale or invalidated. Because creating or refreshing the unique data isn't needed when the node hasn't run yet, `AnimGraphInstance::GetUniqueObjectData():` is suited to the `Rewind()` method.

### Port an existing custom node to version 1.25

1. Drop the `mMustUpdate` flag from the unique data if you relied on it to skip expensive work when shared data changed (a picked joint in the LookAtNode, for example).

1. Drop the `mIsValid` flag from the unique data and rely instead on the `m_hasError` error flag from the base `AnimGraphObjectData`.
**Note**
When the error flag needs to propagate up or down the hierarchy, avoid checking and setting it inside `UniqueData::Update()`. Call `AnimGraphNode::SetHasError()` within the node instead, which populates the update flag for you.

1. If you call `AnimGraphNode::SetHasError()`, note that its first parameter is now a unique data pointer rather than an anim graph instance, done for performance.

1. Provide an override of `AnimGraphObject::CreateUniqueData()` on your custom node that returns a freshly allocated node-specific unique data. Without exception, this method must always hand back a newly allocated unique data.

```
   AnimGraphObjectData* CreateUniqueData(AnimGraphInstance* animGraphInstance) override { return aznew UniqueData(this, animGraphInstance); }
   ```

1. Delete `YourCustomNode::UpdateUniqueData()` and relocate whatever it did into `UniqueData::Update()`.
**Note**
Checking for `mMustUpdate` is no longer necessary, since that flag went away back in step 1.
You also don't have to call `UniqueData::Update()` by hand inside any runtime method — `Update()`, `PostUpdate()`, `Output()`. The unique data is current every time you fetch it with `AnimGraphInstance::FindOrCreateUniqueData()`.
Should you need the node itself, reach it with this code inside your unique data's `Update()` method:

```
     YourCustomNode* customNode = azdynamic_cast<YourCustomNode*>(mObject);
     AZ_Assert(customNode, "Unique data linked to incorrect node type.");
     ```

1. Be sure to invoke `YourCustomNode::Reinit` whenever a UI element change ought to invalidate the unique datas. The way to wire this is: `->Attribute(AZ::Edit::Attributes::ChangeNotify, &YourCustomNode::Reinit)`

1. By default, `AnimGraphObject::Reinit()` invalidates the unique datas of every existing anim graph object for the object it's called on. Only override `Reinit()` when you have extra work to do, and remember to call the base class `Reinit()`. If invalidating the node's own unique data is all you need, just remove `Reinit()` from your custom node.

## Enable Volumetric Scattering

### Enable Volumetric Scattering

Introduces a volumetric effect for re-creating fog, snow, and similar conditions. Because you control the color, speed, and amount per effect, a range of settings such as lava becomes possible.

**Note**
Be aware that this effect is costly to performance and may drag down the frame rate.

For turning the effect off, refer to [Disable Volumetric Scattering](disable-volumetric-scattering-node.md).

**Contents**
+ [Inputs](#enable-volumetric-scattering-note-input)
+ [Outputs](#enable-volumetric-scattering-node-output)

(Figure: enablevolumetricscatttering, enablevolumetricscatteringnode)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Sets volumetric scattering amount. Default value: `1` |
| Tiling | Number | Sets volumetric scattering tiling. Default value: `1` |
| Speed | Number | Sets volumetric scattering animation speed. Default value: `1` |
| Color | Color | Sets volumetric scattering color tint. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## FBX Settings actor export

### FBX Settings actor export

****

| --- |
| This feature is in [preview](ly-glos-chap.html#preview) release and is subject to change.  |

An **Actor** holds geometry equipped with a skeleton and skinning data. That doesn't make an **Actor** a character, though. Anything that drives animation through a skeleton and skinning data — weapons, machines, foliage — qualifies as an **Actor**. Animating an **Actor** is possible either by importing keyframe animation as **Motions**, or by way of PhysX simulation along with other dynamic solvers like **Touch Bending**.

### Export an actor

1. Drop your `.fbx` file into a subfolder of your project at `lumberyard_version\dev\your_project`.

As an alternative, use **Import** on the **File** menu in Lumberyard Editor to bring the `.fbx` file into your project by copy or move.

1. Track down the `.fbx` in **Asset Browser**.

1. Right-click that `.fbx` in **Asset Browser** and pick **Edit Settings** to bring up **FBX Settings**.

1. Inside **FBX Settings**, on the **Actors** tab, make sure the **Select root bone** property has the actor skeleton's intended root bone chosen.

A single **Actor group** holds just one skeleton hierarchy and exports only the bones belonging to the chosen hierarchy.

1. Inside **FBX Settings**, on the **Actors** tab, click the **Hierarchy** button next to **Select base meshes** and confirm that only the meshes the **Actor group** needs are checked in the mesh list.

Click **Add another actor** to spin up more actor groups. Every actor group yields its own runtime `.actor` asset. An actor group can hold any number of meshes from the **Select meshes** list plus one skeleton hierarchy.

1. Configure the properties on each actor group, adding modifiers to them as needed. For details on **Acttor group** properties and modifiers, see [FBX Settings Actors tab](fbx-settings-actor-tab.md).

1. **Optional** - Configure PhysX colliders for your meshes. For more information, see [FBX Settings PhysX export](fbx-physx-export.md)

1. Click the **Update** button in the bottom-right of the **FBX Settings** window. A **File progress** window appears showing asset-processing details. Click **OK** to dismiss the **File progress** window. This either creates or updates the `.assetinfo` file. **Asset Processor** then processes the `.fbx` on its own and produces the runtime `.actor` files, `.pxmesh` files for PhysX, and `.mtl` files for materials.

1. Close the **FBX Settings** window.
**Note**
After you make changes and close **FBX Settings**, a pop-up may warn about unsaved changes. That's a known issue you can ignore.

## Customize FBX asset export with FBX Settings

### Customize FBX asset export with FBX Settings

****

| --- |
| This feature is in [preview](ly-glos-chap.html#preview) release and is subject to change.  |

Anything you create in third-party content tools — meshes, actors, PhysX colliders, motions — has to be exported into a runtime format for your project. To get assets into Lumberyard, export them from your content application as `.fbx` files, then drop those `.fbx` files into one of your project's asset directories. The reason Lumberyard treats `.fbx` as its intermediate format is that nearly every modeling and animation application can read and write `.fbx` files.

**Topics**
+ [FBX Settings introduction](#fbx-settings-intro)
+ [FBX Settings export properties](fbx-properties.md)
+ [FBX Settings mesh export](fbx-mesh-export.md)
+ [FBX Settings actor export](fbx-actor-export.md)
+ [FBX Settings motion export](fbx-motion-export.md)
+ [FBX Settings PhysX export](fbx-physx-export.md)
+ [Multiple UV sets for meshes and actors](fbx-multiple-uv-sets.md)
+ [FBX soft naming conventions](fbx-settings-soft-naming.md)

### FBX Settings introduction

As soon as you place `.fbx` files into a project asset directory, **Asset Processor** spots the new or changed files, works out what they hold, and exports the data using basic settings. That said, `.fbx` files can be intricate, sometimes carrying data an artist, animator, or designer needs but a runtime asset does not. Some data in a `.fbx` file calls for special treatment — higher-precision vertex data or a switch in coordinate space, for instance. **FBX Settings** lets you choose which data from the `.fbx` file gets exported and how **Asset Processor** should handle it.

Customizing export properties and adding modifiers in **FBX Settings** produces a matching `.assetinfo` file holding those settings for the `.fbx` file, while the `.fbx` file itself stays untouched. When **Asset Processor** exports the `.fbx` file, it draws on the settings stored in the `.assetinfo` file to build the runtime asset.

Sample `.fbx` files live in the `lumberyard_version\dev\SamplesProject\Objects\Tutorials\Fbx` directory; you can also type **fbx** into the search field at the top of **Asset Browser** to surface the `.fbx` files in your current project.

## FBX Settings mesh export

### FBX Settings mesh export

****

| --- |
| This feature is in [preview](ly-glos-chap.html#preview) release and is subject to change.  |

A **Mesh** carries geometry with no skeleton and no skinning data. Such assets are also known as *static* **Meshes**. Static meshes usually serve as props and environment objects, though they can act as interactive objects and even player avatars. Entities built around static meshes can be animated by scripts (*kinematics*) or by PhysX simulation (*dynamics*).

**Contents**
+ [Export a mesh](#fbx-exporting-meshes)
+ [Mesh export video tutorial](#fbx-export-mesh-tutorial)
+ [Mesh export tips](#fbx-export-meshes-tips)

### Export a mesh

1. Drop your `.fbx` file into a subfolder of your project at `lumberyard_version\dev\your_project`.

As an alternative, use **Import** on the **File** menu in Lumberyard Editor to bring the `.fbx` file into your project by copy or move.

1. Track down the `.fbx` in **Asset Browser**.

1. Right-click that `.fbx` in **Asset Browser** and pick **Edit Settings** to bring up **FBX Settings**.

1. Inside **FBX Settings**, on the **Meshes** tab, click the **Hierarchy** button next to **Select meshes** and confirm that only the meshes the **Mesh group** needs are checked in the mesh list.

Click **Add another mesh** to spin up more mesh groups. Every mesh group yields a runtime `.cgf` asset. A mesh group can hold any number of meshes from the **Select meshes** list.

1. Configure the properties on each mesh group and add modifiers to them as needed. For details on **Mesh group** properties and modifiers, see [FBX Settings Meshes tab](fbx-settings-meshes-tab.md).

1. **Optional** - Configure PhysX colliders for your meshes. For more information, see [FBX Settings PhysX export](fbx-physx-export.md)

1. Click the **Update** button in the bottom-right of the **FBX Settings** window. A **File progress** window appears showing asset-processing details. Click **OK** to dismiss the **File progress** window. This either creates or updates the `.assetinfo` file. **Asset Processor** then processes the `.fbx` on its own and produces the runtime `.cgf` files for meshes, `.pxmesh` files for PhysX, and `.mtl` files for materials.

1. Close the **FBX Settings** window.
**Note**
After you make changes and close **FBX Settings**, a pop-up may warn about unsaved changes. That's a known issue you can ignore.

### Mesh export video tutorial

### Mesh export tips
+ Give every object that has to collide at runtime a PhysX mesh. Low-resolution PhysX meshes perform better than high-resolution ones, and primitives — a cube, sphere, or capsule — are ideal for the best physics performance.
+ No single static geometry piece may exceed 65,536 vertices. A scene's total can go past 65,536, but each individual static geometry piece must stay under that limit.

Should the combined mesh top 65,536 vertices, apply the following changes in the **FBX Settings** tool:

1. From Lumberyard Editor, in the **Asset Browser**, right-click the `.fbx` file and pick **Edit Settings**.

1. In the **FBX Settings** tool, on the **Meshes** tab, click **Add Modifier**, then choose **Mesh (Advanced)**.

1. Uncheck the **Merge Meshes** setting. Doing so stops **Asset Processor** from merging the meshes, which lets it process the geometry.

## FBX Settings motion export

### FBX Settings motion export

****

| --- |
| This feature is in [preview](ly-glos-chap.html#preview) release and is subject to change.  |

A **Motion** holds keyframe-animated sequences that **Animation Editor** can sequence and blend, then apply to actors to create behaviors. The skeleton hierarchies in a motion must match those of its actor counterparts exactly.

### Export a motion

1. Drop your `.fbx` file into a subfolder of your project at `lumberyard_version\dev\your_project`.

As an alternative, use **Import** on the **File** menu in Lumberyard Editor to bring the `.fbx` file into your project by copy or move.

1. Track down the `.fbx` in **Asset Browser**.

1. Right-click that `.fbx` in **Asset Browser** and pick **Edit Settings** to bring up **FBX Settings**.

1. Inside **FBX Settings**, on the **Motions** tab, make sure the **Select root bone** property has the actor skeleton's intended root bone chosen.

A single **Motion** holds just one skeleton hierarchy and exports only the bones belonging to the chosen hierarchy.

Each **Motion** exports a lone animation sequence. When the `.fbx` carries several animation sequences, add more motions by clicking **Add another motion**.

1. Configure the properties on each motion, adding modifiers as needed. For details on **Motion** properties and modifiers, see [FBX Settings Motions tab](fbx-settings-motions-tab.md).

1. Click the **Update** button in the bottom-right of the **FBX Settings** window. A **File progress** window appears showing asset-processing details. Click **OK** to dismiss the **File progress** window. This either creates or updates the `.assetinfo` file. **Asset Processor** then processes the `.fbx` on its own and produces the runtime `.motion` files.

1. Close the **FBX Settings** window.
**Note**
After you make changes and close **FBX Settings**, a pop-up may warn about unsaved changes. That's a known issue you can ignore.

## Multiple UV sets for meshes and actors

### Multiple UV sets for meshes and actors

****

| --- |
| This feature is in [preview](ly-glos-chap.html#preview) release and is subject to change.  |

**FBX Settings** can bring in more than one UV set. Having multiple UV sets lets you lay a detail or blend layer map onto your geometry using UV sets kept separate from the diffuse, normal, and spec UV sets. They also let you add an animated glow that stays independent of the other texture maps on a mesh.

(Figure: anim multi uv support)

**Topics**
+ [Processing multiple UV sets](#fbx-export-multiple-uv-sets)
+ [Materials and multiple UV sets](#fbx-setup-multiple-uv-sets)
+ [Independent tiling and UV sets](#fbx-uv-independent-tiling)

### Processing multiple UV sets

Each mesh in Lumberyard can hold up to two UV sets. **Asset Processor** applies these rules when handling UV sets:
+ When the `.fbx` file holds one or two UV sets, both are exported automatically.
+ When the `.fbx` file holds three or more UV sets, only the first two are exported automatically and the rest are dropped.

### Materials and multiple UV sets

By default, **FBX Settings** builds materials for the mesh you export. To tell the material how to make use of the second UV set, turn to the **Shader Generation Parameters** in the **Material Editor**.

To apply the second UV set, work through these steps:

1. From Lumberyard Editor, pick **Tools** and then **Material Editor**.

1. Over in the left pane, browse to and select the material you want.

1. In the right pane, beneath **Shader Generation Params**, do the following to route the second UV set to one of these features:
   + Blend Layer – Tick **Blendlayer** and **Use UV set 2 for blendlayer maps** to send the second UV set to the **Second Diffuse Map**, **Specular**, **Height**, **Bump**, and **Blending Map** texture slots.
   + Detail Map – Tick **Detail mapping** and **Use UV set 2 for detail map** to send the second UV channel to the **Detail** texture slot.
   + Emittance Map – Tick **Use UV set 2 for emittance map** to send the second UV channel to the **Emittance** and **Decal** texture slots.

### Independent tiling and UV sets

On the **Second Diffuse Map**, the blend layer's texture inputs — tiling, rotation, and oscillation — can each take their own values. Adjusting them leaves the tiling, rotation, and oscillation on the first **Diffuse Map** alone, and those values also stay off the **Blend Map**. To tile the **Blend Map**, use the **Blend Mask Tiling** parameter found under **Shader Params**.

Independent tiling, rotation, and oscillation values are likewise available for the **Detail** and **Emittance** map features.

To give the texture inputs their own values, work through these steps:

1. From Lumberyard Editor, pick **Tools**, **Material Editor**.

1. Over in the left pane, browse to and select the material you want.

1. In the right pane, do the following:
   + Under **Texture Maps**, change the **Tiling**, **Rotator**, and **Oscillator** values for your diffuse maps.
   + Under **Shader Params**, change the **Blend Mask Tiling** parameter for your blend map.

## FBX Settings export properties

### FBX Settings export properties

****

| --- |
| This feature is in [preview](ly-glos-chap.html#preview) release and is subject to change.  |

**Topics**
+ [FBX Settings overview](#fbx-properties-overview)
+ [Modify FBX Settings](#fbx-properties-modify)
+ [FBX Settings Meshes tab](fbx-settings-meshes-tab.md)
+ [FBX Settings Actors tab](fbx-settings-actor-tab.md)
+ [FBX Settings Motions tab](fbx-settings-motions-tab.md)
+ [FBX Settings PhysX tab](fbx-settings-physx-tab.md)

### FBX Settings overview

With **FBX Settings** you decide how **Asset Processor** turns your `.fbx` files into runtime assets. The options **FBX Settings** shows you depend on what the selected `.fbx` file contains.

(Figure: The FBX Settings tool interface.)

There's no limit on how many assets a `.fbx` file can carry. One `.fbx` file might bundle several characters with their LoDs and animations, or hold every vegetation asset a level needs. Once processed, those assets show up beneath the `.fbx` file as its children in **Asset Browser**.

(Figure: Processed FBX assets in Asset Browser.)

### Modify FBX Settings

1. From **Lumberyard Editor**, in **Asset Browser**, pick the `.fbx` file you want to change.
**Tip**
Type **fbx** into **Asset Browser**'s search bar to locate `.fbx` files.

1. Right-click the `.fbx` file and then pick **Edit Settings**.
(Figure: Right click to open FBX Settings.)

1. **FBX Settings** can show up to four tabs, with the ones available depending on what the `.fbx` file holds:
   + **Meshes** - On the **Meshes** tab, you create groups and adjust export settings for meshes. Exported mesh data goes into a `.cgf` file.

The **Meshes** tab shows up when the `.fbx` file holds meshes.
   + **Actors** - On the **Actors** tab, you create groups and adjust export settings for actors. An actor carries a skeleton and a skinned mesh, yet isn't necessarily a character; any asset with at least one bone counts as an actor. Actor data goes into a `.actor` file.

The **Actors** tab shows up when the `.fbx` file holds at least one bone.
   + **Motions** - On the **Motions** tab, you adjust export settings for animation. Animation data goes into a `.motion` file.

The **Motions** tab shows up when the `.fbx` file holds at least one bone with animated channels.
   + **PhysX** - On the **PhysX** tab, you create groups and adjust export settings for PhysX collider assets. You set properties to fit primitives automatically or generate convex collider assets from the meshes in the `.fbx` file. PhysX collider data goes into a `.pxmesh` file.

The **PhysX** tab shows up when the `.fbx` file holds meshes.
**Note**
Using PhysX collider assets requires the PhysX Gem to be enabled in your project.

1. The **Meshes**, **Actors**, and **PhysX** tabs each support multiple groups, every one carrying its own modifiers, and each group writes its own runtime asset files. Add groups with the **Add another...** button at the top of the tab. To attach a modifier to a group, click the **Add Modifier** button in the group's **Modifiers** section and pick a modifier from the list.

1. The **Motions** tab exports animations one at a time, creating a `.motion` file per animation. Add motions with the **Add another motion** button at the top of the tab. To attach a modifier to a motion, click the **Add Modifier** button in the motion's **Modifiers** section and pick a modifier from the list.

1. Remove a modifier, motion, or group by clicking the **X** button on its entry.

1. Click **Update** to commit your changes. A `.assetinfo` file holding your modified FBX settings is created, or the existing one is updated. **Asset Processor** then exports the data from your `.fbx` files automatically. Depending on file size, complexity, and the options and modifiers you picked, some `.fbx` files may take longer to process.

1. Check the status for any errors or a success message. Click **OK** to head back to the settings.

The exported runtime assets show up beneath the `.fbx` file as its children in **Asset Browser**.
