# Set Input String: Set Input String, Inputs, Outputs

<a id="source-set-input-string"></a> <a id="source-set-input-string-1"></a> <a id="source-inputs-4"></a> <a id="source-outputs-4"></a>

Assigns either a string or an image as an input parameter's value.

When the input parameter is a `string` type, this node sets the text the procedural material uses; when it's an `image` type, it sets the path name of the image file the procedural material draws on.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to modify. |
| Input Name | String | The name of the input parameter to set. |
| String | String | The new value to apply. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
