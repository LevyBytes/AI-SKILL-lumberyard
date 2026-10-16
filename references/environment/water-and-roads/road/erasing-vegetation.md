# Road: Erasing Vegetation, RoadRequestBus Interface, RoadsAndRiversGeometryRequestsBus Interface

<a id="source-erasing-vegetation"></a> <a id="source-roadrequestbus-interface"></a> <a id="source-roadsandriversgeometryrequestsbus-interface"></a>

Vegetation around the borders of a road can be cleared away.

**To erase vegetation**

1. Within the **Road** component's properties, under **Vegetation Editing**, set the **Erase width**. That parameter controls how much vegetation gets cleared at the road's edges.

1. Set the **Erase variance**. That parameter randomizes vegetation removal so the edge reads more naturally.

**Example**
This image shows the road with no vegetation cleared.

Illustration: Road with no vegetation erased. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).

**Example**
This image shows the road with **Erase width** at `0`.

Illustration: Road with Erase width set to 0. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).

**Example**
This image shows the road with **Erase width** at `1` and **Erase variance** at `5`.

Illustration: Road with Erase width set to 1 and Erase variance set to 5. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md)).

### RoadRequestBus Interface

Through the `RoadRequestBus` EBus interface, the request functions below let you communicate with the other components in your game.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| Rebuild | Kicks off a complete rebuild of the road object, covering both geometry and render node generation. | None | None | Yes |
| SetIgnoreTerrainHoles | Chooses whether the road texture is permitted to draw over terrain holes. | Boolean | None | Yes |

### RoadsAndRiversGeometryRequestsBus Interface

Through the `RoadsAndRiversGeometryRequestsBus` EBus interface, the request functions below let you communicate with the other components in your game.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| `SetVariableWidth` | Assigns the variable width along the river by spline index. | AZ::u32, float | None | Yes |
| SetGlobalWidth | Assigns one uniform global width across the road or river. This value is added on top of the variable width that the spline width attribute supplies. With no width attribute set, the spline geometry keeps a uniform width equal to this value. | float | None | Yes |
| SetTileLength | Assigns the tile length, the texture mapping scale running along the geometry spline. | float | None | Yes |
| SetDesiredGranularity | Assigns the desired granularity, the polygon size along the road or river. Smaller numbers produce more polygons. | float | None | Yes |

Prerequisites: [owning Road context](properties.md).
