# Setting Material Opacity: Setting Material Opacity

<a id="source-setting-material-opacity"></a> <a id="source-setting-material-opacity-1"></a>

Opacity describes how transparent an object is. It matters whenever you rely on an alpha channel to drive transparency.

**To set opacity for a material**

1. From Lumberyard Editor, choose **Tools**, **Material Editor**.

1. Within the **Material Editor**, locate your asset by searching or browsing, then select it.

1. The opacity settings let you flip between alpha blend and alpha test modes. With alpha blend mode you can enable soft, semi-transparent opacity; alpha test mode is the faster option and renders a hard black-and-white edge off the alpha map.

Under **Opacity Settings**, you can tune these parameters:
   + **Opacity** – Picks the opacity mode and the material's transparency amount. Use a value from **0** to **99** for alpha blend mode; set it to **100** for alpha test mode.

     Illustration: example renders at **Opacity**=**99** with **AlphaTest**=**0**, **Opacity**=**99** with **AlphaTest**=**10**, and **Opacity**=**50** with **AlphaTest**=**0** ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-opacity.md)).

   + **Alpha Test** – Pushes the alpha edge toward black or white. A value under **50** biases it to the alpha map's white; a value over **50** biases it to the alpha map's black.

     Illustration: example renders at **Opacity**=**100** with **AlphaTest**=**0**, **Opacity**=**100** with **AlphaTest**=**1**, and **Opacity**=**90** with **AlphaTest**=**50** ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-opacity.md)).

   + **Additive** – Turn this on to add the material color onto the background color, which brightens the object's color.
