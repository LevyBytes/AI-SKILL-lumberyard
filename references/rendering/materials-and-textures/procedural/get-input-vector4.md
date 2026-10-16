# Get Input Vector4: Get Input Vector4, Inputs, Outputs

<a id="source-get-input-vector4"></a> <a id="source-get-input-vector4-1"></a> <a id="source-inputs-5"></a> <a id="source-outputs-5"></a>

Hands back an input parameter's value packaged as a Vector4. Pair this node with the `Float4` and `Integer4` substance data types.

**Note**
Every substance data type works here too — `Float1` through `Float4` and `Integer1` through `Integer4`. When the input parameter carries fewer dimensions than requested, the remaining dimensions come back set to `0`.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-vector4-node.md#get-input-vector4-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-vector4-node.md#get-input-vector4-node-output)

![GetInputVector4 gets the Vector4 value for a procedural material's parameter.]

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
| Vector4 | Vector4 | The value of the specified input parameter. Returns `0` if the value can't be found. |
