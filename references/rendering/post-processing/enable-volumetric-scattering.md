# Enable Volumetric Scattering: Enable Volumetric Scattering, Inputs, Outputs

<a id="source-enable-volumetric-scattering"></a> <a id="source-enable-volumetric-scattering-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Introduces a volumetric effect for re-creating fog, snow, and similar conditions. Because you control the color, speed, and amount per effect, a range of settings such as lava becomes possible.

**Note**
Be aware that this effect is costly to performance and may drag down the frame rate.

For turning the effect off, refer to [Disable Volumetric Scattering](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/disable-volumetric-scattering-node.md).

**Contents**
+ [Inputs](enable-volumetric-scattering.md)
+ [Outputs](enable-volumetric-scattering.md)

(Figure: enablevolumetricscatttering, enablevolumetricscatteringnode)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Sets volumetric scattering amount. Default value: `1` |
| Tiling | Number | Sets volumetric scattering tiling. Default value: `1` |
| Speed | Number | Sets volumetric scattering animation speed. Default value: `1` |
| Color | Color | Sets volumetric scattering color tint. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
