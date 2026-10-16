# Setting Material Lighting and Color Settings

<a id="source-setting-material-lighting-and-color-settings-clone-get-param-color-get-param-number-"></a> <a id="source-overview"></a> <a id="source-setting-material-lighting-and-color-settings"></a> <a id="source-setting-material-lighting-and-color-settings-1"></a>

The Material Editor lets you dial in color along with specular reflection and lighting effects such as specularity, glossiness, and glow.

Enter the diffuse, specular, or emissive color values as RGB, or choose them through the **Colors** dialog box. To open that dialog box, click the color swatch beside the parameter. From there the color picker lets you set hue, saturation, and luminance using either standard or custom colors.

**To set lighting and color settings for a material**

1. In Lumberyard Editor, click **Tools**, **Material Editor**.

1. In the left pane, select the asset that you want to modify.

1. Under **Lighting Settings**, set values for the following parameters:

**Material Lighting and Color Settings**

| Parameter | Description |
| --- | --- |
| Diffuse Color | The base color of a material. |
| Specular Color | How bright and what color a material's reflection is when light strikes the object. Higher values yield a shinier material, and gray-scale values drive the reflective brightness. Pick a tint with the color picker to color the specular reflection. |
| Smoothness | How crisp or sharp the specular reflection appears. At 10 or below the reflection scatters; above 10 it sharpens. Glossiness can't exist without a specular color (reflection), since glossiness governs the reflection's sharpness. |
| Emissive Color | Lets objects give off light and stay visible in darkness. Use it to brighten objects. In contrast to glow, it casts no light onto other objects, and it won't function under deferred shading. |
| Emissive Intensity | Lets objects glow and mimic light pouring from very bright surfaces. Apply it in dark scenes for things like monitors, lamps, fire, and neon. Unlike emissive color, it does cast light onto nearby objects. A diffuse texture's RGB channel can set the glow color and its alpha channel can drive glow mapping, letting you mask out pixels where you want little or no glow. Glow works with the Cloth, HumanSkin, and Illum shaders, and you toggle it through the r_Glow console variable. |
