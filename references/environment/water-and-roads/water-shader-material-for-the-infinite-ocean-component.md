# Water Shader Material for the Infinite Ocean Component: Water Shader Material for the Infinite Ocean Component

<a id="source-water-shader-material-for-the-infinite-ocean-component"></a> <a id="source-water-shader-material-for-the-infinite-ocean-component-1"></a>

The **Infinite Ocean** component only works with a material built on the water shader, the default `ocean_default.mtl` file being one example. That water shader is a purpose-built shader Lumberyard reserves for drawing the ocean, layering on effects like reflection, ripple, and foam.

**Example Water Shader**
What follows shows one way to set up the water shader material inside the **Material Editor**.

Illustration: Example Infinite Ocean component with the caustic parameters. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-water-shader-material.md)).

**Note**
While configuring water materials for the ocean, switch the **Water Volume** parameter off.
While configuring water material for other water volumes like lakes and rivers, switch the **Water Volume** parameter on.

For more information, see [Water Shader](../../rendering/shaders/water-shader/overview.md).

For lakes, rivers, and other bodies of water, use the [WaterVolume Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-watervolume.md).
