# Get Input Color: Get Input Color, Inputs, Outputs

<a id="source-get-input-color"></a> <a id="source-get-input-color-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Hands back an input parameter's value as a color. Every channel, the alpha included, is treated as floating point. Reach for this node when the substance data type is `Float4`.

**Note**
This node accepts every substance data type — `Float1` through `Float4` and `Integer1` through `Integer4`. When the input parameter carries fewer dimensions, though, the missing ones come back set to `0`.
No range conversion happens here. If, say, an `Integer4` substance data type holds (`255`, `0`, `0`, `255`), it returns as (`255.0`, `0.0`, `0.0`, `255.0`) — beyond the usual `0.0`-to-`1.0` span of a color value.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-color-node.md#get-input-color-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-color-node.md#get-input-color-node-output)

Illustration: GetInputColor gets the color value for a procedural material's parameter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-color-node.md)).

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
| Color | Color | The value of the specified input parameter.  Returns (`0.0`, `0.0`, `0.0`, `0.0`) if the value can't be found. |
