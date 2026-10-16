# Get Input String: Get Input String, Inputs, Outputs

<a id="source-get-input-string"></a> <a id="source-get-input-string-1"></a> <a id="source-inputs-2"></a> <a id="source-outputs-2"></a>

Hands back an input parameter's value either as a string or as an image.

When the input parameter is a `string` type, the node hands back the text value; when it's an `image` type, the node hands back the path name of the image file.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-string-node.md#get-input-string-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-string-node.md#get-input-string-node-output)

Illustration: GetInputString gets the string value for a procedural material's parameter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-input-string-node.md)).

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
| String | String | The value of the specified input parameter. |
