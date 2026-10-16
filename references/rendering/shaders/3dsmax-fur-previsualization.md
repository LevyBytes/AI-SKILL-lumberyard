# 3DSMax – Fur Previsualization: 3DSMax – Fur Previsualization

<a id="source-3dsmax--fur-previsualization"></a> <a id="source-3dsmax--fur-previsualization-1"></a>

Illustration: Example of using 3DSMax fur previsualization. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previz3dsmax.md)).

**To visualize fur on a mesh**

1. Make sure your renderer is set to **Legacy Direct3D**:

1. Bring up the **Preference Settings** dialog by going to **Customize**, **Preferences**.

1. Pick the **Viewports** tab. The driver in use shows under **Display Drivers**.
Illustration: Example selecting the driver to visualize fur for a mesh. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previz3dsmax.md)).

1. Should it not read **Direct3D 9.0**, click **Choose Driver**, pick **Legacy Direct3D** from the drop-down menu, and click **OK**.
Illustration: Example for displaying driver selection. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previz3dsmax.md)).

1. Bring up the **Material Editor** by going to **Rendering**, **Material Editor**, **Compact Material Editor**.

1. Pick a material you'd like to set up for fur, then click the button just right of the submaterial drop-down menu (it may read "Standard").

Pick **DirectX Shader** and opt to discard the old material.
Illustration: Example of selecting a material to set for the fur. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previz3dsmax.md)).

1. Click in the filename box. Browse to your Lumberyard install folder and pick `dev\Tools\maxscript\fx\Fur.fx`.
Illustration: Example of selecting the fur file name. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previz3dsmax.md)).

1. Within the **Fur.cgfx Parameters** section, set at least the following:
   + **Enable Fur Combing** (disabled/unselected if you haven't prepared your mesh with vertex colors for fur combing)
   + **Use Base Fur Diffuse Map** (unselected/disabled)
   + **Color Texture**
   + **Fur Heightmap**

1. In the viewport, pick your mesh or sub-mesh. Over in the **Material Editor**, click **Assign Material to Selection**.
Illustration: Select the mesh or sub-mesh material picker. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previz3dsmax.md)).

**To apply vertex colors on a mesh**

1. With your object selected, open the **Modify** panel. From the **Modifier List** drop-down menu, pick **VertexPaint**.
Illustration: Example apply vertex colors for a mesh. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previz3dsmax.md)).

1. For fur combing, set the **Channel** to **Vertex Color**.

For fur length scaling, set the **Channel** to **Vertex Alpha**.

1. For fur combing:

1. Click the color swatch under the eraser button and pick the direction you want.

1. Press the **Paint** or **Paint All** button to lay the combing direction onto the mesh.
**Note**
Since meshes default to a white vertex color, it helps to start by **Painting All** with RGB(128, 128, 128). That gives you a default "no combing" baseline to work from.

1. For fur length scaling:

1. Click the color swatch under the eraser button and set the length scale you want in the red channel.

1. Press the **Paint** or **Paint All** button to lay the length scaling onto the mesh.
