# Get Param Number: Get Param Number, Inputs, Outputs

<a id="source-get-param-number"></a> <a id="source-get-param-number-1"></a> <a id="source-inputs-3"></a> <a id="source-outputs-3"></a> <a id="source-get-param-number-2"></a> <a id="source-inputs-4"></a> <a id="source-outputs-4"></a>

Hands back a material parameter expressed as a numeric value.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-get-param-number-node.md#material-get-param-number-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-get-param-number-node.md#material-get-param-number-node-output)

Illustration: getparamnumber, getparamnumbernode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material | Material | The material to query. |
| Param Name | String | The name of the material parameter to return. For more information, see [Finding the Material Parameter Name](finding-the-material-parameter-name.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Number | Number | The queried value. If the parameter is not found, the value is 0. |

### Get Param Number

Hands back the value of a material's numeric parameter for the entity you name.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-get-param-number-node.md#material-owner-get-param-number-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-get-param-number-node.md#material-owner-get-param-number-node-output)

Illustration: getparamnumbernode, getparamnumber ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component attaches the current script. You can also select another entity. For more information, see [Setting Entity Targets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to query. For more information, see [Finding the Material Parameter Name](finding-the-material-parameter-name.md). |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Number | Number | The queried value. If the parameter is not found, the value is 0. |
