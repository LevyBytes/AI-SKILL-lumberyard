# Road: Road, Road Properties, Creating a Road

<a id="source-road"></a> <a id="source-road-1"></a> <a id="source-road-properties"></a> <a id="source-creating-a-road"></a>

****

| --- |
| This is a [preview] feature whose behavior may still change. |

Use the **Road** component to lay down paths inside Lumberyard Editor. By draping a texture over the existing terrain texture, you can build roads that hug the terrain's contours. The **Align heightmap** feature pairs with the **Road** component to reshape terrain to match the height and curve of a road you've placed.

The **Road** component is only available once you enable the **Roads and Rivers** gem. For more information, see [Add modular features and assets with Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).

To define its course along the X, Y, and Z axes, the **Road** relies on the **[Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)** component. Once a road is placed, its spline points stay editable.

**Note**
A road can be regenerated at runtime by editing its spline, but the operation is slow. Continuously editing the spline at runtime is not recommended.

**Topics**
+ [Road Properties](properties.md)
+ [Creating a Road](properties.md)
+ [Modifying Road Width](modifying-road-width.md)
+ [Setting Road Material Properties](modifying-road-width.md)
+ [Using Roads to Modify Terrain](modifying-road-width.md)
+ [Erasing Vegetation](erasing-vegetation.md)
+ [RoadRequestBus Interface](erasing-vegetation.md)
+ [RoadsAndRiversGeometryRequestsBus Interface](erasing-vegetation.md)

### Road Properties

Illustration: Road component properties. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).

Here are the **Road** properties:

****

| Name | Description |
| --- | --- |
| Global width | How wide the road is. |
| Per-Vertex Width Modifiers | A width at one vertex that gets added to or subtracted from the global width. For more information, see [Modifying Road Width](modifying-road-width.md). |
| Elements | The road's points, or vertices. Each vertex takes either a positive or a negative number. |
| Segment length | The length of an individual segment. Shorter segments raise the polycount that forms the road surface. Use smaller segment lengths for a road with smooth corners. |
| Tile length | The length of the road's texture. Tune Tile length together with Segment length so textures don't stretch. |
| Sort priority | A priority you can apply for cases where one road is drawn above or below another. |
| View distance multiplier | How far away the road stays visible. Raising the number extends the visibility range.  It defaults to `1`. |
| Minimum spec | The lowest system configuration level at which the effect shows. Configurations below the chosen value cause the road to disappear. Pick from Low, Medium, High, VeryHigh, and Never.Default value: **Low** |
| Road material | Assigns the road's material. For more information, see [Setting Road Material Properties](modifying-road-width.md). |
| Ignore terrain holes | When on, the road texture draws over terrain holes. |
| Border width | The width of the border that extends out from each side of the road. Use it together with the [**Align heightmap**](modifying-road-width.md) feature. |
| Erase width | How far back from the road's edges vegetation gets cleared. A value of `0` clears only the vegetation sitting on the road. Positive values widen the cleared band beyond the road's edge, while negative values leave some vegetation inside the road's borders.  For more information, see [Erasing Vegetation](erasing-vegetation.md). |
| Erase variance | Adds randomness to vegetation removal so the road edges read more naturally. |

### Creating a Road

**To create a road**

1. [Create an entity.](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md)

1. [Add](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working-adding.md) the **Road** component.

1. Add the **[Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)** component.

The road's path and shape come from the **Spline** component. To learn how to add, remove, and edit individual points, see [Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md).

A new road comes with the default material **defaultRoad**. By default the **Spline** component uses the **Linear** **Spline Type** and holds four vertices (0, 1, 2, 3). For a road that curves smoothly, switch to the [**Bezier**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md#spline-type-bezier) **Spline Type**.

Illustration: Basic road with default road material and four vertices placed with Linear Spline Type. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).
