# Find Sub\-Material: Find Sub\-Material, Find Sub-Material, Inputs, Outputs

<a id="source-find-sub-material"></a> <a id="source-find-sub-material-1"></a> <a id="source-inputs-1"></a> <a id="source-outputs-1"></a>

Locates and returns the submaterial that matches the given name and submaterial ID.

Lumberyard supports two kinds of material asset:
+ Materials – A simple single item standing for one material.
+ Multimaterials – A material holding several submaterials within it.

Reach for the **Find Sub-Material** node when you need a submaterial tucked inside a multimaterial. To get at it, supply the multimaterial's name plus the ID of one of its submaterials. Material IDs run across the count of available submaterials — so a multimaterial with five submaterials lets you pass anything from `1` to`5`.

When you're after a single material instead, use the **[Find by Name](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-find-by-name-node.md)** node.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-find-sub-material-node.md#script-canvas-find-sub-material-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-find-sub-material-node.md#script-canvas-find-sub-material-node-output)

Illustration: findsubmaterial, findsubmaterial, findsubmaterialnode, findchildmaterial ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-find-sub-material-node.md)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Fires the node. |
| Material Name | String | Path name of the material you're after, which has to be a multimaterial. See [Finding the Material Name](finding-the-material-name.md) for more. |
| Material ID | Number | The submaterial's ID within the multimaterial. Numbering begins at 1. |
| Should Load | Boolean | When true, loads the submaterial if it isn't already on hand. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the node wraps up. |
| Material | Material | The submaterial located. Hands back Invalid when no submaterial turns up. |
