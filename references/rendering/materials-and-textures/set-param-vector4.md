# Set Param Vector4: Set Param Vector4, Inputs, Outputs

<a id="source-set-param-vector4"></a> <a id="source-set-param-vector4-1"></a> <a id="source-inputs-4"></a> <a id="source-outputs-4"></a> <a id="source-set-param-vector4-2"></a> <a id="source-inputs-5"></a> <a id="source-outputs-5"></a>

Writes a new value into a material's **Vector4** parameter for the entity you name.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-vector4.md#material-owner-set-param-vector4-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-vector4.md#material-owner-set-param-vector4-output)

Illustration: setparamvector4, setparamvector4node ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to update. For more information, see [Finding the Material Parameter Name](finding-the-material-parameter-name.md). |
| Vector4 | Vector4 | The new value to apply. |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

### Set Param Vector4

Writes a **Vector4** onto one of a material's parameters.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-material-set-param-vector4-node.md#script-canvas-material-set-param-vector4-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-material-set-param-vector4-node.md#script-canvas-material-set-param-vector4-node-output)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Fires the node. |
| Material | Material | Which material gets changed. |
| Param Name | String | Identifies the material parameter you intend to write.  See [Finding the Material Parameter Name](finding-the-material-parameter-name.md) for details. |
| Vector4 | Vector4 | The value that gets assigned. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the node completes. |
