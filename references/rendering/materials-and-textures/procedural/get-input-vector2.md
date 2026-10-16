# Get Input Vector2: Get Input Vector2, Inputs, Outputs

<a id="source-get-input-vector2"></a> <a id="source-get-input-vector2-1"></a> <a id="source-inputs-3"></a> <a id="source-outputs-3"></a>

Hands back an input parameter's value as a Vector2. Reach for this node when the substance data type is `Float2` or `Integer2`.

**Note**
This node accepts every substance data type — `Float1` through `Float4` and `Integer1` through `Integer4`. Should the input parameter carry fewer dimensions, the missing ones come back set to `0`; should it carry more, the extras are dropped.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-vector2-node.md#get-input-vector2-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-vector2-node.md#get-input-vector2-node-output)

Illustration: GetInputVector2 gets the Vector2 value for a procedural material's parameter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-vector2-node.md)).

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
| Vector2 | Vector2 | The value of the specified input parameter.  Returns `0` if the value can't be found. |
