# Volumetric Fog: Volumetric Fog

<a id="source-volumetric-fog"></a> <a id="source-volumetric-fog-1"></a>

For volumetric fog, volume textures act as a view-frustum-shaped [voxel] buffer that holds the incoming light and its properties. It handles regular lights and sunlight with dynamic shadows, environment probes, and ambient light, and it lets fog density vary as well. On top of that, it applies volumetric fog correctly across both opaque and transparent materials.

**Example**
Here, volumetric fog has been switched off.

Illustration: Volumetric fog disabled ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-fog-volumetric.md)).

**Example**
Here, volumetric fog has been switched on.

Illustration: Volumetric fog enabled ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-fog-volumetric.md)).

To produce fog effects, attach the **Fog Volume** component to an entity. For more information, see the **[Fog Volume](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-fog-volume.md)** component.

How light components play into volumetric fog is up to you. For more information, see [Light Component Fog Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-fog-volume.md#fog-component-light-property).

You can also drop a particle emitter into your level with the **Particle Editor** to thicken the fog over an area. For more information, see the **Volume Fog** and **Volume Thickness** parameters for the **Advanced Attribute** in the [Particles Attributes Reference](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-editor-reference.md).

For localized patches of nonvolumetric fog, see [Using Fog Volumes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/weather-fog-volumes.md).

**Topics**
+ [Best Practices for Volumetric Fog](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-fog-volumetric-bp.md)
+ [Setting Global (Time of Day) Volumetric Fog](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-fog-volumetric-global.md)
+ [Console Variables for Volumetric Fog](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-fog-volumetric-console-variables.md)
