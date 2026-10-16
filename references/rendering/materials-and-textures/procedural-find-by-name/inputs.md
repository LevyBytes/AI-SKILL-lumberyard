# Find by Name: Find by Name, Inputs, Outputs

<a id="source-find-by-name"></a> <a id="source-find-by-name-1"></a> <a id="source-inputs-1"></a> <a id="source-outputs-1"></a> <a id="source-find-by-name-2"></a> <a id="source-inputs-2"></a>

Locates a procedural material using the substance file name together with the graph name. Every substance file holds one or more graphs, and each graph maps to a procedural material.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/find-by-name-procedural-material-node.md#find-by-name-procedural-material-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/find-by-name-procedural-material-node.md#find-by-name-procedural-material-node-output)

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

1. Within your script, you reach the `crate.mtl` file through the **[Find by Name](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-find-by-name-node.md#material-find-by-name-node)** node, firing it as the graph begins via the **On Graph Start** node. Even so, the **[Find by Name](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-find-by-name-node.md#material-find-by-name-node)** node may be unable to load the material right away, since loading the material file can take the entity a few extra frames.

1. For this case, either of these nodes can tell you when the `Crate` entity has finished loading the `crate.mtl` file:
   + Swap in the **[Load by Name](../load-by-name.md)** node in place of the **[Find by Name](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-find-by-name-node.md#material-find-by-name-node)** node.
   + Swap in the **[On Ready](../on-ready.md)** node in place of the **On Graph Start** node.

There are times you'll want to keep the material around for later. See **[Material Variables](../material-variables.md)** for details.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-find-by-name-node.md#material-find-by-name-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-find-by-name-node.md#material-find-by-name-node-output)

Illustration: findbymaterialname, findbymaterialnamdenode, findbynamenode, findbyname ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material Name | String | The path name of a material to find. For more information, see [Finding the Material Name](../finding-the-material-name.md). |
