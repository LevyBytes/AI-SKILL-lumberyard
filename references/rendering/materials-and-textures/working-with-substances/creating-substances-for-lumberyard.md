# Working with Substances

<a id="source-working-with-substances-texture-best-practices-working-with-textures-texture-map-types-"></a> <a id="source-overview"></a> <a id="source-working-with-substances"></a> <a id="source-working-with-substances-1"></a> <a id="source-creating-substances-for-lumberyard"></a> <a id="source-exporting-substances-for-lumberyard"></a> <a id="source-working-with-substance-in-lumberyard"></a>

Substances are procedural materials authored in Allegorithmic's Substance Designer. Lumberyard can import Substance `.sbsar` files through the Substance Editor.

### Creating Substances for Lumberyard

When you author Substances for Lumberyard in Allegorithmic's Substance Designer, using the **PBR Specular/Glossiness** substance as your starting point is recommended. That route means fewer tweaks to your default substance outputs. You will, however, need to delete the **Glossiness** output and tuck the **Gloss** map into the alpha channel of the **Normal** map output within Substance Designer.

To take a **PBR Metallic/Roughness** Substance and convert it for Lumberyard, work through these steps:
+ Switch the **BaseColor** output node to **Diffuse**.
+ Add a **Specular** output node in the Substance Graph.
+ Add an **RGB-A Merge** node in the Substance Graph.
  + Route the node that originally fed the **Normal** map into the **RGB** input.
  + Keep in mind that this node's **A (Alpha)** input gets connected later.
  + Route this merge node's output into the input of the **Normal** output node.
+ Add a **BaseColor/Metallic/Roughness** converter node in the Substance Graph.
  + Route the node that originally fed the **BaseColor/Diffuse** map into this converter node's **BaseColor** input.
  + Route the node that originally fed the **Roughness** map into this converter node's **Roughness** input.
  + Route the node that originally fed the **Metallic** map into this converter node's **Metallic** input.
  + Route this converter node's **Diffuse** output into the input of the **Diffuse** output node.
  + Route this converter node's **Specular** output into the input of the **Specular** output node.
  + Route this converter node's **Glossiness** output into the **A (Alpha)** input of the **RGB-A Merge** node.
+ Delete the **Roughness** output node.
+ Delete the **Metallic** output node.
+ Save your Substance, then publish the `.sbs` as a `.sbsar` for import into Lumberyard.

### Exporting Substances for Lumberyard

When you use Allegorithmic's Substance Designer to export textures to Lumberyard, be careful to pick the right file type. These file types export correctly: `.tif`, `.tga`, `.bmp`. Steer clear of these common file types when exporting: `.png`, `.jpg`, `.psd`.

**To export textures in Substance Designer for Lumberyard**

1. From the **File** menu, click **Export Textures**.

1. Click the **Configuration** tab, then under **Presets** choose **Amazon Lumberyard**.

1. Click the **Export** tab. In the file type drop-down menu (upper right corner), pick one of these file types:
   + `.tif`
   + `.tga`
   + `.bmp`

1. Click **Export**.

### Working with Substance in Lumberyard

With Substance Editor you can edit Substance material properties and view substances on objects in real time. Substance Editor can also generate and export static textures out of Substances.

Illustration:  ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-substances.md)).

A few things to bear in mind while working with Substances in Substance Editor:
+ The Substance Gem has to be enabled for the project first using [Creating Lumberyard projects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-intro.md). For more on Gems, see [Add modular features and assets with Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).
+ After importing substance files, restart Lumberyard Editor before the substance textures render correctly.
+ Alongside the imported `.sbsar`, in that same directory, Lumberyard writes a `.smtl` (substance material) file plus a `.sub` (substance texture) file — these are what you use to put the substance material or its textures onto objects.
+ Out of the box, an `.smtl` file pulls in the `.sub` files, routing each into the channel that matches its output in the `.sbsar` you published from Substance Designer. A diffuse output texture, for one, lands in that `.smtl` file's diffuse channel.

**To use Substance Editor**

1. Open Lumberyard Editor and choose **Tools**, **Plug-Ins**, **Substance Editor**. Alternatively, click the Substance icon in Lumberyard Editor's main toolbar.

1. To refresh imported `.sbsar` files, click **Edit**, **Reimport Substance**. Your current changes stay intact.

1. To delete a substance, click **File**, `Delete Substance`.
**Note**
This permanently strips the substance and every associated asset out of the `.sbsar` project, and the Windows Recycle Bin can't recover them.
