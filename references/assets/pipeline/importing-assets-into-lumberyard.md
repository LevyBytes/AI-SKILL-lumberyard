# Importing Assets into Lumberyard

<a id="source-importing-assets-into-lumberyard"></a> <a id="source-importing-assets-into-lumberyard-1"></a> <a id="source-importing-assets-manually-into-lumberyard"></a> <a id="source-importing-assets-from-lumberyard-editor"></a> <a id="source-tutorials-importing-assets-into-lumberyard"></a>

There's more than one way to bring assets into your Lumberyard game project directory.

### Importing Assets Manually into Lumberyard

You can import assets even when Lumberyard isn't running, and you can do it whenever you like.

**To import assets manually**

1. Head to your game project directory, such as `lumberyard_version/dev/My_Game_Project/Objects`.

1. Copy or move the assets into your game project directory. You could, for instance, add your `.cgf` files to the named directory.
   + With Asset Processor already running, it picks up the new files and readies them for Lumberyard Editor.
   + With Asset Processor not running, it will spot the new files on its own the next time you launch Lumberyard Editor.

### Importing Assets from Lumberyard Editor

**To import assets from Lumberyard Editor**

1. From Lumberyard Editor, choose **File** and then **Import**.

1. Browse to your assets and pick the files to add to your game project directory. Then click **OK**.

1. In the **Import Asset(s)** dialog box, the **Destination Folder** path defaults to the root of your game project directory. Click **Browse** to point at a subdirectory within your game project directory.
**Note**
You can import assets to a directory only in the current game project.

1. Decide between **Copy Files**, which pulls them from where they currently sit, and **Move Files**, then click **Import**. Copying means Asset Processor won't track later changes to the originals.

1. In the **Processing asset** dialog box, click **View status** to check on your assets.

### Tutorials: Importing Assets into Lumberyard

For a deeper look at importing your assets, see these video tutorials:
+ [Tutorials: Importing FBX Files as Actors and Motions](../fbx/tutorials-importing-fbx-files-as-actors-and-motions.md)
+ [FBX Settings mesh export](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-mesh-export.md)
