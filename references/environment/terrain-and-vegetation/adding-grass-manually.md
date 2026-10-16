# Adding Grass Manually: Adding Grass Manually

<a id="source-adding-grass-manually"></a> <a id="source-adding-grass-manually-1"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Painting grass into your terrain is fast, but going the manual route conserves memory while giving you finer control and a more believable effect.

**To manually add grass**

1. From Lumberyard Editor, click **Tools**, **Material Editor**.

1. Open the tree on the left and choose a fitting asset.

1. Beneath **Material Settings**, pick the **Vegetation** shader.

1. Beneath **Shader Generation Params**, pick **Grass**.

1. Tweak the remaining settings and parameter values until you get the look you want.

1. Click **Assign Object to Item**, then close Material Editor.

1. Depending on your terrain, you may need to tick the **AlignToTerrain** check box on the **Terrain** tab of the **Rollup Bar**.

1. Click to drop grass into your level, repeating as often as needed.

**Note**
Newly added or moved grass can occasionally jump around. That happens when you drop vegetation somewhere too crowded to hold it; the vegetation then snaps back to its previous spot and shows a red outline. From there you can reposition it elsewhere or remove it.
