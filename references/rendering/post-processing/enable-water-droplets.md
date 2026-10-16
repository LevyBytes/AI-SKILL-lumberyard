# Enable Water Droplets: Enable Water Droplets, Inputs, Outputs

<a id="source-enable-water-droplets"></a> <a id="source-enable-water-droplets-1"></a> <a id="source-inputs-10"></a> <a id="source-outputs-10"></a>

Puts a water effect on the screen that seems to come from different sources. Where the **[Enable Rain Drops](enable-rain-drops.md)** node falls short, this one models a splash of water tossed against the screen — handy, for instance, as the camera emerges from water.

For turning the effect off, refer to [Disable Water Droplets](disable-water-droplets.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-water-droplets-node.md#enable-water-droplets-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-water-droplets-node.md#enable-water-droplets-node-output)

(Figure: enablewaterdropletsnode, enablewaterdroplets)

**Example**

(Figure: Use the Enable Water Droplets node to have water wash down the screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Amount of water.Default value: `5` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the effect starts. |
