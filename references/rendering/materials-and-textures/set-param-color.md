# Set Param Color: Set Param Color, Inputs, Outputs

<a id="source-set-param-color"></a> <a id="source-set-param-color-1"></a> <a id="source-inputs-14"></a> <a id="source-outputs-14"></a> <a id="source-set-param-color-2"></a> <a id="source-inputs-15"></a> <a id="source-outputs-15"></a>

Writes a new value into a material's color parameter for the entity you name.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-color.md#material-owner-set-param-color-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-color.md#material-owner-set-param-color-output)

Illustration: setparamcolornode, setparamcolor ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to update. For more information, see [Finding the Material Parameter Name](finding-the-material-parameter-name.md). |
| Color | Color | The new value to apply. |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

### Set Param Color

Assigns a color value to a material parameter.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-material-set-param-color-node.md#script-canvas-material-set-param-color-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-material-set-param-color-node.md#script-canvas-material-set-param-color-node-output)

Illustration: setparamcolor, setparamcolornode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Fires the node. |
| Material | Material | The material being changed. |
| Param Name | String | Name of the material parameter you're setting. See [Finding the Material Parameter Name](finding-the-material-parameter-name.md) for more. |
| Color | Color | The value to write in. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the node wraps up. |
