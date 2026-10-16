# Concepts: Concepts, Materials, Textures, Shaders

<a id="source-concepts"></a> <a id="source-concepts-1"></a> <a id="source-materials"></a> <a id="source-textures"></a> <a id="source-shaders"></a>

The properties bundled into a material decide how its [surface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-surface-types.md) behaves toward physical forces, neighboring materials, and the surrounding world. Take a metal surface: it's rigid, won't break apart, throws off spark particles when shot, and rings with its own distinctive sound on impact. A grass surface behaves nothing like it — yielding, swaying in wind, kicking up blades of grass and dirt particles when struck, and producing an entirely different sound.

A material's definition also lets you adjust its transparency ([opacity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-opacity.md)) along with its [color, specular reflections, glossiness, and glow](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-color-lighting.md). Both [textures](material-texture-shader-concepts.md) and [shaders](material-texture-shader-concepts.md) count among a material's parameters.

### Textures

At heart, a texture is nothing more than a 2D image. That image file might be a digital photograph or any other picture made in Photoshop, a paint program, or some comparable tool.

Lumberyard can pull these images in from `.tif`, `.jpg`, `.png`, `.bmp`, or `.tga` formats. As you browse for them — in the **Material Editor**, say — they show up under their original extensions, yet behind the scenes they're converted into `.dds` texture files.

Textures are how Lumberyard describes the appearance of an object's surface. Stacking several textures lets you control separate facets of how the material looks. The texture-map types Lumberyard recognizes are listed below, and these are the ones you'll reach for most often alongside the default [Illum](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-illum.md) shader.

[Diffuse](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-diffuse.md)
Sets the material's base color — perhaps a close photo of marble or wood grain. A diffuse texture isn't required; when a flat color is all you want, supply a diffuse color or tint instead.

[Normal](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-normal-intro.md)
Fakes surface bumps on the material. A normal map can give a low-polygon mesh the illusion of high-resolution detail. It never alters the real geometry it's mapped onto — it only mimics differences in height. A rock wall wearing a normal map, for example, can seem pitted and raised, catching light and shadow when you look straight at it, yet from a side angle its outline reveals a flat surface.

Specular
Sets how shiny a surface is and what color its reflective highlights take. Bright pixels (white or light tones, say) read as glossy, like metal trim, whereas darker pixels (black, gray, or similar) read as duller, like leather.

[Detail](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-detail-intro.md)
Adds extra fidelity for close inspection. The map is usually a small image repeated many times across a bigger surface. That detail only registers up close; from afar the object keeps its ordinary look. A boulder, for instance, might pick up scratches, dents, or a pitted texture when seen nearby, and human skin can read as smooth from a distance but show pores and flaws up close. To turn it on, enable **Detail Mapping** under **Shader Generation Params**.

[Heightmap](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-displacement-intro.md)
Encodes height or elevation as a grayscale image spanning 256 shades, with black marking the lowest points and white the highest. For sprawling terrain, [32-bit heightmaps](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-heightmap-import.md) are the recommended choice. Unlike normal mapping, a heightmap actually reshapes the geometry of whatever it's applied to — which matters a great deal for terrain, since objects and players have to react to those elevation shifts. Within the **Material Editor**, Lumberyard's heightmap setting can drive offset bump mapping, [POM], silhouette POM, and displacement mapping.

Emittance Multiplier
Multiplies the emissive color with RGB texture.

[Decal Opacity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-decal-intro.md)
Alpha mask used for decal entities. To use, enable **Decal** under **Shader Generation Params**.

Emittance
Multiplies the emissive color with RGB texture. Emissive alpha mask is contained in alpha channel.

### Shaders

[Shaders](material-texture-shader-concepts.md) lean on real physical laws and material properties to model the way light striking an object behaves. The payoff is that materials stay believable as the lighting around them changes. Shaders fall into two broad camps — metallic and nonmetallic. Iron, gold, and copper are metallic examples, while plastic, stone, wood, skin, and glass are nonmetallic. A single shader can also blend metal and nonmetal together.
