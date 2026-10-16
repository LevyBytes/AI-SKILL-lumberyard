# Painting Terrain Texture Layers

<a id="source-painting-terrain-texture-layers-terrain-faqs-vegetation-texture-mapping-creating-bodies-of-water-"></a> <a id="source-overview"></a> <a id="source-painting-terrain-texture-layers"></a> <a id="source-painting-terrain-texture-layers-1"></a>

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Painting terrain texture layers in Lumberyard draws on two pieces:
+ The first is a low-resolution texture carrying color data. Seen from a distance, it supplies the underlying color for the base terrain texture. Keep this texture under 512 x 512 pixels.
+ The second is a high-resolution material. Visible up close, it can carry several texture maps — diffuse, bump, specular, and so on. Set its diffuse map to white (255).

How far away low-resolution textures give way to higher-resolution ones is governed by the **DetailLayersViewDistRatio** parameter. To reach it, on the **Terrain** tab of the **Rollup Bar**, choose **Environment** and change the value as needed.

**To paint a terrain texture layer**

1. From Lumberyard Editor, pick **Game**, **Terrain**, **Paint Layers**.

1. On the **Terrain** tab of the **Rollup Bar**, choose **Layer Painter**.

1. Tune the terrain brush settings as needed.
**Radius**
Sets the brush size. Drag the slider to resize it, or use these keyboard shortcuts: **[** to grow the brush radius or **]** to shrink it.
**Color Opacity**
Sets how strongly the brush lays down the layer color. It's a spray brush whose color opacity value drives the opacity at the brush center, fading to transparent toward the edge. Lower values give a more translucent brush; higher values give a more opaque one. A value of **0** turns color opacity off. Drag the slider to set the opacity level, or use these keyboard shortcuts:
   + **Shift+[** lowers the opacity.
   + **Shift+]** raises the opacity.
These keyboard shortcuts let you change both parameters at once by the same amount:
   + **Shift+Ctrl+[** lowers both color opacity and detail intensity.
   + **Shift+Ctrl+]** raises both color opacity and detail intensity.
**Detail Intensity**
Sets how strongly the brush lays down the layer's detail texture. As with color opacity, the detail intensity value drives the intensity (opacity) at the brush center and fades to transparent at the edge. Lower values give a more translucent (less intense) texture; higher values give a more opaque one. A value of **0** turns detail intensity off. Drag the slider to set the intensity level, or use these keyboard shortcuts:
   + **Ctrl+[** lowers the intensity.
   + **Ctrl+]** raises the intensity.
These keyboard shortcuts let you change both parameters at once by the same amount:
   + **Shift+Ctrl+[** lowers both color opacity and detail intensity.
   + **Shift+Ctrl+]** raises both color opacity and detail intensity.
**Mask by Layer Altitude and Slope**
Restricts the material so it paints only between the layer **Altitude** and **Slope** parameters set below.
**Mask by**
Picks a layer to keep it from being painted over.

1. Tune the layer brush settings as needed.
**Brightness**
Changes the brightness of the material's base color. Choose the **Color** box to open the color picker and adjust your material's base color. Choose **Save Layer** when you're finished.
**Altitude**
Defines a minimum and maximum altitude mask for painting; the brush works only within those bounds.
**Slope (degrees)**
Defines a minimum and maximum slope mask for painting; the brush works only within those bounds.
