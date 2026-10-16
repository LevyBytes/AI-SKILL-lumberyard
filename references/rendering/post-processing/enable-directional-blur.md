# Enable Directional Blur: Enable Directional Blur, Inputs, Outputs

<a id="source-enable-directional-blur"></a> <a id="source-enable-directional-blur-1"></a> <a id="source-inputs-2"></a> <a id="source-outputs-2"></a>

Puts a directional blur filter into effect. Switching on this node first requires the `r_MotionBlur` console variable to be enabled. See [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md) for further detail.

For turning the effect off, refer to [Disable Directional Blur](disable-directional-blur.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-directional-blur-node.md#enable-directional-blur-note-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-directional-blur-node.md#enable-directional-blur-node-output)

(Figure: enabledirectionalblur, directionalblurnode)

**Example**

(Figure: Use the Enable Directional Blur node to enable blur effects at a specific angle on the screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Direction | Vector2 | Indicates the direction and strength of the blur, in the screen space. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
