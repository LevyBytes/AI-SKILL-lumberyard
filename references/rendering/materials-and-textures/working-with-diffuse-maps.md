# Working with Diffuse Maps: Working with Diffuse Maps, Diffuse Mapping Best Practices

<a id="source-working-with-diffuse-maps"></a> <a id="source-working-with-diffuse-maps-1"></a> <a id="source-diffuse-mapping-best-practices"></a>

As light reaches a surface it parts into two paths: a portion bounces off the surface at once, while the remainder penetrates the surface and refracts. That refracted light may be absorbed or scattered below the surface and then leave again at a new angle. This absorbed, refracted light is what gives an object its diffuse color.

The diffuse color sets how bright a surface reads when a white light source at full 100% intensity hits it directly. In physical terms, it states what fraction of each RGB component survives absorption as light scatters beneath the surface.

Mapping a texture to the diffuse color is much like laying an image across the object's surface. If you want a wall object made of brick, for instance, you'd pick an image file showing a brick photograph. Every object always needs a diffuse map.

The diffuse map shouldn't carry any lighting, shading, or shadow information, since Lumberyard adds all of that dynamically. Pre-baked ambient occlusion (AO) is occasionally needed, and it goes into a dedicated AO map within the diffuse channel of the Detail Map. See [Working with Detail Maps](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-detail-intro.md) for more.

You can pair diffuse maps with other texture maps, like ambient occlusion maps and cavity maps, to add more definition.

### Diffuse Mapping Best Practices
+ Steer clear of textures so light or so dark that they demand heavy color compensation.
+ Give metal objects a black diffuse color, though rusty metal does call for a bit of diffuse color.
+ Darken cracks and holes by painting them or using occlusion mapping.
+ Use crisp colors and contrast to mark out shape variations and break up the image.
+ Build UV maps that strike a fair balance between using space well and avoiding stretching.
