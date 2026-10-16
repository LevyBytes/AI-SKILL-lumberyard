# Setting Ocean Parameters: Setting Ocean Parameters

<a id="source-setting-ocean-parameters"></a> <a id="source-setting-ocean-parameters-1"></a>

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Every new level you create comes with an ocean by default, waves and reflections included. That ocean runs on the [Water Shader](../../rendering/shaders/water-shader/overview.md). Its various properties and effects are yours to change.

**To set ocean parameters**

1. On the **Terrain** tab of the **Rollup Bar**, choose **Environment**.

1. Beneath **Ocean**, set these parameter values:
   + **Material** – Choose the (**...**) icon to reach Material Editor and pick your asset.
   + **Caustic depth** – Set how deep caustic effects stay visible.
   + **Caustic intensity** – Scale the caustic strength against the water surface normals.
   + **Caustic tiling** – Scale the caustic tiling against the water surface normals. You can scale caustics on their own, separate from the surface material, when strong tiled normals call for it, or the reverse.
