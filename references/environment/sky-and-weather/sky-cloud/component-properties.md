# Sky Cloud: Sky Cloud Component Properties, Volumetric Rendering Parameters, Movement Parameters, Display Parameters, Generation Parameters

<a id="source-sky-cloud-component-properties"></a> <a id="source-volumetric-rendering-parameters"></a> <a id="source-movement-parameters"></a> <a id="source-display-parameters"></a> <a id="source-generation-parameters"></a>

Illustration: Sky Cloud component properties in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

The **Sky Cloud** component's properties fall into the categories below. See each section for the detailed parameter descriptions.

**Cloud material**
Assigns the material for [common cloud rendering](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-common-cloud.md). By default this is `baseclouds.mtl`. Click (**…**) to choose another material built on the common cloud shader.

**[Volumetric Rendering](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md#component-sky-cloud-properties-volumetric)**
Turns on [volumetric cloud rendering](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-volumeobject.md) and sets the cloud's material and density.

**[Movement](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md#component-sky-cloud-properties-movement)**
Sets how the clouds drift over time.

**[Display](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md#component-sky-cloud-properties-display)**
Sets which visual aids appear while you view the cloud in Lumberyard Editor.

**[Generation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md#component-sky-cloud-properties-generation)**
Sets the parameters used to generate clouds when you click **Generate**.

### Volumetric Rendering Parameters

Turning on **Volumetric Rendering** produces a realistic-looking volumetric cloud that is [voxelized](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#voxel) and rendered with the [Volume Object shader](../../../rendering/shaders/volume-object-shader.md).

Leaving **Volumetric Rendering** off produces a sprite-based common cloud that uses the [Common Cloud shader](../../../rendering/shaders/common-cloud-shader.md).

| Name | Description |
| --- | --- |
| Enabled | When selected, the cloud renders volumetrically. When cleared, the common cloud shader is used instead. |
| Volume material | The [Volume Object](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-volumeobject.md) based material used to render volumetric clouds. This parameter requires Volumetric rendering to be on. By default it is volumeClouds.mtl. |
| Density | Sets the volumetric cloud's density. This parameter requires Volumetric rendering to be on. |

### Movement Parameters

The **Movement** parameters control how the cloud travels inside its [loop box](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md#component-sky-cloud-loop-box).

| Name | Description |
| --- | --- |
| AutoMove | When selected, the cloud drifts by itself. |
| Velocity | The speed in meters per second and the cloud's motion across the X, Y, and Z axes. |
| FadeDistance | The distance in meters from the loop box edge that marks where the cloud starts fading out before it wraps to the opposite side. |

### Display Parameters

Turn on the **Display** parameters to make the cloud easier to picture while editing.

| Name | Description |
| --- | --- |
| Display Spheres | Shows a sphere for every particle. Turn this on to picture the cloud's full volume. |
| Display Volumes | Shows the box for each volume making up the cloud. Turn this on to see the cloud's general shape. For more information, see [Setting Up Cloud Generation Areas](setting-up-cloud-generation-areas.md). |
| Display Bounds | Shows the bounds of the whole cloud, particles included. Turn this on to help you position clouds. |

### Generation Parameters

The **Generation** parameters set the variables used to build clouds procedurally.

| Name | Description |
| --- | --- |
| Rows | How many rows the cloud texture has. Leave this at 4 when the default cloud material or volume material is in use. |
| Seed | The seed for the random number generator. A given seed produces the same clouds no matter where it's applied. |
| Columns | How many columns the cloud texture has. Leave this at 4 when the default cloud material or volume material is in use. |
| Sprites | How many sprites get generated. |
| Render Row | Which row of the cloud texture is set aside for rendering. |
| Scale | The base scale of the cloud's sprites. |
| Size Variation | The random size spread among the sprites within the cloud. |
| Min Distance | The minimum spacing between the generated sprites inside the cloud. |
| Fill By Volume | Fills the boxes on the child entities according to volume. |
| Fill By Loopbox | Fills the loop box volume rather than the box volumes on the child entities. |
| Generate | Builds a cloud from the current generation variables. |


Prerequisites: [owning Sky Cloud context](creating-a-cloud-with-the-sky-cloud-component.md).
