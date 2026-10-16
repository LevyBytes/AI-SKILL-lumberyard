# Enable Effect Group: Enable Effect Group, Inputs, Outputs

<a id="source-enable-effect-group"></a> <a id="source-enable-effect-group-1"></a> <a id="source-inputs-3"></a> <a id="source-outputs-3"></a>

Switches on a particular set of effect settings that live in an `xml` file.

**Note**
Effect group `xml` files that carry the **fadeDistance** parameter require the **[Apply Effect Group At Position](apply-effect-group-at-position.md)** node.

For turning the effect off, refer to [Disable Effect Group](disable-effect-group.md).

To read more about effect group files, see [Customizing Post-Processing Effects](customizing-post-processing-effects.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-effect-group-node.md#enable-effect-group-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-effect-group-node.md#enable-effect-group-node-output)

(Figure: enableeffectgroup, enableeffectgroupnode)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node |
| Group Name | String | Relative path to the effect group xml file. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the effect starts. |
