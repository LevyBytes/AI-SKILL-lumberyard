# FBX Settings export properties: FBX Settings export properties, FBX Settings overview, Modify FBX Settings

<a id="source-fbx-settings-export-properties"></a> <a id="source-fbx-settings-export-properties-1"></a> <a id="source-fbx-settings-overview"></a> <a id="source-modify-fbx-settings"></a>

****

| --- |
| This feature is in preview release and is subject to change.  |

**Topics**
+ [FBX Settings overview](fbx-settings-export-properties.md)
+ [Modify FBX Settings](fbx-settings-export-properties.md)
+ [FBX Settings Meshes tab](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-meshes-tab.md)
+ [FBX Settings Actors tab](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-actor-tab.md)
+ [FBX Settings Motions tab](fbx-settings-motions-tab/motions-tab-properties.md)
+ [FBX Settings PhysX tab](fbx-settings-phys-x-tab/phys-x-tab-properties.md)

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
