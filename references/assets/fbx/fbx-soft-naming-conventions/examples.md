# FBX soft naming conventions: Examples, Configuring soft naming conventions

<a id="source-examples"></a> <a id="source-configuring-soft-naming-conventions"></a>

With these parameters you can shape how Asset Processor handles the `.fbx` files you bring in.

**Example Node name setting**
A node name inside a source asset file can be tied to a built-in Lumberyard virtual type.

1. Under **Node name setting**, for **Pattern**, enter **_lod1**.

1. For **Matcher**, enter **Postfix**.

1. For **Virtual type**, enter **LODMESH1** and check the **Include child nodes** box.

1. As Asset Processor handles the `.fbx` file, it scans for node names ending in **_lod1**. Matching nodes are tagged with the **LODMESH1** virtual type, and the change carries down to every child node.

**Example File name setting**
A file name inside a source asset file can be tied to a built-in Lumberyard virtual type.

1. Under **Node name setting**, for **Pattern**, enter **anim_**.

1. For **Matcher**, enter **Prefix**.

1. For **Virtual type**, enter **Ignore**.

1. For **Graph type**, enter **IAnimData** and check the **Inclusive** box.

1. As Asset Processor handles your files, it scans for file names starting with **anim_** that use the **IAnimData** graph type. Matching names are tagged with the **Ignore** virtual type.

### Configuring soft naming conventions

The conventions that ship preconfigured might not suit your pipeline. You're free to edit the existing ones, or add and remove them as you see fit.

**To change soft naming conventions**

1. In the System Entity Editor, under **Node name settings**, the options you can set are:

1. For **Pattern**, supply a value. The matcher tests this value against the file.

1. For **Matcher**, choose one of:
      + **PreFix**
      + **PostFix**
      + **Regex**

1. For **Virtual type**, choose one of:
      + **Ignore**
      + **LODMesh1** – **LODMesh5**
      + **PhysicsMesh**

1. For **Include child nodes**, state whether the virtual type reaches the node and its children.

1. Under **File name setting**, the options you can set are:

1. For **Pattern**, type a value. The matcher tests this value against the file.

1. For **Matcher**, choose one of:
      + **PreFix**
      + **PostFix**
      + **Regex**

1. For **Virtual type**, choose one of:
      + **Ignore**
      + **LODMesh1** – **LODMesh5**
      + **PhysicsMesh**

1. For **Graph type**, choose the graph types you want.

1. For **Inclusive**, state whether the virtual type reaches the graph node types you selected in the prior step. When off, it reaches the graphs left unselected.

1. To add a configuration, click the **+** icon.

1. For **Classes**, choose **File name setting** or **Node name setting**, then click **Save**.

1. To delete a configuration, click the **x** icon.

1. Click **Save**.


Prerequisites: [owning FBX soft naming conventions context](viewing-soft-naming-conventions.md).
