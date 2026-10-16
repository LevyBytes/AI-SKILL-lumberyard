# Clone: Clone, Inputs, Outputs

<a id="source-clone"></a> <a id="source-clone-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Produces a duplicate of the material you specify. That material has to be in memory already for the node to locate it; when it can't be found, the node returns `Invalid`.

Illustration: materialclone, clonematerial, materialclonenode, clonematerialnode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-clone-node.md)).

There are times you'll want to hold onto the material for use later on. See **[Material Variables](material-variables.md)** for details.

**Warning**
Avoid firing this node every frame. A fresh copy of the material is made each time the **In** event arrives.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-clone-node.md#material-clone-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-clone-node.md#material-clone-node-output)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material | Material | The material to be cloned. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Material | Material | The cloned material. |
