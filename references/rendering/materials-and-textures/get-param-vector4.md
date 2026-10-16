# Get Param Vector4: Get Param Vector4, Inputs, Outputs

<a id="source-get-param-vector4"></a> <a id="source-get-param-vector4-1"></a> <a id="source-inputs-9"></a> <a id="source-outputs-9"></a> <a id="source-get-param-vector4-2"></a> <a id="source-inputs-10"></a> <a id="source-outputs-10"></a>

Hands back the value of a material's **Vector4** parameter for the entity you name.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-get-param-vector4-node.md#material-owner-get-param-vector4-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-get-param-vector4-node.md#material-owner-get-param-vector4-node-output)

Illustration: getparamvector4node, getparamvector4 ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to query. For more information, see [Finding the Material Parameter Name](finding-the-material-parameter-name.md). |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Vector4 | Vector4 | The queried value. If the parameter is not found, the value is (0, 0, 0, 0). |

### Get Param Vector4

Hands back a material parameter as a **Vector4** value.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-material-get-vector4-param-node.md#script-canvas-material-get-vector4-param-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-material-get-vector4-param-node.md#script-canvas-material-get-vector4-param-node-output)

Illustration: getparamvector4, getparamvector4node ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Fires the node. |
| Material | Material | The material being queried. |
| Param Name | String | Name of the material parameter to read back. See [Finding the Material Parameter Name](finding-the-material-parameter-name.md) for more. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the node wraps up. |
| Vector4 | Vector4 | The value read back. Should the parameter be missing, it comes out as (0, 0, 0, 0). |
