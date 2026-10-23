# Adding Detail Bending Effects: Adding Detail Bending Effects, Defining Vegetation Vertex Colors with a DCC Tool, Setting the Detail Bending Parameter

<a id="source-adding-detail-bending-effects"></a> <a id="source-adding-detail-bending-effects-1"></a> <a id="source-defining-vegetation-vertex-colors-with-a-dcc-tool"></a> <a id="source-setting-the-detail-bending-parameter"></a>

The procedural sway of larger foliage stirred by wind or comparable forces is what detail bending describes. You drive that motion through vertex colors painted in your DCC tool.

For detail bending to work cleanly, keep the polygon spread on your foliage geometry even and well tessellated; otherwise visual artifacts can show up.

**Contents**
+ [Defining Vegetation Vertex Colors with a DCC Tool](adding-detail-bending-effects.md)
+ [Setting the Detail Bending Parameter](adding-detail-bending-effects.md)

### Defining Vegetation Vertex Colors with a DCC Tool

Detail bending on vegetation objects is specified through vertex colors. All three RGB channels are used by Lumberyard to steer how the geometry moves. Edit and inspect each channel on its own inside your DCC tool.

As you paint the vertices, lead off with the blue channel to rough in the vegetation object's overall motion. Then move to the red channel with vertex color mode set to additive, working at a low opacity so the effect builds up gradually. Finish with the green channel, again with vertex color mode set to additive and a low opacity so the effect accumulates slowly.

****

| Color | RGB Values | Bending Influence |
| --- | --- | --- |
| Red | 255/0/0 | Irregular bending at the outsides – movement of smaller shapes. Random sinusoidal noise with a high frequency. The red channel works only if the surface normals of the vegetation face horizontally. If the leaf is flat and all normals face up, the red channel has no effect. |
| Green | 0/255/0 | Delays the start of the movement – used to create variations.Random sinusoidal noise with a high frequency.Values less than 0, 255, 0 delay the start of the sinusoidal noise. |
| Blue | 0/0/255 | Bends the leaves up and down – movement of the big shapes. Random sinusoidal noise with a low frequency. Values less than `0`, `0`, `255` introduce a greater amount of the noise. Only the blue channel can stop all movement. You can use the blue channel for the unmoving parts of vegetation, such as the base of a blade of grass or where a leaf attaches to its stem. Also use the blue channel on tree trunks so that they sway in the wind. |

With every channel painted, export your asset as an `.fbx` file. The outcome may resemble what follows.

**Example**

Illustration: Example of painted channels final image. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-detail-intro.md)).

### Setting the Detail Bending Parameter

After the vertex colors are defined, the **Bending** parameter for detail bending still has to be set. That value drives the procedural bending applied to vegetation and runs from `0` to `100`, where `0` produces no bending and `100` gives the strongest effect under environmental wind.

For more information, see, [Adding Global Wind](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/weather-wind-global.md).

**To set the vegetation detail bending parameter**

1. From Lumberyard Editor, choose **Tools**, **Terrain Tool** and then choose **Vegetation**.

1. Within the **Vegetation** section, click the first icon [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-detail-intro.md) to add a vegetation object.

1. From the dialog box, pick your vegetation object and click **OK**.

1. Inside the **Vegetation** section, choose the asset you want to change, then set its **Bending** parameter anywhere from `0.0` to `100`.
Illustration: Example of a tree object with detail bending parameter set. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-detail-intro.md)).

1. With your vegetation object selected, click **Paint Objects**, then click in the viewport to drop the vegetation object.

1. To change the vegetation material, right-click the asset in the **Vegetation** section and choose **Go To Object Material**.

Doing so launches the **Material Editor**, where the material and its [Vegetation Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-vegetation.md) can be edited.

1. In the **Material Editor**, pick the material assigned to the asset whose vertex colors you painted in your DCC.

Beneath **Shader Generation Params**, turn on the following options:
   + **Detail bending**
   + **Leaves** or **Grass**, depending on your use

Checking these options causes several fresh **Shader Params** to show up.

1. Tune the following parameters to reach the look you're after.
   + **Bending branch amplitude** – Drives the amplitude of the blue-painted vertices.
   + **Bending edges amplitude** – Drives the amplitude of the red-painted vertices.
   + **Detail bending frequency** – Drives how frequently the detail bending occurs.

The example below relies on the `am_aspen_01_group.cfg` file from Starter Game.
**Example**

Illustration: the same vegetation rendered with Bending = 2.0 and with Bending = 6.0 ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-detail-intro.md)).
