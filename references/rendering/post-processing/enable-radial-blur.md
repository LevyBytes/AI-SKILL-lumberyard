# Enable Radial Blur: Enable Radial Blur, Inputs, Outputs

<a id="source-enable-radial-blur"></a> <a id="source-enable-radial-blur-1"></a> <a id="source-inputs-6"></a> <a id="source-outputs-6"></a>

Switches on the radial blur filter centered on a chosen 2D point on the screen. Using this feature first requires the `r_MotionBlur` console variable to be enabled. See [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md) for further detail.

For turning the effect off, refer to [Disable Radial Blur](disable-radial-blur.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-radial-blur-node.md#enable-radial-blur-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-radial-blur-node.md#enable-radial-blur-node-output)

(Figure: enableradialblurnode, enableradialblur)

**Example**

(Figure: Use the Enable Radial Blur node to add blur radius on the screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Amount of blurring. Default value: `1` |
| Screen Position | Vector2 | Screen position of the center of the blur. Default value: (`0.5`, `0.5`) This is the center of the screen. |
| Radius | Number | Blurring radius. Default value: `1` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
