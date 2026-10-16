# Adding Vegetation: Adding Vegetation, Vegetation Best Practices, Vegetation Recommendations

<a id="source-adding-vegetation"></a> <a id="source-adding-vegetation-1"></a> <a id="source-vegetation-best-practices"></a> <a id="source-vegetation-recommendations"></a>

Realistic trees, bushes, grasses, and other plant life can all be added to your Lumberyard terrain.

**Topics**
+ [Vegetation Best Practices](adding-vegetation.md)
+ [Vegetation Recommendations](adding-vegetation.md)
+ [Vegetation Texture Mapping](vegetation-texture-mapping.md)
+ [Adding Trees and Bushes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-trees.md)
+ [Adding Grass](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-grass-intro.md)
+ [Adding Vegetation Bending Effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-intro.md)
+ [Vegetation Parameters](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-params-ref.md)
+ [Vegetation Debugging](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-debugging.md)
+ [Using SpeedTree 8 for Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-speedtree-lumberyard-intro.md)

### Vegetation Best Practices

As you add vegetation to your terrain level, bear in mind the following best practices, recommendations, and guidelines.
+ Place vegetation by hand to get the tightest control and the best results.
+ Place grass manually to conserve memory.
+ Hold the polygon count on grass blades down as low as you can.
+ Stay within an 8-meter diameter for grass patches; that size strikes a balance between performance and coverage.
+ Specular and opacity texture maps aren't needed on grasses and small plants. For more information, see [Working with Textures](../../rendering/materials-and-textures/working-with-textures.md).
+ Author the **Opacity** texture at a far lower resolution than the rest of the maps.
+ For realistic results, set a **Glossiness** value of 8 or higher.
+ Apply wind bending to grass using the automerged method.
+ Cap touch bending at 72 bones per tree.

### Vegetation Recommendations

When you build vegetation in your DCC tool, the following settings are recommended.

****

| Vegetation | Polygon Range | Texture Size | Proxies | Material IDs |
| --- | --- | --- | --- | --- |
| Grass | 0-300 | 512x512 | Bending | Grass, grass proxy |
| Bushes | 300-600 | 1024x1024 | Bending, collision | Leaf, leaf proxy |
| Small Trees | 600-1000 | (2) 1024x1024 | Bending, collision ** | Trunk, leaf, leaf proxy |
| Large Trees |  | (2) 1024x1024 | Bending, collision *** | Trunk, leaf, leaf proxy, trunk proxy |

** Smaller breakable tree trunks are physicalized.

*** Larger non-breakable tree trunks are not physicalized.
