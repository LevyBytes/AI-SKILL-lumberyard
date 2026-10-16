# Disable Effect Group: Disable Effect Group, Inputs, Outputs

<a id="source-disable-effect-group"></a> <a id="source-disable-effect-group-1"></a> <a id="source-inputs-4"></a> <a id="source-outputs-4"></a>

Switches off a particular group of effect settings that had been turned on with the **[Enable Effect Group](enable-effect-group.md)** node. The **Group Name** has to be the same name you gave in the **[Enable Effect Group](enable-effect-group.md)** node.

For more on effect group files, see [Customizing Post-Processing Effects](customizing-post-processing-effects.md).

Illustration: disableeffectgroupnode, disableeffectgroup ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/disable-effect-group-node.md)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Group Name | String | Relative path to the effect group xml file. |

### Outputs

**Outputs**

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the effect is disabled. |
