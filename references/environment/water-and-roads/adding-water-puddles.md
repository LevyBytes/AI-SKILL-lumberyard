# Adding Water Puddles: Adding Water Puddles

<a id="source-adding-water-puddles"></a> <a id="source-adding-water-puddles-1"></a>

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

For believable water puddles and water rifts, reach for non-tiling textures you can drop in as decals. A puddle could be made as a water volume, but decals are gentler on resources. For more on decals, see [Working with Decals](../../rendering/materials-and-textures/working-with-decals.md).

So the puddle blends cleanly into the terrain, give it an alpha channel with a smooth gradient that fades into the ground and hides the seam.

**To add a water puddle**

1. From Lumberyard Editor, pick **Tools**, **Material Editor**.

1. In the Material Editor, pick a fitting material asset.

1. Beneath **Lighting Settings\Specular**, type **85,85,85**

1. Click in your level to drop the puddle.

1. On the **Objects** tab of the **Rollup Bar**, choose **Custom**, **GameVolume**.

1. Beneath **GameVolume Params**, choose **VolumeClass** and pick **WaterVolume**.

1. Click around the puddle to set its boundary points in your level. Double-click the final point to seal the enclosure.
