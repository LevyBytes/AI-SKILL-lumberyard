# Fur Features: Fur Features, Anisotropic Specular Highlights, Subsurface Scattering, Simulated Self-Shadowing, Fur in Shadows

<a id="source-fur-features"></a> <a id="source-fur-features-1"></a> <a id="source-anisotropic-specular-highlights"></a> <a id="source-subsurface-scattering"></a> <a id="source-simulated-self-shadowing"></a> <a id="source-fur-in-shadows"></a>

Drawing on assorted [Fur Material Settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-materialsettings.md) and [Fur Console Variables](fur-console-variables.md), the fur shader lends your furry entities believable highlights, dynamic shadows, reactive motion, and a good deal more.

**Topics**
+ [Anisotropic Specular Highlights](fur-features.md)
+ [Subsurface Scattering](fur-features.md)
+ [Simulated Self-Shadowing](fur-features.md)
+ [Fur in Shadows](fur-features.md)
+ [Bending](bending.md)
+ [Motion Bending](motion-bending.md)
+ [Level of Detail](level-of-detail.md)

### Anisotropic Specular Highlights

When a mesh supplies [fur combing](fur-combing.md) data, anisotropic specular highlights become available. The feature produces highlights that look "banded" running crosswise to the fur strands. Look at how the green light's highlight bands across the bear's fur.

Illustration: Example anisotropic highlights for fur rendering. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-features.md)).

Where the mesh vertex color sets fur length to `0`, no anisotropic highlights appear. So fur-free regions such as a nose, mouth, or claws get isotropic (hotspot) highlights rather than the banded, anisotropic kind.

Illustration: Example fur shader reference for non-furry areas. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-features.md)).

### Subsurface Scattering

Around the fur's silhouette edges, where there's less inscattering and absorption, the fur shader mimics subsurface scattering. The upshot is a glow whenever the fur is backlit. Tune the feature through the material parameters **SSS Strength** and **SSS Falloff**.

Illustration: Example of subsurface scattering for fur rendering. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-features.md)).

### Simulated Self-Shadowing

For the look of fur shadowing itself, you can assign a blend color or a blend layer. Do this by turning on **Fur Blendlayer** or **Fur Blend color**. With both on, only **Fur Blendlayer** applies. Then pick the color with the **Fur Self Shadowing Color** property. That value gets interpolated with the default diffuse texture, with self-shadowing intensifying toward the mesh surface.

The image below shows a furry sphere with no self-shadowing (1), the same sphere using fur blend color (2), and once more with fur blendlayer (3).

Illustration: Example furry sphere without shadowing, fur blend color, and blendlayer. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-features.md)).

Change how fast the interpolation runs through the material parameter **Fur Self Shadowing Bias**.

Illustration: Example adjusting interpolation speed with the Fur Self Shadowing Bias parameter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-features.md)).

### Fur in Shadows

A shadow cast by fur sharpens the silhouette. Without fur casting a shadow, you'd just see a smooth edge on whatever structure the fur sits over. The image below shows the bear's fur shadow on the wall.

Illustration: Example fur in shadows. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-features.md)).

Shadow passes can include fur, wind-driven bending and all. In those passes the fur is alpha-tested.

Adjust this through the material parameter **Fur Fins Alpha Test**.

You can also switch on fur in shadows with the console variable `r_furfinshadowpass`.
