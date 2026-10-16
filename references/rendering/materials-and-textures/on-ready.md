# On Ready: On Ready, Inputs, Outputs

<a id="source-on-ready"></a> <a id="source-on-ready-1"></a> <a id="source-inputs-12"></a> <a id="source-outputs-12"></a>

This node fires once the material owner has finished loading its assets. Using this event to drive the **Get Param*** and **Set Param*** nodes (for instance the **[Get Param Color](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-get-param-color-node.md)** and **[Set Param Color](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-color.md)** nodes) is recommended. If you don't, the material asset may not be ready when the script first activates. A **[Mesh](../mesh.md)** component, for example, holds off loading its mesh until at least one frame past the script's start.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-on-material-owner-ready-node.md#material-owner-on-material-owner-ready-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-on-material-owner-ready-node.md#material-owner-on-material-owner-ready-node-output)

Illustration: onmaterialownerreadynode, onmaterialownerready ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-on-material-owner-ready-node.md)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component attaches the current script.  You can also specify another entity. For more information, see [Setting Entity Targets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-referencing-entities.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the material owner's material is available for use. |
