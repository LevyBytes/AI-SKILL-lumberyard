# FBX Settings actor export: FBX Settings actor export, Export an actor

<a id="source-fbx-settings-actor-export"></a> <a id="source-fbx-settings-actor-export-1"></a> <a id="source-export-an-actor"></a>

****

| --- |
| This feature is in preview release and is subject to change.  |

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

1. Configure the properties on each actor group, adding modifiers to them as needed. For details on **Acttor group** properties and modifiers, see [FBX Settings Actors tab](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-actor-tab.md).

1. **Optional** - Configure PhysX colliders for your meshes. For more information, see [FBX Settings PhysX export](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-physx-export.md)

1. Click the **Update** button in the bottom-right of the **FBX Settings** window. A **File progress** window appears showing asset-processing details. Click **OK** to dismiss the **File progress** window. This either creates or updates the `.assetinfo` file. **Asset Processor** then processes the `.fbx` on its own and produces the runtime `.actor` files, `.pxmesh` files for PhysX, and `.mtl` files for materials.

1. Close the **FBX Settings** window.
**Note**
After you make changes and close **FBX Settings**, a pop-up may warn about unsaved changes. That's a known issue you can ignore.
