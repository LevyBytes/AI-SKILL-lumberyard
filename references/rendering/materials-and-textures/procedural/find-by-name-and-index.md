# Find by Name and Index: Find by Name and Index, Inputs, Outputs

<a id="source-find-by-name-and-index"></a> <a id="source-find-by-name-and-index-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Locates a procedural material using the substance file name together with a graph's index. Every substance file holds one or more graphs, and each graph maps to a procedural material.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/find-by-name-and-index-node.md#find-by-name-and-index-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/find-by-name-and-index-node.md#find-by-name-and-index-node-output)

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
