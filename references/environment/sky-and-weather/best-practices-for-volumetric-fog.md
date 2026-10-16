# Best Practices for Volumetric Fog: Best Practices for Volumetric Fog

<a id="source-best-practices-for-volumetric-fog"></a> <a id="source-best-practices-for-volumetric-fog-1"></a>

Keep the recommendations below in mind when working with volumetric fog.
+ Attach a **[Fog Volume](fog-volume/properties.md)** and a **[Box Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)** component to the entity.
+ Set the `r_DeferredShadingTiled` console variable to a value greater than 0. The recommended value is `1` to `2`. This is required to use volumetric fog. For more information, see [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md).
+ Leave the **Ramp Start** and **Ramp End** parameters in the **Time of Day** editor at their defaults to head off performance trouble. For more information, see [Setting Global (Time of Day) Volumetric Fog](setting-global-time-of-day-volumetric-fog.md).
+ Within the **Time of Day Editor**, pushing the **Range** parameter to large values can trigger fog flicker and light bleeding through walls.

Tune the `r_VolumetricFogTexDepth` console variable to dial that artifact back.
**Example**

By default `r_VolumetricFogTexDepth` sits at `32` and **Range** at `64`. Should you want a wider range like **Range**=`256` while holding the same visual quality, set `r_VolumetricFogTexDepth` to `64`.

For a **Range** of `1024`, set `r_VolumetricFogTexDepth` to `128`.
