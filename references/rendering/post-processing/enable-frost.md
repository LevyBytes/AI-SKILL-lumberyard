# Enable Frost: Enable Frost, Inputs, Outputs

<a id="source-enable-frost"></a> <a id="source-enable-frost-1"></a> <a id="source-inputs-4"></a> <a id="source-outputs-4"></a>

Puts patches of frost onto the screen.

For turning the effect off, refer to [Disable Frost](disable-frost.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-frost-node.md#enable-frost-note-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-frost-node.md#enable-frost-node-output)

(Figure: enablefrost, enablefrostnode)

**Example**

(Figure: Use the Enable Frost node to enable frost on the screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Amount of frost. Default value: `0` |
| Center Amount | Number | Amount of frost at the center of the screen. Default value: `1` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
