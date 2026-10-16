# Enable Ghosting: Enable Ghosting, Inputs, Outputs

<a id="source-enable-ghosting"></a> <a id="source-enable-ghosting-1"></a> <a id="source-inputs-5"></a> <a id="source-outputs-5"></a>

Adds a ghosting effect, layering and blurring earlier frames over one another.

For turning the effect off, refer to [Disable Ghosting](disable-ghosting.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-ghosting-node.md#enable-ghosting-note-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-ghosting-node.md#enable-ghosting-node-output)

(Figure: enableghosting, enableghostingnode)

**Example**

(Figure: Use the Enable Ghosting node to add blurriness as you move the camera.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Strength of the ghosting effect. Default value: `0` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
