# Set Param Number

<a id="source-set-param-number-set-param-vector3-set-param-vector4-finding-the-material-parameter-name-"></a> <a id="source-overview"></a> <a id="source-set-param-number"></a> <a id="source-set-param-number-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a> <a id="source-set-param-number-2"></a> <a id="source-inputs-1"></a> <a id="source-outputs-1"></a>

Writes a new value into a material's numeric parameter for the entity you name.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-number.md#material-owner-set-param-number-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-number.md#material-owner-set-param-number-output)

Illustration: setparamnumber, setparamnumbernode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to update. For more information, see [Finding the Material Parameter Name](finding-the-material-parameter-name.md). |
| Number | Number | The new value to apply. |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

### Set Param Number

Assigns a number value to a material parameter.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-material-set-param-number-node.md#script-canvas-material-set-param-number-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-material-set-param-number-node.md#script-canvas-material-set-param-number-node-output)

Illustration: setparamnumbernode, setparamnumber ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Kicks off the node. |
| Material | Material | The material under modification. |
| Param Name | String | Name of the material parameter being set. See [Finding the Material Parameter Name](finding-the-material-parameter-name.md) for more. |
| Number | Number | The value to put in place. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires when the node has finished |
