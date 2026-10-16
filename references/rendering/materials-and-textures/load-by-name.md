# Load by Name: Load by Name, Inputs, Outputs

<a id="source-load-by-name"></a> <a id="source-load-by-name-1"></a> <a id="source-inputs-7"></a> <a id="source-outputs-7"></a>

Locates and hands back the material whose name you give, loading it first if it isn't already in memory.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-load-by-name-node.md#material-load-by-name-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-load-by-name-node.md#material-load-by-name-node-output)

Illustration: loadbynamenode, loadbyname ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-load-by-name-node.md)).

There are times you'll want to hold onto the material for use later on. See **[Material Variables](material-variables.md)** for details.

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material Name | String | The path name of a material to find and load. For more information, see [Finding the Material Name](finding-the-material-name.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Material | Material | The material that was found. Returns Invalid if the material is not found. |
