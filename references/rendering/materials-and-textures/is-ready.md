# Is Ready: Is Ready, Inputs, Outputs

<a id="source-is-ready"></a> <a id="source-is-ready-1"></a> <a id="source-inputs-11"></a> <a id="source-outputs-11"></a>

Reports whether the material owner has finished loading its assets and the material is now ready.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-is-material-owner-ready.md#material-owner-is-material-owner-ready-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-is-material-owner-ready.md#material-owner-is-material-owner-ready-output)

Illustration: isreadynode, isready ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-is-material-owner-ready.md)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component attaches the current script. You can also specify another entity. For more information, see [Setting Entity Targets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-referencing-entities.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Boolean | Boolean | Indicates whether the material owner is ready, so that request functions can be called. |
