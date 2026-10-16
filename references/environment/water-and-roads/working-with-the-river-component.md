# Working with the River Component

<a id="source-working-with-the-river-component"></a> <a id="source-working-with-the-river-component-1"></a> <a id="source-creating-a-river"></a> <a id="source-modifying-the-river-width"></a> <a id="source-erasing-river-vegetation"></a> <a id="source-setting-river-material-properties"></a>

The procedures that follow show how to create a river and adjust its look.

**Contents**
+ [Creating a River](working-with-the-river-component.md)
+ [Modifying the River Width](working-with-the-river-component.md)
+ [Erasing River Vegetation](working-with-the-river-component.md)
+ [Setting River Material Properties](working-with-the-river-component.md)

### Creating a River

For a convincing river, use the **River** component's **Carve River Bed** tool to shape the surrounding terrain. The tool digs out a riverbed and raises riverbanks along the edges so they sit above the river's water level.

The riverbed can also take a texture distinct from the terrain around it, which is handy when the water reads as translucent. For more on painting the terrain, see [Painting Terrain Texture Layers](../terrain-and-vegetation/painting-terrain-texture-layers.md).

**To create a river**

1. [Create an entity.](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md)

1. [Add](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working-adding.md) the **River** component.

1. Add the **[Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)** component.

The path and shape of the river come from the **Spline** component. For how to add, remove, and edit individual points, see the **[Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)** component.

1. Under **Terrain Editing**, set values for these parameters:
   + **Border width** – Sets how wide the slope is on the river's sides.
   + **Embankment height** – Sets how tall the hills on the river edges are. When the river sits at ground level, this parameter makes it look like the water flows in the riverbed.
   + **Depth of the river bed** – Sets how deep the riverbed is.
   + **Riverbed width offset** – Sets the riverbed's width relative to the river's width. A value of `0`, for instance, makes the riverbed match the river's width; `-1` makes it one meter narrower than the river; `1` makes it one meter wider.

1. Click **Carve River Bed**.

**Example**
A river sitting on the ground before any riverbed is carved.

A river with a **Border width** of `5.0`, **Embankment** of `1.0`, **Depth** of `2.0`, and **River bed offset** of `-1`.

A river with a **Border width** of `10.0`, **Embankment** of `3.0`, **Depth** of `2.0`, and **River bed offset** of `-1`.

You can also drop the river beneath ground level and carve the riverbed there, which yields a different kind of terrain deformation.
A river with a **Border width** of `10.0`, **Embankment** of `1.0`, **Depth** of `2.0`, and **River bed offset** of `-1`. This river sits below ground level.

### Modifying the River Width

The **Global width** parameter lets you change the river's width. It affects every point along the river.

For finer control over width, adjust individual points through the **Per-Vertex Width Modifiers** parameter.

**To adjust the width of individual points**
+ In the **River** component, enter a negative or positive number for the element you want to change.

A negative number subtracts from the **Global Width** parameter and a positive number adds to it. A value of `0` leaves that point at global width.
**Example**

This river's global width is 2, and the width at the selected point is set to `5`, so the total width there comes to `7`.

### Erasing River Vegetation

Vegetation along the river's borders can be erased.

**To erase vegetation**

1. In the **River** component, for **Vegetation Editing**, set the **Erase width**. This sets how much vegetation gets erased at the river's edges.

1. Set the **Erase variance**. This parameter randomizes vegetation removal so the edge looks more natural.

### Setting River Material Properties

The road material has to use the [WaterVolume Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-watervolume.md).

**To set the river material**

1. Press **M** or go to **Tools**, **Material Editor**

1. Choose the **defaultRiver** material or another river material that fits.

For details on the **WaterVolume Shader** properties, see [WaterVolume Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-watervolume.md).
