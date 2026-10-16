# Creating Bodies of water: Creating Bodies of water

<a id="source-creating-bodies-of-water"></a> <a id="source-creating-bodies-of-water-1"></a>

You can build convincing oceans, lakes, rivers, waterfalls, and pools, complete with waves and ripples. Players and objects that touch the water surface set off waves and ripples too. Water draws its look from surface reflections and from how light plays off particles suspended below the surface — you need both for a genuine result.

For rendering bodies of water, Lumberyard provides three different shaders:
+ **[Water Shader](../../rendering/shaders/water-shader/overview.md)** – Oceans only
+ **[WaterVolume Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-watervolume.md)** – Lakes, rivers, ponds, and every other water volume
+ **[Waterfall Shader](../../rendering/shaders/waterfall-shader.md)** – Waterfalls only

Caustics are supported in Lumberyard as well. They're the optical patterns light makes as it refracts through a body of water, throwing light and dark shapes onto the bottom. True-to-life caustics also pick up the water ripples that players and other objects stir up at the surface.

**Note**
For caustics to show, your water volumes must sit at a height of 1 or more in the level.

**Topics**
+ [Preparing the Terrain](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-water-prepare-terrain.md)
+ [Setting Ocean Parameters](setting-ocean-parameters.md)
+ [Creating Rivers](creating-rivers.md)
+ [Adding Waterfalls](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-water-waterfalls.md)
+ [Adding Water Puddles](adding-water-puddles.md)
+ [Adding Fog Beneath Water](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-water-fog.md)
+ [Advanced Water Volume Parameters](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-water-params-ref.md)
