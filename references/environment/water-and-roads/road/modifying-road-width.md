# Road: Modifying Road Width, Setting Road Material Properties, Using Roads to Modify Terrain

<a id="source-modifying-road-width"></a> <a id="source-setting-road-material-properties"></a> <a id="source-using-roads-to-modify-terrain"></a>

To change the road's width, adjust its **Global width** property. Changing that property affects every point on the road at once.

When you need finer control, tune individual points through the **Per-Vertex Width Modifiers** property.

Illustration: Per-Vertex Width Modifications with four Elements ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).

**To adjust the width of individual points**
+ Within the **Road** component properties, type a positive or negative number into the property you want to change.

A negative number is subtracted from the **Global width** property, while a positive one is added to it. Setting `0` keeps that point at the global width.
**Example**

This road has a global width of `2`, and the chosen point's width is set to `5`, giving the point a total width of `7`.
Illustration: Road with one vertex widened ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).

### Setting Road Material Properties

Because roads are [Decals](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-decal.md) laid along a spline, setting up a road material works much like setting up a decal material.

A road material has to use the [Illum Shader](../../../rendering/shaders/illum-shader/shader-parameters.md), and it should also switch on the **Decal** and **Vertex Colors** parameters under **Shader Generation Params**.

**To open the **Material Editor****

1. Within Lumberyard Editor, choose **Tools**, **Material Editor**, or press **M**.

1. Pick the road material, expand **Shader Generation Params**, and select the parameters below:
****Vertex Colors****
Turns on a blend fadeout at each end of the road. The fadeout runs from 100% to 0% across the length of the final step, and neither the textures nor the alpha channel affect it.
****Decal****
Turns on alpha blending along the road's sides, drawn from the diffuse texture's alpha channel.

Illustration: Road with one vertex widened. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).

**Example**
**Vertex Colors** is on in the left image and off in the right image.

Illustration: Road with Vertex Color enabled and disabled. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).

### Using Roads to Modify Terrain

Roads can also be used to reshape the terrain.

**To modify the terrain with roads**

1. [Create a road.](properties.md)

1. Shape the road by moving its individual vertices. For more information, see [Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md).

1. Within the **Road** component's properties, under **Terrain Editing**, set the **Border width**. That parameter controls how wide the slope at the road's edges is.

1. Click **Align heightmap**.

**Example**
This image shows a road that has been built and shaped but not yet aligned.

Illustration: Road not yet aligned with terrain. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).

**Example**
This image shows the road and terrain once aligned with a **Border width** of `5`.

Illustration: Road aligned with terrain with Border width of 5. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).

**Example**
This image shows the road and terrain once aligned with a **Border width** of `20`.

Illustration: Road aligned with terrain with Border width of 5. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).


Prerequisites: [owning Road context](properties.md).
