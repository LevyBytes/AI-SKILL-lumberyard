# Displacement Mapping Best Practices: Displacement Mapping Best Practices

<a id="source-displacement-mapping-best-practices"></a> <a id="source-displacement-mapping-best-practices-1"></a>

To get the best outcome when building displacement maps, follow the best practices below.

**Content Creation Practices**
+ Store the displacement map in your texture's alpha channel. This map type ignores the RGB values, which you can leave empty.
+ Apply the _displ suffix. For instance, `road.tif` becomes `road_displ.tif`.

**Game Implementation Practices in Lumberyard**
+ In Lumberyard Editor, dial the performance up to **High** or **Very High** for your target platform.

**To set the graphics performance for your target platform**

1. In Lumberyard Editor, choose **Edit**, **Editor Settings**, **Graphics Performance**.

1. Choose your platform, then choose the performance setting.
+ The console variable `e_ShadowsTessellateCascades=1` turns on shadows for tessellated geometry. Reach for this console variable sparingly, because the feature drives up performance cost.
+ Apply the **Displacement Map** preset to hold _displ textures, where height maps become A8 textures. If no displacement shows, open the texture file in the **Material Editor** and check the preview render; should the file not be A8, repair the preset, save, and reload.
+ In the **Material Editor**, under **Shader Generation Params**, choose the **Displacement mapping** parameter. Then, under **Texture Maps**, assign the displacement map to the **Height Map** parameter.
