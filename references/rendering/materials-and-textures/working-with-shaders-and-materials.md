# Working with shaders and materials: Working with shaders and materials

<a id="source-working-with-shaders-and-materials"></a> <a id="source-working-with-shaders-and-materials-1"></a>

Materials, textures, and shaders are tightly linked. To build a material, you pick a shader and then define properties and attributes the shader uses to render the object, such as color, specularity, and texture. The shader, in turn, fully determines the object's appearance. Lumberyard runs on physically-based rendering (PBR) shaders, which draw on real physical laws and material properties to describe how light meets object surfaces. The upshot is that game-object materials read as realistic across every lighting condition. See [Shader Rendering System](../shaders/shader-rendering-system.md) for more.

Computer monitors work in the sRGB color space rather than RGB. sRGB affords finer precision in the darker tones the human eye notices most, and it also reduces banding artifacts. Always keep your monitor properly calibrated. Under sRGB, a 50% mid-gray isn't 0.5 or 127; it's 0.5 raised to the inverse of gamma 2.2, which lands at 187 in Adobe Photoshop. In Photoshop, set color management to sRGB and Gray-to-Gray Gamma 2.2. Gray frequently defaults to Dot Gain 20%, which shifts the alpha channel's color; a value of 127 then arrives in Lumberyard as 104 and produces inconsistencies.

The Material Editor is the main tool for building materials, doing texture mapping, configuring opacity and lighting effects, setting shader parameters, applying vertex deformations and tessellation, and more, as pictured below.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-intro.md)

**Topics**
+ [Concepts](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-concepts.md)
+ [Shader Rendering System](../shaders/shader-rendering-system.md)
+ [Shader Reference](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-intro.md)
+ [Selecting Material Surface Type](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-surface-types.md)
+ [Setting Material Opacity](setting-material-opacity.md)
+ [Setting Material Lighting and Color Settings](setting-material-lighting-and-color-settings.md)
+ [Material ID Mapping in Autodesk 3ds Max](material-id-mapping-in-autodesk-3ds-max.md)
+ [Working with Textures](working-with-textures.md)
+ [Working with Substances](working-with-substances/creating-substances-for-lumberyard.md)
+ [Working with Blend Layers](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-blend.md)
+ [Parallax Mapping](parallax-mapping.md)
+ [Using Vertex Colors](using-vertex-colors.md)
+ [Customizing Post-Processing Effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/effect-groups-customizing-intro.md)
+ [Toon Shading (Experimental Feature)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-rendering-toon-shading.md)
+ [Order-Independent Transparency](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-rendering-order-independent-transparency.md)
