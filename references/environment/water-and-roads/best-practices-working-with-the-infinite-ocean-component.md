# Best Practices Working with the Infinite Ocean Component: Best Practices Working with the Infinite Ocean Component

<a id="source-best-practices-working-with-the-infinite-ocean-component"></a> <a id="source-best-practices-working-with-the-infinite-ocean-component-1"></a>

Consider these recommended practices as you work with the **Infinite Ocean** component.
+ A default ocean comes straight from the stock **Infinite Ocean** component parameters paired with the `ocean_default.mtl` material, and you're free to adjust those settings however you like.
**Note**
Editing the `ocean_default.mlt` material carries over to every level whose ocean relies on that material.
+ The hues feeding the ocean's look are adjustable.
  + On the **Infinite Ocean** component side, reach for the **Color** and **Near Fog Color** parameters. For more information, see [Fog](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md#infinite-ocean-component-properties-fog).
  + On the water material (`ocean_default.mlt`), turn to the **Diffuse Color** and **Specular Color** parameters. For more information, see [Water Shader Material for the Infinite Ocean Component](water-shader-material-for-the-infinite-ocean-component.md).
+ Combine reflections together with the underwater fog to land the water look you're after. For more information, see [Reflection](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md#infinite-ocean-component-properties-reflection) and [Fog](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md#infinite-ocean-component-properties-fog).
+ A drab environment yields drab reflections on the water, so build an engaging sky and a graded skyline. For a night setting, lean on bright accents like city lights.
+ Apply foam effects with restraint.
+ How far ocean reflections draw is bound to the terrain detail draw distance.

**To customize the ocean appearance for a specific level, do the following:**

1. Head to the `lumberyard_version/dev/Engine/EngineAssets/Materials/Water/ocean_default.mtl` directory and duplicate `ocean_default.mtl` into a separate file.

1. Point the **Infinite Ocean** component at that new file. See [General](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md#infinite-ocean-component-properties-general).

1. Within the Material Editor, tailor the material settings for the level you're on.

**Tip**
To keep performance healthy, the following is recommended:
Turn these parameters off when your level has no need for sun reflection.
Turn this parameter off when your level has no need for foam.
When caustic rendering isn't needed, drop the **Caustic Multiplier** parameter to `0` to switch it off.
