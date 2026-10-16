# Get Enabled: Get Enabled, Inputs, Outputs

<a id="source-get-enabled"></a> <a id="source-get-enabled-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Reports whether the **[High Quality Shadow](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-high-quality-shadow.md)** component on an entity is turned on.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/high-quality-shadow-get-enabled.md#high-quality-shadow-get-enabled-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/high-quality-shadow-get-enabled.md#high-quality-shadow-get-enabled-output)

![getenabled, highqualityshadow, highqualityshadownode]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | Points at the particular entity that fires the events. Out of the box it points at **Self** — the entity onto which the **[Script Canvas](../../scripting/script-canvas/script-canvas.md)** component has attached the running script.  Picking a different entity is also allowed. See [Setting Entity Targets](../../scripting/script-canvas/setting-entity-targets.md) for details. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Enabled | Event | Returns true if the [Script Canvas](../../scripting/script-canvas/script-canvas.md) component is enabled. |
