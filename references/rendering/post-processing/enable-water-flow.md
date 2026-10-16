# Enable Water Flow: Enable Water Flow, Inputs, Outputs

<a id="source-enable-water-flow"></a> <a id="source-enable-water-flow-1"></a> <a id="source-inputs-11"></a> <a id="source-outputs-11"></a>

Renders water streaming down the whole screen. It fits scenarios where the player stands beneath running water, like a waterfall.

For turning the effect off, refer to [Disable Water Flow](disable-water-flow.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-water-flow-node.md#enable-water-flow-note-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-water-flow-node.md#enable-water-flow-node-output)

(Figure: enablewaterflow, enablewaterflownode)

**Example**

(Figure: Use the Enable Water Flow node to simulate waterfall effects on the screen .)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Amount of water. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
