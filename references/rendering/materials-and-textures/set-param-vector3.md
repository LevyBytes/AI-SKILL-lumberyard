# Set Param Vector3: Set Param Vector3, Inputs, Outputs

<a id="source-set-param-vector3"></a> <a id="source-set-param-vector3-1"></a> <a id="source-inputs-2"></a> <a id="source-outputs-2"></a> <a id="source-set-param-vector3-2"></a> <a id="source-inputs-3"></a> <a id="source-outputs-3"></a>

Writes a new value into a material's **Vector3** parameter for the entity you name.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-vector3.md#material-owner-set-param-vector3-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-vector3.md#material-owner-set-param-vector3-output)

Illustration: setparamvector3, setparamvector3node ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to update. For more information, see [Finding the Material Parameter Name](finding-the-material-parameter-name.md). |
| Vector3 | Vector3 | The new value to apply. |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

### Set Param Vector3

Assigns a **Vector3** value to a material parameter.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-material-set-param-vector3-node.md#script-canvas-material-set-param-vector3-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-material-set-param-vector3-node.md#script-canvas-material-set-param-vector3-node-output)

Illustration: set param vector3, setparamvector3 ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Kicks off the node. |
| Material | Material | The material under modification. |
| Param Name | String | Name of the material parameter being set. See [Finding the Material Parameter Name](finding-the-material-parameter-name.md) for more. |
| Vector3 | Vector3 | The value to put in place. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the node wraps up. |
