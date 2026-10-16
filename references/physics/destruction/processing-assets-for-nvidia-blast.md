# Processing assets for NVIDIA Blast: Processing assets for NVIDIA Blast, Process Blast assets automatically, Process Blast mesh assets manually

<a id="source-processing-assets-for-nvidia-blast"></a> <a id="source-processing-assets-for-nvidia-blast-1"></a> <a id="source-process-blast-assets-automatically"></a> <a id="source-process-blast-mesh-assets-manually"></a>

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Blast assets exported out of Houdini have to go through **Asset Processor** to produce run-time assets. You have two ways to process Blast assets for Lumberyard: an automated route via Python Asset Builder, and a manual route where you pick the meshes to process yourself.

**Important**
Letting meshes process automatically takes less time than hand-configuring blast meshes for processing. Still, it pays to understand both routes. A common pattern is to use the automatic route for that first export and afterward hand-edit the mesh assets, attaching modifiers that supply custom normals or a vertex color stream.
Once you've hand-edited the `.fbx` asset in **FBX Settings**, a `.assetinfo` file gets created for that `.fbx` asset. The `.assetinfo` file keeps **Python Asset Builder** from processing the mesh assets automatically. Any later change to the source `.fbx` file — adding or removing fracture levels or chunks, for instance — then has to be made by hand in **FBX Settings**.

**Contents**
+ [Process Blast assets automatically](processing-assets-for-nvidia-blast.md)
+ [Process Blast mesh assets manually](processing-assets-for-nvidia-blast.md)

### Process Blast assets automatically

When Blast assets process automatically, a blast slice asset is produced that folds the blast mesh chunks into the **Blast Family Mesh Data** component. When a blast asset carries dozens of chunks, letting the Python asset builder for NVIDIA Blast process it automatically can spare you some time.

**Note**
Processing assets automatically for NVIDIA Blast requires that your project was built with the **Python Asset Builder** and **EditorPythonBidnings** gems turned on. See [Python Asset Builder gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/python-asset-builder.md) for more.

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
