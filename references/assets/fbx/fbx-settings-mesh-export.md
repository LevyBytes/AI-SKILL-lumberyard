# FBX Settings mesh export: FBX Settings mesh export, Export a mesh, Mesh export video tutorial, Mesh export tips

<a id="source-fbx-settings-mesh-export"></a> <a id="source-fbx-settings-mesh-export-1"></a> <a id="source-export-a-mesh"></a> <a id="source-mesh-export-video-tutorial"></a> <a id="source-mesh-export-tips"></a>

****

| --- |
| This feature is in preview release and is subject to change.  |

A **Mesh** carries geometry with no skeleton and no skinning data. Such assets are also known as *static* **Meshes**. Static meshes usually serve as props and environment objects, though they can act as interactive objects and even player avatars. Entities built around static meshes can be animated by scripts (*kinematics*) or by PhysX simulation (*dynamics*).

**Contents**
+ [Export a mesh](fbx-settings-mesh-export.md)
+ [Mesh export video tutorial](fbx-settings-mesh-export.md)
+ [Mesh export tips](fbx-settings-mesh-export.md)

### Export a mesh

1. Drop your `.fbx` file into a subfolder of your project at `lumberyard_version\dev\your_project`.

As an alternative, use **Import** on the **File** menu in Lumberyard Editor to bring the `.fbx` file into your project by copy or move.

1. Track down the `.fbx` in **Asset Browser**.

1. Right-click that `.fbx` in **Asset Browser** and pick **Edit Settings** to bring up **FBX Settings**.

1. Inside **FBX Settings**, on the **Meshes** tab, click the **Hierarchy** button next to **Select meshes** and confirm that only the meshes the **Mesh group** needs are checked in the mesh list.

Click **Add another mesh** to spin up more mesh groups. Every mesh group yields a runtime `.cgf` asset. A mesh group can hold any number of meshes from the **Select meshes** list.

1. Configure the properties on each mesh group and add modifiers to them as needed. For details on **Mesh group** properties and modifiers, see [FBX Settings Meshes tab](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-meshes-tab.md).

1. **Optional** - Configure PhysX colliders for your meshes. For more information, see [FBX Settings PhysX export](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-physx-export.md)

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
