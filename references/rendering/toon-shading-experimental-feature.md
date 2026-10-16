# Toon Shading \(Experimental Feature\): Toon Shading \(Experimental Feature\), Toon Shading (Experimental Feature)

<a id="source-toon-shading-experimental-feature"></a> <a id="source-toon-shading-experimental-feature-1"></a>

Toon shading lets you fake cartoon-style visuals for your game. Rather than blend across a shade gradient, it relies on fewer shading colors so 3D graphics read as flat — perfect for giving your game a comic-book or cartoon feel. Behind the scenes, Lumberyard's toon shading maps the scene's luminance into a lookup table, and that table governs how smoothly the surface is shaded to land the look you're after.

A good practice with toon shading is to keep your game art's textures clean and sparse on patterns. In the same spirit, give your models a reduced feature count and a lower level of detail (LOD). Skip that and your models risk turning into dark meshes in the distance because of their feature lines. Dense vegetation polygons, for example, can come out looking too dark or riddled with black lines.

To switch toon shading on, set the console variable (CVAR) `r_AlphaBlendLayerCount` from the console.

Valid values: 0 – 1

For more information, see [Configuring Console Variables](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md#configuring-console-variables-cvars).

In the example level below, toon shading is off (`r_AlphaBlendLayerCount=0`).

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-rendering-toon-shading.md)

In the example level below, toon shading is on (`r_AlphaBlendLayerCount=1`).

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-rendering-toon-shading.md)

A few more examples with toon shading switched on:

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-rendering-toon-shading.md)

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-rendering-toon-shading.md)
