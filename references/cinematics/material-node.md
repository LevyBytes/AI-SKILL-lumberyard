# Material Node: Material Node

<a id="source-material-node"></a> <a id="source-material-node-1"></a>

**Material** nodes let you animate the everyday material properties you'd usually adjust in the **Material Editor**. You can bring **Material** nodes in by way of a sequence or from the **Director** node.

**Note**
A **Material** node's name has to be the full path of the material you mean to animate, exactly as it reads in the **Material Editor**.

It works well to first pick the material you want to animate inside the **Material Editor**.

**To add a Material node in the Track View**

1. From Lumberyard Editor, open **Tools**, **Material Editor**.

1. Browse to the material you intend to animate.

1. Right-click the selected material and choose **Copy Path to Clipboard**. Where the material sits in a material group, pick the group and copy its name to the clipboard.

1. Choose **Tools**, **Track View**.

1. Make or pick an existing sequence or **Director** node to hold the animation.

1. From the node tree, right-click and choose **Add Material Node**, then in the **Material Name** dialog box press **Ctrl+V** to paste the full material path you copied back in step 3, and click **OK**.

1. Where the material lives in a material group, the text turns red on the **Material** node in the Track View. That signals no submaterial has been picked yet.

To bring in a submaterial, do the following:

1. Within the Track View, right-click the **Material** node.

1. Pick the submaterial you mean to animate.

1. The **Material** node text should stop showing red.

1. To attach tracks to the **Material** node, right-click the node name and choose **Add Track**. The table below lists the tracks on offer.

**Material Node Tracks**

| Track | Key Property | Description |
| --- | --- | --- |
| Diffuse | Color (RGB) | RGB values that set a material's base color. |
| Emissive Color | Color (RGB) | RGB values letting objects throw off light and stay visible in the dark. |
| Emissive Intensity | Float (0.00 to 1.0) | A float steering the brightness, faking light cast off the surface so an object glows. |
| Emittance Map Gamma | Float (1.0 to 2.0) | A float stretching the emittance map's lower range, which dims the darker colors. |
| Glossiness | Float (0 to 255) | How sharp or acute the specular reflection reads. Values of `10` or under scatter the reflection; values above `10` tighten it. |
| Indirect Color | Color (RBG) | RGB values that tint the bounce light coming from global illumination. |
| Opacity | Float (0.00 to 1.0) | The level of transparency. Values under `50` lean toward the white end of the alpha channel map; values over `50` lean toward the black end. |
| SSSIndex | Float (0.00 to 3.99) | Governs the subsurface scattering profile and its amount.  For marble, give a value from `0.01` to `0.99`.  For skin, give a value from `1.00` to `1.99`. |
| Specular | Color (RGB) | A material's reflective brightness and color when light strikes the object — the higher the value, the shinier it reads.  For reflections in shades of black and white, give R, G, and B the same value; for colored reflections, give each a different one. |
