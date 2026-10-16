# Enable Sharpen: Enable Sharpen, Inputs, Outputs

<a id="source-enable-sharpen"></a> <a id="source-enable-sharpen-1"></a> <a id="source-inputs-8"></a> <a id="source-outputs-8"></a>

Puts a sharpen filter into effect. Supplying a negative value blurs the screen instead.

For turning the effect off, refer to [Disable Sharpen](disable-sharpen.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-sharpen-node.md#enable-sharpen-note-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-sharpen-node.md#enable-sharpen-node-output)

(Figure: enablesharpennode, enablesharpen)

**Example**

(Figure: Use the Enable Sharpen node to sharpen the game details.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Amount of sharpening. Default value: `1` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
