# Get Input Vector3: Get Input Vector3, Inputs, Outputs

<a id="source-get-input-vector3"></a> <a id="source-get-input-vector3-1"></a> <a id="source-inputs-4"></a> <a id="source-outputs-4"></a>

Hands back an input parameter's value as a Vector3. Reach for this node when the substance data type is `Float3` or `Integer3`.

**Note**
This node accepts every substance data type — `Float1` through `Float4` and `Integer1` through `Integer4`. Should the input parameter carry fewer dimensions, the missing ones come back set to `0`; should it carry more, the extras are dropped.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-vector3-node.md#get-input-vector3-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-vector3-node.md#get-input-vector3-node-output)

Illustration: GetInputVector3 gets the Vector3 value for a procedural material's parameter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-vector3-node.md)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to query. |
| Input Name | String | The name of the input parameter to return. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Vector3 | Vector3 | The value of the specified input parameter.  Returns `0` if the value can't be found. |
