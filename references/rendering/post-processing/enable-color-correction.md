# Enable Color Correction

<a id="source-enable-color-correction-enable-depth-of-field-enable-directional-blur-enable-effect-group-"></a> <a id="source-overview"></a> <a id="source-enable-color-correction"></a> <a id="source-enable-color-correction-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Applies color correction settings. Through this node you can dial in a scene's CMYK, brightness, contrast, saturation, and hue. Since most color correction properties don't update smoothly, masking any heavier color correction shifts behind cuts or scene fades is a good idea.

Color correction can also be applied from the Track View. See [Color Correction Node](../../cinematics/color-correction-node.md).

For turning the effect off, refer to [Disable Color Correction](disable-color-correction.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-color-correction-node.md#enable-color-correction-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-color-correction-node.md#enable-color-correction-node-output)

(Figure: enableeffectcorrection)

**Example**
Here, **Saturation** is set to `2.0`.

(Figure: Use the Enable Color Correction node to change colors for your screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Cyan | Number | Adjusts cyan to enhance the color of the scene. |
| Magenta | Number | Adjusts magenta to enhance color of the scene. |
| Yellow | Number | Adjusts yellow to enhance color of the scene. |
| Luminance | Number | Adjusts luminance to enhance the color of the scene. |
| Brightness | Number | Adjusts brightness to enhance light and darkness of the scene. |
| Contrast | Number | Adjusts contrast to enhance the bias of highlights and shadows of the scene. |
| Saturation | Number | Adjusts saturation to enhance the color intensity of the scene. |
| Hue | Number | Adjusts hue to enhance the color globally. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
