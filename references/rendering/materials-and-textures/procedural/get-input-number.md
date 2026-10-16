# Get Input Number: Get Input Number, Inputs, Outputs

<a id="source-get-input-number"></a> <a id="source-get-input-number-1"></a> <a id="source-inputs-1"></a> <a id="source-outputs-1"></a>

Hands back an input parameter's value as a number. Reach for this node when the substance data type is `Float1` or `Integer1`.

**Note**
This node accepts every substance data type — `Float1` through `Float4` and `Integer1` through `Integer4`. Where the dimensions don't line up, however, the input parameter's surplus dimensions are dropped.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-number-node.md#get-input-number-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-number-node.md#get-input-number-node-output)

Illustration: GetInputNumber gets the numeric value for a procedural material's parameter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-number-node.md)).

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
| Number | Number | The value of the specified input parameter.  Returns `0` if the value can't be found. |
