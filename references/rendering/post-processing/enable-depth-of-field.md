# Enable Depth of Field: Enable Depth of Field, Inputs, Outputs

<a id="source-enable-depth-of-field"></a> <a id="source-enable-depth-of-field-1"></a> <a id="source-inputs-1"></a> <a id="source-outputs-1"></a>

Sets up the depth of field (DOF) effect, letting you govern distance, range, and amount. Reach for this node to lend scenes realism by mimicking how an actual camera behaves. A broad depth of field keeps the whole scene in focus, while a shallow one sharpens only objects sitting at a particular distance from the camera.

For turning the effect off, refer to [Disable Depth of Field](disable-depth-of-field.md).

Depth of field can also be applied from the Track View. See [Adding a Depth of Field Node](../../cinematics/adding-a-depth-of-field-node.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-depth-of-field-node.md#enable-depth-of-field-note-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-depth-of-field-node.md#enable-depth-of-field-node-output)

(Figure: enabledepthoffieldnode, enabledepthoffield)

**Example**

(Figure: Use the Enable Depth of Field node to simulate focusing like a camera.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Focus Distance | Number | Distance the focus is from the camera. Positive values are in front of the camera while negative values are behind the camera. |
| Focus Range | Number | Distance toward and away from the camera until maximum blurriness is reached. |
| Blur Amount | Number | Maximum blurriness value. |
| CoC Scale | Number | Sets the circle of confusion scale when a cone of light in a specific area appears unfocused or blurry. For example, a cone of light from a lens focuses on a specific point, but the light does not appear in perfect focus.   This is also known as the blur circle of a blur spot. |
| Center Weight | Number | Sets the central samples weight. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
