# Using AutoMerged Wind Bending Effects: Using AutoMerged Wind Bending Effects

<a id="source-using-automerged-wind-bending-effects"></a> <a id="source-using-automerged-wind-bending-effects-1"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Wind motion on automerged vegetation is physically accurate, driven by a mix of wind environment properties and assorted vegetation properties. Grass is the recommended use case for it.

By merging multiple meshes across several sectors that share the same material and texture, automerged vegetation lowers draw-call counts while still letting you scatter grass patches of any quantity or size across the terrain. Single grass-blade objects can be painted on the terrain as well as on brushes at independent heights, and they get fused into larger chunks on the fly.

Switching AutoMerged on causes touch bending, vertex colors, and detail bending settings to be disregarded entirely, leaving the AutoMerged parameters as the sole driver of vegetation movement. For more information, see [Adding Touch (Collision) Bending Effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-touch-intro.md) and [Adding Detail Bending Effects](adding-detail-bending-effects.md).

**To enable AutoMerged vegetation and set parameters**

1. On the **Terrain** tab of the **Rollup Bar**, click **Vegetation**, **Add Vegetation Object**.

1. Open the **Objects** tree and pick the grass object you intend to change.

1. Tick the **AutoMerged** check box, then tune the following parameter values:
   + **Stiffness** – Sets how stiff the vegetation is
   + **Damping** – Sets the level of damping applied to the bending motion
   + **AirResistance**–- Sets a degree of bending comparable to the **Bending** parameter described in [Setting the Detail Bending Parameter](adding-detail-bending-effects.md).

Acting together, the four AutoMerged parameters govern how much and what kind of bending the vegetation object shows as it responds to wind and breezes. For more information, see, [Adding Global Wind](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/weather-wind-global.md).
