# Enable Rain Drops: Enable Rain Drops, Inputs, Outputs

<a id="source-enable-rain-drops"></a> <a id="source-enable-rain-drops-1"></a> <a id="source-inputs-7"></a> <a id="source-outputs-7"></a>

Puts raindrops onto the screen.

For turning the effect off, refer to [Disable Rain Drops](disable-rain-drops.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-rain-drops-node.md#enable-rain-drops-note-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-rain-drops-node.md#enable-rain-drops-node-output)

(Figure: enableraindrops, enableraindropsnode)

**Example**

(Figure: Use the Enable Rain Drops node to enable raindrops falling on the screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Enables raindrops. A value of `0` disables raindrops. Default value: `1` |
| Spaw Time Distance | Number | Sets the spawn time distance for the raindrops.  Default value: `0.35` For example, a value of `0.35` means the node waits at least `0.35` seconds between drops. |
| Size | Number | Specifies the raindrop size. Default value: `5.0` |
| Size Variation | Number | Sets raindrops variation. Default value: `2.5` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
