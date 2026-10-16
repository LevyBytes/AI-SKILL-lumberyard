# Common\.Cloud Shader: Common\.Cloud Shader, Common.Cloud Shader, Shader Parameters

<a id="source-commoncloud-shader"></a> <a id="source-commoncloud-shader-1"></a> <a id="source-shader-parameters"></a>

Only [common clouds](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md) make use of the Common.Cloud shader. It applies per-vertex gradient lighting, factoring in where the sun, the cloud, and the viewer sit. The gradient lighting blends from a bright color, derived from the HDR Sun color multiplier, to a dark color, derived from the HDR Sky color multiplier. On top of that, rim lighting is added per pixel so the light scattering shows through when you look at clouds backlit by the sun.

To fade in and out smoothly at the near and far clipping planes, common clouds rely on soft clipping. That keeps distant rendering artifacts away and stops flickering as cloud particles cross into and out of the view cone close to the camera during a flythrough. Clouds also blend gently against solid scene geometry.

For this shader, the default **Diffuse** texture map is `cumulus_01.dds`, which holds images of cloud particles.

Illustration: Default diffuse texture map for the common cloud shader ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-common-cloud.md)).

Illustration: Example image of default diffuse texture map for the common cloud shader. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-common-cloud.md)).

### Shader Parameters

**CloudAngularAtten**
Sets the rim-lighting angular attenuation factor. As the value drops, the rim-lighting effect on clouds that (partly) sit in front of the sun spreads out more from the viewer's vantage point.
Valid values: `1` to `100`
Default value: `30`

**Example**
The examples below show a cloud at angular attenuation `20` and `100`.

Illustration: Example clouds with angular attenuation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-common-cloud.md)).

**CloudBacklightingScale**
Sets the scaling applied to rim lighting. Raising the value makes cloud edges glow more.
Valid values: `0` to `5`
Default value: `1`

**Example**
The examples below show a cloud at backlighting scale `0` and `5`.

Illustration: Example clouds with backlighting. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-common-cloud.md)).

**CloudOutlineSlope**
Sets the slope of the ramp function that fades rim lighting in. Larger values make the transitions sharper.
Valid values: `0` to `20`
Default value: `1`

**Example**
The examples below show a cloud at outline slope `0` and `20`.

Illustration: Example clouds with the cloud outline slope. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-common-cloud.md)).

**CloudOutlineThreshold**
Sets the cloud opacity threshold under which rim lighting kicks in. Raising the threshold pushes the rim lighting further inward.
Valid values: `0.0` to `1.0`
Default value: `0.4`

**Example**
The examples below show a cloud at outline threshold `0.0` and `1.0`.

Illustration: Example clouds with the cloud outline threshold. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-common-cloud.md)).

**HDRBrightnessAdjust**
Governs how bright clouds appear in high dynamic range (HDR) image format compared with low dynamic range (LDR) image format.
Default value: `1`
