# Maya – Fur Previsualization: Maya – Fur Previsualization

<a id="source-maya--fur-previsualization"></a> <a id="source-maya--fur-previsualization-1"></a>

Illustration: Example Maya fur visualization. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previzmaya.md)).

**To visualize fur on a mesh**

1. Confirm that the **Cgfx Shader** is turned on.

Within Maya, go to **Windows**, **Settings/Preferences**, **Plug-in Manager**.

Locate `cgfxShader.mll` in the list and confirm that both **Loaded** and **Auto load** are checked.

Restart Maya if you changed anything.
Illustration: Example for setting the cgfxShader parameter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previzmaya.md)).

1. Bring up the **Hypershade** editor by going to **Rendering Editors**, **Hypershade**.
Illustration: Example Hypershade editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previzmaya.md)).

1. Make a new material: within the **Hypershade** window, go to **Create**, **Materials**, **Cgfx Shader**.
Illustration: Example of creating a new material in the Hypershade editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previzmaya.md)).

1. Over in the **Property Editor**, click the folder icon beside the **CgFX File** text box.
**Note**
Should the **Property Editor** not be showing, go to **Windows**, **Property Editor**.
Illustration: Example of navigating to the .cgfx file. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previzmaya.md)).

1. Browse to your Lumberyard install folder and pick `dev\Tools\Maya\fx\Fur.cgfx`.

1. Within the **Fur.cgfx Parameters** section, set at least the following:
   + **Enable Fur Combing** (disabled/unselected if you haven't prepared your mesh with vertex colors for fur combing)
   + **Use Base Fur Diffuse Map** (selected/enabled)
   + **ColorSampler**
   + **FurHeightmapSampler**
Illustration: Example fur height map sampler parameters. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previzmaya.md)).

1. Pick the mesh or sub-mesh you want to visualize fur on, then right-click-hold on the CgFX shader material in **Hypershade**. Pick **Assign Material to Selection**.

1. In the main viewport, hit 6 so that **Shaded Display (with texture maps)** is turned on.

1. Tune fur settings on the material however you like.

**To apply vertex colors on a mesh**

1. Turn on fur combing for the material: on the **Fur.cgfx Parameters**, pick **Enable Fur Combing**.
Illustration: Example of enabling fur combing. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previzmaya.md)).

1. Bring up the **Paint Vertex Color Tool** by clicking the square box next to **Color**, **Paint Vertex Color Tool**.

1. Because Maya won't let you paint alpha on its own across an RGBA color set, start by painting RGBA to set fur length scaling:

1. Over in the tool's **Color** section, choose **RGBA** for the **Channels**.

1. Click the color swatch beside **Color value**. Enter `0.5`, `0.5`, `0.5` as the color using the **RGB, 0.0 to 1.0** mode.

1. Put the alpha value at whatever fur scaling you want.

1. Adjust any other tool settings you need, then apply fur scaling to your mesh.

1. Next, paint RGB on its own to set combing:

1. Over in the tool's **Color** section, choose **RGB** for the **Channels**.

1. Click the color swatch beside **Color value**. Pick the direction you want.

1. Adjust any other tool settings you need, then apply fur scaling to your mesh.
